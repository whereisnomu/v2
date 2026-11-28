# Web layer: evidence-first overview

Дата исследования: 2026-11-28  
Репозиторий: `C:\Users\admin\Desktop\projects\agentnative-v2-full`  
Проверенный commit: `66a323be7a4f3afea20e4d14f3dd99b68d5aea07`  
Область: `web/src`, `web/package.json`, Vite/build/embedding, `v2 diff` server, media endpoints, comment/timeline/player/compare workflows, связанные e2e-тесты.  
Ограничения работы: проектные скрипты не запускались; код приложения не изменялся; `sources.jsonl`, `claims.jsonl` и `synthesis.md` не изменялись.

## Короткий вывод

Web-слой — небольшое React-приложение без client-side router-библиотеки. Vite собирает его в `cmd/v2/dist`, а Go-пакет встраивает этот каталог через `//go:embed`; `v2 diff` затем раздаёт и HTML/JS/CSS, и локальные API/media endpoints из одного loopback-сервера (`cmd/v2/diff.go:32-35,61-110`).

Браузер получает два JSON-снимка (`/api/versions`, `/api/comments`), затем сам строит feed, comment mode и compare из hash-маршрута (`web/src/main.tsx:10-54`, `web/src/lib.ts:73-110`). Видео, poster, waveform peaks и PNG-рисунки не входят в JSON: они запрашиваются отдельными URL (`web/src/Feed.tsx:49-53`, `web/src/CommentMode.tsx:87-109,189`, `web/src/Timeline.tsx:72-93`; server routes `cmd/v2/diff.go:81-99`).

Главная модель данных — структурированные `changes` из `.v2/commit.json` плюс наличие render-asset в `.v2/assets.json`. Каждая версия читается из Git tag и commit tree, render берётся из content-addressed object store; поэтому браузер не получает исходные файлы проекта (`cmd/v2/versions.go:23-41,56-105`, `cmd/v2/diff.go:140-176`).

## 1. Как строится UI и выбирается экран

### Entry point и routing

- `web/index.html:1-16` задаёт пустой `<div id="root">`, подключает `/src/main.tsx` как module и внешний Google Fonts stylesheet. UI собирается в `createRoot(...).render(<App />)` (`web/src/main.tsx:57-58`).
- Весь маршрут — `location.hash`: без hash показывается feed, `#v3` — comment mode для версии, `#v3/vs/v1` — compare. Это явно описано в комментарии и разобрано в `web/src/main.tsx:10,15-19,48-54`.
- `hashchange` только обновляет React state; отдельная загрузка данных не происходит (`web/src/main.tsx:17-27`). `Top` и Escape меняют hash через обычные `<a>`/`location.hash` (`web/src/Chrome.tsx:4-18,25-41`, `web/src/hooks.ts:90-100`).

### Начальная загрузка и состояния

- При mount выполняются параллельно `GET /api/versions` и `GET /api/comments`; ответ сохраняется как `project + History` и полный массив комментариев (`web/src/main.tsx:12-27`).
- До ответа UI возвращает `null`; ошибка начальной загрузки показывает только сообщение `Couldn't load the versions`; пустая история показывает подсказку выполнить `v2 save` (`web/src/main.tsx:29-45`).
- После первой загрузки версии не polling-ятся и не перезапрашиваются при смене hash. Комментарии обновляются только через `refresh`, который вызывается после add/done/reopen/delete (`web/src/main.tsx:51-54`, `web/src/CommentMode.tsx:61-79`). Это означает, что изменения из другого процесса/вкладки не появляются автоматически.

### Feed

- `Feed` показывает версии в обратном порядке, считает открытые комментарии по `version`, а `Entry` для render-версии создаёт native `<video>` с `/video/{v}` и `/poster/{v}` (`web/src/Feed.tsx:6-29,33-55`). Для версии без video выводится `No render saved` и текстовые change lines (`web/src/Feed.tsx:41-45,54,87-97`).
- Кнопка `Comment mode` ведёт на `#vN`; compare menu появляется только если есть более ранние версии с `video`, и создаёт `#new/vs/old` (`web/src/Feed.tsx:66-83`). Открытый comment count вычисляется в feed, но сами комментарии не запрашиваются отдельно для каждой версии (`web/src/Feed.tsx:19-27`).
- Feed стилизован как вертикальная лента с одним entry минимум на viewport, sticky top bar и scroll snap (`web/src/styles.css:302-359,482-499`). На ширине до 860px card складывается в одну колонку, до 640px часть подписей скрывается (`web/src/styles.css:1189-1220`).

## 2. Контракт данных между server и браузером

### Версии и changes

- Go-ответ версии (`versionView`) содержит `version`, `message`, `prompts`, `model`, `saved_at`, `changes`, `duration`, `aspect`, `video`; внутренние `sum/ext` наружу не сериализуются (`cmd/v2/diff.go:37-48`). `GET /api/versions` оборачивает результат в `{project, versions}` (`cmd/v2/diff.go:84-92`).
- Источник истории — Git tags формы `vN`, отсортированные численно (`cmd/v2/versions.go:16-41`). Для каждой версии `commitAt` читает `.v2/commit.json` через `git show`; legacy `cuts` дополнительно сворачиваются в общий `changes` список (`cmd/v2/versions.go:56-80`).
- `loadView` переносит commit metadata в API view. Если render отсутствует, не найден в assets или его object отсутствует, версия остаётся без video; при наличии object server пробивает duration/aspect через media store и сохраняет hash/extension только в server-side view (`cmd/v2/diff.go:156-176`).
- `change` — span с `from/to`, текстом и необязательными `kind`, `src`, `type`; cut имеет `kind: "cut"`, `removed` и одинаковые from/to. `from/to == nil` означает whole-video change (`cmd/v2/changes.go:11-24,34-40`; parser `cmd/v2/changes.go:43-85`).
- Frontend нормализует raw JSON в `Version`: cut уходит в `cuts`, timed changes — в `changes`, no-time — в `whole`; `aspect` по умолчанию становится `16/9`, `prompts` — `[]`, saved_at локализуется в строку браузером (`web/src/lib.ts:50-68,70-108`).

### Media и его производные

- Server registers `GET /video/{v}`, `/poster/{v}`, `/peaks/{v}` и `GET /comments/{file}` alongside the JSON/comment routes (`cmd/v2/diff.go:81-99`).
- `findVideo` принимает только имя, соответствующее `^v[0-9]+$`, повторно проверяет наличие версии и render; это не даёт path-like input попасть в `git` или media lookup (`cmd/v2/diff.go:179-200`).
- `/video/{v}` открывает object store по sha256, отвечает через `http.ServeContent` (поэтому поддерживаются range requests для seek), ограничивает MIME типом `video/*`/`audio/*`, ставит `nosniff`, `Content-Security-Policy: sandbox` и immutable cache (`cmd/v2/diff.go:229-255`).
- `/poster/{v}` генерирует JPEG из середины render, ширина 160px; `/peaks/{v}` отдаёт binary little-endian float32 peaks и также кешируется на время server process (`cmd/v2/diff.go:202-226`, memo `cmd/v2/diff.go:257-283`).
- Media helper использует `ffprobe` для duration/aspect/FPS и `ffmpeg` для poster/peaks. Peaks — 100 значений в секунду, максимум каждого 10ms окна; комментарий оценивает размер примерно 24KB/минуту (`internal/media/media.go:28-77,80-103`). При ошибках ffmpeg/ffprobe helper возвращает нулевую/пустую информацию, так что UI может деградировать без явной диагностики (`internal/media/media.go:1-3,34-41,80-87,90-103`).

### Browser request map

| UI need | Browser request | Payload / source | Evidence |
|---|---|---|---|
| Initial history | `GET /api/versions` | `{project, versions[]}`; server reads Git tags + `.v2/commit.json` + `.v2/assets.json` | `web/src/main.tsx:20-23`; `cmd/v2/diff.go:84-92`; `cmd/v2/versions.go:23-105` |
| Initial/local comments | `GET /api/comments` | Full local comment array | `web/src/lib.ts:110`; `cmd/v2/diffcomments.go:31-38` |
| Feed playback | `GET /video/{v}`, optional `GET /poster/{v}` | Stored render bytes; poster generated from render | `web/src/Feed.tsx:49-53`; `cmd/v2/diff.go:202-255` |
| Timeline waveform | `GET /peaks/{v}` only when a sound lane exists | Binary float32 peaks, decoded with `arrayBuffer()` | `web/src/Timeline.tsx:72-93`; `internal/media/media.go:90-103` |
| Comment drawing | `GET /comments/{file}` | PNG saved under `.v2/comments` | `web/src/CommentMode.tsx:87-89,189`; `cmd/v2/diffcomments.go:106-108` |
| Add comment | `POST /api/comments` multipart form | version, time, text, optional PNG | `web/src/CommentMode.tsx:50-70`; `cmd/v2/diffcomments.go:40-69` |
| Edit comment | `POST /api/comments/{id}/{action}` | action `done`, `reopen`, `delete` | `web/src/CommentMode.tsx:72-79`; `cmd/v2/diffcomments.go:72-104` |

## 3. Timeline and player workflow

### Shared player controls

- `usePlayer` reads `HTMLVideoElement.currentTime` on `requestAnimationFrame` while playing, tracks paused state, clamps seek to `[0, video.duration || supplied dur]`, and calls native `play/pause` (`web/src/hooks.ts:8-44,68-87`). On `document.visibilitychange` it pauses hidden video (`web/src/hooks.ts:31-42`).
- Keyboard controls are global while focus is not in input/textarea/select: Space toggles, arrows seek 5s, Shift+arrows seek 1s; modifier keys bypass the handler (`web/src/hooks.ts:47-65`).
- `Scrub` is a custom pointer-driven slider, not `<input type=range>`: pointer position maps to time, it draws fill/playhead and marks for comments/changes/cuts, and exposes ARIA slider attributes (`web/src/Player.tsx:13-60`).

### Version timeline

- `Timeline` groups timed changes by `kind`: text, captions, graphics, video, voice, music, SFX, other (`web/src/Timeline.tsx:4-19`). Overlapping spans of one kind are packed into additional rows by `pack` (`web/src/Timeline.tsx:59-70`).
- Whole-video changes are a separate `All` row; timed changes render as positioned buttons with labels and optional `src`; text lanes use quoted phrase extraction, sound lanes show basename and optional waveform, other lanes show the text before the first comma/colon (`web/src/Timeline.tsx:20-22,116-142,251-302`).
- Waveform is fetched only when at least one change belongs to voice/music/SFX. The request is memoized per version, successful bytes are reused, failed loads are removed so a later view can retry (`web/src/Timeline.tsx:72-93`).
- During playback, the playhead is written into CSS variable `--p` each animation frame; React state changes only when the set of currently active changes changes. Seeking updates the video and the CSS variable immediately, without waiting for a `seeked` event (`web/src/Timeline.tsx:146-219`).
- Clicking a timed block selects it and seeks/plays at its start; hover/focus selects detail; the detail area follows active changes during playback or the pointed block while paused (`web/src/Timeline.tsx:216-320`). The visual implementation is CSS-based with a ruler, per-kind lanes, a playhead, and responsive shrinking of narrow blocks (`web/src/styles.css:508-709,745-783`).

### Timeline limitations

- The timeline is only as expressive as the `--change` records. It does not inspect source files, edit decision lists, captions, or the video itself in the browser; it renders the structured text supplied at save time (`cmd/v2/changes.go:11-14,43-85`).
- A timed change with `from == to` is represented as a zero-duration marker but still becomes a button; the code makes its minimum visual width 20px (`web/src/Timeline.tsx:283-297`).
- A failed peaks request removes waveform data but does not surface an error in the UI (`web/src/Timeline.tsx:87-92`).

## 4. Compare workflow and time mapping

- `main.tsx` enters compare only when the hash names a known `V` and a known earlier `B` with `B.video` (`h.num(base) < h.num(ver)`); `Compare` then renders `base` left and `ver` right (`web/src/main.tsx:48-54`, `web/src/Compare.tsx:7-15,79-107`). The feed itself only offers comparisons from a video version to earlier video versions (`web/src/Feed.tsx:36-40,71-83`).
- `History.changesSince(ver, base)` walks versions after `base` through `ver`, maps each timed span onto the final version timeline with `spanIn`, includes cuts and whole-video changes, and marks changes that were later cut as `gone` (`web/src/lib.ts:151-189`).
- `spanIn` samples every 0.05s and projects points through `forward`; this is an approximation, not an edit-graph or frame-accurate mapping (`web/src/lib.ts:144-158`).
- `back`/`forward` know only cut offsets. `stepForward` returns `null` when a time falls inside removed material; otherwise it subtracts/​adds cut durations (`web/src/lib.ts:127-149`). Compare uses `back(ver, base, currentTime)` to seek the old video and re-seeks it when drift exceeds 0.3s (`web/src/Compare.tsx:19-53`).
- Native playback events on the newer video start/pause the old one; a seek on the newer video force-syncs the old one. The old player is muted and has no independent controls (`web/src/Compare.tsx:29-53,79-106`).
- The compare scrub marks non-whole, non-gone changes; clicking a change seeks near its start, while a cut seeks 1.5s before its current location. A cut badge explains the removed duration and version (`web/src/Compare.tsx:109-165`).

### Compare limitations

- The synchronizer models cuts, not retimes or arbitrary content edits. `type: "retimed"` is carried/displayed as metadata but is not used by `History.stepBack/stepForward`; two versions with a retimed segment can therefore be visually misaligned even though the compare UI still presents them as synchronized (`cmd/v2/changes.go:19-22`, `web/src/lib.ts:127-149`, `web/src/Compare.tsx:119-145`).
- The 0.05s sampling in `spanIn` and the 0.3s drift threshold trade exactness for a simple implementation (`web/src/lib.ts:152-158`, `web/src/Compare.tsx:19-26`).
- The route guard checks that the base has video, but a hand-written hash could name a newer `V` without a render; that edge is not rejected before `Compare` creates `/video/{ver}` (`web/src/main.tsx:48-54`). The normal feed cannot create this route because it only links video entries (`web/src/Feed.tsx:66-76`).

## 5. Comment workflow and persistence

### Browser interaction

- Comment mode filters the initial full comment array to `V.id`, sorts by timestamp, separates open/done, and creates scrub marks from changes, cuts and open comments (`web/src/CommentMode.tsx:21-42`).
- Submit pauses conceptually at the current native video time, rounds it to 0.1s, sends version/time/text as `FormData`, and optionally converts canvas strokes plus the current video frame into a full-resolution PNG before `POST /api/comments` (`web/src/CommentMode.tsx:44-70`, `web/src/Ink.tsx:3-9,73-86`).
- The drawing canvas stores points as fractions of its displayed frame, redraws on resize, and is pointer-enabled only while drawing mode is on (`web/src/Ink.tsx:11-53`). The uploaded image is composited at `video.videoWidth/video.videoHeight`, so the agent receives the displayed frame with annotations at video resolution (`web/src/Ink.tsx:73-86`).
- Selecting a comment pauses and seeks to its time. Its drawing overlays the video only while paused and within 0.15s of the comment time; thumbnails are always loaded from `/comments/{drawing}` (`web/src/CommentMode.tsx:80-89,176-206`).
- `done` sets the local status to `you`, `reopen` clears it, and `delete` removes the comment. After each action the page reloads the complete comment array (`web/src/CommentMode.tsx:72-79,190-205`).

### Server-side comment data

- The persisted record has `id`, `version`, `at`, `text`, optional `drawing`, `created_at`, optional `done_in` (`cmd/v2/comments.go:15-26`). Records live in `.v2/comments/comments.json`; drawings are `<id>.png` in the same directory (`cmd/v2/comments.go:40-46,83-100`).
- The comment directory writes its own `*` `.gitignore`, so comments and drawings are temporary local working data and do not count as project changes (`cmd/v2/comments.go:64-72`). The code comment states that a save which fixes a comment marks it, and the following save deletes already-done records/drawings (`cmd/v2/comments.go:127-147`).
- `readComments` strips drawing names containing a path component or starting with `.`, and the drawing handler applies `filepath.Base` again (`cmd/v2/comments.go:44-54`, `cmd/v2/diffcomments.go:106-108`). This prevents an invalid stored drawing name from being exposed as a project path.
- POST body size is capped at 32 MiB; server validates that time parses, text is nonempty and version has `vN` shape, but does not validate that the time is within the selected video duration (`cmd/v2/diffcomments.go:40-65`). The browser normally supplies a clamped native-video time (`web/src/hooks.ts:71-78`).
- A mutex serializes comment edits in one diff-server process, but the file comment explicitly notes that a concurrent save can still lose a page edit (`cmd/v2/diffcomments.go:3-5,62-64,74-76`).

### Local/site boundary

- The page's comment UI talks only to local `.v2/comments`. Site comments from `v2.video` are a separate CLI workflow: `sitecomments.go` reads the configured video ID and authenticated login, filters locally remembered resolved IDs, and queues remote resolves until `v2 push` (`cmd/v2/sitecomments.go:1-12,25-49,66-93`). No site-comment endpoint is registered in `runDiff` (`cmd/v2/diff.go:93-99`).

## 6. Server, embedding and local security boundary

- `v2 diff` first requires `ffmpeg`/`ffprobe`, resolves the project, binds `127.0.0.1:<port>`, optionally opens the browser, and serves through `localOnly` (`cmd/v2/main.go:172-188`; `cmd/v2/diff.go:61-118`). With no explicit port it asks the OS for a free port (`cmd/v2/diff.go:101-106`).
- The static page is embedded at compile time with `//go:embed all:dist`; Vite output is configured to land at `../cmd/v2/dist` (`cmd/v2/diff.go:32-35`, `web/vite.config.ts:4-10`). In this checkout `cmd/v2/dist` is absent, so the generated browser bundle was not inspected and no build was run.
- `localOnly` accepts only `127.0.0.1`/`localhost` Host values. For non-GET/HEAD methods it rejects cross-site Origin or `Sec-Fetch-Site` values; its comments explain the DNS-rebinding and cross-site-write threat model (`cmd/v2/diff.go:120-137`). The e2e suite covers evil Origin, same-site-without-Origin headers, rebound Host, `Origin: null`, the dev-server origin, and localhost (`e2e/comments_test.go:91-133`).
- Media requests are not arbitrary file reads: version IDs are regex-checked, the asset hash is checked by `savedAssetsAt` against a 64-hex or `unhashed:...` form, and the object is read from the object store (`cmd/v2/versions.go:88-105`, `cmd/v2/diff.go:179-199,229-254`). The forged-hash test verifies that a path such as `../../../secret.txt` is not served (`e2e/diff_test.go:85-101`).
- The video response is sandboxed with CSP and `nosniff`, but the local server has no user authentication/token in the page API. The practical trust boundary is therefore the user's local machine/browser and the loopback-only binding, not an authenticated multi-user service (`cmd/v2/diff.go:101-110,120-137,245-254`).

## 7. Dependencies, build constraints and operational limitations

- `web/package.json:1-24` has runtime dependencies only on `react` and `react-dom`; build/dev dependencies are React Vite plugin, TypeScript, Vite, `oxlint`, and `oxfmt`. `npm run build` is `typecheck` followed by `vite build`; `npm run dev` is Vite; lint/format are separate scripts.
- `web/package-lock.json:1-20` is lockfile v3 and pins the same root dependency ranges. `web/vite.config.ts:5-10` hardcodes the dev proxy target `http://127.0.0.1:7777` and proxies `/api`, `/video`, `/poster`, `/peaks`, `/comments`; dev mode therefore requires a separately running `v2 diff --port 7777 --no-open` (`CONTRIBUTING.md:5-12`).
- TypeScript is strict and targets ES2022 while including ES2023/DOM libs, with `noUnused*`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitReturns` and related checks (`web/tsconfig.json:1-19`). The source also uses modern APIs such as `toSorted`, `toReversed`, `at`, `ResizeObserver`, pointer capture and native media APIs (`web/src/lib.ts:126-187`, `web/src/Ink.tsx:25-31`, `web/src/Player.tsx:27-47`). Actual minimum browser versions are not documented in the inspected files.
- `README.md:31-40` says source builds require Node 24, the web build must precede `go build`, and `go install` does not work because the page must be built first. Root `AGENTS.md:3` repeats the build-before-Go constraint.
- `web/index.html:7-10` fetches Geist fonts from Google at runtime. CSS has `Geist, system-ui, sans-serif` and monospace fallbacks (`web/src/styles.css:28-29`), so the UI can fall back if the font request is unavailable, but the external request is still part of the page.
- The page fetches all versions and all comments into memory and maps every version to an entry; there is no pagination, virtualization, or incremental API (`web/src/main.tsx:20-23`, `web/src/lib.ts:80-110`, `web/src/Feed.tsx:19-27`). This is simple for a local history but is a plausible scale limitation for very large histories/comments.
- Feed video uses `preload="none"`, while comment/compare video uses `preload="auto"` (`web/src/Feed.tsx:50-53`, `web/src/CommentMode.tsx:100-105`, `web/src/Compare.tsx:84-104`). Browser playback still depends on a codec/container supported by the browser; the server only serves the stored render and does not transcode in the diff path (`cmd/v2/diff.go:229-255`).
- `media.Probe`, `Poster` and `Peaks` fail soft rather than returning structured diagnostics (`internal/media/media.go:34-41,80-103`). A missing/unsupported media tool or unreadable render can therefore appear as missing metadata/poster/waveform, while `v2 diff`'s upfront dependency check only verifies executable presence (`cmd/v2/main.go:179-183`, `internal/media/media.go:18-25`).

## 8. What the tests prove, and what they do not

Direct evidence in `e2e/diff_test.go`:

- structured `changes` are persisted and malformed ranges are refused (`:19-34`);
- embedded page and script are served from the binary, `/api/versions` exposes video/change metadata, stored renders support HTTP range requests, and missing/invalid versions return 404 (`:36-83`);
- forged object hashes do not escape the object store (`:85-101`);
- poster is JPEG and one-second audio produces approximately 100 float32 peaks (`:179-201`).

Direct evidence in `e2e/comments_test.go`:

- comments and drawings reach the agent's local `.v2/comments` view, `--resolves` marks them, later saves clear completed comments/drawings, and a no-file-change save can close comments in the latest version (`:11-89`);
- localOnly rejects cross-site/rebound requests and allows expected local/dev-proxy cases (`:91-133`);
- path-climbing drawing names are not exposed/deleted outside `.v2/comments`, and page edit actions work (`:136-212`).

These are HTTP/e2e tests driven by the Go binary, not browser automation. In the inspected tests there is no DOM assertion for hash routing, compare synchronization, timeline lane rendering, keyboard controls, pointer scrubbing, canvas annotation, overlay timing, responsive layout or actual built React behavior beyond the bundle being nontrivial (`e2e/diff_test.go:47-57`, `e2e/comments_test.go:168-212`). The repository's contribution guide also states that tests are e2e and there are no unit tests (`CONTRIBUTING.md:24-30`).

## 9. Unknowns and assumptions left open

1. The generated `cmd/v2/dist` is absent at this checkout and build scripts were intentionally not run. Therefore the exact emitted asset names, bundle size, source-map policy and browser runtime behavior remain unverified.
2. No browser session was used. Codec compatibility, autoplay/user-gesture behavior, `canvas.toBlob` behavior, font fallback, mobile touch ergonomics and accessibility behavior beyond static ARIA attributes are unknown.
3. No performance measurement was made. In particular, the impact of loading all versions/comments, native video seek across large renders, 0.05s span sampling and per-frame CSS updates is unknown.
4. The code assumes a version is immutable for the lifetime of one diff server and memoizes view/probe/poster/peaks results (`cmd/v2/diff.go:50-59,257-283`). The behavior after external mutation of Git tags, `.v2/assets.json` or object storage while the server is running is not tested.
5. The server validates comment time syntax but not duration bounds (`cmd/v2/diffcomments.go:47-50`). Whether downstream agent workflows tolerate out-of-range manually crafted comments is not established.
6. Compare's temporal model is known to account for cuts, but the intended semantics for retimed or otherwise re-edited content are not documented beyond the structured `type` field (`cmd/v2/changes.go:19-22`; `web/src/lib.ts:127-149`).
7. The page API has no authentication. The repository documents the server as machine-local, but the security properties of browser extensions, local malware, shared desktop sessions and users who intentionally expose/bind the server are outside this source review.

## Evidence boundary

All positive implementation statements above are tied to the checked-out source or e2e tests at the stated commit. Interpretive statements are marked as limitations, plausible scale constraints or unknowns. No claim is made here about deployed `v2.video` behavior, production uptime, adoption, or performance.
