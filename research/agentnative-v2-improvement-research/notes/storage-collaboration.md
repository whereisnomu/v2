# Storage, versioning и distributed collaboration для `v2`

Статическое исследование checkout `agentnativeinc/v2` на commit
`66a323be7a4f3afea20e4d14f3dd99b68d5aea07` (`v0.11.3`). Проектный код, сборка,
e2e и реальные API не запускались. В этой заметке рассматриваются только storage,
versioning, transfer и совместная работа; это не утверждение о фактическом поведении
production-сервиса `v2.video`, если оно не следует из клиентского кода.

## Короткий вывод

У `v2` уже есть хорошее локальное ядро: бинарные файлы хранятся один раз по SHA-256,
`assets.json` связывает пути с точными bytes, Git хранит текст и metadata, а тег `vN`
даёт пользователю понятную последовательность версий. `store.Put` сначала делает
копию, считает hash и выполняет atomic rename; `store.Get` проверяет hash перед тем,
как положить bytes в рабочее дерево (`internal/store/store.go:14-52`). Это надёжнее,
чем просто коммитить большие `.mp4` в Git.

Главный недостающий слой — не ещё один тип локального object store, а явная
распределённая модель:

1. **immutable snapshot manifest** для всего результата: Git commit, assets, media,
   render/proxy и provenance должны иметь один корневой digest;
2. **mutable refs с optimistic concurrency**: `main`, `published` и review branches
   должны обновляться как compare-and-swap по ожидаемому старому head;
3. **идемпотентный protocol operation**: потерянный ответ на `push` не должен
   приводить к дубликату версии или к неопределённому состоянию;
4. **возобновляемый pull**, а не только push: сейчас незавершённый upload продолжает
   переданные части, но незавершённая загрузка blob начинается снова с начала;
5. **отдельная модель collaboration** для комментариев, маркеров и timeline. Git и
   `vN` хорошо подходят для последовательных agent-сессий, но не задают семантику
   двух одновременных редакторов.

Рекомендуемый путь — сохранить локальную модель и добавить поверх неё небольшой
manifest/ref protocol. Git LFS, Git partial clone, event log, locks и CRDT полезны
как отдельные идеи, но ни один из них не должен целиком заменить текущий local-first
workflow.

## 1. Что есть в текущем `v2`

### Локальная content-addressed модель

Видимая схема разделяет четыре сущности:

- рабочие файлы проекта и Git-история;
- `.v2/objects/<sha256>` для binary bytes;
- Git-tracked `assets.json`, где для каждого пути записаны `sha256`, размер и
  источник;
- `commit.json` и тег `vN`, где находятся prompt, model, changes, assemble, render и
  время сохранения.

Это прямо зафиксировано в `docs/decisions.md:15-38`, а `saveVersion` сканирует
рабочее дерево, кладёт binary в store, записывает assets и создаёт Git commit/tag
(`cmd/v2/save.go:66-167`). Поэтому Git commit уже является криптографическим корнем
для tracked text и `assets.json`, но не является отдельным digest всего remote
артефакта: posters, 1080p preview, bundle и server-side отношения добавляются при
push.

Защита локальных bytes сделана добротно для текущего масштаба:

- hash считается с копии, а не с файла, который агент может ещё менять;
- запись объекта выполняется через временное имя и rename;
- чтение объекта повторно хешируется перед materialize;
- одинаковые bytes дедуплицируются по SHA-256.

Это сильная основа, но в заметной части это **blob addressing**, а не полноценное
**snapshot addressing**. Зная hash одного файла, нельзя восстановить из него весь
проект, состав render pipeline или связь с конкретным timeline без дополнительного
metadata.

### Push: хороший resumable upload, но не transaction protocol

`pushBuild.version` для каждой версии строит payload с commit hash, Git bundle,
списком файлов, changes и render metadata (`cmd/v2/pushbuild.go:75-136`). Для render
добавляются poster и при необходимости 1080p preview (`:149-190`). Код, bundles и
media представлены как blobs, а перед загрузкой клиент запрашивает отсутствующие
hashes (`cmd/v2/push.go:49-80`, `:126-144`).

Большие blobs отправляются multipart:

- part size — 64 MiB, максимум 10 000 частей (`cmd/v2/api.go:23-33`);
- `r2Start` создаёт upload, parts получают signed URLs;
- `ETag` каждой успешно отправленной части сохраняется в
  `.git/v2-uploads.json`;
- повторный `v2 push` пропускает уже записанные parts и вызывает `r2Complete`
  (`cmd/v2/upload.go:19-30`, `:135-205`);
- ошибки части повторяются до трёх раз (`cmd/v2/upload.go:207-236`).

Это соответствует базовой модели multipart storage: initiate → upload parts →
complete; S3-документация также подчёркивает, что part number позиционирует часть,
повторная загрузка того же номера заменяет прежнюю, а завершение строит объект в
порядке номеров. См. [S3 Multipart Upload Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html),
разделы “Multipart upload process”, “Parts upload” и “Multipart upload completion”.

Но текущая модель не видна как атомарная distributed transaction:

- клиент отправляет `versions` в `POST`-подобный `cli:push`, но в checkout не видно
  `expectedHead`, `operationId` или compare-and-swap condition;
- `nextVersion` вычисляется как `max(local vN)+1` (`cmd/v2/versions.go:23-53`),
  то есть `v4` — локальный номер, а не глобальный branch ref;
- при потере ответа на финальный `cli:push` клиент не имеет видимой операции
  `status(operationId)`, по которой можно отличить “не применилось” от “применилось,
  но ответ потерян”;
- `v2-uploads.json` хранит upload ID и ETags, но не записывает явно schema version,
  part size, source fingerprint, создание/истечение upload и operation ID;
- конкурентный запуск двух `push` в одном working tree не защищён видимым lock-файлом
  на этот журнал.

Точный server-side outcome неизвестен: Convex/R2 implementation и API contract в
репозитории отсутствуют. Поэтому это не доказанная уязвимость production, а
архитектурный пробел, который нужно закрыть контрактом и e2e-тестом.

### Clone: возобновление на уровне blob, но не на уровне частей

`clone` получает site metadata, строит план из Git versions и replayed versions,
создаёт `.part`, сохраняет скачанные объекты и только после полного успеха переименовывает
каталог в итоговый (`cmd/v2/clone.go:105-189`). `fetch` сначала дедуплицирует нужные
hashes и запрашивает URL пачками (`cmd/v2/clonefetch.go:50-97`).

Однако `download` пишет blob во временный файл, последовательно читает все URL и
проверяет hash только после полного скачивания (`cmd/v2/clonefetch.go:100-138`).
Если соединение оборвалось на 80% одного 20-гигабайтного render, сохранённая
частичная длина не используется: повтор начинается с начала этого blob. Это
отличается от push-resume и от стандартного сценария resumable pull.

Исключение `unhashed:` проверяет только размер (`cmd/v2/clonefetch.go:18-20`,
`:115-121`). Для старого формата это может быть необходимым compatibility trade-off,
но новый protocol не должен создавать такие объекты: без content authentication
одинаковый размер не доказывает идентичность bytes.

## 2. Сравнение с существующими подходами

### 2.1 Git LFS и pointer files

Git LFS сохраняет в Git маленький pointer с `version`, `oid sha256` и `size`, а сами
bytes держит в отдельном object store. Официальная спецификация показывает формат
pointer и требует сохранять неизвестные ключи при parse/regenerate; clean/smudge
filters атомарно кладут content в `.git/lfs/objects`, а в Git записывают pointer.
См. [Git LFS pointer specification](https://github.com/git-lfs/git-lfs/blob/main/docs/spec.md),
разделы “Pointer Files” и “Intercepting Git”.

Текущее `v2` концептуально похоже, но pointer находится не на месте binary-файла в
Git tree: рабочий файл остаётся обычным файлом, Git его исключает, а ссылка живёт в
`assets.json`. Это даёт важные преимущества для agent workflow:

- агент видит и редактирует нормальный путь `assets/foo.mp4`, не сталкиваясь со
  smudge/clean hooks;
- `v2` остаётся одним Go binary и не требует установки Git LFS;
- store может использовать APFS clone/reflink и собственную политику import/restore;
- `assets.json` одновременно описывает все binary пути версии.

Цена собственной схемы — меньше interoperability: обычные Git/LFS-инструменты не
понимают, что `assets.json` является pointer index; отсутствует стандартный
transfer API и понятная семантика pointer для сторонних tools. Полный переход на
LFS тоже не выглядит правильным: hooks, smudge, read-only lockable files и
необходимость не смешивать project snapshot с metadata могут ухудшить agent UX.

**Рекомендация.** Не заменять store на Git LFS, а сделать `assets.json` версией
собственного descriptor schema, близкой к LFS:

```json
{
  "schema": "v2.assets/1",
  "files": {
    "assets/imported/scene.mp4": {
      "digest": "sha256:<64 hex>",
      "size": 123456789,
      "mediaType": "video/mp4",
      "role": "source",
      "source": "imported"
    }
  }
}
```

Старые поля `sha256` и `source` следует читать для совместимости. Новые поля нельзя
удалять при round-trip, как и в LFS pointer spec. Это даст понятный contract без
принудительного перехода рабочего дерева на pointer files.

### 2.2 Git partial clone и promisor objects

Git partial clone уменьшает initial transfer: сервер не присылает заранее ненужные
objects, а promisor remote обещает доставить их по требованию. Git поддерживает
filters вроде `blob:none`/`blob:limit`, bulk prefetch и специальное поведение для
отсутствующих objects. См. [Git partial clone documentation](https://git-scm.com/docs/partial-clone),
особенно “Design Overview”, “Handling Missing Objects” и “Current Limitations”.

В `v2` уже есть частичный аналог на уровне media: `clonefetch` запрашивает только
hashes, перечисленные в versions, а не весь локальный store. Но выборка крупнее,
чем нужно для многих сценариев: `gitMedia` собирает media всех Git-версий, а
`fetchReplayed` — media replayed versions (`cmd/v2/clonegit.go:132-148`,
`cmd/v2/clonefetch.go:34-47`). Клиент не предлагает “metadata only”, “latest only”,
“proxy only” или lazy materialization.

Прямое встраивание Git partial clone не решает media-задачу: большие `.mp4` живут
вне Git object graph. Нужен собственный **v2 promisor layer**:

- `v2 clone --metadata-only` получает Git history и manifests без крупных blobs;
- `v2 clone --version v17 --media proxy` материализует только выбранный snapshot и
  proxy/thumbnail;
- `v2 fetch <digest>` или автоматический materializer догружает оригинал при
  обращении;
- missing media явно отображается как `promised`, а не как corrupted или absent;
- offline режим заранее проверяет, какие descriptors локально доступны.

Trade-off существенный: lazy object fetch экономит диск и bandwidth, но делает
обычные операции зависимыми от сети. Даже Git partial clone предупреждает, что
динамическая загрузка по одному object может быть медленной и поэтому использует
bulk prefetch (`partial-clone`, lines 253-268). Для видео нужен batch manifest
prefetch по timeline, а не запрос каждого frame/clip отдельно.

### 2.3 Content-addressed manifest и immutable snapshot

Для object store достаточно адресовать bytes hash-ом. Для проекта нужен ещё один
уровень: **manifest** — канонический JSON, который перечисляет descriptors и
metadata, а сам получает digest. Хороший внешний аналог — OCI:

- descriptor содержит `mediaType`, `digest`, `size` и optional metadata;
- digest является content identifier и позволяет проверить bytes из недоверенного
  источника;
- manifest ссылается на config и набор layers/других descriptors;
- tag — mutable human-readable pointer, тогда как digest — immutable reference.

См. [OCI Content Descriptors](https://github.com/opencontainers/image-spec/blob/v1.1.1/descriptor.md),
lines 0-9, 22-30, 56-60, 87-112, и
[OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/v1.1.1/spec.md),
разделы “Definitions”, “Content Verification”, “Resumable Push” и “Resumable Pull”.

Нельзя буквально называть видеопроект OCI image: это только полезный паттерн
content-addressed artifact registry. Для `v2` разумен собственный media type, например
`application/vnd.agentnative.v2.snapshot.v1+json`.

Предлагаемый snapshot manifest:

```json
{
  "schema": "v2.snapshot/1",
  "project": "project-id",
  "parents": ["sha256:<parent-manifest>"],
  "git": {
    "commit": "<git-oid>",
    "bundle": {"digest": "sha256:<bundle>", "size": 1234}
  },
  "entries": [
    {
      "path": "assets/imported/scene.mp4",
      "digest": "sha256:<blob>",
      "size": 123456789,
      "mediaType": "video/mp4",
      "role": "source"
    }
  ],
  "artifacts": [
    {"kind": "render", "digest": "sha256:<render>", "subject": "sha256:<timeline>"},
    {"kind": "proxy", "digest": "sha256:<proxy>", "subject": "sha256:<render>"}
  ],
  "provenance": {
    "tool": "v2@0.11.3",
    "ffmpeg": "...",
    "assemble": "...",
    "promptDigest": "sha256:<redacted-or-prompt-record>"
  }
}
```

Практические правила:

- сериализация должна быть канонической: стабильный порядок массивов и ключей,
  определённые правила отсутствующих/пустых полей;
- digest manifest вычисляется только после нормализации, а не по map iteration;
- `vN` остаётся compatibility label, но clone/push/review работают по
  `snapshotDigest`;
- render, poster, proxy, waveform и Git bundle — отдельные descriptors, связанные
  через `subject`, а не скрытые поля в mutable project row;
- manifest содержит `parent`/parents и author/time, но это metadata, а не источник
  доверия: целостность даёт digest, а подлинность автора — отдельная signature;
- удаление одного project не должно физически удалять blob, пока его digest достижим
  из другой ветки, fork или retention policy.

Это решает важную разницу между **immutable content** и **mutable name**:

```text
immutable: blob digest -> bytes
immutable: manifest digest -> complete snapshot
mutable:   refs/main -> manifest digest
mutable:   refs/published -> manifest digest
human:     v17 -> manifest digest
```

### 2.4 Multipart и resumable transfer

#### Что оставить

Текущий push уже выбирает правильное направление: deduplicate по digest, отдельно
инициирует upload, отправляет parts, сохраняет ETags и завершает upload только после
всех parts. Для больших media это лучше, чем один PUT на весь файл.

#### Что исправить

1. **Целостность part и объекта.** `ETag` нельзя трактовать как универсальный
   SHA-256 всего файла: S3 прямо указывает, что итоговый ETag multipart object не
   обязан быть MD5 (`mpuoverview`, lines 32, 39-41). API должен хранить:
   `digest`, `size`, `partSize`, `partNumber`, `partSizeActual`, checksum part и
   checksum final object. `r2Complete` должен проверять ожидаемый full digest.

2. **Идемпотентная start/complete.** `r2Start` должен принимать
   `(blobDigest, size, contentType)` и возвращать существующий active upload либо
   новый с уникальным ID. `r2Complete` должен принимать `operationId` и повторно
   возвращать тот же outcome, если объект уже зарегистрирован.

3. **Локальный operation journal.** Вместо неявного списка только ETags хранить
   `schema`, `operationId`, `blobDigest`, `size`, `partSize`, `uploadId`, список
   подтверждённых parts, время последнего контакта и состояние `started|uploading|completed|aborted`.
   Записывать journal atomic rename.

4. **Локальная сериализация.** Один repository lock должен защищать
   `v2-uploads.json` и финальный push. Для параллельных разных repositories lock
   должен быть независимым. Если lock недоступен, команда должна сообщить, какой
   процесс держит его, а не молча создавать второй upload.

5. **Abort/expiry/GC.** In-progress multipart parts занимают storage до complete или
   abort; S3 отдельно предупреждает об этой стоимости (lines 34-36). У `v2` должна
   быть операция `abortUpload` и server-side TTL/cleanup для заброшенных sessions.

6. **Resumable pull.** Сохранять `.part` рядом с `digest`, bitmap/range completed и
   per-part checksum; догружать отсутствующие ranges через HTTP `Range`; после
   полного размера проверить SHA-256 и atomic rename в `.v2/objects`. OCI Distribution
   прямо перечисляет resumable pull через сохранение partial data и Range requests
   (`spec.md`, lines 81-91).

7. **Параллельность с пределом.** Для большого render можно передавать независимые
   parts параллельно, но не делать это без back-pressure: CPU/hashing, disk IO и
   network saturation должны иметь отдельные лимиты. Перед завершением нужно
   убедиться, что получены все part numbers, а не только “частей достаточно”.

### 2.5 Idempotency и “ровно один раз”

HTTP даёт полезную основу: RFC 9110 определяет PUT, DELETE и safe methods как
idempotent и допускает автоматический повтор PUT после обрыва до получения ответа
([RFC 9110 §9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods)).
Но это не делает произвольный POST бизнес-операцией idempotent.

В `v2` повтор part к одному upload ID/part number практически соответствует нужной
семантике, но финальный `cli:push` должен иметь собственную защиту. Рекомендуемая
модель — **at-least-once transport + idempotent server state transition**, а не
попытка обещать “exactly once” на ненадёжной сети:

```text
operationId = random UUID generated before first remote mutation
request     = projectId, baseHead, snapshotDigest, operationId
server key  = (projectId, operationId)
retry       = same operationId and same payload
result      = stable accepted/rejected/conflict outcome
```

Дополнительно server может дедуплицировать immutable manifest по digest. Но digest
сам по себе не заменяет operation ID: два разных пользователя могут легитимно
опубликовать один и тот же snapshot, а один пользователь может повторить одну
операцию после timeout.

Минимальный API:

- `POST /operations/push` с `Idempotency-Key` или JSON `operationId`;
- `GET /operations/<id>` для восстановления ответа после сетевого обрыва;
- `PUT /blobs/<digest>` или multipart session, где один part number заменяем;
- `PUT /manifests/<digest>` create-if-absent;
- `PATCH /refs/main` с `expectedOldDigest` и `newDigest`.

Сервер должен различать:

- “blob уже был”;
- “blob загружен, но manifest ещё не зарегистрирован”;
- “manifest зарегистрирован, ref не обновился”;
- “ref уже указывает на этот snapshot”;
- “тот же operation ID пришёл с другим payload” — это ошибка, а не новый push.

### 2.6 Optimistic concurrency и remote refs

Git уже имеет нужный примитив. `git update-ref <ref> <new-oid> <old-oid>` обновляет
ref только если текущее значение совпадает с ожидаемым старым OID, а `--stdin`
позволяет выполнить несколько изменений транзакционно. См. [git-update-ref](https://git-scm.com/docs/git-update-ref.html),
раздел “DESCRIPTION”, lines 217-231. Git protocol описывает ту же проверку при push:
сервер принимает old/new object IDs, проверяет, что ref не изменился во время
обработки, и лишь затем обновляет refs ([pack protocol, “Pushing Data To a Server”](https://git-scm.com/docs/pack-protocol.html),
lines 462-518).

У `v2` клиентский `runPush` знает `videoID`, строит все локальные versions и вызывает
`cli:push`, но в видимом payload нет старого remote head (`cmd/v2/push.go:49-103`).
Значит, семантика двух пользователей, построивших `v4` от одного `v3`, остаётся на
стороне неизвестного API.

Нужна явная модель refs:

```text
refs/main                -> manifest A
refs/published           -> manifest B
refs/review/alice-cut    -> manifest C
refs/fork/bob            -> manifest D
```

Push должен отправлять `baseHead` и принимать только если `refs/main == baseHead`.
При несовпадении сервер отвечает `409 Conflict` с `currentHead`, `commonAncestor`
и ссылкой на новые snapshots. Клиент не должен молча перенумеровывать локальный
`v4` в удалённый `v5` или перезаписывать чужой результат.

Варианты разрешения:

- **reject and rebase** — минимальная и безопасная версия для первой реализации;
- **new branch/fork** — подходит для agent sessions, которые не должны блокировать
  основную ветку;
- **semantic merge** — только для mergeable metadata/timeline, не для MP4;
- **force/publish override** — отдельное действие с явным human confirmation и
  audit event.

`vN` можно оставить как локальный display number. Для remote collaboration он не
должен быть единственным идентификатором состояния: номера в двух branches могут
совпасть, а один snapshot может быть достижим из нескольких refs.

### 2.7 Locks

Git LFS File Locking API показывает практичную модель для non-mergeable files:
exclusive lock по path, list locks, verification перед push и запрет снятия чужого
lock без force. См. [Git LFS File Locking API](https://github.com/git-lfs/git-lfs/blob/main/docs/api/locking.md),
“Create Lock”, “List Locks” и “List Locks for Verification”.

Для `v2` locks полезны, но узко:

- lock на canonical timeline/EDL/OTIO sidecar, если команда договорилась о
  sequential editing;
- lock на relink/ingest operation или project-wide publish gate;
- не lock на неизменяемый imported source blob и не на каждый render output;
- lock должен иметь owner, TTL, heartbeat, reason, branch/ref и force-break с audit.

Lock не заменяет versioning: процесс может умереть, сеть может быть недоступна,
lease может протухнуть. Для offline-first основным механизмом должен оставаться
optimistic branch + conflict detection, а lock — advisory/exclusive режимом для
сценариев, где merge заведомо бессмысленен.

### 2.8 Event log

Текущая Git history уже даёт локальную последовательность commits, но remote API не
представлен в checkout как отдельный append-only журнал операций. Для distributed
collaboration стоит разделить:

- immutable blobs и manifests — источник данных;
- mutable refs — быстрый текущий state;
- append-only events — аудит и восстановление хода операций.

Минимальное событие:

```json
{
  "eventId": "uuid",
  "project": "project-id",
  "operationId": "uuid",
  "actor": "user-or-agent-id",
  "parent": "sha256:<head-before>",
  "snapshot": "sha256:<head-after>",
  "kind": "push|publish|comment|lock|unlock|fork",
  "affected": ["sha256:<timeline>", "path:src/Video.tsx"],
  "createdAt": "..."
}
```

Event log полезен для ответа на вопрос “push применился или нет?”, для аудита
publish/unpublish и для уведомлений. Исследование OLEP показывает, что event log с
application-defined events может поддерживать atomicity и invariants в системах,
где распределённые транзакции непрактичны; см. [Kleppmann & Beresford, Online Event Processing](https://doi.org/10.1145/3312527).
Это не означает, что `v2` должен превращаться в event-sourced database: media bytes
не следует помещать в log. Нужны периодические immutable snapshots, retention и
возможность materialize текущие refs без replay миллионов событий.

Риски event log:

- prompt и comments могут содержать персональные или секретные данные;
- append-only не равен “никогда не удалить”: нужны redaction/retention policies;
- ordering и causality должны быть определены, а не выведены из wall-clock;
- дублирование Git history и remote log создаёт два источника истины, если не
  определить, что Git commit/snapshot — authoritative, а event — transition record.

Рекомендация: для `v2` event log хранит **remote state transitions**, а не каждый
frame/byte и не заменяет Git commit. Один accepted push создаёт ровно один logical
event, даже если транспорт повторил запрос.

### 2.9 CRDT

CRDT подходят там, где несколько replica должны принимать операции offline и
детерминированно сходиться. Базовая работа Shapiro et al. формализует state-based и
operation-based CRDT в условиях eventual consistency: [Conflict-Free Replicated Data Types](https://doi.org/10.1007/978-3-642-24550-3_29),
также доступна первичная версия [INRIA/HAL PDF](https://inria.hal.science/inria-00609399v2/file/RR-7687.pdf).

Для `v2` естественная граница применения:

**Хорошо подходит:**

- comment threads;
- review status и acknowledgements;
- markers, notes, tags, shot lists;
- небольшие agent intents и presence metadata.

**Потенциально подходит после отдельного дизайна:**

- timeline как sequence/map из clip IDs, ranges, tracks, transitions;
- пользовательские annotations на OTIO objects;
- concurrent reorder/insert/delete, если заранее определены intent semantics.

**Не следует начинать с CRDT для:**

- MP4, WAV и других immutable media bytes;
- rendered output;
- произвольного Remotion/ffmpeg/Blender кода;
- всего Git tree без модели доменных операций.

Проблема timeline CRDT не в том, чтобы “склеить JSON”. Нужно определить, что значит
одновременное “сдвинуть clip на 2 секунды”, “обрезать его до 4 секунд” и “удалить
его”, когда другая replica добавила transition и поменяла track. Ошибка merge может
дать формально convergent, но режиссёрски неверный результат. Поэтому первая версия
collaboration должна использовать CRDT только для review sidecar, а production
timeline — через immutable snapshots + branches + human-reviewed merge.

Для комментариев якорь не должен быть только `(version=vN, time=12.3)`: после
restore/branch/re-render это может указывать на другой кадр. Лучше хранить
`subjectSnapshot`, media/clip stable ID, source time range и optional screen-space
coordinates. Если проект имеет OTIO sidecar, его модель естественно даёт Timeline,
Stack, Track, Clip, Gap и Transition; см. [OTIO architecture tutorial](https://github.com/AcademySoftwareFoundation/OpenTimelineIO/blob/main/docs/tutorials/architecture.md),
lines 183-215. OTIO разумно использовать как interchange/semantic diff layer, но
не обязательно как единственный authoritative format для кодового проекта.

## 3. Сравнение вариантов

| Подход | Что решает | Плюсы | Цена/риск | Оценка для `v2` |
|---|---|---|---|---|
| Текущий Git + локальный CAS + bundle | Local version/restore и dedup media | Уже реализован, понятен агенту, local-first | Нет общего snapshot digest, remote head/GC/concurrency неявны | Сохранить как базовый слой |
| Git LFS-compatible pointers | Стандартная ссылка из Git на binary | Interoperability, понятный oid/size | Hooks/smudge, внешний LFS protocol, возможный agent friction | Взять descriptor ideas, не делать обязательную замену |
| Git partial clone | Lazy Git objects | Экономия initial clone, зрелая модель promisor | Git-centric; не покрывает media store, offline misses | Использовать только для code/history или как аналог |
| `v2.snapshot` manifest + CAS | Полный immutable artifact | Один root digest, typed descriptors, reproducibility, GC reachability | Нужна schema/versioning и migration | Главный приоритет |
| Multipart + resumable pull | Большие media и плохая сеть | Повтор частей, экономия bandwidth | Cleanup, checksum, range cache, complexity | Upload оставить, pull добавить |
| Optimistic ref CAS | Два клиента не теряют изменения | Простая safety invariant, Git-подобно | Нужны branches и conflict UX | Обязательно до multi-user push |
| Locks/leases | Non-mergeable editing | Ясная ownership policy | Stale lock, offline и availability | Узко для timeline/publish, не глобально |
| Event log + snapshots | Audit, retry outcome, notifications | Видимая причинность и recovery | Retention/privacy/ordering | Добавить для remote transitions |
| CRDT sidecar | Offline review/comments/markers | Merge без центрального lock | Сложная semantics, overhead | Только metadata/review сначала |

## 4. Предлагаемая архитектура следующего поколения

### Локальный layout

```text
.git/                                  # Git recipe/history/tags
.git/v2-uploads.json                   # compatibility journal, later per-operation
.git/v2-ops/<operation-id>.json        # resumable push/pull journal
.v2/objects/<digest>                   # immutable local blobs
.v2/manifests/<manifest-digest>.json   # canonical immutable snapshots
.v2/cache/proxies/<digest>             # disposable derived cache
.v2/comments/                          # local review data
```

`assets.json` остаётся совместимым индексом для текущих бинарных путей. Новый
manifest materializes его состояние, но не заставляет сразу переписывать Git history.

### Remote layout

```text
blobs/<digest>       immutable bytes
manifests/<digest>   immutable canonical JSON
refs/main            CAS-updated pointer
refs/published       explicit published pointer
refs/review/<name>   review/fork pointers
events/<sequence>    accepted logical transitions
uploads/<id>         expiring multipart sessions
```

### Push protocol

1. Локально построить и canonicalize manifest.
2. Вычислить `manifestDigest`; проверить, что все referenced blobs доступны и
   локально проходимы по hash/size.
3. Сохранить operation journal и получить repository lock.
4. Batch-запросом определить missing blobs.
5. Загрузить immutable blobs multipart; повторять по `(digest, partNumber)`.
6. Зарегистрировать manifest create-if-absent.
7. CAS-обновить выбранный ref с `expectedOldDigest`.
8. Записать/получить accepted event и сохранить remote head локально.
9. Только после подтверждения очистить journal и временные uploads.

Если шаг 7 получает conflict, blobs и manifest не нужно удалять: они immutable и
могут понадобиться branch/fork. Нельзя считать push успешным только потому, что
upload bytes завершился.

### Clone/fetch protocol

1. Получить ref и manifest digest.
2. Получить manifest и проверить его digest/size.
3. Выбрать materialization policy: metadata only, proxy, selected version или full.
4. Batch запросить descriptors и уже имеющиеся local objects.
5. Для больших blobs возобновлять ranges из local journal.
6. Проверить размер, full digest и media type; только затем atomic rename в store.
7. Восстановить Git bundle и `assets.json`; отсутствующие promised blobs явно
   пометить для будущего fetch.

Это допускает “быстрый просмотр” через poster/proxy без скачивания исходных
camera files и не ломает полный clone для offline работы.

## 5. Приоритеты и roadmap

Оценки ниже относительные: S — небольшое изменение протокола/клиента, M — новый
контракт и e2e, L — новая модель данных и UX. Это не оценка часов и не benchmark.

### P0: safety remote state (S/M)

1. Добавить `operationId`, stable retry result и `GET operation status` для final
   push.
2. Добавить `expectedHead/baseHead` и атомарный `409 Conflict` вместо silent append
   или overwrite.
3. Защитить локальный upload journal repository lock-ом; записывать schema, digest,
   size, part size и timestamps.
4. Проверять final full SHA-256/size при server-side completion; не использовать ETag
   как content digest.
5. Добавить abort/TTL cleanup для незавершённых uploads.
6. Запретить новые `unhashed:` downloads; старые оставлять только в explicit legacy
   compatibility mode.

### P1: snapshot manifest и refs (M)

1. Ввести `v2.snapshot/1` с canonical JSON, typed descriptors и root digest.
2. Хранить manifest как immutable object, а `main/published/review` — как refs.
3. Оставить `vN` alias для совместимости и отображения.
4. Добавить `v2 inspect --manifest <digest>` и проверку reachability.
5. Реализовать mark-and-sweep/retention-aware GC: корни — refs, forks, pinned
   versions и active operations.

### P1.5: resumable pull и selective materialization (M)

1. Сохранять partial downloads и bitmap/ranges.
2. Использовать HTTP Range или server-native part URLs для продолжения clone.
3. Добавить `--version`, `--metadata-only`, `--proxy-only`.
4. Отдельно описать offline guarantees: какой набор descriptors должен быть
   локально до отключения сети.

### P2: review collaboration (M)

1. Перенести comments/markers/review status на subject snapshot + stable anchor.
2. Ввести append-only remote events для push/publish/comment/lock и materialized
   head.
3. Сначала реализовать CRDT для comments/markers, с bounded history и compaction.
4. Добавить optional locks с TTL для canonical timeline/publish gate.

### P3: semantic timeline collaboration (L)

1. Сохранять OTIO-compatible sidecar или adapter output как descriptor.
2. Строить semantic diff по clip/track/time, а не только по тексту `--change`.
3. Разрешать merge только тех timeline operations, для которых определены intent
   semantics; остальные направлять в branch + human review.
4. Не делать CRDT для rendered bytes и не скрывать codec/render conflicts за
   “автоматическим merge”.

## 6. Минимальные acceptance tests

До объявления remote collaboration готовой нужны статические/интеграционные тесты
следующих инвариантов:

- два клиента от одного `baseHead`: ровно один CAS push проходит, второй получает
  conflict и не меняет `main`;
- повтор того же `operationId` после потерянного ответа возвращает тот же result и
  не создаёт вторую logical version/event;
- два клиента одновременно загружают один digest: remote хранит один immutable blob;
- crash после part N продолжает с N+1 и не считает неподтверждённую часть готовой;
- crash на 80% download продолжает Range/parts, проверяет final digest и не оставляет
  corrupted object;
- изменение manifest bytes под тем же digest всегда отклоняется;
- GC удаляет только объекты, недостижимые от refs, forks, pins и active operations;
- lock expiry/force-break оставляет audit event и не позволяет чужому unlock без
  explicit force;
- comment, anchored to snapshot/clip ID, корректно отображается после branch и
  re-render; comment только с `vN/time` помечается как legacy/ambiguous;
- full clone и metadata-only clone дают разные, но явно документированные guarantees.

## 7. Что не стоит делать

- Не заменять Git и существующую историю на CRDT без доказанного сценария
  simultaneous editing.
- Не считать blob hash достаточным идентификатором проекта: нужен root manifest.
- Не считать human tag `vN` глобальным head: нужны refs и expected-old condition.
- Не считать “upload parts complete” успешным publish: ref update должен быть
  подтверждён отдельно.
- Не использовать ETag как SHA-256 всего объекта.
- Не реализовывать locks как единственный concurrency механизм: они ухудшают
  offline availability и требуют recovery policy.
- Не делать lazy clone без явной маркировки promised/missing bytes; иначе агент
  примет сетевую задержку за corruption.

## Неизвестные, которые нужно проверить отдельно

1. Как production API `cli:push` обрабатывает повторный запрос, существующий
   `videoId`, конфликт двух writers и потерянный response.
2. Есть ли server-side full-object checksum, TTL/abort для R2 multipart и гарантия
   signed URL без небезопасных redirect.
3. Что является retention root для fork и site-only historical versions.
4. Нужна ли пользователям реальная simultaneous timeline editing или достаточно
   asynchronous branch/review workflow.
5. Какой timeline/interchange format фактически нужен проектам `v2`: OTIO sidecar,
   Remotion code, ffmpeg graph или несколько adapters.
6. Какие privacy/retention правила должны применяться к prompt, comments и event log.

## Источники

### Локальные первичные источники

- `internal/store/store.go:14-92` — copy-before-hash, SHA-256, atomic store/get.
- `cmd/v2/save.go:66-167,250-269` — scan, storeMedia, assets, Git commit/tag.
- `cmd/v2/versions.go:23-105` — numeric `vN`, assets loaded from Git revision.
- `cmd/v2/pushbuild.go:75-136,149-225` — version payload, bundles, media/code blobs,
  poster and preview.
- `cmd/v2/push.go:22-103,126-144` — full push orchestration and missing blob query.
- `cmd/v2/upload.go:19-30,55-83,135-236` — upload journal, multipart parts, retries,
  completion.
- `cmd/v2/clonefetch.go:18-20,50-138` — blob discovery, full temporary download,
  final hash/size check and legacy `unhashed:`.
- `cmd/v2/clone.go:105-189` и `cmd/v2/clonegit.go:103-148` — `.part` clone and
  version/media reconstruction.
- `docs/decisions.md:15-38,69-72,129-143` — intended storage/versioning model,
  atomic object decisions and comparison with LFS/annex.

### Внешние официальные specifications и primary papers

- [Git LFS pointer specification](https://github.com/git-lfs/git-lfs/blob/main/docs/spec.md)
  — pointer fields, preservation of unknown keys, clean/smudge and local LFS object
  layout.
- [Git partial clone](https://git-scm.com/docs/partial-clone) — promisor remote,
  filters, demand fetch, bulk prefetch and limitations.
- [git-update-ref](https://git-scm.com/docs/git-update-ref) и
  [Git pack protocol](https://git-scm.com/docs/pack-protocol) — compare-and-swap
  ref update and old/new object ID validation.
- [Amazon S3 Multipart Upload Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
  — initiate/parts/complete, part replacement, checksums, ETags and abandoned upload
  storage.
- [OCI Content Descriptors](https://github.com/opencontainers/image-spec/blob/v1.1.1/descriptor.md),
  [OCI Image Manifest](https://github.com/opencontainers/image-spec/blob/v1.1.1/manifest.md)
  и [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/v1.1.1/spec.md)
  — typed descriptors, digest-addressed content, manifests, refs, resumable push/pull
  and deduplication use cases.
- [RFC 9110 §9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods) и
  [§13.1.1 If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match) — retryable
  idempotent methods and lost-update protection.
- [Git LFS File Locking API](https://github.com/git-lfs/git-lfs/blob/main/docs/api/locking.md)
  — exclusive locks, verification before push, conflict responses and force unlock.
- [Kleppmann & Beresford, Online Event Processing](https://doi.org/10.1145/3312527)
  — event log as a consistency/audit primitive; use as a distributed-systems
  reference, not as a mandate for full event sourcing.
- [Shapiro et al., Conflict-Free Replicated Data Types](https://doi.org/10.1007/978-3-642-24550-3_29)
  и [INRIA/HAL primary version](https://inria.hal.science/inria-00609399v2/file/RR-7687.pdf)
  — state-/operation-based CRDT foundations under eventual consistency.
- [OpenTimelineIO architecture](https://github.com/AcademySoftwareFoundation/OpenTimelineIO/blob/main/docs/tutorials/architecture.md)
  — Timeline/Stack/Track/Clip/Gap/Transition model and adapter boundary for semantic
  video timeline metadata.

