# Domain/interchange: чего не хватает `v2` для профессиональной модели видеомонтажа

Дата исследования: 2026-11-28  
Репозиторий: `C:\Users\admin\Desktop\projects\agentnative-v2-full`  
Проверенный commit: `66a323be7a4f3afea20e4d14f3dd99b68d5aea07`  
Режим: статическое исследование, без сборки, запуска кода, браузерного сценария и изменения исходников.

Общие файлы Vanguard workspace (`charter.md`, `protocol.md`, `state.json`, `sources.jsonl`, `claims.jsonl`, `synthesis.md`) в этой работе не изменялись. Создана только эта заметка.

## Короткий вывод

`v2` уже имеет удачную модель **версии результата и provenance**: Git хранит recipe, отдельное content-addressed-хранилище — бинарные файлы, `commit.json` — prompt/model/change summary, а `v2 diff` даёт человеку просмотр, сравнение и timed comments. Но его «timeline» — это не timeline монтажа. Это слой объяснения того, что агент утверждает о готовом render.

Главный gap: в `v2` нет первой сущности профессионального монтажа — **машинно исполнимого монтажного решения**, связывающего media asset, source range, record/timeline range, track, порядок, overlap, transition, audio/caption/effect/metadata и стабильную идентичность элемента. Есть только `change {from, to, kind, src, type, removed, text}` и отдельный render.

Отсюда следуют практические последствия:

- `v2` может показать «в этом месте добавлен voice-over» или «здесь вырезано 3.4 s», но не может без рецепта агента восстановить, какой source clip и какой source time range породили участок.
- lanes в UI похожи на tracks только визуально: они группируют change annotations по `kind`, а не содержат композицию, которую можно выполнить или экспортировать.
- `captions`, `voice`, `music`, `graphics` — категории текста для review, а не отдельные доменные сущности с cue/role/channel/style/effect semantics.
- direct `EDL`/`AAF`/`FCPXML` не стоит делать внутренним форматом. Практичнее отделить `v2`-provenance и CAS от editorial timeline, использовать OTIO как семантический interchange-слой, а экспорт в EDL/AAF/FCPXML строить как адаптеры с явным loss report.

Рекомендуемая граница продукта: **`v2` остаётся version/review layer, но получает опциональный canonical timeline sidecar**. Для новых версий sidecar описывает монтаж; `commit.json` продолжает описывать provenance и human-readable change summary; render остаётся проверяемым derived artifact. Внутренний sidecar может быть OTIO JSON либо совместимым с OTIO доменным JSON с тонким mapping-слоем, но экспорт обязан предупреждать о потере семантики.

## 1. Что фактически есть в текущем `v2`

### 1.1. Asset и версия

В [cmd/v2/project.go:25-29] описан asset только полями:

```text
sha256, size, source
```

Это хорошо для целостности и дедупликации байтов, но не является media reference в смысле монтажного домена. В asset-модели отсутствуют, например, duration, available range, source start timecode, frame rate, audio channel layout, color information, reel/scene/take, proxy relation и альтернативные locators.

`commitInfo` в [cmd/v2/project.go:36-45] хранит `version`, `message`, `prompts`, `model`, `changes`, `assemble`, `render`, `saved_at`. Поле `changes` — единственная доменная связь с тем, что произошло внутри видео. Отдельного `timeline`, `tracks`, `clips`, `markers`, `effects`, `captions` или `audio layout` нет.

`v2 save` сканирует проект, помещает бинарные файлы в store, записывает `assets.json`, затем сохраняет `commit.json` и Git tag ([cmd/v2/save.go:66-167]). Поэтому текущая единица атомарности — **snapshot проекта + render**, а не snapshot монтажной композиции.

### 1.2. Change annotation

В [cmd/v2/changes.go:11-23] `change` моделирует:

- `from`/`to` в секундах timeline новой версии;
- `kind` (`text`, `captions`, `graphics`, `video`, `voice`, `music`, `sfx`);
- `src` как строку с путём файла;
- `type` только `added` или `retimed`;
- `removed` только для cut;
- свободный `text`.

Парсер в [cmd/v2/changes.go:43-85] поддерживает span, point, cut и whole-video line. Это удобный CLI для агента, но не монтажная модель:

- `0:04-0:09 video assets/generated/broll.mp4: new b-roll` не говорит, какой участок `broll.mp4` использован, с какой скоростью, на каком track, с каким blend mode и под каким clip id;
- `cut 0:03.4 3.4s ...` записывает факт удаления, но не даёт source/record edit decision для соседних клипов;
- `retimed` — label, не time-warp function;
- timebase и frame-accurate semantics отсутствуют: используются `float64` seconds, а не rational frame/timecode representation;
- нет стабильной идентичности элемента, поэтому rename/move/trim можно спутать с удалением и добавлением.

В `docs/decisions.md:175-180` прямо зафиксировано, что выбранная timeline была сделана как timeline изменений, а не как общий timeline format; агенты читают raw diffs ffmpeg/Remotion code, а человекочитаемый смысл приходит из `--change`.

### 1.3. Что показывает web timeline

`web/src/Timeline.tsx:4-18` задаёт lanes по kind: Text, Captions, Graphics, Video, Voice, Music, SFX и Changes. `pack()` в [web/src/Timeline.tsx:59-70] укладывает перекрывающиеся annotations в визуальные строки. Это корректная review-визуализация, но не `Track` из NLE: у lane нет собственного ordered sequence of items, media reference, enabled state, source range или compositing semantics.

Waveform строится из финального render: сервер декодирует аудио в [internal/media/media.go:90-103], а браузер получает peaks через `/peaks/{v}` ([cmd/v2/diff.go:72-79,217-226]). Поэтому waveform показывает результат mix, но не отдельные dialogue/music/sfx tracks, channel layout, gain, pan, ducking или audio roles.

Типы UI ([web/src/lib.ts:3-27]) содержат `Span`, `Whole`, `Cut` и `Comment`; `RawChange` повторяет annotation-схему ([web/src/lib.ts:50-67]). `History.spanIn()` маппит span между версиями выборкой каждые 0.05 s ([web/src/lib.ts:151-158]). Это полезно для approximate visual comparison, но не является структурным diff-алгоритмом для clip graph или frame-accurate conform.

Timed comment — отдельная сущность: [cmd/v2/comments.go:15-25] хранит version, один float timestamp, text и необязательный PNG drawing; `CommentMode` ставит marks для changes, cuts и comments ([web/src/CommentMode.tsx:38-42]) и создаёт комментарий в текущем `currentTime` ([web/src/CommentMode.tsx:50-61]). Комментарии намеренно временные и удаляются после следующего save ([cmd/v2/comments.go:127-147]; `docs/decisions.md:275-278`). Это хороший feedback loop, но не durable marker/chapter/annotation layer, который можно экспортировать вместе с timeline.

### 1.4. Media metadata в текущей реализации

`ffprobe`-обёртка в [internal/media/media.go:28-77] извлекает только duration, width, height, aspect и average frame rate для конкретного видео. Poster и loudness — derived preview data ([internal/media/media.go:80-103]). В push payload `pushVersion` есть `Duration`, `Width`, `Height`, `FPS`, но нет source media metadata и нет timeline graph ([cmd/v2/pushbuild.go:24-43]).

`v2` сохраняет bytes надежно, но не сохраняет полноценную **описательную модель media**. Это различие важно: CAS отвечает на вопрос «какие байты были», а interchange отвечает на вопрос «какая часть каких байтов в каком времени и с какой ролью была смонтирована».

## 2. Что считается монтажной моделью в профессиональном домене

### 2.1. OTIO: современный editorial interchange, а не media container

[OpenTimelineIO Overview](https://opentimelineio.readthedocs.io/en/latest/) описывает OTIO как API и interchange format для editorial cut information, с plugin system для преобразования существующих форматов и media-linking. В overview явно перечислены clips, timing, tracks, transitions, markers и metadata; видео и аудио не встраиваются, а внешне референцируются.

Это важное разделение для `v2`: OTIO не конкурирует с `.v2/objects`. Его естественная роль — описать монтажную композицию, пока `v2` продолжает хранить actual media bytes и проверять их SHA-256.

Официальная [OTIO Serialized Data Documentation](https://opentimelineio.readthedocs.io/en/latest/tutorials/otio-serialized-schema.html) показывает следующие примитивы:

- `Timeline`, `Stack`, `Track` и вложенные `Composition`;
- `Clip` как segment editable media, содержащий `MediaReference` и trim;
- `Gap` как явное отсутствие контента во времени;
- `Transition` между соседними composable items;
- `Marker` с `marked_range`, name, color, comment и metadata;
- `Effect`, `FreezeFrame`, `LinearTimeWarp` и `GeneratorReference`;
- `ExternalReference`, `MissingReference`, `ImageSequenceReference`;
- `RationalTime`, `TimeRange`, `TimeTransform`.

Официальная [Timeline Structure](https://opentimelineio.readthedocs.io/en/latest/tutorials/otio-timeline-structure.html), разделы *Rendering*, *Transitions* и *Multiple Tracks*, уточняет семантику:

- top-level timeline содержит Stack, а Stack содержит Tracks;
- в Track идут Clip/Gap/Transition; Stack задаёт painter order для video layers;
- Transition имеет `in_offset` и `out_offset`, то есть overlap описан явно;
- Gap используется для сдвига или заполнения времени;
- audio tracks суммируются, а image tracks композятся по слоям;
- OTIO не определяет точный эффект каждого arbitrary Effect: render semantics остаются application-specific.

Официальная [Time Ranges](https://opentimelineio.readthedocs.io/en/latest/tutorials/time-ranges.html), разделы *Clips* и *Ranges of the Clip in its parent Track or Stack*, особенно важна для gap analysis:

- `available_range` описывает доступный материал и его начальный timecode;
- `source_range` обрезает используемый отрезок source media;
- `trimmed_range` говорит, сколько clip занимает в parent;
- `visible_range` учитывает соседние transitions;
- `range_in_parent` выражает положение clip в timeline coordinate system.

Именно этих двух координат не хватает `v2`: **source time** и **record/timeline time**. Сейчас `from`/`to` — только координаты annotation в готовом render.

### 2.2. EDL / CMX 3600: минимальный cut-list interchange

[SMPTE 258M-2004](https://pub.smpte.org/latest/st258/st0258-2004_stable2011.pdf), раздел 1 *Scope* (p. 1), определяет EDL как data format для обмена списком audio/video content decisions, достаточным для воспроизведения продукта на совместимой editing system. Разделы 3–4 вводят edit decision, source, effect, mix и timecode, а документ отдельно отмечает, что medium/storage format этим стандартом не задаётся.

Это хороший baseline для узкого режима `v2`, но плохой canonical model для продукта:

- EDL выражает decisions и timecode, а не полноценный project graph;
- классический EDL ограничен и плохо переносит nested compositions, много video tracks, arbitrary effects, captions и rich metadata;
- в EDL важно различать source in/out и record in/out, чего нынешний `change` не содержит.

Официальный [OpenTimelineIO CMX3600 adapter](https://github.com/OpenTimelineIO/otio-cmx3600-adapter/blob/main/README.md), раздел *Adapter Feature Matrix*, показывает границу практически:

- поддерживаются single track of clips, audio tracks/clips, gaps, markers, transitions, linear speed effects, CDL и image-sequence reference;
- не поддерживаются multiple video tracks, nesting, audio/video effects и fancy speed effects.

Практический вывод: EDL можно добавить как **export для простого conform**, но результат должен сопровождаться `loss report`. Нельзя считать успешную запись `.edl` доказательством, что timeline сохранён без потерь.

### 2.3. AAF: богатый объектный граф и separation of essence

Официальная [AAF Object Specification, AAF Association](https://aafassociation.org/html/specs/AAFSpecDR4.pdf), раздел *Components* (pp. 18–19; PDF lines 802–823), описывает:

- Component с duration в edit units, связанными с edit rate TimelineSlot;
- `SourceClip`, который ссылается на часть Slot другого Package;
- `Sequence`, который располагает Components последовательно;
- `Effect`, который изменяет один Segment или комбинирует несколько;
- `Filler` для неопределённого контента;
- `Transition`, который должен находиться между двумя Segments и перекрывает их через effect.

Раздел *File SourcePackages and EssenceData objects* (pp. 19–21; PDF lines 824–842) отделяет описание essence от самих больших audio/video данных. Раздел *How and Why One Package Refers to Another Package* (pp. 20–21; PDF lines 881–899) описывает цепочку CompositionPackage → MaterialPackage → File SourcePackage → physical/source provenance.

Это близко к тому, чего `v2` добивается частично разными средствами: CAS/store хранит bytes, Git — recipe, commit metadata — provenance. Но AAF показывает, что профессиональный interchange дополнительно нуждается в:

- стабильных package/clip/slot identifiers;
- source-to-composition references;
- edit units и rate per timeline slot;
- композициях и последовательностях, а не только готовом render;
- связи с essence без обязательного встраивания essence в interchange file.

Официальный [OpenTimelineIO AAF adapter](https://github.com/OpenTimelineIO/otio-aaf-adapter/blob/main/README.md), раздел *Feature Matrix*, подтверждает, что даже адаптер богатого формата имеет границы: read/write для multiple video tracks, audio tracks, gaps, markers, nesting и transitions, но audio/video effects не поддерживаются, а linear speed effects read-only для writer. Это аргумент в пользу явного report о потерях, а не обещания полного round-trip.

### 2.4. FCPXML: ресурсы, story elements и прикладные semantics

[Apple FCPXML Reference](https://developer.apple.com/documentation/professional-video-applications/fcpxml-reference) описывает FCPXML как формат обмена media, metadata, projects и timeline sequences между приложением и Final Cut Pro. Apple отдельно предупреждает, что FCPXML описывает только определённые аспекты проектов и не является заменой native library bundle.

Для модели `v2` важны следующие официальные разделы:

- [Timing Attributes](https://developer.apple.com/documentation/professional-video-applications/timing-attributes): `offset`, `start`, `duration`; время выражается rational seconds с 64-bit numerator и 32-bit denominator; значения обычно кратны frame duration;
- [spine](https://developer.apple.com/documentation/professional-video-applications/spine): story elements, упорядоченные последовательно во времени;
- [clip](https://developer.apple.com/documentation/professional-video-applications/clip): clip содержит video и/или audio components и использует timing attributes;
- [asset-clip](https://developer.apple.com/documentation/professional-video-applications/asset-clip): один media asset может представить audio и video components, а `audio-role`/`video-role` выражают роли;
- [transition](https://developer.apple.com/documentation/professional-video-applications/transition): transition имеет offset/duration и references video/audio filters; документация прямо упоминает J-cut/L-cut через audio-specific timing;
- [Creating FCPXML Documents](https://developer.apple.com/documentation/professional-video-applications/creating-fcpxml-documents): FCPXML captures clip order, audio/video effects, transitions, metadata, ratings, keywords и markers;
- [Document Type Definition](https://developer.apple.com/documentation/professional-video-applications/document-type-definition): FCPXML 1.10 DTD перечисляет `clip`, `asset-clip`, `spine`, `transition`, `title`, `caption`, markers, audio/video filters и metadata, а соответствие DTD не гарантирует семантически корректный импорт.

FCPXML показывает важное отличие между «kind=caption» и доменной caption сущностью: в формате есть отдельный story element, timing, metadata, style/effect context и связь с project/resource graph. Он также показывает audio-specific timing, roles и nested/compound/multicam story elements — то, что не выражается одним `src` и `text`.

### 2.5. Captions/subtitles: timed text, а не только текстовый lane

[W3C WebVTT](https://www.w3.org/TR/webvtt1/), раздел 3.3 и раздел 4, определяет cue как time-aligned text/data block. У cue есть:

- уникальный identifier;
- start/end timing, причём cues могут overlapping;
- payload текста или metadata;
- cue settings для position, line, size, align, region;
- voice span и language span;
- inline styling spans и timestamp внутри cue.

Следовательно, даже минимальная caption модель должна отделять как минимум:

```text
cue id
track/language
start/end in timeline time
text runs
speaker/voice
position/region/style
source/provenance
```

Текущий `kind=captions` — достаточен, чтобы подсветить annotation на review timeline, но недостаточен для captions sidecar, subtitle export, accessibility validation или interchange в WebVTT/TTML/FCPXML.

## 3. Gap analysis по доменным примитивам

| Примитив | Что есть в `v2` | Чего не хватает | Следствие | Приоритет |
|---|---|---|---|---|
| Media asset/reference | SHA-256, size, source и project-relative path ([project.go:25-29]) | available range, source start timecode, proxy/alternate locator, codec/container, channels, color, reel/scene/take | нельзя надёжно relink/conform и отличать bytes от editorial reference | P0 |
| Clip | Свободная change-строка и `src` ([changes.go:11-23]) | stable clip id, media reference, source range, timeline range, enabled, name, metadata | нельзя понять, какой source segment смонтирован | P0 |
| Timeline/track | UI lanes по `kind` ([Timeline.tsx:4-18]) | ordered clips, track kind, z-order, audio roles, track metadata, nested compositions | визуальная «полоса изменений» не исполнима и не экспортируема | P0 |
| Time | `float64` seconds; `from/to`, cut `removed` | rational frame/time, per-track rate, timecode/drop-frame, source vs parent coordinate systems | off-by-frame и неоднозначный conform на 23.976/29.97/59.94 и mixed-rate media | P0 |
| Gap/filler | cut annotation | explicit gap duration and position | нельзя отличить intentional silence/black/empty region от отсутствующего item | P1 |
| Transition | факт cut; `type=retimed` label | transition type, in/out offsets, alignment, audio/video filter, J/L-cut semantics | cross-dissolve, wipe, fade, audio crossfade не представлены | P1 |
| Audio | voice/music/sfx kind и waveform финального render | separate audio tracks, clips, channel layout, role, gain, pan, mute, fades, source range, mix metadata | нельзя проверить или экспортировать mix decision, только услышать result | P1 |
| Captions/subtitles | kind + text span | cue id, language, speaker, text runs, position, region, style, export format, overlap rules | нельзя сделать round-trip WebVTT/TTML/FCPXML captions | P1 |
| Titles/graphics | graphics/text annotation | title/generator object, layout, typography, keyframes, template identity | нельзя отличить rendered graphic from editable title | P1 |
| Effects | prose in `text`; no effect object | effect id, parameter values, enabled state, keyframes, scope and unsupported state | render diff visible, but effect is not editable/interchangeable | P1 |
| Time effects | `retimed` marker only | linear/nonlinear time warp, speed curve, frame interpolation policy | retime cannot be reconstructed or validated | P1 |
| Markers/chapters | temporary comments with one timestamp and optional PNG ([comments.go:15-25]) | durable marker range, name, color, chapter/rating/keyword, author/status, item ownership | review feedback disappears and cannot travel with exported timeline | P1 |
| Metadata | prompt/model/save/render info | clip/project metadata, reel, scene, take, camera, rights, language, color/audio technical metadata | downstream NLE and conform tools lose context | P1 |
| Compound/nested/multicam | not represented | nested Stack/Timeline, multicam angles, source group identity | production workflows cannot be described without flattening | P2 |
| Interchange | ad hoc `commit.json`; no adapters | OTIO native file plus EDL/AAF/FCPXML/WebVTT adapters and loss report | lock-in to v2-specific annotations; no deterministic handoff to NLE | P0/P2 |
| Validation | parser checks syntax and backwards spans ([changes.go:57-85]) | asset range checks, overlap/transition rules, timebase conformance, unresolved media, unsupported feature reporting | a syntactically valid save can be semantically impossible to conform | P0 |
| Structural diff | `History.spanIn()` samples time and maps changes ([web/src/lib.ts:151-158]) | stable IDs, move/trim/split/merge/replace operations, graph diff | UI cannot explain whether clip was moved, trimmed or replaced | P1 |

`P0` здесь означает «необходима основа для machine-readable timeline», а не «нужно немедленно строить полноценный NLE». `P1` — полезно для первого реально переносимого editorial workflow. `P2` — профессиональное расширение после доказанного core.

## 4. Что добавить, а что не следует делать

### 4.1. Не превращать `change` в timeline через ещё больше свободного текста

`--change` хорошо решает задачу human-readable review. Не стоит превращать его в перегруженный mini-language, в котором агент должен кодировать все source in/out, tracks, transitions, effects и captions в shell arguments. Это создаст хрупкий parser, плохие diffs и неявную семантику.

Лучше сохранить два слоя:

1. `change`: короткое объяснение намерения и observable result для человека;
2. `timeline`: структурированный snapshot монтажной композиции для машин, adapters и validator.

Если timeline отсутствует, `v2` должен честно маркировать версию как `annotation-only`, а не пытаться реконструировать edit graph из prose.

### 4.2. Не делать AAF/FCPXML/EDL canonical storage

EDL слишком узок и теряет tracks/effects/nesting. AAF богат, но сложен, имеет heavy object graph и фактически требует специализированных implementation details. FCPXML хорошо описывает Apple-specific story/resource model, но не является универсальным project format и не заменяет native library bundle.

Эти форматы нужны как **границы системы**:

- import/export;
- conform handoff;
- interoperability tests;
- compatibility with a target NLE.

Canonical working representation должен быть независимым от одного vendor format.

### 4.3. Не обещать, что OTIO описывает полный renderer

OTIO официально оставляет precise semantics arbitrary effects application-specific. Поэтому OTIO хорошо подходит для editorial structure, но не заменяет Remotion/ffmpeg/GStreamer render recipe, shader graph, font environment или color-management pipeline.

Рекомендуемая композиция:

```text
v2 provenance/version layer
  ├── Git recipe + prompt/model + human change summary
  ├── timeline.otio (editorial cut/interchange)
  ├── v2 media manifest (SHA-256/CAS + technical metadata)
  ├── assemble/render recipe (actual executable pipeline)
  └── render + derived review assets
```

`timeline.otio` отвечает за cut decisions; `assemble` отвечает за то, как конкретный renderer превращает decisions и assets в bytes; `v2` фиксирует оба и связывает их с version.

## 5. Варианты технического подхода

### Вариант A — сохранить annotation-only модель и улучшить review

**Идея.** Не добавлять canonical timeline. Улучшить `change`/comments: stable change IDs, before/after snapshots, comment ranges, comment labels, sidecar caption preview и структурированные change operations.

**Плюсы:** минимальная сложность; не ломает текущий agent workflow; сохраняет главный продуктовый фокус — review of agent-generated renders.

**Минусы:** не решает interchange, relink, conform и deterministic re-edit; не позволяет безопасно утверждать, что проект можно «клонировать и продолжить монтаж» без tool-specific recipe.

**Когда уместно:** если product boundary сознательно остаётся «Git-like review for generated videos», а не version control for edit decisions.

### Вариант B — OTIO sidecar как canonical editorial timeline (рекомендуется)

**Идея.** Добавить к версии `timeline.otio` или `.v2/timeline.otio` с OTIO Timeline/Stack/Track/Clip/Gap/Transition/Marker/Metadata и media references, связывая media reference с v2 asset SHA-256 через namespaced metadata.

**Плюсы:** готовая объектная модель, rational time, source/parent ranges, external references, markers/effects/time effects; есть official adapter/plugin architecture и готовые пути к EDL/AAF/FCP7 XML/FCPXML ecosystem.

**Минусы:** OTIO не описывает весь render; adapters lossy; в Go-проекте появится вопрос runtime/dependency boundary (встроить совместимую JSON serializer, optional Python helper или отдельный adapter process).

**Критическое правило:** не класть абсолютный путь в качестве единственного locator. Хранить `v2` asset id/SHA-256 и project-relative path в metadata/sidecar; absolute path или URL — только как optional locator. При relink сначала искать по hash, затем по relative path/name/technical metadata, и выдавать conflict, если совпало несколько кандидатов.

**Рекомендуемая реализация:** на первом шаге не подключать все OTIO adapters. Сначала поддержать собственный OTIO JSON read/write и round-trip fixtures, затем отдельно добавить EDL, AAF и FCPXML adapters. `timeline.otio` можно versionировать как текстовый артефакт Git, а media bytes оставить в `.v2/objects`.

### Вариант C — собственный `v2.timeline/1` JSON, OTIO только на границе

**Идея.** Определить маленькую Go-native схему, удобную для agent и Git diff: `timeline`, `tracks`, `items`, `source`, `range`, `effects`, `markers`, `metadata`, `loss`. Экспортировать её в OTIO/EDL/AAF/FCPXML.

**Плюсы:** нет обязательной OTIO runtime dependency; можно жёстко определить semantics, которые реально умеет v2; проще валидировать в одном binary и интегрировать с текущим `commit.json`.

**Минусы:** команда становится владельцем нового стандарта; нужно самостоятельно решить source/parent time, transitions, nesting, schema evolution, adapter plugin API и mapping fidelity. Есть риск создать ещё один частичный interchange format.

**Когда уместно:** если `v2` намеренно оптимизируется под code-driven generators, а полноценная NLE interoperability вторична. В этом случае schema должна быть OTIO-shaped и иметь явный экспорт в OTIO, а не изобретать собственную независимую терминологию.

### Вариант D — использовать vendor format как canonical

**Идея.** Хранить FCPXML или AAF, а EDL оставить упрощённым export.

**Оценка:** не рекомендуется. Это привязывает продукт к одному ecosystem, усложняет cross-platform/local-first use и всё равно не решает render semantics. Формат может быть импортным target, но не должен быть внутренним источником истины для `v2`.

## 6. Предлагаемая минимальная схема timeline

Ниже не готовый API и не требование немедленно менять код; это минимальный vocabulary для дальнейшего design review.

```json
{
  "schema": "v2.timeline/1",
  "timebase": { "rate": { "numerator": 30000, "denominator": 1001 }, "drop_frame": true },
  "duration": { "value": 9000, "rate": { "numerator": 30000, "denominator": 1001 } },
  "tracks": [
    {
      "id": "vtrack-main",
      "kind": "video",
      "name": "Main",
      "items": [
        {
          "id": "clip-001",
          "type": "clip",
          "timeline_range": { "start": 0, "duration": 150 },
          "source": {
            "asset_sha256": "...",
            "available_range": { "start": 0, "duration": 2400 },
            "source_range": { "start": 300, "duration": 150 }
          },
          "enabled": true,
          "metadata": { "v2": { "path": "assets/imported/a.mov" } }
        },
        {
          "id": "tr-001",
          "type": "transition",
          "transition_type": "cross_dissolve",
          "in_offset": 15,
          "out_offset": 15
        }
      ]
    }
  ],
  "markers": [],
  "metadata": {}
}
```

Минимальные правила схемы:

1. Временные значения хранить как rational frame/time values, не как `float64` seconds. Допускается JSON-форма `value + rate`; rate должен быть явным для timeline и source media.
2. Явно различать `available_range`, `source_range`, `timeline_range` и `range_in_parent`.
3. Дать stable `id` для timeline, track, clip, transition, caption cue, marker и effect. ID должен сохраняться при trim/retime/move, если это тот же объект.
4. Ссылаться на media через v2 asset SHA-256, но не терять optional external locators и технические metadata.
5. Track должен иметь `kind` (`video`, `audio`, `caption`, `data`), name/role, enabled и ordered items. Для video Stack нужен z-order; для audio — channel/role metadata.
6. Transition должен иметь offsets, type и optional adapter-specific metadata. Невыражаемый effect должен быть `unsupported`/`opaque`, а не silently dropped.
7. Captions должны быть отдельными cues/items с language, speaker/style/position metadata; `text` одной строки не заменяет cue model.
8. Marker/comment должны различать durable marker, chapter, review comment и task state. Timed review comment не следует автоматически удалять только потому, что создан новый render, если пользователь хочет сохранить decision history.
9. Schema должна разрешать `MissingReference`/offline state. Отсутствие media не должно уничтожать edit decision.
10. Canonical timeline hash и schema version должны входить в commit provenance; render manifest должен указывать timeline hash, recipe hash, input asset hashes и tool/environment fingerprint.

## 7. Как должна выглядеть структурная diff-модель

Нынешний `History.spanIn()` маппит время и annotations. Для timeline нужен второй diff layer, например:

```text
timeline diff
  tracks
    clip-001: unchanged
    clip-002: moved +12 frames
    clip-003: source_range trimmed [300..540] -> [360..540]
    clip-004: added on v2
    transition-001: changed duration 12 -> 18 frames
    caption-cue-17: text changed, timing unchanged
```

Это позволяет UI показывать не только «видео changed 0:04–0:09», а:

- which asset/clip changed;
- whether source material, placement, duration, speed or effect changed;
- which parts are visible in current render;
- whether an element was deleted, moved, split, merged or replaced;
- which changes cannot be mapped after a cut or retime.

При отсутствии stable IDs можно использовать matching heuristic по asset hash + source range + neighboring context, но результат нужно помечать как heuristic. Нельзя выдавать его за exact provenance.

## 8. Loss-aware interchange policy

Каждый adapter должен возвращать не только file, но и structured report:

```text
export report
  status: exact | lossy | rejected
  supported: [clips, audio_tracks, markers]
  dropped: [video_track_2, effect:blur-3, caption:cue-17-style]
  approximated: [transition:tr-001 -> dissolve]
  warnings: [mixed_rate_conform, missing_media, out_of_range_source]
```

Основание — официальная документация OTIO сама говорит, что `.otio` lossless для объектов/metadata/features OTIO, а остальные formats lossy и сохраняют только то, что поддерживают формат и adapter ([Writing an OTIO Adapter](https://opentimelineio.readthedocs.io/en/latest/tutorials/write-an-adapter.html), раздел *Adapters*). Матрицы CMX3600, AAF и FCP7 XML показывают конкретные неподдерживаемые features.

Минимальная политика:

- `exact`: round-trip fixture сравнивает normalized graph;
- `lossy`: файл можно получить только с report, который входит в log/artifact;
- `rejected`: export запрещён при feature, которую нельзя безопасно аппроксимировать;
- никакого silent drop для transitions, captions, speed effects, track layers или source ranges.

## 9. Roadmap, ориентированная на текущий продукт

### Фаза 0 — contract и fixtures, без изменения user-facing scope

1. Зафиксировать distinction: `change` = review annotation; `timeline` = editorial graph.
2. Создать design/schema document для `timeline` и time model.
3. Собрать маленький fixture corpus: one-track cuts, multitrack, gap, cross-dissolve, audio-only, captions, marker, retime, missing media, mixed-rate.
4. Для каждого fixture определить expected normalized graph, render mapping и export loss report.
5. Решить, какие генераторы реально должны поставлять timeline: Remotion, ffmpeg scripts, MoviePy/Manim и другие. Не считать возможность прочитать финальный mp4 доказательством, что graph можно восстановить.

### Фаза 1 — P0 machine-readable timeline

1. Добавить optional `timeline.otio`/`timeline.json` к save; старые версии остаются annotation-only.
2. Добавить rational `timebase`, stable IDs, media reference и source/timeline ranges.
3. Расширить asset metadata: probe per imported/generated media, not only final render; сохранять техническое описание отдельно от content hash.
4. Валидировать source ranges, missing references, track ordering, transition adjacency/offsets и timebase.
5. В `v2 log`/`diff` показывать, есть ли structural timeline, или версия только annotation-based.

### Фаза 2 — structural review

1. Добавить timeline graph diff: add/delete/move/trim/retime/replace/effect/marker/caption changes.
2. Якорить comments не только к absolute time, но и к `timeline item id` + local offset, с fallback к render time.
3. Разделить durable markers, chapters, caption review notes и temporary agent tasks.
4. Показывать before/after time mapping с confidence и warnings, а не только approximate span placement.

### Фаза 3 — adapters и interchange

1. Сначала native OTIO JSON read/write или совместимый OTIO sidecar.
2. Затем EDL export для simple single-track conform, с явным ограничением возможностей.
3. Далее FCPXML adapter для clips/tracks/audio/markers/captions, а после доказанного use case — AAF.
4. Каждая команда `export` выдаёт loss report и fixture-backed status.
5. Добавить WebVTT/TTML caption import/export отдельно от editorial video export.

### Фаза 4 — renderer integration

1. Сделать renderer adapter, который принимает timeline graph и возвращает render manifest.
2. Manifest должен содержать timeline hash, input hashes, tool versions, command/recipe, output hash, frame rate, dimensions, audio layout и color assumptions.
3. Отдельно решать proxies, render cache, color management и hardware codec behavior; они не должны быть скрыты под словом `timeline`.

## 10. Метрики качества, которыми стоит проверять улучшение

- **Frame accuracy:** no unexpected drift after import/export on 23.976, 24, 25, 29.97 DF/NDF and 59.94 fixtures.
- **Round-trip fidelity:** normalized OTIO graph before/after native serialization is equal; every non-equal field appears in loss report.
- **Conformability:** every clip source range resolves to a hash-identified asset or explicit MissingReference.
- **Structural diff precision:** known move/trim/replace/split/merge fixtures are classified correctly; heuristic matches are labeled.
- **Interchange honesty:** EDL/AAF/FCPXML exports never silently drop a transition, caption, effect, track or marker.
- **Review continuity:** comments anchored to item id survive cuts/retimes when semantically possible; otherwise UI explains why mapping is unknown.
- **Reproducibility:** render manifest names all timeline/asset/recipe inputs; deleting a derived render either reconstructs it or reports exactly which input is missing.

## 11. Что осталось неизвестным

1. Не проверялось, какие инструменты и проекты реально являются основными генераторами `v2`; от этого зависит, кто и когда создаёт canonical timeline.
2. Не запускались build/e2e и не проверялся production `v2.video`; выводы о remote interchange ограничены checkout.
3. Не определено, хочет ли продукт стать редактором, conform/review tool или version control layer для code-driven video. От этого зависит, нужен ли full editing graph или достаточно экспортного sidecar.
4. OTIO effect semantics application-specific; для render fidelity всё равно нужен renderer/tool-specific metadata.
5. AAF/FCPXML adapters имеют feature gaps и version-specific behavior; перед roadmap нужен corpus конкретных target NLE, а не абстрактное обещание «поддержки AAF/FCPXML».

## Официальные источники и локаторы

1. [OpenTimelineIO documentation](https://opentimelineio.readthedocs.io/en/latest/) — *Overview*: editorial cut interchange, plugins, external media references.
2. [OTIO Timeline Structure](https://opentimelineio.readthedocs.io/en/latest/tutorials/otio-timeline-structure.html) — *Rendering*, *Transitions*, *Multiple Tracks*: Stack/Track/Clip/Gap/Transition and composition semantics.
3. [OTIO Time Ranges](https://opentimelineio.readthedocs.io/en/latest/tutorials/time-ranges.html) — *Clips*, `available_range`, `source_range`, `trimmed_range`, `visible_range`, `range_in_parent`.
4. [OTIO Serialized Data Documentation](https://opentimelineio.readthedocs.io/en/latest/tutorials/otio-serialized-schema.html) — `MediaReference`, `RationalTime`, `TimeRange`, `TimeTransform`, `Clip`, `Marker`, `Effect`, `ExternalReference`, `Transition`.
5. [OTIO Writing an Adapter](https://opentimelineio.readthedocs.io/en/latest/tutorials/write-an-adapter.html) — adapter/plugin model; `.otio` is lossless for OTIO features, other formats are lossy.
6. [OpenTimelineIO CMX3600 EDL Adapter](https://github.com/OpenTimelineIO/otio-cmx3600-adapter/blob/main/README.md) — *Adapter Feature Matrix*: supported/unsupported EDL features; rate/timecode caveat.
7. [OpenTimelineIO AAF Adapter](https://github.com/OpenTimelineIO/otio-aaf-adapter/blob/main/README.md) — *Feature Matrix*: tracks, gaps, markers, nesting, transitions, effects and speed support boundaries.
8. [SMPTE 258M-2004 PDF](https://pub.smpte.org/latest/st258/st0258-2004_stable2011.pdf) — *Scope* p. 1; *Definitions* pp. 1–2; EDL as a list of audio/video content decisions and timecode-based transfer.
9. [AAF Object Specification, AAF Association](https://aafassociation.org/html/specs/AAFSpecDR4.pdf) — *Components* pp. 18–19; *File SourcePackages and EssenceData objects* pp. 19–21; *How and Why One Package Refers to Another Package* pp. 20–21.
10. [Apple FCPXML Reference](https://developer.apple.com/documentation/professional-video-applications/fcpxml-reference) — document structure/resources and the warning that FCPXML is not a native library replacement.
11. [Apple Creating FCPXML Documents](https://developer.apple.com/documentation/professional-video-applications/creating-fcpxml-documents) — project story elements, clip order, effects, transitions, metadata, ratings, keywords and markers.
12. [Apple Timing Attributes](https://developer.apple.com/documentation/professional-video-applications/timing-attributes) — offset/start/duration and rational-second timing.
13. [Apple FCPXML DTD](https://developer.apple.com/documentation/professional-video-applications/document-type-definition) — FCPXML 1.10 element grammar: resources, spine, clips, asset-clips, transitions, captions, filters and metadata.
14. [Apple spine](https://developer.apple.com/documentation/professional-video-applications/spine), [clip](https://developer.apple.com/documentation/professional-video-applications/clip), [asset-clip](https://developer.apple.com/documentation/professional-video-applications/asset-clip), [transition](https://developer.apple.com/documentation/professional-video-applications/transition) — sequential story, media components/roles and transition/filter semantics.
15. [W3C WebVTT](https://www.w3.org/TR/webvtt1/) — Abstract and sections 3.3–4.2: time-aligned cues, identifiers, start/end timing, overlap, position/region/style, voice and language spans.

## Локальные источники `v2`

- `README.md:3-5,15-26` — product boundary: version/save/diff/comments/push, Git + ffmpeg.
- `cmd/v2/project.go:25-45` — asset/config/commit metadata shapes.
- `cmd/v2/changes.go:11-23,43-85` — annotation and parser model.
- `cmd/v2/save.go:66-167` — snapshot/save behavior.
- `cmd/v2/comments.go:15-25,127-147,191-224` — temporary timed comments and resolve lifecycle.
- `internal/media/media.go:28-103` — render probe, poster and final-render loudness only.
- `cmd/v2/pushbuild.go:24-43,75-76,149-176,197-225` — pushed version metadata, render-derived assets and readable code.
- `cmd/v2/diff.go:37-58,140-176,217-255` — review server views, duration/aspect, video/poster/peaks.
- `web/src/lib.ts:3-27,50-67,119-189` — UI data model and approximate cross-version time mapping.
- `web/src/Timeline.tsx:4-18,59-70,72-113,146-168,216-324` — lanes, visual packing, final-render waveform and annotation timeline.
- `web/src/CommentMode.tsx:38-42,50-61,87-109` — marks, timed comment creation and frame drawing.
- `docs/decisions.md:46,175-186,270-291,294-299` — explicit design choice for change timeline, review UI, comments and retimed labels.

