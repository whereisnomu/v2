# Research charter

## Primary question

Исследовать GitHub-проект agentnativeinc/v2: назначение, архитектура, CLI и ключевые сценарии, модель хранения и публикации, web-прослойку, тестирование/CI, безопасность, зрелость, риски, ограничения и практическую применимость; привязать выводы к исходникам и официальным документам.

## Scope and exclusions

- Scope: inspect the repository at the checked-out `main` commit and the official GitHub presentation of the project; cover (1) user problem and product boundary, (2) repository architecture and data flow, (3) CLI commands and end-to-end workflows, (4) storage, versioning, cloning and publishing, (5) web/diff viewer, (6) tests, CI and release automation, (7) security/privacy/reliability controls, and (8) maturity, adoption fit, risks and operational prerequisites.
- Exclusions: no code changes; no claim about production uptime, real-world adoption, performance, or maintainership beyond evidence visible in the repository and official project pages; no execution of untrusted repository scripts or network actions that mutate remote state.

## Completion criteria

- Each substantive conclusion is linked to one or more source records and a specific locator.
- Contradictory or missing evidence and unresolved questions are made explicit.
- A reviewer can trace the synthesis back through claims to sources.
- At least one primary/official source is recorded for each subquestion, with source locators tied to the checked-out commit or official page sections.
- The final synthesis distinguishes direct repository observations from interpretation and lists unresolved questions and environment-dependent assumptions.

## Subquestions

1. What problem does v2 solve, for whom, and what is the product boundary?
2. What are the major Go packages, embedded assets, web components, and data flows?
3. What commands and workflows are exposed by the CLI (`init`, `save`, `publish`, `clone`, `update`, `diff`, `restore`, `replay`, `log`, comments, secrets)?
4. How are project state, versions, media, comments and remote publication represented and synchronized?
5. How does the web diff/player layer work, and what is required to build or serve it?
6. What do the e2e tests, CI, linting, release scripts and coverage setup demonstrate—and what do they not demonstrate?
7. What security controls and trust boundaries are visible, including secrets, media, remote endpoints and local files?
8. What are the practical strengths, limitations, risks, and likely fit for different users or teams?

## Research owner and start date

- Owner: user
- Started: 2026-11-28T12:45:46.569982+00:00
