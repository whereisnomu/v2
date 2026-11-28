# Media pipeline: gap analysis и варианты улучшения

Дата исследования: 2026-11-28. Проверенный v2: commit
`66a323be7a4f3afea20e4d14f3dd99b68d5aea07`. Работа статическая: исходный код и
документация прочитаны, проектные скрипты, сборка и media-команды не запускались.
Общие `sources.jsonl`, `claims.jsonl`, `synthesis.md` и код проекта не изменялись.

## Короткий вывод

На этом commit `v2` — хороший content-addressed журнал версий и браузерный review
слоя для готовых renders, но ещё не media pipeline редактора. В нём есть:

```text
файл -> SHA-256 store -> сохранённый render -> HTTP Range -> <video> -> комментарии
```

Для серьёзного code-driven монтажа нужна другая цепочка:

```text
ingest -> probe/validate -> master + media manifest
       -> proxies + keyframe index + thumbnails + per-track waveforms
       -> timeline с рациональным временем и source ranges
       -> preview -> cached render -> validate -> publish
```

Главный недостаток — не отсутствие конкретного кодека, а отсутствие устойчивого
контракта между этими стадиями. `assets.json` знает путь, hash, размер и грубое
происхождение файла, но не знает контейнер, streams, codec parameters, timebase,
timecode, цвет, audio layout, proxy relationship или recipe производной.

Рекомендация: не начинать с полной замены FFmpeg на GStreamer или WebCodecs. Сначала
ввести media manifest и content-addressed derived-artifact cache, используя FFmpeg
как первый backend. Затем добавить рациональную timeline-модель (совместимую с OTIO)
и только после измерений рассматривать GStreamer/GES для интерактивного preview либо
WebCodecs для браузерного frame-level review.

## Что фактически делает текущий v2

| Стадия | Наблюдение в commit | Практический разрыв | Исходники v2 |
|---|---|---|---|
| Ingest | `v2 import` помещает файлы в `assets/imported`; save классифицирует бинарные файлы по расширению или NUL-byte и хэширует их | Нет проверки «это действительно media», нет нормализации контейнера, проверки повреждения, multi-stream inventory и relink-кандидатов | `cmd/v2/main.go:134-143`; `internal/walk/walk.go:20-39, 67-115, 248-263`; `cmd/v2/save.go:250-269` |
| Probe | `media.Probe` вызывается для render при `diff` и `push`, читает только `format.duration` и первый `v:0`: width, height, `avg_frame_rate`, rotation side data | Не индексируются imported clips, audio streams, codec/profile/level, pixel format, color/HDR, sample rate/layout, timebase, PTS/DTS, timecode, chapters, VFR и ошибки probe | `internal/media/media.go:28-77`; `cmd/v2/diff.go:50-79,156-176`; `cmd/v2/pushbuild.go:149-176` |
| Containers/codecs | MIME при отдаче определяется расширением; preview жёстко делается как MP4/H.264/AAC, но только если доступен `libx264` или `libopenh264` | Capability зависит от машины и PATH; проект не хранит codec/container policy и не объясняет, почему исходный render проиграется в конкретном браузере | `cmd/v2/diff.go:245-254`; `internal/media/copy1080.go:17-25,43-72`; `cmd/v2/upload.go:148-154` |
| Proxies/transcode | `push` создаёт один 1080p copy для большого финального render; cache-файл лежит в `.git/v2-1080p/<render-sha>.mp4` | Нет proxy для исходных clips, выбора proxy profile, relink master↔proxy, proxy validity check и локального preview без push | `cmd/v2/pushbuild.go:149-190`; `e2e/push_test.go:251-283` |
| Thumbnails | Один JPEG кадр в середине render; при `diff` результат хранится только в memo на время процесса | Нет filmstrip/contact sheet, thumbnails по keyframes, thumbs для imported media и устойчивого disk/CAS cache | `internal/media/media.go:80-87`; `cmd/v2/diff.go:50-79,202-215`; `docs/decisions.md:175-186` |
| Waveform | FFmpeg декодирует весь audio финального render в mono 8 kHz; берётся max каждого 10 ms окна | Нет waveform по исходным audio tracks, channel-aware/RMS metadata, streaming/chunked расчёта и disk cache; длинный файл полностью попадает в память процесса | `internal/media/media.go:90-103`; `cmd/v2/diff.go:217-226`; `web/src/Timeline.tsx:72-113` |
| Seeking | `http.ServeContent` отдаёт stored bytes с HTTP Range; browser `<video>` сам декодирует и seek-ит | Нет keyframe/index service, frame-accurate status, понятия approximate/exact seek и source-time mapping; compare синхронизирует два HTML video с допуском 0.3 s | `cmd/v2/diff.go:229-255`; `e2e/diff_test.go:72-83`; `web/src/Compare.tsx:19-53`; `web/src/hooks.ts:47-87` |
| Render/cache | `assemble` — свободная строка команды; save принимает уже существующий render и хранит его bytes | Нет input manifest, нормализованного render spec, dependency/toolchain digest, cache key и worker job graph; шаги, создавшие промежуточные файлы, могут быть не записаны | `cmd/v2/main.go:146-169`; `cmd/v2/save.go:66-167`; `docs/decisions.md:194-205` |
| Deterministic export | Restore возвращает точные bytes сохранённого render | Это byte-exact restore, а не гарантированная повторная сборка: system FFmpeg, fonts, package/runtime и hardware могут отличаться; текущий `commitInfo` не хранит FFmpeg/toolchain fingerprint | `cmd/v2/project.go:36-45`; `docs/decisions.md:194-205,211-218`; `README.md:31-42` |

Это не означает, что текущие решения ошибочны. Для исходной цели «агент изменил
код, человек посмотрел итерацию и оставил timed comment» хранение полного render
даёт очень сильную воспроизводимость просмотра. Проблема возникает при переходе от
review готовых итераций к монтажу исходников: сейчас v2 не знает, из каких clip
ranges, tracks и stream timestamps эти итерации получены.

## Какие понятия нужно добавить

### 1. Media asset, master и derivative

`asset` должен оставаться неизменяемым объектом по hash, но рядом нужен manifest:

```json
{
  "asset_sha256": "...",
  "kind": "video|audio|image|subtitle|render",
  "container": {"format": "mov", "mime": "video/quicktime"},
  "streams": [
    {
      "index": 0,
      "type": "video",
      "codec": "hevc",
      "codec_tag": "hvc1",
      "coded_width": 3840,
      "coded_height": 2160,
      "display_aspect": "16:9",
      "time_base": "1/600",
      "start_pts": 0,
      "duration_pts": 360000,
      "frame_rate": "30000/1001",
      "pixel_format": "yuv420p10le",
      "color": {"primaries": "bt2020", "transfer": "smpte2084", "matrix": "bt2020nc"}
    }
  ],
  "probe": {"backend": "ffprobe", "version": "...", "schema": 1}
}
```

Названия полей здесь эскизные. Важно не сериализовать всё в `float64`: время надо
хранить как integer ticks плюс rational `time_base` либо как OTIO-style
`RationalTime`. Секунды можно вычислять только на границе UI. Причина — контейнеры
описывают PTS/DTS, edit lists, keyframes и разные clocks; одна величина `duration`
и `avg_frame_rate` не может восстановить монтажную временную шкалу.

FFmpeg уже предоставляет для этой задачи machine-readable `-show_streams`,
`-show_format`, `-show_entries`, packet/frame timestamps, timecode и error output в
`ffprobe`. См. [ffprobe documentation](https://www.ffmpeg.org/ffprobe.html), разделы
`-select_streams`, `-show_format`, `-show_entries`, `-show_packets`, `-show_frames`
и `Timecode`. Текущий `Probe` использует лишь урезанный запрос
`stream=width,height,avg_frame_rate:stream_side_data_list` плюс `format=duration`
(`internal/media/media.go:34-77`).

### 2. Три времени вместо одного `float seconds`

Нужны явно различимые пространства:

- `source_time`: позиция в исходном asset, включая его start time/timecode;
- `timeline_time`: позиция в sequence после trim, speed change, gap и transition;
- `presentation_time`: timestamp конкретного output stream/frame.

Для каждого clip должны быть как минимум `media_ref`, `source_range`, `timeline_start`,
`duration`, `rate/time_transform`, `enabled`, track/channel и optional transition.
Кадр с 29.97 fps, аудио 48 kHz, VFR video и source с non-zero start time не должен
проходить через неявное округление в секунды.

Это соответствует модели [OpenTimelineIO](https://github.com/AcademySoftwareFoundation/OpenTimelineIO/blob/main/docs/index.rst):
Timeline/Track/Clip/Gap/Transition, внешние media references и `RationalTime`/
`TimeRange`. В документации OTIO отдельно сказано, что это interchange/API для
editorial cut information, а не контейнер аудио/видео. Поэтому для v2 разумен
OTIO-compatible timeline или subset с адаптером, а не попытка заменить им CAS.
Полезные локаторы: `docs/index.rst`, разделы `Overview`; `docs/tutorials/architecture.md`,
разделы `schema.Timeline`, `Clip`, `ExternalReference`, `RationalTime`, `TimeRange`;
`docs/tutorials/write-an-adapter.md`, разделы `Media References` и `Source Range vs
Available Range`.

### 3. Производные должны быть объектами с provenance

Любой proxy, poster, filmstrip, waveform, seek index и render cache должен иметь
immutable key, например:

```text
derived_key = SHA-256(canonical_json({
  input_assets: [...sha256...],
  operation: "proxy|poster|waveform|render",
  recipe: {...},
  toolchain: {backend, version, build, encoder},
  profile: {...}
}))
```

Manifest производной должен ссылаться на master и описывать, для какого profile и
какого time mapping она создана. Тогда удаление cache безопасно, а `v2 restore` может
отличить «точный сохранённый результат» от «результата, который можно перестроить».
Текущий `.git/v2-1080p/<render-sha>.mp4` keyed только по render hash и не описывает
полный recipe (`cmd/v2/pushbuild.go:180-190`).

## Сопоставление технических подходов

| Подход | Что он даёт | Где подходит v2 | Что не решает / риск |
|---|---|---|---|
| Текущий v2 + `<video>` | Byte-exact render history, Range seeking, poster, peaks и timed review | Оставить как local-first review baseline | Не понимает clips/tracks/streams, не строит proxy до push, не имеет authoritative timeline и persistent derived cache |
| FFmpeg/ffprobe CLI | Широкие demuxer/decoder/encoder/filter/muxer, JSON probe, thumbnails/waveforms/transcode; легко использовать из Go subprocess | Лучший первый backend для ingest/probe, proxy, index, export и validation | Process boundary, разная сборка/encoder/hardware, нет готовой domain timeline; свободная command string сама по себе не даёт reproducibility |
| GStreamer + GES | Pipeline graph, async playback, stream negotiation, accurate/approx seek modes, hardware paths; GES даёт Timeline/Layer/Track/Clip/Effect, proxy assets и preview/render | Отдельный optional backend или worker для real-time preview, many tracks, device/network input и долгих render jobs | Большая plugin/runtime surface, packaging/CGO сложнее, capability зависит от registry; GES project format требует sandboxing, особенно при открытии недоверенного файла |
| WebCodecs | Browser `VideoDecoder`/`VideoEncoder`, frame-level `VideoFrame`, microsecond timestamps, optional hardware hints, worker-friendly interactive preview | Позже: frame thumbnails, lightweight browser analysis, smooth proxy playback или visual diff без полного server render | Encoded media в WebCodecs не containerized; нужны отдельные demux/mux, codec support browser-dependent, export не становится кросс-платформенно deterministic |
| Hybrid | Canonical media/timeline contract + FFmpeg authoritative render + optional GStreamer/WebCodecs adapters | Сохраняет простоту v2 и позволяет добавлять возможности по измеренной потребности | Нужно строго разделить canonical result, best-effort preview и backend capabilities |

### FFmpeg: разумная основа ближайшей версии

Официальная документация FFmpeg описывает цепочку demuxer → packets → decoder →
frames → filtergraph → encoder → muxer; filtering выполняется до encoding и может
быть простой или complex filtergraph. См. [ffmpeg documentation](https://ffmpeg.org/ffmpeg.html),
раздел `Filtering`.

Для v2 это хорошо ложится на subprocess backend:

1. `probe(path)` вызывает `ffprobe` с JSON и сохраняет raw probe + нормализованный
   manifest. Нельзя терять rational timestamp fields и список streams.
2. `make-proxy(asset, profile)` создаёт производную по manifest recipe, а не заменяет
   master path.
3. `make-thumbnails(asset, index)` и `make-waveform(asset, stream)` пишут временный
   файл и atomically promote-ят его в CAS.
4. `render(timeline, profile)` использует заранее разрешённый argv, input manifest и
   output profile; shell interpolation не должна быть неявной частью provenance.
5. `validate(output)` повторно probe-ит result и проверяет duration, streams, codec,
   dimensions, color/audio layout и отсутствие non-monotonic timestamp errors.

FFmpeg документирует, что `-ss` обычно ищет к ближайшей seek point до позиции, а при
transcode `-accurate_seek` декодирует и отбрасывает лишний сегмент; поэтому UI должен
различать быстрый keyframe seek и точный frame seek. См. [ffmpeg `-ss` section](https://ffmpeg.org/ffmpeg.html),
`-ss position`.

Для timebase FFmpeg прямо описывает `-enc_time_base` и предупреждает, что при VFR
иногда нужен demuxer timebase, чтобы избежать non-monotonic timestamps. См.
[FFmpeg output options](https://ffmpeg.org/ffmpeg.html), `-enc_time_base`, `-copytb`.
Это аргумент в пользу integer/rational time в manifest, а не только `duration: float`.

Для test-grade reproducibility есть `bitexact`: документация FFmpeg говорит, что
режим пишет platform/build/time-independent data и предназначен прежде всего для
regression testing. См. [FFmpeg formats](https://ffmpeg.org/ffmpeg-formats.html),
`Format Options` → `bitexact`, и [FFmpeg codecs](https://ffmpeg.org/ffmpeg-codecs.html),
`Codec Options` → `bitexact`. Это полезная настройка, но не доказательство полной
воспроизводимости: fonts, external assets, filter implementation, hardware encoder,
threads, color management и версии сборки всё равно должны быть частью toolchain
policy и regression test.

Для waveform FFmpeg имеет готовый `showwavespic` (`ffmpeg-filters`, раздел `20.30`),
но для интерактивной timeline лучше сохранять числовые peaks/RMS в chunked формате с
metadata `sample_rate`, `channels`, `window`, `time_base`, а картинку строить в UI.
Текущий `Peaks` теряет channel layout и привязывает waveform к финальному render
(`internal/media/media.go:90-103`).

### GStreamer/GES: мощнее для настоящего редактора, но не первый шаг

GStreamer разделяет discover/playback/encoding pipeline. `GstDiscoverer` exposes
container and stream topology, включая audio/video-specific info; см.
[GstDiscoverer](https://gstreamer.freedesktop.org/documentation/pbutils/gstdiscoverer.html),
разделы `GstDiscovererStreamInfo`, `GstDiscovererAudioInfo`,
`GstDiscovererVideoInfo`, `GstDiscovererContainerInfo`.

Его seeking-модель явно различает `ACCURATE` и `KEY_UNIT`: без `ACCURATE` demuxer
может приблизить позицию, а с ним допускается полный scan; см.
[GStreamer Seeking](https://gstreamer.freedesktop.org/documentation/additional/design/seeking.html),
`ACCURATE and KEY_UNIT combinations`.

GStreamer Encoding and Muxing описывает container/stream encoding profiles, remuxing
без decode, и lossless cutting; см. [Encoding and Muxing](https://gstreamer.freedesktop.org/documentation/additional/design/encoding.html),
разделы `Encoding profiles`, `Transmuxing`, `Loss-less cutting`.

Для редактора особенно важен GES: `GESTimeline` contains layers/tracks, `GESClip`
maintains timing of child track elements, `GESPipeline` switches between preview and
render, а `GESAsset` поддерживает high-resolution asset и ordered proxies. См.
[GStreamer Editing Services](https://gstreamer.freedesktop.org/documentation/gst-editing-services/),
[GESClip](https://gstreamer.freedesktop.org/documentation/gst-editing-services/gesclip.html),
[GESPipeline](https://gstreamer.freedesktop.org/documentation/gst-editing-services/gespipeline.html),
и [GESAsset proxies](https://gstreamer.freedesktop.org/documentation/gst-editing-services/gesasset.html),
раздел `Proxies`.

Но GStreamer не следует встраивать в первый Go CLI просто ради «профессиональности».
Это отдельный runtime/plugin ecosystem, а не один статический бинарник. Есть и
конкретная security-граница: официальный [GStreamer security advisory
2026-0090](https://gstreamer.freedesktop.org/security/sa-2026-0090.html) описывает
crafted GES project, в котором свободное pipeline description могло instantiate
элементы, читать/писать файлы и делать network requests при открытии или
thumbnailing. Если GES станет backend, проектные файлы и generated pipelines нужно
запускать в sandbox с allow-list plugins, а не доверять расширению файла.

### WebCodecs: оптимизатор браузерного review, не media authority

WebCodecs задаёт low-level encoded chunks и decoded frames. В спецификации timestamp
`VideoFrame`, `AudioData` и encoded chunks — integer microseconds относительно media
sequence, а не обязательно wall clock; см. [WebCodecs](https://www.w3.org/TR/webcodecs/),
раздел `Presentation Timestamp`.

Он требует `VideoDecoderConfig` с codec string и параметрами coded/display size и
предоставляет `isConfigSupported`; см. [§7.6 VideoDecoderConfig](https://www.w3.org/TR/webcodecs/#video-decoder-config).
Аппаратное ускорение — только hint `prefer-hardware`/`prefer-software`, которое User
Agent может игнорировать; см. [§7.9 Hardware Acceleration](https://www.w3.org/TR/webcodecs/#hardware-acceleration).
Спецификация отдельно отмечает, что encoded media не containerized: WebCodecs не
является MP4/MKV demuxer/muxer. См. [WebCodecs codec string section](https://www.w3.org/TR/webcodecs/#codec-string).

Следствие для v2: можно позже добавить browser worker, который получает уже
проиндексированный asset/proxy и строит frame thumbnails или visual diff через
WebCodecs. Нельзя сделать WebCodecs единственным export engine и считать результат
одинаковым на Chrome/Firefox/Safari/разном GPU. Для выбора profile можно дополнительно
использовать [Media Capabilities](https://www.w3.org/TR/media-capabilities/), но это
Working Draft; его own status section предупреждает, что документ может быть
обновлён или заменён.

## Предлагаемый target design

### Media contract

Ввести отдельную версионируемую схему, например `.v2/media-manifest.json` или
`.v2/media/<sha>.json`:

- `asset_sha256`, logical path(s), `source=imported|generated|render|derived`;
- container format, MIME, file size, probe backend/version/schema;
- all streams: type/index/id, codec/tag/profile/level, dimensions, SAR/DAR,
  pixel format, color primaries/transfer/matrix/range, audio sample rate/channels/layout,
  language, disposition, timebase, start/duration PTS, frame/sample counts when known;
- rotation/display matrix and embedded timecode/chapters;
- `master_of`, `derived_from`, `derivation_recipe`, `quality_profile`;
- validation status and warnings: unsupported codec, VFR, missing index, bad timestamps,
  HDR-to-SDR risk, missing audio channel mapping.

`assets.json` can remain the path→bytes index. Media manifest must be keyed by content
hash, otherwise the same bytes imported under two paths get probed twice and a rename
can silently change identity.

### Derived cache

Make derivatives lazy and content-addressed, but keep the current stored render until
rebuilds are proven. The minimum derived kinds are:

- `proxy`: one or more explicit profiles, with master hash and source-time mapping;
- `poster`: deterministic timestamp/profile/codec and image dimensions;
- `filmstrip`: a bounded set of timestamps or keyframes plus a VTT/JSON index;
- `waveform`: per audio stream, channel or downmix policy, window size and numeric data;
- `seek-index`: keyframe positions, packet time ranges and approximate/exact capability;
- `render`: canonical timeline hash, inputs, recipe, toolchain and output profile.

Each job should write to a temporary path, verify output hash and probe result, then
atomically rename into CAS. Failed or cancelled jobs must never be considered valid.
The cache key must include encoder/backend version and all relevant options, not just
the master hash.

### Timeline and review

Keep the current human-readable `--change` records as review annotations. Do not make
them the authoritative edit decision list: a phrase such as «music quieter» is useful
to a reviewer but cannot reconstruct channel gain, automation or exact source ranges.

Add a canonical timeline with:

- tracks/layers for video, audio, captions and metadata;
- clip references by asset hash, source in/out, timeline start/duration and rate;
- transitions and effects as typed parameters, not only prose;
- markers/comments in a declared time domain;
- explicit mapping after cuts, retimes and restores.

An OTIO subset/export adapter is the most defensible interchange boundary. It gives
the project a known vocabulary without forcing OTIO to carry bytes. A v2-native JSON
model may remain the runtime source of truth if it can round-trip to OTIO without
losing hashes and provenance.

### Render and reproducibility

Replace a free-form `assemble` string as the only provenance with a structured render
spec, while preserving an escape hatch for existing projects:

```json
{
  "timeline_sha256": "...",
  "inputs": [{"asset_sha256": "...", "role": "master"}],
  "backend": "ffmpeg",
  "backend_version": "...",
  "argv": ["..."],
  "profile": {"container": "mp4", "video": "h264", "audio": "aac"},
  "fonts": [{"name": "...", "sha256": "..."}],
  "environment": {"package_lock_sha256": "..."}
}
```

The cache key is over canonical JSON. The stored result records both `bytes_sha256`
and a decoded semantic validation summary. “Deterministic” should be split into two
claims:

1. **byte reproducible**: same bytes, requiring a pinned toolchain and controlled
   metadata/encoder/hardware;
2. **media reproducible**: decoded frames/audio and stream semantics match within a
   declared tolerance, allowing a different container or encoder.

FFmpeg `-bitexact` can support the first goal for the parts it controls, but v2 must
not claim full byte reproducibility solely because a render was made with FFmpeg.
Existing `docs/decisions.md:194-205` already records a useful experiment: some renders
rebuilt byte-for-byte on the author’s machine, while another project depended on a
derived intermediate whose command was not recorded. The improved manifest should
make that distinction machine-checkable.

## Приоритетный roadmap

| Приоритет | Изменение | Размер | Зависимости и риск |
|---|---|---:|---|
| P0 | `probe` всех imported/generated/render assets; content-addressed media manifest; explicit warnings | M | FFmpeg remains external; first schema must preserve unknown fields and rational values |
| P0 | Persistent CAS derivatives for poster, filmstrip, per-stream waveform and probe JSON | M | Atomic jobs, cache invalidation and disk quota/GC are required |
| P0 | Configurable browser proxy profile, master↔proxy manifest and local lazy generation | M/L | Must not replace master or make `push` the only trigger; validate codec/container after encode |
| P1 | Keyframe/seek index and UI state `approximate` vs `accurate`; frame/timecode stepping | M | VFR, B-frames, edit lists and audio preroll need tests with real media corpus |
| P1 | Structured render spec, input manifest, backend/toolchain fingerprint and semantic export validation | L | Fonts, package locks, hardware and external assets remain environment problems |
| P1 | Rational-time timeline with clips/tracks/source ranges; retain prose `changes` as annotation | L | Need migration from existing `changes` and a clear restore/compare mapping |
| P2 | OTIO import/export adapter and relink based on asset hash/time ranges | L | OTIO is interchange, not media storage; unresolved vendor-specific effects must be explicit |
| P2 | Optional GStreamer/GES worker for interactive preview, proxy fallback and complex timelines | XL | Plugin packaging, sandboxing, CGO/process supervision and capability matrix |
| P2 | Optional WebCodecs browser worker for frame thumbnails/visual diff | L | Demux/mux remains separate; browser support and GPU behavior are nondeterministic |

## Что не стоит делать

- Не считать `avg_frame_rate` заменой per-frame timestamps или timebase.
- Не строить waveform только по финальному render, если timeline показывает voice/music/sfx
  lanes: это создаёт визуальную детализацию без физической связи с tracks.
- Не превращать 1080p copy в «proxy» без master hash, profile, generation recipe и
  relink semantics.
- Не удалять сохранённые renders в пользу cache, пока rebuild проверяется только на
  машине автора. Сначала разделить `stored exact result` и `rebuildable derived result`.
- Не использовать WebCodecs как MP4/MKV parser или authoritative export engine.
- Не добавлять GStreamer/GES в обязательную установку v2 без sandbox и allow-list для
  plugins/pipeline descriptions.
- Не считать FFmpeg `-bitexact` достаточным без фиксации toolchain, fonts, encoder
  settings, color policy и regression fixtures.
- Не оставлять единственный arbitrary shell command как provenance для render: рядом
  нужны canonical inputs, resolved argv, tool versions и output validation.

## Нерешённые вопросы

1. Целевая аудитория остаётся code-driven Remotion/FFmpeg-проектами или v2 должен
   обслуживать ручной NLE workflow с многими source clips и tracks?
2. Нужен ли frame-accurate edit/review, или для текущего agent workflow достаточно
   секундных timed comments плюс отдельный exact mode для export?
3. Какой default delivery profile нужен: browser review, social H.264, archival master,
   или несколько независимых outputs?
4. Можно ли считать system fonts и browser decoder частью доверенного toolchain, или
   необходимы vendored fonts/containers и reproducibility fixtures?
5. Какой лимит диска и retention policy допустимы для persistent proxy/thumbnail/cache,
   и кто запускает garbage collection неиспользуемых derivatives?
6. Должен ли remote `v2.video` принимать master, proxy, filmstrip, waveform и manifest
   как отдельные immutable objects, или remote останется только хранилищем saved renders?

## Использованные официальные источники и локаторы

Все внешние источники просмотрены 2026-11-28; официальность относится к документации
проекта/стандарта, а не к гарантии конкретной установленной версии на машине.

1. [FFprobe documentation](https://www.ffmpeg.org/ffprobe.html) — `3.4 Main options`,
   `-select_streams`, `-show_format`, `-show_entries`, `-show_packets`, `-show_frames`,
   `Timecode`.
2. [FFmpeg documentation](https://ffmpeg.org/ffmpeg.html) — `Filtering`, `-ss position`,
   `-accurate_seek`, `-copytb`, `-enc_time_base`, `-bitexact`.
3. [FFmpeg Formats](https://ffmpeg.org/ffmpeg-formats.html) — `Format Options`,
   `probesize`, `seek_flags`, `bitexact`; `mov/mp4/3gp` demuxer.
4. [FFmpeg Filters](https://ffmpeg.org/ffmpeg-filters.html) — `5 Timeline editing`,
   `20.30 showwavespic`, `scale`, frame timestamp expressions.
5. [GStreamer Application Development Manual](https://gstreamer.freedesktop.org/documentation/application-development/index.html)
   — pipeline interaction, threading, clocks and synchronization.
6. [GStreamer Seeking](https://gstreamer.freedesktop.org/documentation/additional/design/seeking.html)
   — playback segments, `ACCURATE`/`KEY_UNIT`, exact versus approximate seeking.
7. [GStreamer Encoding and Muxing](https://gstreamer.freedesktop.org/documentation/additional/design/encoding.html)
   — encoding profiles, transmuxing, loss-less cutting.
8. [GstDiscoverer](https://gstreamer.freedesktop.org/documentation/pbutils/gstdiscoverer.html)
   — stream topology and container/audio/video information.
9. [GStreamer Editing Services](https://gstreamer.freedesktop.org/documentation/gst-editing-services/)
   — timeline, layers, tracks, clips, effects; [GESPipeline](https://gstreamer.freedesktop.org/documentation/gst-editing-services/gespipeline.html)
   — preview/render; [GESAsset](https://gstreamer.freedesktop.org/documentation/gst-editing-services/gesasset.html)
   — proxy assets.
10. [GStreamer security advisory 2026-0090](https://gstreamer.freedesktop.org/security/sa-2026-0090.html)
    — untrusted GES project files and arbitrary pipeline element instantiation.
11. [W3C WebCodecs](https://www.w3.org/TR/webcodecs/) — `Presentation Timestamp`,
    `VideoDecoderConfig`, `Codec String`, `Hardware Acceleration`.
12. [W3C Media Capabilities](https://www.w3.org/TR/media-capabilities/) — `Introduction`
    and `Status of this document`; decoding/encoding capability query is a Working Draft.
13. [OpenTimelineIO documentation](https://github.com/AcademySoftwareFoundation/OpenTimelineIO/blob/main/docs/index.rst)
    — `Overview`; [OTIO architecture](https://github.com/AcademySoftwareFoundation/OpenTimelineIO/blob/main/docs/tutorials/architecture.md)
    — Timeline/Track/Clip/ExternalReference/RationalTime/TimeRange; [adapter tutorial](https://github.com/AcademySoftwareFoundation/OpenTimelineIO/blob/main/docs/tutorials/write-an-adapter.md)
    — media references and source ranges.
14. [ISO/IEC 14496-12:2026](https://www.iso.org/standard/85596.html) — official ISO
    abstract and scope for ISO Base Media File Format: timing, structure and media
    information for timed presentations; concepts of presentation time, edit lists,
    sync samples and random access are relevant to container-aware seeking.
15. [RFC 6381](https://datatracker.ietf.org/doc/rfc6381/) — `codecs` and `profiles`
    parameters for unambiguous codec/profile signalling in media types.

