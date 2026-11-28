# Agent UX, human review, provenance and security improvements

Дата среза: 2026-11-28  
Репозиторий: `C:\Users\admin\Desktop\projects\agentnative-v2-full`  
Проверенный commit: `66a323be7a4f3afea20e4d14f3dd99b68d5aea07`  
Метод: статическое чтение исходников, `AGENTS.md`, существующего `agentnative-v2-overview` и первичных официальных источников/исследовательских работ. Проектные скрипты, сборка, e2e и реальный `v2.video` API не запускались.

Эта заметка является отдельным handoff. Общие `sources.jsonl`, `claims.jsonl`, `synthesis.md`, `state.json`, `events.jsonl` и код не изменялись.

## Краткий вывод

У v2 уже есть хорошие локальные основы: версии связывают Git-историю с хешами медиа, `restore` не затирает несохранённую работу, `diff` даёт видео-ревью с таймкодами, а clone проверяет хеши, symlink-и и пути. Главная недостающая часть — не ещё один формат монтажа, а доверенный контур вокруг coding agent:

1. проектные файлы и комментарии должны быть явно разделены на данные и инструкции;
2. `push`/`publish` должны проходить через machine-readable manifest и risk-based human approval;
3. provenance должен описывать не только то, что агент сообщил в `--change`, но и доказуемую цепочку `request → actions → source tree → media inputs → render → reviewer`;
4. воспроизводимость должна быть проверяемой и градуированной, а не подразумеваться из записи версии ffmpeg;
5. публикация должна по умолчанию делиться готовым видео, а исходники и prompts — только по явному opt-in.

Это особенно важно потому, что v2 расширяет полномочия обычного coding agent: агент читает `AGENTS.md`, файлы проекта и комментарии, выполняет локальные команды, сохраняет результат, а при наличии ссылки может автоматически инициировать `push`. В такой системе любой текст, который попал в рабочее дерево или в remote review, потенциально является входом модели, но не должен автоматически получать статус инструкции.

## Что уже есть в v2 и где именно граница

### Сильные текущие контроли

- `v2 init` создаёт отдельный layout, `.v2/objects`, `.v2ignore` и ограничивает запуск в `Desktop`, `Documents`, домашнем каталоге и других широких папках (`cmd/v2/init.go:46-92`, `156-179`).
- Вложения хранятся content-addressed; чтение и восстановление проверяют hash, а запись использует временный файл и atomic rename (`internal/store/store.go`, уже разобрано в `research/agentnative-v2-overview/notes/architecture-storage.md`).
- `restore` отказывается работать поверх несохранённых изменений и сначала проверяет подготовленные бинарные объекты (`cmd/v2/restore.go`, `docs/decisions.md:146-154`).
- Локальный diff ограничен loopback, проверяет Host/Origin/Fetch Metadata и отдаёт видео с MIME/CSP sandbox (`cmd/v2/diff.go:101-136`, `229-255`).
- Clone проверяет commit, tree, media hash, symlink-и и запрет записи через `.git`/`.v2` (`cmd/v2/clonegit.go:103-180`, `cmd/v2/project.go:115-146`).
- Site-комментарий от автора, отличного от владельца, помечается как недоверенный в CLI; `--resolves` не закрывает неизвестный комментарий (`cmd/v2/comments.go:102-124`, `191-224`, `e2e/push_test.go:405-438`).

Это хорошие integrity- и path-safety меры. Они не образуют полноценной policy boundary для агента: большая часть критичных правил пока находится в prose-инструкции, которую должен правильно прочитать и выполнить внешний agent runtime.

### Критичные разрывы

| Область | Наблюдение на commit | Почему это важно | Класс улучшения |
|---|---|---|---|
| Инструкции проекта | `v2 init` добавляет инструкции в `AGENTS.md` и `CLAUDE.md`; clone чужого проекта только предупреждает после сборки дерева (`cmd/v2/init.go:88-104`, `cmd/v2/clone.go:202-224`) | `AGENTS.md`, README, scripts и editor settings могут быть prompt-injection или command/config injection | quarantine + trust labels |
| Comments | Текст комментария становится входом для агента через `v2 comments`; различие owner/stranger выводится как предупреждение, но действие не блокируется архитектурно | «исправь комментарии» не должен превращать внешний текст в авторизованное действие | structured review item |
| Source disclosure | `push` отправляет readable tracked files (`cmd/v2/pushbuild.go:197-225`), а regex-секреты проверяются только в `--prompt`, title и `--change` (`cmd/v2/secrets.go:9-16`) | секрет в script, transcript, config, lockfile или старой Git-версии может попасть на v2.video | full preflight scan + allowlist |
| Automatic remote action | `save` после уже созданной ссылки печатает агенту «run `v2 push` now» (`cmd/v2/save.go:170-175`); AGENTS section рекомендует push после каждого save (`cmd/v2/agents_section.md:29`) | новый код/медиа могут уйти наружу без нового человеческого осмотра | approval bound to candidate digest |
| Public gate | `publish` по сути вызывает `cli:setVisibility` (`cmd/v2/publish.go:10-41`) | нет локального обязательного scan/review/approval, который связывает public state с конкретным состоянием дерева | state machine for publication |
| Provenance | `commit.json` хранит message, prompts, model, changes, assemble, render и UTC time (`cmd/v2/project.go:36-45`) | это декларация агента, а не полная аттестация происхождения и участия человека | signed activity manifest |
| Reproducibility | записываются assemble и ffmpeg, но не полный environment/dependency/encoder/GPU/locale context; `--change` проверяет только наличие названного файла (`cmd/v2/save.go:241-323`) | одинаковый Git tree не гарантирует одинаковый render; описание change может быть неполным или неточным | verify/rebuild profiles |
| Trust ownership | v2 может защищать свои операции, но не весь shell/file/network access coding agent | prompt injection может действовать до вызова v2 | host sandbox + v2 policy, defense in depth |

## 1. Agent UX: интерфейс — это часть safety-модели

`agents_section.md` — удачный onboarding: он объясняет layout, требует `--prompt`, описывает timed changes, показывает поведение comments и запрещает публиковать без слов пользователя. Но это длинный текстовый контракт, а не проверяемый протокол. Внешний agent может пропустить пункт, неверно классифицировать комментарий или выполнить команду из чужого проекта до того, как увидит предупреждение.

Исследование SWE-agent показывает более общий принцип: интерфейс agent–computer влияет на способность агента искать, редактировать и проверять изменения, поэтому интерфейс нельзя считать нейтральной оболочкой вокруг модели ([SWE-agent, NeurIPS 2024 / arXiv](https://arxiv.org/abs/2405.15793), abstract). Для v2 это означает, что свободные строки `--change` и prose-only instructions должны дополняться структурированными операциями.

### Предлагаемый минимальный UX-контракт

Добавить локальные machine-readable представления, не заставляя пользователя изучать новый DSL:

- `v2 status --json`: dirty state, last version, open comments, linked remote, pending site resolves, untrusted files, current render and missing objects;
- `v2 review vN` или `v2 inspect --publish`: candidate manifest, changed files, media hashes, render probe, prompts/model, outgoing data, scan findings, reproducibility status and required approvals;
- `v2 comments --json`: id, version, timestamp, author, trust class, local/remote origin, drawing path, status and exact action relation;
- `v2 save --change-json <file>` as optional typed alternative to repeated free-text flags. Existing syntax can remain for convenience;
- явные result codes: `needs-human-approval`, `blocked-by-policy`, `untrusted-input`, `reproducibility-unknown`, `safe-to-push`.

UI должен показывать не только «что изменилось в ролике», но и «что именно агент собирается сделать дальше»: какие файлы уходят, какой remote будет затронут, какие comments будут закрыты, какая модель и какой toolchain указаны, какие проверки прошли.

### Что не следует делать

- Не превращать каждое сохранение в обязательное подтверждение: это породит approval fatigue.
- Не считать текстовое совпадение с prompt доказательством намерения пользователя.
- Не строить безопасность на AI-detector или классификаторе «этот комментарий вредный». Классификация может помочь, но полномочия должны ограничиваться policy и approval.
- Не заставлять пользователя читать историю каждого tool call. Для человека лучше краткий risk summary с drill-down до доказательств.

## 2. Human-in-the-loop review

### Требуемая модель

Нужен не один boolean `approved`, а approval, привязанный к неизменяемому кандидату:

```text
working tree
    │
    ├─ v2 save → local version + candidate manifest
    │
    ├─ v2 inspect/review → findings + exposure summary
    │                         │
    │                         └─ human approve exact manifest digest
    │
    ├─ v2 push --private → remote project state
    │
    └─ v2 publish → allowed only for the approved digest
```

Approval должен содержать как минимум: manifest digest, scope (`private-push`, `source-share`, `public-publish`), reviewer identity, timestamp, decision, optional note, and policy version. Любой новый save, изменение remote, добавление файла, изменение render или смена visibility делает approval stale. Такой принцип соответствует зрелой практике protected branches: GitHub умеет требовать review/status checks и отзывать approval для изменившегося reviewable push ([GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches), sections “Managing protected branches” and “About protected branches”).

Для v2 полезны три уровня:

1. **Local save** — можно выполнять автоматически; не меняет remote и не делает public claim.
2. **Private push** — по умолчанию разрешать для уже доверенного проекта, но показывать exposure summary и блокировать при high-confidence secret/policy finding. Для нового remote лучше требовать подтверждение.
3. **Public publish** — всегда требует явного интерактивного подтверждения или заранее выданного approval token, связанного с exact digest; никакого «agent решил, что пользователь уже хотел ссылку».

Веб-review должен иметь кнопки `approve private`, `approve source share`, `approve public`, `reject`, `request changes`. Рецензент должен видеть candidate video, version diff, source file allowlist, prompts, model, scan findings и provenance—not only the player. Если пользователь меняет комментарий прямо в review, новый комментарий должен быть частью следующего candidate, а не скрытым side effect.

Предварительная работа AgentClick, хотя и является demo paper, поддерживает именно такой паттерн: структурированный просмотр артефакта, targeted intervention до исполнения, локальная правка и удалённое review удобнее, чем одно terminal confirmation ([AgentClick, CAIS 2026](https://openreview.net/pdf?id=451wo4AiJ2), pp. 3–4, lines 323–383 in the retrieved PDF). Для v2 это не доказательство эффективности в видеомонтаже, а полезная HCI-гипотеза, которую надо проверить на пользователях.

## 3. Untrusted project instructions и prompt injection

### Реальная trust boundary в v2

Clone уже распознаёт `.claude`, `.mcp.json`, `.codex`, `.cursor`, `.vscode`, `.zed`, `.idea`, `.envrc` и предупреждает, что они могут запускать команды при открытии проекта (`cmd/v2/clone.go:214-224`). Это сильное наблюдение разработчиков. Однако:

- `AGENTS.md` и `CLAUDE.md` не входят в `commandSettings`, хотя именно они могут менять поведение coding agent;
- tracked files возвращаются в рабочее дерево до того, как пользователь открывает agent;
- README, transcripts, captions, SVG/HTML, scripts and package metadata могут содержать инструкции, хотя выглядят как данные;
- предупреждение выводится после clone, но нет отдельного quarantine/trust workflow;
- у собственного проекта warning отсутствует, а remote account/owner не является доказательством, что каждый файл безопасен.

В replay path clone также записывает site README в рабочую папку (`cmd/v2/replay.go:181-186`). Это удобно для продолжения проекта, но README становится потенциальным agent input.

Первичная работа Greshake et al. показывает, что retrieved data может незаметно стать инструкцией и управлять вызовами API/произвольным выполнением; атака не требует прямого общения злоумышленника с моделью ([AISec 2023](https://arxiv.org/abs/2302.12173), abstract). AgentDojo формализует ту же проблему для tool-using agents и показывает, что даже современные агенты и защиты ломаются на части задач ([NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html)). OWASP рекомендует уменьшать functionality, permissions и autonomy и оставлять человеку ручной review для внешнего действия ([OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/), mitigation example).

### Практический дизайн

Для `v2 clone` чужого проекта рекомендуется default-safe режим:

- сохранить instruction-bearing files в `.v2/untrusted/<digest>/` или в отдельной quarantine branch;
- создать активный `AGENTS.md` только с минимальной доверенной инструкцией v2;
- показать список quarantined files и команды, которые они потенциально настраивают;
- разрешить `v2 trust <path|digest>` для пофайлового или project-scoped opt-in;
- помечать README, comments, transcripts and captions как `data`, а не как system instructions в structured output;
- не запускать package manager lifecycle scripts, editor tasks, hooks, MCP servers или `.envrc` как часть clone/review;
- иметь `v2 scan-instructions` и adversarial e2e fixtures.

Это не заменяет sandbox coding agent. Anthropic описывает permissions и sandboxing как взаимодополняющие слои: даже если prompt injection обманул решение модели, sandbox должен ограничить ущерб ([Anthropic, “Beyond permission prompts”](https://claude.com/resources/articles/beyond-permission-prompts-making-claude-code-more-secure-and-autonomous), lines 21–24, 68–76). У v2 нет контроля над всеми shell/file/network правами агента; он должен защищать собственные state-changing boundaries, а host runtime — ограничивать окружение.

## 4. Provenance: от декларации к проверяемой цепочке

Сейчас `commit.json` — полезный human-readable журнал, но его смысл ближе к «агент сообщил»:

- `prompts` и `model` могут быть переданы вручную;
- `changes` — свободное описание; `checkSources` проверяет только существование указанного файла (`cmd/v2/save.go:311-323`), но не то, что файл реально повлиял на указанный time span;
- нет user/session/agent identity, parent request id, tool call digest, dependency resolution, OS/GPU/locale, input capture policy, reviewer или approval;
- точные prompts по умолчанию становятся частью remote payload (`cmd/v2/pushbuild.go:24-43`, `108-112`), что может раскрывать персональные или коммерческие данные.

W3C PROV полезен как vocabulary: entity (asset, source file, render), activity (edit/render/publish), agent (human, coding agent, tool) и relations `wasGeneratedBy`, `wasAssociatedWith`, `used` ([W3C PROV-DM](https://www.w3.org/TR/prov-dm/), sections 4.1 and 5). Не обязательно сразу сериализовывать весь PROV-граф; достаточно сделать стабильный manifest, в котором эти связи не теряются.

### Предлагаемый activity manifest

Для каждой версии добавить отдельный canonical manifest, например `.v2/activity.json` или CBOR/JSON equivalent:

- `version`, parent Git commit/tag and source tree digest;
- exact paths and hashes of input assets, generated intermediates and final render;
- render command as argv array, not only shell string;
- toolchain: v2 version, ffmpeg/ffprobe build fingerprint, OS, architecture, locale/timezone, runtime versions, package-lock hashes and relevant hardware/encoder;
- agent actor: provider, model id/version if available, session/run id and whether the field is asserted or verified;
- user request: local hash by default, plaintext only with explicit privacy opt-in;
- actions/operations summary with source class (`user`, `project`, `remote-comment`, `tool-output`, `agent-generated`);
- findings and policy version;
- human review decision, reviewer identity and approval digest;
- `redactions` and omitted data policy.

The manifest should be append-only or content-addressed and signed at the point where it is approved. The signature protects the statement and its binding to bytes; it does not prove that the video is truthful or that an untrusted input was harmless. C2PA makes the same distinction: manifests can cryptographically bind provenance facts to content, but provenance alone cannot establish factual truth ([C2PA Content Credentials](https://spec.c2pa.org/specifications/specifications/2.5/specs/ContentCredentials.html), lines 38–40; [C2PA Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html), “Is provenance always complete?” and “Can provenance determine truth?”).

For exported videos, C2PA can be an optional interoperability layer, not a replacement for the private v2 activity log. v2 needs additional private fields—exact Git tree, policy verdict, reviewer and reproducibility check—that should not all be embedded in a public media credential.

## 5. Publish gates and data minimization

The largest practical product risk is that `v2 push` currently bundles both media and readable source code. The implementation deliberately does this so the site can display code (`cmd/v2/pushbuild.go:197-225`), and the project decisions explicitly note that public code can be read by anyone and a key committed in a script would be public (`docs/decisions.md:306-311`). The existing `refuseSecrets` regex is valuable as a narrow prompt redaction check, but it is not a publication gate.

### Recommended publication state machine

```text
local draft
  → saved candidate
  → preflight passed
  → human-reviewed exact digest
  → private push
  → public approval
  → public release
```

The candidate should carry a **share profile**:

- `render-only` (recommended default for a video link);
- `render-plus-provenance` (redacted manifest, no source or raw prompts);
- `project-source` (explicitly includes selected code/text/media metadata);
- `full-debug` (only for trusted collaborators and never public by default).

`push` should show a disclosure report before first remote upload:

- files and byte totals by class: render, source, prompts, metadata, comments, media;
- high-confidence secret findings across current tree, Git history and metadata;
- likely personal data in filenames, transcripts, captions and README;
- license/rights fields for imported media where the user chooses to track them;
- missing/unknown provenance and reproducibility status;
- whether comments will be closed remotely;
- destination, account, visibility and retention assumptions.

Block or require explicit override for high-confidence secrets, untrusted instructions included in source share, missing required rights/provenance fields, stale approval, or candidate digest mismatch. A “force publish” should produce an audit event and require an interactive user action; it must not be an agent-only flag hidden in prose.

The approval model should follow the protected-branch idea: approval is for a specific reviewable state, not an identity-independent permanent permission. If source, render, comments, visibility, or share profile changes, the approval is invalidated. GitHub’s Copilot documentation provides a useful related control: privileged workflows are not run automatically and the user is asked to inspect changes before approving execution ([GitHub, review Copilot output](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output), lines 40–57). For v2, “run workflow” maps to “upload source/publicly publish”.

## 6. Reproducibility and release evidence

Current v2 records an `assemble` command and the ffmpeg version, and the repository decision log contains a successful reconstruction experiment (`docs/decisions.md:188-205`). That is valuable evidence, but it is not a general reproducibility guarantee. The reproducible-builds definition requires the same source code, build environment and build instructions to recreate bit-identical artifacts ([Reproducible Builds definition](https://reproducible-builds.org/docs/definition/)). FFmpeg exposes a `-bitexact` mode for muxers/encoders/decoders, but availability of the option does not make every codec, hardware path or filtergraph deterministic ([FFmpeg documentation](https://ffmpeg.org/ffmpeg.html), `-bitexact`).

Use explicit result classes:

1. **Exact** — rebuilt bytes equal stored render hash.
2. **Container-equivalent** — decoded streams/metadata match under a declared tolerance, while container bytes differ.
3. **Perceptually equivalent** — video/audio metrics pass a declared threshold; this is weaker than exact reconstruction.
4. **Unverified** — required environment or source step is absent.

Recommended commands:

- `v2 verify vN`: validate all referenced objects, manifest signature, render probe and remote/local digest consistency;
- `v2 rebuild --check vN`: check out the exact source, materialize assets, execute a recorded argv recipe in a controlled environment and compare by the declared profile;
- `v2 doctor`: report missing tools, unpinned dependencies, nondeterministic flags, missing derived-file recipes and untracked inputs;
- `v2 reproduce --export`: produce a redacted environment manifest or a portable recipe without requiring Docker.

The implementation should record a command as structured argv plus working directory and declared environment, not only a shell string. If a script downloads assets or creates an intermediate file outside the final assemble command, the manifest must record that dependency or classify the version as not reproducible. This follows the project’s own lesson that a deleted derived file could not be rebuilt when the command that created it was not recorded (`docs/decisions.md:195-205`).

For supply-chain style provenance, SLSA’s useful distinction is between source provenance and build provenance; build provenance tracks an artifact back to the source and build process ([SLSA Provenance v1.2](https://slsa.dev/spec/v1.2/provenance), lines 48–52; [Build Provenance](https://slsa.dev/spec/v1.2/build-provenance)). v2 does not need to become a general CI attestation system, but it should borrow the digest-based model.

## 7. Security ownership: what v2 can and cannot guarantee

| Layer | Responsible component | Minimum control |
|---|---|---|
| Agent shell/filesystem/network | Claude Code/Codex/host runtime | sandbox, least-privilege permissions, network allowlist, approval for dangerous commands |
| Project trust | v2 clone/init | quarantine instructions and command settings, trust-on-review, no auto-execution |
| Version integrity | v2 local store | hash, atomic writes, signed/verified manifests, safe restore |
| Agent review | v2 CLI + web UI | structured comments, source/remote labels, candidate diff, exact-digest approval |
| Publication disclosure | v2 preflight + v2.video | full scan, share profile, stale approval invalidation, audit trail |
| Remote service | v2.video backend | authz, token scope/expiry, signed URLs, retention/deletion and rate limits |
| Media authenticity | optional C2PA/credential layer | signed provenance, clear UX that it is not proof of truth |

This division prevents a common design error: asking v2’s regex or AGENTS prose to solve arbitrary command execution that happens before the agent calls v2. Conversely, the host agent cannot know which exact render, code files and public disclosure set a human approved; that is the part v2 should own.

## 8. Priority roadmap

### P0 — publication and trust hardening

1. Add `v2 inspect --publish` with source/media/prompt disclosure report.
2. Scan the entire candidate tree, Git history and metadata; block high-confidence secrets and offer path allowlists/redaction.
3. Make `render-only` the default share profile; source upload requires explicit opt-in.
4. Bind private/public approval to candidate manifest digest; invalidate it on any relevant change.
5. Quarantine `AGENTS.md`, `CLAUDE.md`, editor configs, MCP configs, hooks and environment files when cloning a stranger’s project. Add a `v2 trust` operation.
6. Add e2e tests for malicious instructions, committed secrets, stale approval and remote comment injection.

### P1 — evidence and human review

1. Add signed activity manifest with source classification and redaction policy.
2. Add `status --json`, `comments --json`, `review` and stable exit codes.
3. Add a web approval screen showing candidate video, source diff, media list, provenance and findings.
4. Represent comments as review items with author/origin/trust, requested action, resolution evidence and stale state.
5. Record structured render argv, toolchain fingerprint and dependency/asset hashes.

### P2 — reproducibility and interoperability

1. Implement `verify`, `doctor` and `rebuild --check` with exact/equivalent/unknown result classes.
2. Add optional C2PA credentials for published renders and optional SLSA/in-toto-compatible build attestation for reproducible pipelines.
3. Add policy profiles for solo local work, trusted team review and public release.
4. Only after these controls are stable, expand collaboration primitives or a richer timeline model.

## 9. Success metrics and research gaps

Measure the safety/UX change rather than only number of commands:

- fraction of public releases with a verified manifest and human approval;
- secret findings caught before upload, including false-positive rate;
- number of cloned projects opened by an agent before instruction review;
- prompt-injection success rate on adversarial clone/comment fixtures inspired by AgentDojo;
- time for a human to understand and approve a candidate;
- percentage of versions in each reproducibility class;
- rate of comments resolved with correct version/time mapping;
- bytes of source and prompt data uploaded per render-only share.

Open questions that require controlled product research, not static inference:

- Do users prefer a render-only link often enough to justify changing the current source-sharing default?
- Which approval granularity avoids fatigue for an individual creator without weakening public-release control?
- Can a compact media diff and source disclosure report be understood on a phone?
- Which reproducibility tolerance is useful for codecs and hardware encoders in the target user base?
- Should a trusted owner’s remote comments be treated as executable intent, or always as data requiring a local user request?

## Sources used in this note

Local primary evidence:

- `cmd/v2/agents_section.md:1-35` — instructions injected into agent projects.
- `cmd/v2/init.go:46-104,156-179` — project setup, ignore patterns and instruction-file writes.
- `cmd/v2/save.go:19-35,66-175,204-323` — save metadata, prompts, push hint, render and source checks.
- `cmd/v2/secrets.go:9-16` — narrow regex scan for prompts/title/changes.
- `cmd/v2/comments.go:15-26,102-224` and `cmd/v2/sitecomments.go:14-90` — local/site comment model and trust warning.
- `cmd/v2/push.go:22-104` and `cmd/v2/pushbuild.go:24-43,75-136,197-225` — remote upload and readable source files.
- `cmd/v2/publish.go:10-41` — visibility mutation.
- `cmd/v2/clone.go:202-224` and `cmd/v2/clonegit.go:45-180` — stranger-project warning, command settings and clone validation.
- `cmd/v2/diff.go:101-136,229-255` — loopback and media-serving controls.
- `docs/decisions.md:146-154,175-182,188-205,276-283,306-329` — restore, diff/comments, reproducibility lesson, source upload and comment decisions.
- Existing overview notes: `research/agentnative-v2-overview/notes/architecture-storage.md`, `web-layer.md`, `quality-security.md`.

External primary/official evidence:

- [NIST AI RMF Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf), Appendix A.1.2: additional human review, tracking and documentation for GAI use, including code and video workflows.
- [OWASP LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/), mitigation example: reduce functionality/permissions/autonomy and require human review for consequential external actions.
- [Greshake et al., Indirect Prompt Injection](https://arxiv.org/abs/2302.12173), abstract: retrieved data can control functionality and API calls.
- [AgentDojo, NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/97091a5177d8dc64b1da8bf3e1f6fb54-Abstract-Datasets_and_Benchmarks_Track.html), abstract: dynamic evaluation of tool-using agents over untrusted data.
- [SWE-agent, NeurIPS 2024](https://arxiv.org/abs/2405.15793), abstract: agent–computer interface design affects software-engineering agent performance.
- [AgentClick, CAIS 2026 demo paper](https://openreview.net/pdf?id=451wo4AiJ2), pp. 3–4: structured artifact review, pre-execution intervention and remote oversight; preliminary evidence only.
- [Anthropic sandboxing article](https://claude.com/resources/articles/beyond-permission-prompts-making-claude-code-more-secure-and-autonomous), lines 21–24, 68–76: permissions and sandboxing as defense in depth against prompt injection.
- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/), sections 4.1 and 5: entities, activities, agents and provenance relations.
- [C2PA Content Credentials specification](https://spec.c2pa.org/specifications/specifications/2.5/specs/ContentCredentials.html) and [explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/Explainer.html): signed content provenance, preserved history, and the limitation that provenance is not proof of truth.
- [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches): required reviews/status checks and review-gated changes.
- [GitHub review of Copilot output](https://docs.github.com/en/enterprise-cloud@latest/copilot/how-tos/copilot-on-github/use-copilot-agents/review-copilot-output), lines 40–57: inspect agent changes and privileged workflow modifications before execution.
- [Reproducible Builds definition](https://reproducible-builds.org/docs/definition/): same source, environment and instructions should yield bit-identical artifacts.
- [FFmpeg documentation](https://ffmpeg.org/ffmpeg.html), `-bitexact`: available deterministic mode, not a blanket guarantee for all pipelines.
- [SLSA Provenance v1.2](https://slsa.dev/spec/v1.2/provenance) and [Build Provenance](https://slsa.dev/spec/v1.2/build-provenance): source/build provenance and artifact-to-source linkage.

