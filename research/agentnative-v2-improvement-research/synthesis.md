# Как развить v2 в систему видеомонтажа и ревью

Статус: рабочий синтез исследования, 28 ноября 2026 года. Базовая версия проекта: commit `66a323be7a4f3afea20e4d14f3dd99b68d5aea07` (`v0.11.3`).

## Короткий вывод

v2 уже решает важную и нетривиальную задачу: версионирует кодовый видеопроект, связывает Git с бинарными медиа, строит превью и даёт интерфейс сравнения/комментирования. Но сейчас это прежде всего **слой истории, ревью и публикации вокруг генератора видео**, а не редактор, в котором монтажная семантика является машиночитаемым исходником.

Главный недостающий слой — не ещё один эффект и не новый UI, а **каноническая модель монтажа**. Сейчас `change` описывает утверждение агента о сделанном изменении (`from`, `to`, `kind`, `src`, `type`, `text`), а web-таймлайн раскладывает эти утверждения по дорожкам. Для настоящего редактирования нужны версии таймлайна: timebase, tracks, clips, source ranges, gaps, transitions, markers, captions, audio roles и ссылки на конкретные media objects. Рендер должен быть производным результатом этой модели, а текстовое описание — объяснением для человека.

Это позволяет сохранить сильную сторону v2 — code-first и local-first — и постепенно добавить монтаж, не пытаясь сразу воспроизвести Premiere или Resolve.

## Что есть и чего не хватает

| Область | Что есть сейчас | Чего не хватает | Приоритет |
|---|---|---|---|
| Монтажная семантика | Свободные изменения и набор категорий: video, voice, music, sfx, captions, graphics, text | Версионируемый timeline manifest с клипами, дорожками, source ranges, временем, переходами и параметрами | P0 |
| Редактор | Сравнение версий, preview, poster, peaks, комментарии | Изменение структуры монтажа с проверяемым diff: добавлен клип, сдвинут диапазон, изменен переход, а не только текстовая декларация | P0 |
| Медиаданные | `ffprobe`, poster, waveform peaks, отдельное хранилище SHA-256 | Полный asset index: duration, timebase, streams, codec, color/audio metadata, proxy, relink status | P1 |
| Производство | Сборка/рендер и optional preview | Job graph: ingest → analyze → proxy → edit → render → validate → publish; логи, повторяемость, отмена и кэш | P1 |
| Интерчейндж | Собственный кодовый формат и Git | OTIO import/export как практический мост; явное предупреждение о потерях при EDL/XML/AAF/FCPXML | P1 |
| Хранение | CAS на SHA-256, Git bundle, media upload | Immutable snapshots, manifest refs, GC, lazy fetch, chunk/resume, quotas и политика retention | P0/P1 |
| Коллаборация | Git-подобная история, comments/resolution | Locking для бинарных/монтажных конфликтов, optimistic branches, review gates; real-time CRDT только для подходящих сущностей | P2 |
| Надёжность | Проверка хешей, локальные e2e и ограничения origin/CSP | Детерминированный render manifest, audit trail, проверка полного payload, более сильный secret scan, cross-platform CI | P0 |
| Доверенная публикация | `push`/`publish` и предупреждения о чужих инструкциях | Quarantine, exposure summary, render-only sharing, preflight полного дерева и approval для exact digest | P0 |
| UX для агента | Prompt/model metadata, free-text changes, comments | Structured edit plan, evidence links, semantic diff, validation errors, explainable render recipe и publish checklist | P0 |

## Профессиональная модель, на которую стоит равняться

В традиционном NLE timeline состоит из нескольких видео- и аудиодорожек, а клип имеет позицию на таймлайне и диапазон исходного медиа. В Resolve отдельно представлены дорожки, маркеры, аудиослои, микширование и эффекты; Premiere также опирается на sequence с несколькими треками, клипами, переходами и эффектами. Это не означает, что v2 должен копировать весь NLE: для первого полезного шага достаточно сделать явными композицию, время и происхождение медиа.

OpenTimelineIO хорошо подходит как **граница обмена**, потому что его каноническая структура выражает Timeline → Stack → Track → Clip/Gap/Transition, а media reference содержит source range и available range. Однако OTIO не следует автоматически объявлять единственным исходным форматом: его feature matrix показывает, что при обмене между OTIO, EDL, FCP XML, FCPX, AAF и другими форматами часть эффектов, transitions или metadata может не переноситься. Поэтому лучше иметь собственный минимальный доменный manifest и адаптер OTIO, который явно сообщает о потерях.

## Технические подходы и рекомендация

### 1. Модель таймлайна

**Вариант A — оставить annotations.** Дёшево и совместимо с текущим v2, но невозможно надёжно определить, что именно изменилось в монтаже и воспроизвести его без доверия к тексту агента.

**Вариант B — собственный versioned manifest.** Практичный канонический источник истины. В нём можно стабильно валидировать идентификаторы, timebase, overlap, source ranges, media hashes и render recipe. Минус — нужно разработать схему и адаптеры.

**Вариант C — OTIO как canonical model.** Быстрее получить обмен с монтажным миром, но придётся решать вопросы расширений, lossiness и того, где хранить agent-specific provenance, генеративные параметры и гарантии воспроизводимости.

**Рекомендация:** B как источник истины + C как import/export. Старые `changes` оставить как human-readable explanation и слой совместимости.

Минимальный manifest может выглядеть концептуально так:

```json
{
  "schema": "v2.timeline/1",
  "timebase": {"rate": 25, "drop_frame": false},
  "tracks": [{
    "id": "v1", "kind": "video", "role": "program",
    "items": [{
      "id": "clip-01", "asset": "sha256:...",
      "timeline_start": 0, "duration": 250,
      "source_start": 120, "source_duration": 250,
      "transition_in": null, "transition_out": null
    }]
  }],
  "captions": [], "markers": [],
  "render": {"recipe": "...", "output": "sha256:..."}
}
```

Реальная схема должна использовать рациональное время/таймкод, а не двоичные floating-point seconds, и должна иметь строгую валидацию.

### 2. Медиапайплайн

FFmpeg — разумный первый backend: он уже является зависимостью v2 и покрывает probing, фильтры, кодеки и batch render. `ffprobe` даёт машиночитаемые сведения о контейнере и streams; filtergraph позволяет описывать преобразования. Но одного вызова FFmpeg недостаточно для профессионального workflow: нужны нормализация, proxy, индексирование, relink/conform, версии render job и проверка результата.

GStreamer полезен позже для длинноживущих pipeline, caps negotiation, потоковых сценариев и аппаратно-зависимых веток. Он повышает сложность отладки и деплоя, поэтому не должен становиться обязательной первой зависимостью.

WebCodecs полезен для быстрой браузерной расшифровки/превью, но это низкоуровневые codec interfaces, без гарантии конкретного codec support; спецификация W3C остаётся рабочим draft и поведение зависит от реализации. Его стоит использовать как ускоритель UI, а не как единственный authoritative render backend.

**Рекомендация:** FFmpeg для детерминированного server/CLI render; WebCodecs — optional preview; GStreamer — optional adapter после измерений.

### 3. Хранение и передача

Локальный content-addressed store — хороший фундамент: одинаковый SHA-256 object не нужно хранить дважды, а temp+rename снижает риск частично записанного файла. Но для роста нужны immutable snapshot manifests, ссылки на корни снапшотов, GC в режиме dry-run, quotas и проверка orphan objects.

Git LFS показывает модель pointer-файлов в Git и удалённого хранения контента; partial clone даёт lazy retrieval объектов; Git bundle удобен для offline/incremental передачи истории. Для больших медиа нужны multipart uploads с retry/resume, а HTTP Range — строительный блок для частичного чтения больших representations. Ни один из этих механизмов не решает сам по себе семантику media snapshot: её должен задавать manifest.

**Рекомендация:** сохранить CAS, добавить snapshot manifest и remote protocol; передавать только недостающие objects, поддержать resumable chunks и Range; GC выполнять только по явно известным snapshot roots.

### 4. Коллаборация

Для видео важна граница между сущностями. Бинарный исходник, render artifact и timeline structure часто требуют блокировки или явного конфликта: тихое автоматическое слияние опасно. Для них подойдут Git-подобные branches, optimistic version check и lock.

CRDT полезны там, где нужна совместная работа и операции хорошо определены: comments, markers, annotations, review state. CRDT дают eventual/strong eventual convergence при выполнении условий модели, но не делают автоматически разрешимым конфликт «два человека по-разному изменили композицию и render graph». Поэтому не стоит начинать с real-time CRDT для всего проекта.

**Рекомендация:** P2 — locks + branch/review gates; CRDT только для комментариев, markers и, возможно, простых annotations.

### 5. UX для ИИ

У агента должен появиться не только prompt и текстовое описание, но и контракт действия:

1. план: какие assets, tracks и ranges будут изменены;
2. проверка до применения: существование медиа, допустимые диапазоны, отсутствие конфликтов;
3. применение как структурированный patch;
4. render/validation: duration, streams, codec, hash, visual/audio smoke checks;
5. evidence: какие строки/объекты/кадры подтверждают результат;
6. короткое объяснение для человека и reversible undo/restore.

Главный UX-объект — semantic diff: «clip X на track V1 сдвинут на 12 кадров, source range изменён с A–B на C–D, transition изменён с none на dissolve». Text diff и agent prompt остаются дополнительным контекстом.

### Доверенный publish-контур

Это отдельный критический пробел. `push` может отправлять читаемый исходный код вместе с медиа, а текущая проверка секретов не является полноценным аудитом всего дерева и Git-истории. Кроме того, инструкции в `AGENTS.md`, README, scripts и editor settings могут быть недоверенным входом при clone чужого проекта. Поэтому до расширения real-time editing нужен безопасный контур публикации:

- quarantine/trust labels для instruction-bearing файлов из чужого проекта;
- `v2 inspect --publish` или `v2 review`, показывающий candidate digest, список исходников, media hashes, prompts/model, scan findings, render probe и reproducibility status;
- отдельные профили `render-only`, `render-plus-provenance`, `source-share`;
- явное подтверждение для нового remote и public publish;
- approval, привязанный к точному immutable digest, scope, reviewer, времени и policy version;
- инвалидирование approval при изменении дерева, media, render, visibility или outgoing payload;
- provenance-цепочка `request → actions → source tree → media inputs → render → review → publish`.

Подпись provenance связывает утверждение с байтами, но не доказывает истинность содержания и не делает недоверенный вход безопасным. Поэтому подпись должна дополнять policy, sandbox/quarantine и human review, а не заменять их. Для публичного видео C2PA может быть опциональным interop-слоем; внутренний v2 activity log всё равно должен хранить точный tree digest, render inputs и решение reviewer.

## Предлагаемая архитектура

```text
Timeline manifest (canonical)
        ↓ validates
Asset registry + local CAS + snapshot roots
        ↓ resolves
Job graph: ingest → analyze → proxy → render → validate
        ↓ produces
Media artifacts + render manifest + evidence bundle
        ↓ reviewed by
Semantic diff + preview + comments + publish gate
        ↓ transferred by
Git/bundle for text + resumable object protocol for media
```

Принципиально важно разделить: (а) editorial intent, (б) executable render recipe, (в) produced artifact, (г) evidence of validation. Сейчас эти уровни частично смешаны в `commit.json`, `changes` и render metadata.

## Дорожная карта

Оценки ниже — инженерная прикидка, не результат benchmark.

### P0 — сделать результат проверяемым (1–2 недели, M)

- Ввести `timeline/1` schema и JSON Schema/Go validation.
- Добавить `v2 doctor` / `v2 status`: media missing, broken source range, duplicate IDs, unsupported codec, dirty snapshot.
- Писать immutable manifest hash в commit metadata.
- Сохранять render manifest: exact command/recipe, inputs, tool versions, outputs, checksums.
- Добавить GC dry-run и pre-publish scan полного tracked payload, а не только metadata.
- Ввести quarantine для чужих instruction-bearing файлов и approval, связанный с exact candidate digest; public publish не должен быть неявным следствием `save`/`push`.
- Зафиксировать cross-platform CI (как минимум Linux + Windows, если Windows остаётся целевой платформой).
- Сделать semantic diff для добавления/удаления/сдвига клипа; старый `changes` отображать как пояснение.

### P1 — превратить storage в production media workflow (4–8 недель, M/L)

- Asset index: streams, duration, timebase, color/audio metadata, proxy and relink state.
- Proxy generation, thumbnails/waveforms, cache invalidation and deterministic job IDs.
- Conform/relink по asset hash, а не только по исходному пути.
- OTIO import/export с отчётом о потерях.
- Preview that points to exact manifest version and exact render artifact.

### P2 — удалённая работа и контроль публикации (8–12 недель, L)

- Snapshot-based remote API, resumable multipart, Range, lazy fetch and quotas.
- Locks for source/timeline editing, branches and optimistic version checks.
- Review gates: required validation checks, approval, provenance bundle.
- API contract tests against a real staging service, а не только fake site.

### P3 — расширение экосистемы (после P2, XL)

- WebCodecs-assisted interactive preview/editing where supported.
- Optional GStreamer backend for streaming/hardware paths.
- CRDT for comments/markers/review state.
- Adapters to NLE ecosystems (AAF/FCPXML/EDL where licensing and loss model are acceptable).

## Как измерять, что стало лучше

- доля сохранений с валидным manifest и воспроизводимым hash;
- процент restore, завершающихся тем же render artifact или объяснимым различием;
- время до первого proxy frame и доля повторно использованных cache jobs;
- успешность upload resume после обрыва;
- число конфликтов timeline и доля разрешённых без ручной правки;
- покрытие secret scan на специально составленном тестовом корпусе;
- false-positive/false-negative publish gates;
- сколько времени занимает понять semantic diff и подтвердить результат.

## Решение для ближайшего релиза

Если выбирать только одну большую работу, нужно сделать `timeline manifest + validation + render manifest + semantic diff`. Это даст наибольший прирост: монтаж перестанет быть только заявлением агента, а станет проверяемым, переносимым и восстанавливаемым объектом. После этого proxy, OTIO, remote snapshots и collaboration будут надстройками над устойчивым основанием, а не разрозненными функциями.

Открытые вопросы, от которых зависит детализация: целевая аудитория (кодовые генераторы или монтажёры NLE), обязательные форматы обмена, наличие реального production API, Windows/macOS/Linux приоритеты, требования к цвету/аудио и допустимая серверная стоимость хранения.

## Актуальный аудит 29 ноября 2026 года

Upstream `main` по-прежнему находится на `66a323b` / `v0.11.3`. Локальная ветка `03abd76` содержит шесть незапушенных коммитов с timeline/provenance-прототипом; issue #8 оформляет этот слой как предложение, но не меняет upstream. В репозитории также открыты [PR #6](https://github.com/agentnativeinc/v2/pull/6), [PR #7](https://github.com/agentnativeinc/v2/pull/7) и [issue #9](https://github.com/agentnativeinc/v2/issues/9) о Windows. [C-018] [C-020]

Главный новый практический приоритет — Windows. Проверка `GOOS=windows GOARCH=amd64 go test ./cmd/v2 ./internal/...` на текущем checkout завершается до тестов: отсутствуют `platform.InstallHint`, `store.Clone` и `copyReason`, а `internal/walk` использует Unix-only `unix.Stat_t`. Issue #9 сообщает о готовом локальном патче, поэтому разумнее интегрировать и проверить существующую работу, чем проектировать Windows-порт с нуля. Нужны также Windows CI, решение по updater/release artifact и перенос Unix-зависимых e2e helpers. [C-019]

После этого порядок работ стоит изменить так:

1. принять малые upstream PR #6/#7;
2. интегрировать Windows с консервативным hash-cache, copy-only store clone, CI и явной политикой выпуска;
3. добавить publish preflight: сейчас `push` отправляет readable tracked code и полный Git bundle, а secret check проверяет только prompt/title/change metadata. Нужны exposure report, full-tree/history scan, candidate digest и approval перед public publish; [C-021]
4. добавить `gc --dry-run` на основе snapshot roots, не удаляя объекты без явного подтверждения; [C-022]
5. расширить asset index: streams, duration, timebase, codec, color/audio metadata и probe status, чтобы `doctor` мог проверять source ranges и render dependencies; [C-023]
6. добавить staging API contract tests, поскольку fake site не доказывает production authorization, token expiry, signed redirects, quotas и retention; [C-024]
7. только затем расширять timeline gap/transition/effect/keyframe semantics и OTIO adapters.

Эта последовательность лучше, чем немедленно строить браузерный NLE: она сначала устраняет фактический платформенный и publish-риск, затем делает media provenance и lifecycle проверяемыми. Новые наблюдения и приоритеты сохранены в `notes/current-audit-2026-11-29.md`.
