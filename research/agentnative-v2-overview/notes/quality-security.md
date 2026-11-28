# Quality and security overview

Дата аудита: 2026-11-28  
Репозиторий: `C:\Users\admin\Desktop\projects\agentnative-v2-full`  
Проверенный commit: `66a323be7a4f3afea20e4d14f3dd99b68d5aea07` (`main`, `Point people to the v2 Discord when v2 fails them, and once at login (#5)`).

## Граница и метод

Это статический аудит checkout на указанном commit. Прочитаны корневой `AGENTS.md`, `e2e/`, единственный workflow `.github/workflows/ci.yml`, `scripts/`, `SECURITY.md`, `CONTRIBUTING.md`, код `update`/подписи, сетевой и request-validation код, secrets/comments и `docs/decisions.md`. Проектные скрипты, `go test`, сборка, сетевые запросы и браузерный сценарий не запускались. Общие `sources.jsonl`, `claims.jsonl`, `state.json` и `synthesis.md` не изменялись.

## Краткий вывод

`v2` — version control для AI-видеопроектов: текст и код идут в git, медиа — в SHA-256 store; `diff` поднимает loopback web UI, `push` публикует сохранённые версии на v2.video (`README.md:L3-L5`, `cmd/v2/main.go:L17-L30`).

Сильная сторона — защитный слой вокруг локальных файлов и восстановления: хэширование объектов, атомарная запись, отказ от прохода через symlink, ограничения путей при clone/restore, защита loopback diff-сервера и хорошие adversarial e2e-кейсы. Self-update проверяет Ed25519-подпись checksums, хэш бинарника и его `--version` до замены старого executable.

Главный риск — граница публикации данных. Детектор секретов проверяет только `--prompt`, `-m` и `--change`; `push` отдельно отправляет git-tracked code и git bundle. Поэтому секрет, уже попавший в tracked code/README/script, может уйти на v2.video и стать читаемым после `publish`. Это прямо оговорено в `docs/decisions.md:L306-L310`, но не предотвращается автоматически.

## Что покрыто тестами

### E2E-модель

- Тесты строят настоящий бинарник и гоняют его в временных проектах; helper и режим coverage находятся в `e2e/main_test.go:L3-L43`, а `CONTRIBUTING.md:L24-L30` прямо говорит, что unit-тестов нет.
- На checkout 15 `*_test.go` файлов и 121 `func Test...`; fake site заменяет API и signed storage, а не проверяет настоящий v2.video: `e2e/fake_site_test.go:L29-L35`, `L107-L162`.
- `scripts/coverage.sh:L1-L9` лишь описывает получение списка непокрытых функций через `GOCOVERDIR`; фактическое покрытие в этом аудите не запускалось и скрипт не даёт branch/negative-property coverage.

### Проверенные положительные сценарии

- Self-update: успешная замена, сохранение symlink, отсутствие мусора и повторный `up to date` — `e2e/update_test.go:L112-L132`.
- Self-update не принимает изменённый архив, другую signing key и бинарник с неправильной версией; старый бинарник остаётся неизменным — `e2e/update_test.go:L134-L172`.
- Loopback request boundary: cross-site Origin, `Sec-Fetch-Site`, DNS-rebound Host, `localhost` и Vite-origin — `e2e/comments_test.go:L91-L134`; это соответствует `localOnly` в `cmd/v2/diff.go:L120-L137`.
- Media/path safety: forged object hash в diff не должен читать файл вне store — `e2e/diff_test.go:L85-L101`; clone проверяет symlink в `.git`, выход asset path и planted files в `.v2` — `e2e/clone_test.go:L575-L655`.
- Restore не пишет через link в `.git` и не коммитит позднее добавленные ignored secrets — `e2e/restore_test.go:L168-L194`, `L218-L237`.
- Comments: drawing хранится в `.v2/comments`, path traversal не доходит до агента/удаления, комментарии закрываются через save — `e2e/comments_test.go:L11-L89`, `L136-L157`.
- Secrets в CLI metadata отклоняются с `[REDACTED]` — `e2e/push_test.go:L627-L644`; default `.v2ignore` и отдельные cache/secret paths проверяются — `e2e/layout_test.go:L131-L160`.
- Resumable uploads, hash/ETag checks, storage quota and no upload before taken-name refusal покрыты `e2e/push_test.go:L178-L220`, `L515-L555`.

### Что тесты не доказывают

- Fake site не доказывает поведение настоящего API, Convex, R2 redirects, authorization, TLS или production CORS. E2E используют `httptest`/`http.DefaultClient`, а не реальный браузер и production endpoint (`e2e/fake_site_test.go:L77-L105`, `e2e/comments_test.go:L101-L130`).
- Таймаут no-progress намеренно не тестируется: это зафиксировано в `docs/decisions.md:L331-L335`. Нет видимого теста на `-race`, fuzzing, property tests или отдельную проверку branch coverage.
- Дискозависимые тесты пропускаются без root/подходящей среды: например, `e2e/layout_test.go:L244-L260`, `e2e/save_test.go:L237-L245`, `e2e/restore_test.go` (disk-image tests), `e2e/import_test.go:L81-L107`, `L127-L147`. Linux/old-git/Fedora/macOS matrix снижает риск, но не заменяет все комбинации filesystem и права.
- `AGENTS.md`/Codex интеграция остаётся частично неизвестной: `docs/decisions.md:L270-L273` прямо помечает Codex как untested.

## CI, scripts и release process

### Наблюдения

- CI имеет минимальные `contents: read`, concurrency и все action references закреплены SHA (`.github/workflows/ci.yml:L11-L17`, `L34-L48`, `L57-L90`). Есть Go lint/vuln, web typecheck/lint/format, shellcheck/shfmt/actionlint/gitleaks/typos/zizmor — `.github/workflows/ci.yml:L25-L90`.
- Страница собирается отдельным job и артефактом попадает в тестовые jobs — `.github/workflows/ci.yml:L92-L110`; e2e запускаются на Ubuntu, Ubuntu 20.04, Fedora и macOS, плюс root disk tests — `.github/workflows/ci.yml:L112-L206`.
- `ci-ok` не даёт skipped/failure job считаться успехом — `.github/workflows/ci.yml:L229-L238`. Dependabot обновляет Go, npm и GitHub Actions еженедельно с cooldown 7 дней — `.github/dependabot.yml:L1-L23`.
- `scripts/check.sh:L1-L28` дублирует non-test checks CI. `CONTRIBUTING.md:L14-L30` требует `scripts/check.sh` и `go test ./...`, но release workflow в `.github/workflows/` не найден: release — ручной `scripts/release.sh`.

### Риски и пробелы

1. `scripts/check-live.sh:L18-L27` скачивает `checksums.txt` и binaries и проверяет только `shasum -a 256 -c`; `.sig` там не скачивается и не проверяется. Конечный `v2 update` подпись проверяет (`cmd/v2/update.go:L121-L144`), поэтому это пробел release-gate/операционной проверки, а не обход клиентской проверки.
2. CI проверка старого release также сверяет только checksum (`.github/workflows/ci.yml:L129-L135`), не подпись.
3. `scripts/release.sh:L35-L55` собирает и подписывает, затем `scripts/release.sh:L57-L70` загружает через `npx --yes wrangler`. Вызов Wrangler не закреплён версией, а `busybox:1.36.1-musl` используется по mutable tag (`scripts/release.sh:L40-L45`); это supply-chain/репродуцируемость risk для release-машины.
4. Установка из README — внешний `curl -fsSL https://v2.video/install.sh | sh` (`README.md:L7-L15`). `install.sh` не находится в этом checkout, его содержимое и защита цепочки поставки в рамках локального аудита не проверены.
5. `scripts/coverage.sh` полезен как список функций, но без фактического запуска неизвестно, какие ветки и функции реально покрыты на этом commit. В CI нет явного `-race`/coverage gate (`.github/workflows/ci.yml:L136-L206`).

## Update и подпись

Клиент получает `checksums.txt` и `.sig`, проверяет Ed25519 public key, затем проверяет SHA-256 platform file (`cmd/v2/update.go:L121-L144`). Перед rename новый файл записывается рядом, запускается с `--version`, и только совпавший version заменяет старый executable (`cmd/v2/update.go:L164-L180`). Test matrix воспроизводит tampered archive, wrong key и wrong-version binary (`e2e/update_test.go:L134-L172`). Private key читается из внешнего файла и используется только release script/sign tool (`scripts/sign/main.go:L1-L27`, `scripts/release.sh:L4-L9`).

Открытые вопросы: в коде видна одна compiled-in key (`cmd/v2/update.go:L29-L31`), но не видны механизм key rotation/revocation/expiry или recovery при компрометации signing key. Документация подтверждает trust model «signature, not server» (`docs/decisions.md:L337-L342`), но operational lifecycle ключа этим не описан.

## Network и request validation

### Положительные контроли

- API имеет default HTTPS server/site, minute client timeout и 60-second no-progress timeout (`cmd/v2/api.go:L23-L40`); API calls передают CLI `version` и имеют структурированную обработку cut-off/5xx (`cmd/v2/api.go:L75-L126`).
- `v2 diff` слушает только `127.0.0.1`, требует Host `127.0.0.1`/`localhost`, а небезопасные методы дополнительно требуют local Origin и `same-origin`/`none` fetch site (`cmd/v2/diff.go:L61-L110`, `L120-L137`).
- Comment body capped at 32 MiB, version must match `vN`, text non-empty, drawing stored under generated basename (`cmd/v2/diffcomments.go:L40-L69`; `cmd/v2/comments.go:L83-L100`). Drawing paths are normalized before listing and served with `filepath.Base` (`cmd/v2/comments.go:L44-L54`, `cmd/v2/diffcomments.go:L106-L108`). React renders comment text as text nodes, not HTML (`web/src/CommentMode.tsx:L174-L190`).
- Downloaded hashed blobs are checked after transfer before placement; only legacy `unhashed:` objects are checked by size (`cmd/v2/clonefetch.go:L100-L123`). Local object reads are hash-verified and writes are temp+rename (`internal/store/store.go:L41-L68`).
- Remote project data is treated as hostile enough to warn about command-running settings and refuse symlinks/paths into `.git`/`.v2` (`cmd/v2/clone.go:L202-L215`, `cmd/v2/clonegit.go:L151-L184`). Git and ffmpeg are executed as argument arrays, not through a shell (`internal/gitx/gitx.go:L22-L48`, `internal/media/media.go:L34-L39`).

### Risks / unknowns

- `V2_SERVER` and `V2_SITE` override the defaults, and the saved login stores server/site/token (`cmd/v2/api.go:L43-L51`, `L129-L133`; `cmd/v2/login.go:L27-L45`). There is no visible allowlist or TLS enforcement for an override; the client can send the bearer token to an operator-selected HTTP endpoint. This is useful for tests/self-hosting, but must be treated as trusted environment configuration.
- Signed storage URLs returned by the API are passed to `http.DefaultClient` for GET/PUT without an explicit host/scheme policy (`cmd/v2/api.go:L165-L189`, `L209-L231`). Hash verification protects downloaded bytes, not confidentiality of a request sent to an unexpected redirect target. Whether the production API guarantees safe signed URL origins is outside this checkout.
- `unhashed:` legacy blobs have no content authentication beyond length (`cmd/v2/clonefetch.go:L18-L20`, `L115-L120`); a same-size replacement is not locally detected.
- The comment handler checks only a parseable float and tag-shaped version; it does not verify that the version exists or that the timestamp lies inside the render duration (`cmd/v2/diffcomments.go:L47-L50`). This can create orphan/out-of-range local comments. The current tests cover traversal and common browser headers, not those semantic cases.
- The CSRF boundary is header-based and has no session token. The tests cover common Origin/Fetch-Metadata cases (`e2e/comments_test.go:L101-L112`), but the code permits a non-GET request with local Host when both headers are absent (`cmd/v2/diff.go:L128-L135`). Any local process already has loopback access, so this is primarily browser/legacy-client hardening.

## Secrets, comments and publication boundary

- Default `.v2ignore` excludes common env files, private keys, caches and scratch (`cmd/v2/init.go:L18-L44`). Restore preserves current ignored paths so older versions cannot cause a later save to commit them (`cmd/v2/restore.go:L55-L93`; test `e2e/restore_test.go:L168-L194`).
- `secretShapes` is a regex over the three user-controlled save metadata fields only (`cmd/v2/secrets.go:L9-L16`; test `e2e/push_test.go:L633-L643`). It is not a scan of files, git history, README, bundle or media bytes. False negatives/false positives are therefore expected and not quantified.
- `push` adds git-tracked non-media files as readable `source: code` entries, up to 1000, while the full git bundle remains part of the payload (`cmd/v2/pushbuild.go:L99-L128`, `L193-L224`). Public video code is readable by anyone and a committed key would be public (`docs/decisions.md:L306-L310`). This is the highest-priority data-loss/privacy risk.
- Login token is kept per computer in a `0600` file under the OS config directory and removed locally by logout (`cmd/v2/login.go:L77-L104`). It is not encrypted; the login is one-per-computer and a different server replaces the saved one (`docs/decisions.md:L350-L353`).
- Local comments are deliberately temporary and ignored by git (`cmd/v2/comments.go:L15-L17`, `L64-L72`). Site comments carry `author`/`mine`; comments from a non-owner are flagged to the agent rather than silently trusted (`cmd/v2/sitecomments.go:L14-L21`, `cmd/v2/comments.go:L216-L220`, `e2e/push_test.go:L405-L428`). This is a behavioral instruction boundary, not cryptographic authorization; the agent/user still has to follow the warning.
- `publish` is an explicit visibility mutation and e2e covers publish/unpublish state transitions (`e2e/push_test.go:L664-L693`). The repository does not provide an independent privacy review/redaction step before publication.

## SECURITY.md, CONTRIBUTING.md and decisions

- `SECURITY.md` gives a private GitHub Security-tab route and includes the CLI, update signature check, file/credential leaks and v2.video (`SECURITY.md:L3-L7`). It does not state a disclosure policy, supported versions, response SLA beyond “within a few days”, key-compromise procedure or public advisories process.
- `CONTRIBUTING.md:L5-L22` documents the web-before-Go build dependency and says CI blocks merges on lint/format/vulnerability/spelling/secret checks. `CONTRIBUTING.md:L24-L36` establishes e2e-only behavior tests and requires a regression test plus a decision entry.
- `docs/decisions.md` records the relevant threat-model choices: symlink and local-server fixes (`L331-L334`), release trust model (`L337-L342`), secret metadata refusal (`L344-L348`), comments’ temporary storage and lifecycle (`L275-L283`, `L313-L329`), and public code exposure (`L306-L310`). The documentation is consistent with the inspected code on these points.
- The “Still open” list names time mapping across restore, Codex integration and re-rendering deleted preview (`docs/decisions.md:L270-L273`). These are product/reliability unknowns rather than confirmed vulnerabilities.

## Priority follow-up questions

1. Verify the production API contract for signed URL scheme/redirect behavior, TLS, token scope/expiry and authorization for clone/push/comments.
2. Add a release-gate check that verifies `checksums.txt.sig`, and pin Wrangler/container by immutable version or digest.
3. Decide whether `push` should scan tracked code/README/history or require an explicit pre-publication secret review; current metadata regex is not a substitute.
4. Add tests for nonexistent/out-of-range comment times, missing security headers, `unhashed:` replacement, update key rotation/revocation, and real-browser/real-site integration in a controlled environment.

Overall assessment: good defensive engineering in local path/object handling and a credible e2e safety suite, but privacy depends heavily on repository hygiene and user intent. The release and cloud trust boundaries remain only partially evidenced by this local checkout.
