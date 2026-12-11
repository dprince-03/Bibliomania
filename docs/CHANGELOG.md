# Changelog

## 2026-12-11

- Added `.claude/CLAUDE.md`, a short project guide for Claude, and
  `.claude/settings.json`, which blocks edits to the code folders during
  planning, blocks staging, committing and destructive Git commands, and
  hides `.env` files.
- Recorded that every API is versioned, and proposed version rules and
  Protobuf with `buf` checks for events and jobs, in `docs/plan.md`.
- Recorded no TypeScript (Next.js apps use JavaScript) and Go for
  `scripts/` in `docs/plan.md`.
- Recorded that services and tooling can use different languages, and
  proposed which heavy workloads become Rust engines, in `docs/plan.md`.
- Recorded that `translations` uses machine learning to translate
  documents, written in Python, in `docs/plan.md`.
- Added `docs/design-brief/`: a design brief for an outside designer (product,
  rules, apps and screens, journeys and statuses, design requirements), plus a
  single PDF, `bibliotheca-design-brief.pdf`. The owner stopped work on the
  HTML mock-ups; a designer will do the design from this brief.
- Recorded author approval, identity checks, public pages and free reads in
  `docs/plan.md`.
- Finished the Group B questions and added Group C proposals in
  `docs/plan.md`.
- Recorded fines, badges and progress visibility, and proposed unlimited
  digital books by default, in `docs/plan.md`.
- Agreed unlimited digital books by default and added Group D proposals in
  `docs/plan.md`.
- Finished the Group D questions and added Group E proposals in
  `docs/plan.md`.
- Recorded the 10% added commission, revenue splits and refunds, and added
  Group F proposals, in `docs/plan.md`.
- Finished the Group E and F questions and added data proposals in
  `docs/plan.md`.
- Recorded the account deletion rule and the proposed book tables in
  `docs/plan.md`.
- Agreed PostgreSQL for `books` and added communication proposals in
  `docs/plan.md`.
- Agreed RabbitMQ and added security and privacy proposals in
  `docs/plan.md`.
- Agreed MFA, copy protection and the `audit` service, added
  `services/audit`, and added client proposals in `docs/plan.md`.
- Added the new `membership`, `search` and `translations` folders to the
  service list in `docs/plan.md`.
- Recorded the 11 client apps, separated by audience, in `docs/plan.md`.
- Added `shared` folders under `clients/web`, `clients/mobile` and
  `clients/desktop`.
- Added `docs/mockups.html`, a temporary mock-up of every screen, and
  `docs/system-map.html`, diagrams of the systems, their communication and
  their states.
- Project owner rejected the first mock-up. It was made without the skills in
  `.claude/skills/`; the redesign must use them.
- Redesigned both pages with glass panels and a modern software-product style.
  They now live in `docs/mock-ups/`.

## 2026-12-10

- Added `docs/plan.md` and recorded the chosen technology stack.
- Recorded the microservices, database-per-service, job queue and S3 storage
  decisions in `docs/plan.md`, with a proposed service map.
- Recorded OpenAPI as the API documentation standard in `docs/plan.md`.
- Recorded OpenTelemetry, the Collector, Tempo and the trace propagation rules
  in `docs/plan.md`.
- Recorded the project structure and its open questions in `docs/plan.md`.
- Renamed the service folders to lowercase and recorded the updated service
  list in `docs/plan.md`: `borrow` replaces lending; `books`, `authors` and
  `gateway` are new.
- Recorded the multi-tenant and author account decisions in `docs/plan.md`.
- Recorded separate library catalogues, library and author selling, and the
  expanded service list in `docs/plan.md`.
- Recorded what `files`, `media`, `room`, `video`, `voice`, `notes` and `awards`
  do in `docs/plan.md`.
- Updated the service list in `docs/plan.md` to match the folders: added
  `audio`, `library` and `voice`, renamed `analysis` to `analytics`, and
  removed `author_auth`.
- Recorded that `video` and `voice` stay separate in `docs/plan.md`.
- Moved `services/audio` into `services/media/audio`, and added
  `services/media/video` and `services/reading`.
- Recorded the planning-first decision and a proposed agenda in `docs/plan.md`.
- Recorded the purpose, user and revenue answers in `docs/plan.md`.
- Recorded the main goal, both office types and both subscription types in
  `docs/plan.md`.
- Recorded the reader, library and author triangle, the priority access
  barriers, cross-library search and the membership share in `docs/plan.md`.
- Recorded how libraries register and readers join, with the Group A
  proposals, in `docs/plan.md`.
- Recorded membership-based pricing, branch coverage and family accounts in
  `docs/plan.md`.
- Finished the Group A questions and added Group B proposals in
  `docs/plan.md`.
