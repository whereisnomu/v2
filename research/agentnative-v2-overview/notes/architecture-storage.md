# Архитектура и storage-модель `agentnative/v2`

Статическое исследование локального checkout на коммите `66a323be7a4f3afea20e4d14f3dd99b68d5aea07`. Проектные скрипты, Go/Node-команды, бинарник и внешние API не запускались. Ниже разделены наблюдение, интерпретация и ограничения.

## 1. Назначение и границы продукта

- **Наблюдение.** README определяет `v2` как version control для AI-видеопроектов: текст и код проходят через Git, а footage/music/renders — через собственное хранилище; `init` обучает агента сохранять версии, `diff` показывает их в браузере, `push` отправляет их на `v2.video`. Проект требует Git и FFmpeg. **Файл:** `README.md:1-15,17-29`.
  **Интерпретация.** Это orchestration/tooling-слой вокруг папки видеопроекта и coding-agent workflow, а не видеоредактор, renderer или универсальная замена Git.
  **Ограничения/неизвестное.** Реальная доступность `v2.video`, серверный контракт и эксплуатационные свойства не проверялись; вывод основан на README и клиентском коде.

- **Наблюдение.** `v2 init` создаёт фиксированные каталоги `assets/imported`, `assets/generated`, `assets/scratch`, `src`, `scripts`, `out`, служебный `.v2`, `.v2ignore`, README и агентские инструкции; существующий Git сохраняется, а широкие каталоги вроде Desktop/Documents отклоняются. **Файл:** `cmd/v2/layout.go:13-34`; `cmd/v2/init.go:46-92,156-179`.
  **Интерпретация.** Продукт предполагает один проект на отдельную папку и навязывает понятный layout, чтобы агент не смешивал код, медиа, scratch и render.
  **Ограничения/неизвестное.** Layout проверяется предупреждениями или блокировками при save, но не является отдельной схемой проекта для всех инструментов.

- **Наблюдение.** Встроенная инструкция агента требует сначала выполнить внешний render, затем один `v2 save` с prompt и описаниями изменений; секреты в prompt/message/change запрещаются, а содержимое этих полей отправляется на `v2.video`. **Файл:** `cmd/v2/agents_section.md:4-13,15-24`.
  **Интерпретация.** Единицей работы является запрос пользователя → изменение проекта → сохранённая версия с provenance, а не отдельный коммит каждого файла.
  **Ограничения/неизвестное.** Инструкция — embedded guidance для агента, не доказательство того, что любой агент ей следует.

## 2. Layout и Go-архитектура

- **Наблюдение.** Корневой CLI построен на Cobra; `cmd/v2/main.go` регистрирует команды и делегирует их `run*`-функциям. `internal/gitx` запускает установленный `git`, `internal/store` отвечает за бинарные объекты, `internal/walk` сканирует проект и hash-cache, `internal/media` вызывает ffmpeg/ffprobe, `internal/platform` содержит OS-specific детали. **Файлы:** `cmd/v2/main.go:1-11,16-40`; `internal/gitx/gitx.go:1-49`; `internal/store/store.go:1-12`; `internal/walk/walk.go:1-18,67-115`; `internal/media/media.go:1-25`; `internal/platform/doc.go:1-2`.
  **Интерпретация.** Архитектура — thin Go CLI/orchestrator поверх системных Git/FFmpeg и локального content store; Git-библиотеки в Go нет, команда выполняется через `os/exec`.
  **Ограничения/неизвестное.** Поддержка в checkout явно разделена на Darwin/Linux (`internal/platform/platform_darwin.go:1-14`, `internal/platform/platform_linux.go:1-36`); Windows-пути и Windows build не представлены.

- **Наблюдение.** React/Vite-страница собирается в `cmd/v2/dist`, затем встраивается через `//go:embed`; Go-сервер отдаёт UI, JSON версий, видео, poster, sound peaks и comments. Он слушает только `127.0.0.1` и фильтрует чужие Host/Origin для write-запросов. **Файлы:** `web/vite.config.ts:4-10`; `cmd/v2/diff.go:32-35,50-115,120-138`.
  **Интерпретация.** Web-слой является локальным diff/player UI, не отдельным обязательным web-сервисом для обычной работы CLI.
  **Ограничения/неизвестное.** Сгенерированный `cmd/v2/dist` отсутствует среди tracked-файлов checkout; по `AGENTS.md` перед любой Go-командой его нужно получить сборкой web. Сборка не запускалась. **Файл:** `AGENTS.md:3-6`.

## 3. CLI-команды

- **Наблюдение.** Публичный набор команд: `init`, `clone`, `import`, `save`, `diff`, `log`, `comments`, `login`, `logout`, `push`, `publish`, `unpublish`, `restore`, `update`; у `save` есть flags для message/prompt/model/change/assemble/render/resolves, у `diff` — port/no-open. **Файл:** `cmd/v2/main.go:40-125,134-188`.
  **Интерпретация.** CLI покрывает локальный lifecycle, review/comments, auth, remote sync и visibility; отдельной пользовательской команды `replay` нет — replay является внутренней частью clone для старых uploads.
  **Ограничения/неизвестное.** Список взят из регистрации Cobra, а не из запуска `v2 --help`.

- **Наблюдение.** `publish`/`unpublish` требуют уже сохранённый `v2.video` ID и меняют visibility через `cli:setVisibility`; `push` по умолчанию оставляет проект private. **Файлы:** `cmd/v2/publish.go:10-41`; `cmd/v2/main.go:91-112`.
  **Интерпретация.** Загрузка и публикация — разные действия с отдельным пользовательским намерением.
  **Ограничения/неизвестное.** Политики доступа реализуются на сервере; клиент показывает только ожидаемые ответы.

## 4. Git + store: модель данных

- **Наблюдение.** В `.v2` определены `assets.json`, `commit.json`, `config.json`; `asset` хранит `sha256`, `size`, `source`, а `commitInfo` — version, message, prompts, model, changes, assemble, render и UTC timestamp. **Файл:** `cmd/v2/project.go:19-45`.
  **Интерпретация.** Git-коммит хранит воспроизводимую карту состояния и human/agent provenance, но не сами большие бинарные данные.
  **Ограничения/неизвестное.** Точная совместимость с будущими форматами сервера не следует из этих структур; это формат данного checkout.

- **Наблюдение.** `store.Put` сначала клонирует файл во временный путь, хеширует clone и атомарно переименовывает его в `.v2/objects/<first-2-hex>/<rest>`; `Get` проверяет SHA-256 до помещения результата в проект. **Файл:** `internal/store/store.go:14-52,55-73,81-92`.
  **Интерпретация.** Store content-addressed и дедуплицирует одинаковые bytes независимо от пути; временный файл и rename защищают от половинного объекта, а read-back hash защищает restore от повреждённого объекта.
  **Ограничения/неизвестное.** Нет отдельной garbage-collection политики: из кода видно добавление/чтение объектов, но не удаление неиспользуемых объектов.

- **Наблюдение.** `walk.Scan` различает text/binary, не следует symlink в бинарные каталоги, пропускает `.git`/`.v2` и `.v2ignore`-пути, а hash-cache использует size/mtime/ctime/inode с защитой racily-clean случаев. **Файл:** `internal/walk/walk.go:20-27,41-69,82-115,178-210,266-308`.
  **Интерпретация.** Scan — общий seam между save/restore/clone; он позволяет не перечитывать неизменившиеся media, но сохраняет обычные text/code через Git.
  **Ограничения/неизвестное.** Производительность и поведение на всех файловых системах не измерялись.

- **Наблюдение.** При save бинарные пути переписываются в `assets.json`, missing objects восстанавливаются в store, а `.gitignore` получает v2-managed block для media/store; `.v2ignore` копируется в `.git/info/exclude`, поэтому локальные caches/secrets не становятся частью Git. Затем выполняются `git add -A`, commit `commit.json` и tag `vN`. **Файлы:** `cmd/v2/save.go:66-167,250-269`; `cmd/v2/ignorefiles.go:20-44`; `cmd/v2/versions.go:16-53`.
  **Интерпретация.** Версия — это Git commit + tag + `assets.json`, а `.v2/objects` — локальная backing store. `config.json` задаёт assemble/render, но save сам не запускает assemble.
  **Ограничения/неизвестное.** Конкретная semantics Git ignore зависит от состояния рабочего репозитория и локального `.git/info/exclude`; статический обзор не проверял конфликтующие пользовательские правила.

## 5. Основные flows

### `save`

1. **Наблюдение.** Save требует prompt, message и change; проверяет секреты и наличие source-файлов, читает config, сканирует проект с callback `store.Put`, проверяет layout и формирует asset map. **Файл:** `cmd/v2/save.go:19-50,66-109,311-323`.
2. **Наблюдение.** После подготовки Git staged state проверяется на nested repositories; при изменении создаются `commit.json`, Git commit и tag `vN`, затем закрываются resolved comments. **Файл:** `cmd/v2/save.go:111-167,272-287`.
3. **Интерпретация.** Save атомарен на уровне отдельных файлов/объектов, но это последовательность нескольких Git/filesystem операций; проектная версия появляется только после commit/tag.
4. **Ограничения/неизвестное.** Поведение при сбое между commit и tag или при внешнем прерывании выводится из кода, но не проверялось запуском.

### `restore`

1. **Наблюдение.** Restore принимает только существующий `vN` и сначала отказывается, если `unsaved` находит изменения в text или binaries. **Файл:** `cmd/v2/restore.go:16-33,107-121,160-199`.
2. **Наблюдение.** Целевые binaries сначала извлекаются из store во временные файлы с hash-проверкой; затем удаляются лишние media, выполняется `git restore --source=v --staged --worktree`, временные файлы переименовываются на место, hash-cache запоминает их, а результат сохраняется как новая версия `restore v`. **Файл:** `cmd/v2/restore.go:35-105,124-151`; `cmd/v2/save.go:138-160`.
3. **Интерпретация.** История не переписывается: restore — forward operation, сохраняющая и старую версию, и новую точку возврата; предварительная загрузка снижает риск частично испорченного restore при missing/corrupt object.
4. **Ограничения/неизвестное.** При ошибке во время последовательного rename код прямо предупреждает о возможной остановке halfway и предлагает восстановить latest; полной транзакции файловой системы нет. **Файл:** `cmd/v2/restore.go:76-84`.

### `clone`

1. **Наблюдение.** Clone получает проект и список версий через `cli:clone`, строит план: Git-backed версии восстанавливаются из bundles, старые uploads без Git — через replay; перед записью проверяются hash/номера/AppleDouble. **Файл:** `cmd/v2/clone.go:3-5,34-110,142-160`.
2. **Наблюдение.** Работа идёт в `<dir>.part` с marker `clone-of`; bundles скачиваются в `.v2/objects`, импортируются через `git fetch`, commit и Git tree сверяются с данными сайта, затем checkout и media размещаются из store. **Файлы:** `cmd/v2/clone.go:173-201`; `cmd/v2/clonefetch.go:50-123`; `cmd/v2/clonegit.go:20-72,103-128`.
3. **Наблюдение.** Для чужого проекта clone сохраняет предупреждение о недоверии к его файлам и проверяет потенциально command-running settings (`.claude`, `.mcp.json`, `.codex`, `.cursor`, `.vscode` и др.). **Файл:** `cmd/v2/clone.go:202-224`.
4. **Интерпретация.** Clone — не обычный `git clone`: он реконструирует два слоя — Git history и content store — и поддерживает совместимость с legacy site uploads.
5. **Ограничения/неизвестное.** При отсутствии на сервере необязательные blobs пропускаются с warning, но missing required render/history делает clone невозможным. **Файл:** `cmd/v2/clonefetch.go:75-83`.

### `push`

1. **Наблюдение.** Push проходит по всем локальным `vN`, для каждого собирает commit metadata, media, readable code files и incremental Git bundle (`git bundle create`, исключая предыдущий tag); render дополнительно получает duration/shape/poster и при необходимости 1080p copy. **Файлы:** `cmd/v2/push.go:22-64`; `cmd/v2/pushbuild.go:75-136,149-190,197-225`.
2. **Наблюдение.** Сервер сначала сообщает missing hashes; для fork blobs могут быть расшарены из исходного проекта. Отсутствующие blobs загружаются multipart по 64 MiB, с retry и resumable state в `.git/v2-uploads.json`; после этого вызывается `cli:push`, а `v2.video` ID записывается в `.git/config`, не в версию. **Файлы:** `cmd/v2/push.go:62-103,126-144`; `cmd/v2/api.go:23-40`; `cmd/v2/upload.go:19-45,55-83,135-189`.
3. **Интерпретация.** Remote модель также content-addressed: одинаковые blobs пользователя не отправляются повторно, а Git history и binaries передаются раздельно. Push нового проекта, update своего проекта и fork чужого проекта различаются по `v2.video`, `v2.forkOf`, `v2.forkN` в локальном Git config. **Файл:** `cmd/v2/push.go:107-123`.
4. **Ограничения/неизвестное.** Клиент использует внешний API `https://festive-scorpion-564.convex.cloud` и `https://v2.video`, login token хранится в пользовательском config; серверная авторизация, retention, лимиты и фактическое поведение storage требуют отдельной проверки. **Файл:** `cmd/v2/api.go:23-30,43-72,75-126`.

## Итоговая оценка и открытые вопросы

- **Подтверждено кодом:** разделение text/Git и binary/store; SHA-256 objects; Git tags `vN`; forward-only restore; clone через bundles + blobs; push с dedup/resumable multipart; локальный embedded diff UI.
- **Практическая сила:** агент получает единый короткий workflow с prompt/change provenance и exact byte restoration, при этом большие binaries не попадают в Git history.
- **Риски/границы:** локальный store не имеет видимой GC; restore не транзакционен на уровне всей папки; внешний push зависит от login/API; clone чужого проекта остаётся trust boundary, несмотря на проверки; Windows и runtime compatibility не доказаны.
- **Не проверено по запросу:** сборка web/Go, e2e-тесты, реальный `v2.video`, сетевые ответы, производительность и фактический размер/retention remote store.
