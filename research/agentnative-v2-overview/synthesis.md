# Исследование `agentnativeinc/v2`

Проверенный commit: `66a323be7a4f3afea20e4d14f3dd99b68d5aea07` (`main`, tag `v0.11.3`). Исследование выполнено по локальному checkout и официальной странице GitHub; проектные скрипты, сборка, e2e и реальные API не запускались.

## Короткий вывод

`v2` — не видеоредактор и не замена Git, а CLI-слой для проектов, которые редактируются coding-agent-ом. Он делает одну версию составной: код/текст фиксируются Git-коммитом и тегом `vN`, крупные бинарные файлы — в SHA-256 store, а prompt/change metadata — рядом с коммитом. Затем локальный diff/player позволяет человеку посмотреть результат и оставить timed comments, а `push` отправляет версии на `v2.video`. [C-001] [C-004]

Главная инженерная идея проекта удачна для agent workflow: единица работы — «запрос пользователя → изменение → сохранённая версия с provenance», а восстановление не переписывает историю, а создаёт новую версию. Сильные стороны — content-addressed storage, атомарные файлы, path/symlink checks, предупреждение о недоверенных настройках чужого clone, signed self-update и достаточно широкая e2e-модель. [C-005] [C-006] [C-007] [C-012] [C-013] [C-014]

Главный практический риск — граница публикации: проверка секретов относится к полям metadata, но `push` также отправляет tracked code и полный Git bundle. Команда не делает автоматический аудит уже закоммиченных секретов перед публикацией; после `publish` такой код может стать читаемым. [C-008] [C-018]

## Как устроен проект

Go CLI в `cmd/v2` тонко оркестрирует установленный Git, ffmpeg/ffprobe, локальный store и HTTP API. `v2 init` создаёт layout `assets/imported`, `assets/generated`, `assets/scratch`, `src`, `scripts`, `out`, служебный `.v2` и инструкции для `AGENTS.md`/`CLAUDE.md`; широкие папки вроде Desktop/Documents отклоняются, чтобы агент случайно не начал отслеживать весь профиль пользователя. [C-002] [C-003]

Состояние проекта разделено так:

- Git хранит исходники, текст, `.v2/commit.json`, `.v2/assets.json`, конфигурацию и version tags `vN`.
- `.v2/objects` хранит бинарные объекты по SHA-256; одинаковые bytes дедуплицируются.
- `assets.json` связывает путь медиа с hash/size/source; `commit.json` хранит title, prompt(s), model, changes, assemble/render и timestamp.
- `.v2/comments` — временные локальные комментарии и PNG-рисунки, защищённые собственным `.gitignore`.
- remote identity (`v2.video`, fork metadata) лежит в `.git/config`, а не в версии.

Эта модель хорошо отделяет большие бинарные данные от Git history, но в видимом коде нет garbage collection для неиспользуемых объектов. [C-004] [C-005] [C-010]

## Основные пользовательские сценарии

1. `v2 init` подготавливает папку и обучает агента workflow.
2. Агент меняет проект и выполняет `v2 save` с prompt, title и change descriptions; CLI сканирует файлы, складывает binaries в store, коммитит metadata и ставит следующий tag `vN`.
3. `v2 diff` запускает локальную web-страницу; `v2 log` показывает историю, `comments` отдаёт открытые замечания агенту.
4. `v2 restore vN` проверяет отсутствие несохранённых изменений, восстанавливает text/media и сохраняет результат как новую версию.
5. `v2 push` собирает metadata, Git bundles, readable code, media и derived render assets, загружает только отсутствующие hashes и возвращает ссылку; `publish` — отдельное изменение видимости.
6. `v2 clone` реконструирует Git history и store: CLI-pushed версии берутся из bundles, старые site-only uploads replay-ятся, загрузки можно продолжить из `.part`.

Список команд и flags подтверждён регистрацией Cobra; отдельной пользовательской команды `replay` нет — это внутренний механизм clone. [C-002] [C-006] [C-007] [C-008]

## Web-слой

React/Vite собирается в `cmd/v2/dist` и встраивается в Go binary. Go-сервер слушает `127.0.0.1`, отдаёт embedded UI и endpoints для `/api/versions`, `/video`, `/poster`, `/peaks`, `/api/comments` и drawings. UI использует hash-навигацию без router-библиотеки и имеет три режима: feed всех версий, comment mode одной версии и side-by-side compare двух версий. [C-009] [C-010]

Timeline строит lanes по типу изменения, синхронизирует playhead с video и загружает компактные audio peaks вместо декодирования всего render в браузере. Compare делает отображение времени между версиями с учётом cuts. Это хороший review-oriented UX, но он зависит от того, что агент честно и корректно записал `--change` в save. [C-009] [C-010] [S-013]

## Качество и безопасность

Репозиторий требует сначала собрать web page, затем Go binary; CI отдельно проверяет Go lint/vuln, web typecheck/lint/format, shell/workflow linting, gitleaks, typos и zizmor, а e2e запускает настоящий бинарник во временных проектах на Linux, old Git, Fedora и macOS. Есть cross-build и проверка совместимости с прошлым release. Windows job в workflow не представлен. [C-013]

Видимые защитные меры:

- hash verification при чтении/скачивании binaries и temp+rename при записи;
- запрет выхода путей в `.git`/`.v2`, symlink-защита при clone/restore;
- loopback binding, Host/Origin/Fetch-Metadata checks и sandbox MIME/CSP для local diff;
- 32 MiB cap на comment body и basename для drawing paths;
- Ed25519 signature + signed checksum + `--version` перед заменой бинарника.

Это не равно полной production security review. Fake site в e2e не доказывает поведение настоящих Convex/R2 endpoints, TLS, authorization или signed redirects; в коде также остаются вопросы key rotation, `unhashed:` legacy blobs, semantics out-of-range comment times и release-gate `check-live.sh`, который проверяет checksum, но не подпись. [C-005] [C-009] [C-012] [C-013] [C-019] [C-020]

## Практическая оценка

Проект особенно подходит, если:

- видеопроект создаётся кодом и agent-ом, а не в основном ручным монтажом;
- важны «посмотреть каждую итерацию», объяснимое происхождение изменений и точное восстановление bytes;
- команда готова хранить Git и binaries в разных слоях и доверяет внешнему `v2.video` для remote sharing.

Он хуже подходит как единственная система, если нужны self-hosting без внешнего сервиса, Windows-first поддержка, автоматический secret scanning всей истории, независимый privacy/redaction gate или полноценные гарантии cloud retention/availability. Это оценка по архитектуре и заявленным ограничениям, а не результат нагрузочного или production тестирования. [C-015] [C-017] [C-018]

Публичная GitHub-страница при доступе 2026-11-28 показывала 178 stars, 12 forks и 3 commits. Это полезный snapshot интереса к проекту, но не доказательство зрелости, adoption или надежности. [C-016]

## Что проверить следующим шагом

1. Собрать web + Go и прогнать `go test ./...` в поддерживаемой среде; отдельно проверить, что текущий checkout соответствует заявленному release.
2. В контролируемом тестовом аккаунте проверить реальный `login → save → push → publish → clone`, включая signed URLs, authorization, token scope/expiry и удаление/retention.
3. Решить, нужен ли pre-publish scan tracked code/README/history и как должна работать ротация signing key.
4. Проверить Windows-портируемость или явно зафиксировать отсутствие поддержки.

Долговременные материалы: [architecture-storage.md](notes/architecture-storage.md), [web-layer.md](notes/web-layer.md), [quality-security.md](notes/quality-security.md). Общие claims и источники находятся в `claims.jsonl` и `sources.jsonl`; shared knowledge base не обновлялся.
