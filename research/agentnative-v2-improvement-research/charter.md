# Research charter

## Primary question

Исследовать, чего не хватает проекту agentnativeinc/v2 и как его улучшить: сопоставить текущую реализацию с профессиональным видеомонтажом и media pipeline, компьютерными науками (модели данных, version control, distributed systems, storage, concurrency, security, HCI/agent UX) и техническими подходами (timeline/OTIO, media containers/codecs, diffing, proxies, collaboration, plugin/adapter architecture). Сформировать доказательный gap analysis, варианты архитектуры, приоритеты и roadmap с оценкой сложности/риска.

## Scope and exclusions

- Scope: compare the checked-out `agentnativeinc/v2` commit `66a323be7a4f3afea20e4d14f3dd99b68d5aea07` with capabilities and design patterns needed for code-driven and professional video editing. Cover (1) editing-domain primitives and user workflows, (2) timeline/interchange/data models, (3) media ingest, codecs, proxies and render pipelines, (4) binary versioning/content-addressed storage and reproducibility, (5) collaboration, synchronization and resumability, (6) security, provenance and agent/HCI guardrails, and (7) feasible architecture options, priorities, metrics and roadmap.
- Exclusions: do not claim that a feature is required for every editor; do not equate a professional NLE feature checklist with a product mandate; do not benchmark performance without running controlled tests; do not recommend copying proprietary formats or UI without checking licenses/specifications; do not change application code during research.

## Completion criteria

- Each substantive conclusion is linked to one or more source records and a specific locator.
- Contradictory or missing evidence and unresolved questions are made explicit.
- A reviewer can trace the synthesis back through claims to sources.
- Each major gap is classified as missing, partial, or intentionally out of scope, and tied to a user workflow and a technical consequence.
- At least three implementation approaches are compared for timeline/interchange, media pipeline, collaboration/storage, and agent review UX.
- The roadmap separates near-term hardening from medium-term architecture and long-term product expansion, with dependencies and risks stated.

## Subquestions

1. What does a serious video-editing workflow need beyond v2's current version/save/diff model: clips, tracks, timing, transitions, audio, captions, color, markers, effects, metadata, and export?
2. Which timeline/interchange models are viable for v2: current descriptive changes, OTIO, EDL/AAF/FCPXML-like interchange, or a domain-specific event model?
3. What media-pipeline capabilities are missing: ingest/probe, proxy generation, relink, conform, render cache, thumbnails/waveforms, codec/container policy, and deterministic export?
4. How should large binary versioning and reproducibility evolve: local CAS, Git LFS-like pointers, bundles, manifests, immutable snapshots, deduplication, garbage collection, and integrity proofs?
5. Which distributed-systems approaches fit remote push/clone, resumability, sharing and collaboration: idempotent manifests, multipart transfer, optimistic concurrency, event logs, locks or CRDTs?
6. What security/provenance and agent UX controls are needed before an agent can safely edit, publish, or act on comments?
7. Which gaps are highest value for the existing product, and what phased roadmap minimizes complexity and preserves the current local-first model?

## Research owner and start date

- Owner: user
- Started: 2026-11-28T13:10:11.388263+00:00
