# Current implementation audit — 2026-11-29

## Scope and evidence

This audit compares the current upstream repository with the local implementation branch and the open GitHub discussion:

- upstream `main` is still `66a323b` / `v0.11.3`;
- local `main` is `03abd76`, six commits ahead, and contains the unpushed timeline/provenance prototype;
- [issue #8](https://github.com/agentnativeinc/v2/issues/8) proposes the timeline/provenance layer;
- [issue #9](https://github.com/agentnativeinc/v2/issues/9) reports a concrete Windows port;
- [PR #6](https://github.com/agentnativeinc/v2/pull/6) and [PR #7](https://github.com/agentnativeinc/v2/pull/7) are small open fixes for empty diff state and restore recovery hints.

The local Windows build was checked with the repository's current source and fails before tests: `platform.InstallHint` has no Windows implementation, `store.Clone`/`copyReason` have no Windows implementation, and `internal/walk` imports Unix-only `Stat_t`. This confirms issue #9 is an integration gap, not only a documentation request.

## Findings

### P0 — integrate Windows support as a supported platform

The repository has Darwin/Linux platform and store files only, and CI lints Go for Linux/Darwin and cross-builds only four Darwin/Linux targets. A Windows contributor already reports a working local patch in issue #9.

Work required:

1. add Windows platform install/open behavior;
2. implement copy-only store cloning for NTFS and a Windows hash-cache stat key;
3. decide whether `v2 update` is disabled until Windows releases exist or add a Windows artifact to the release contract;
4. split Unix-specific e2e helpers/tests or provide portable equivalents;
5. add a Windows CI job and document ffmpeg/Git installation and release support.

Acceptance: `GOOS=windows GOARCH=amd64 go test/vet ./...`, a real Windows e2e run for init/save/restore/diff, and an explicit updater/release policy.

Risk: file-time precision, creation-time semantics, symlinks, executable permissions, browser opener behavior and ffmpeg installation differ on Windows. The cache must be conservative: a false re-hash is acceptable; a stale hash is not.

### P0 — add a full-tree publish preflight

`v2 save` scans secrets only in prompt/title/change flags, while `v2 push` uploads readable tracked code and a complete Git bundle. The existing protection therefore does not audit committed source, README, history, or the exact outgoing payload before public sharing.

Recommended seam: `v2 inspect --publish` or `v2 push --check`, producing a deterministic candidate digest and an exposure report:

- files and history that will be sent;
- detected secret findings with paths and redacted snippets;
- media/render hashes and visibility;
- instruction-bearing files from a clone;
- exact policy/tool version and a pass/fail result.

The normal push should refuse a failed preflight, with an explicit opt-out only for a deliberate local/private workflow. This should be separate from `refuseSecrets`, which remains useful for user-provided metadata.

### P0/P1 — make storage lifecycle explicit

The local CAS has atomic writes and hash verification, but there is no user-facing root manifest or garbage collection. A long-lived project can accumulate objects from deleted media, old previews and failed operations.

Add `v2 gc --dry-run` first:

- derive roots from every version's `assets.json`, render/provenance entries, timeline references and unfinished clone/upload state;
- report reclaimable bytes and suspicious/unreadable objects;
- never delete by default;
- require an explicit confirmation/digest for deletion;
- test stores moved to another disk and interrupted clone/push directories.

Do not add automatic GC until snapshot roots and remote retention semantics are documented.

### P1 — upgrade binary assets into a real media index

Current `ffprobe` use returns only render duration/aspect/FPS/size. Timeline validation checks that an asset path or known hash exists, but cannot detect a source range past the asset duration, missing audio/video streams, incompatible timebase, codec/container problems or relink state. The render manifest currently records all binary assets except the output, not the actual dependency graph of a render job.

Add a hash-keyed asset metadata record with probe version, duration, streams, timebase, codec, color/audio metadata and probe status. Then let `v2 doctor` validate source ranges and render inputs. Keep probing cached and make failures explicit rather than silently treating an asset as valid.

Only after this index exists should proxy generation, relink/conform and deterministic job IDs be added.

### P1 — test the real remote contract

The e2e suite uses a local fake HTTP/storage service. It verifies client behavior, but not production authorization, token expiry, signed redirects, TLS, retention, quota or API schema compatibility. Add a small staging contract suite or recorded, versioned protocol fixtures before changing push/clone semantics.

### P1 — close release-gate gaps and merge small upstream fixes

`v2 update` verifies the signed checksum inside the client, but `scripts/check-live.sh` currently downloads `checksums.txt.sig` only indirectly through the release layout and validates checksums, not the detached signature. Make the live check verify the signature with the same public key/policy used by the updater.

PR #6 and PR #7 are isolated, low-risk fixes and should be reviewed/merged before larger architecture work; they reduce first-run and restore-recovery friction.

### P2 — collaboration and richer timeline semantics

After the safety and asset foundations, add optimistic version checks/locks for timeline and binary edits, review gates and branches. CRDTs are better reserved for comments, markers and review state than arbitrary media/render graphs.

The local timeline prototype still intentionally omits gaps, transitions, effects, keyframes, audio roles and captions as first-class objects. Add them only after a stable `timeline/1` contract and an OTIO import/export loss report exist; do not turn v2 into a general NLE prematurely.

## Recommended order

1. Review/merge PR #6 and #7.
2. Integrate Windows support from issue #9, including CI and release policy.
3. Build publish preflight and complete-payload secret audit.
4. Add CAS root accounting and `gc --dry-run`.
5. Add the asset index and source-range/render validation.
6. Add staging API contract tests, then remote snapshots/locks.
7. Extend timeline semantics and OTIO adapters.

This order gives immediate platform reach and safety improvements before introducing a proxy/job graph or collaborative editor.

## Open decisions

- Is the primary audience code-first AI video authors, traditional NLE editors, or a mixed team?
- Is Windows a release target or only a build target until the remote updater supports it?
- Which production API/storage environment can host contract tests?
- Is public sharing allowed to expose source code by default, or should render-only sharing become the default?
