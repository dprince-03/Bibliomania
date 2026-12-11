# Bibliotheca

A multi-tenant platform that brings the library closer to people by
connecting readers, libraries and authors. "Bibliotheca" is a working name.

## Current phase: planning

No code is written yet. Every area is planned in depth first.

- `.claude/settings.json` blocks file edits in `services/`, `clients/`,
  `contracts/`, `deploy/`, `infra/` and `scripts/`. Do not work around it
  with shell commands. The owner lifts the block when coding starts.
- The folders under `services/` and `clients/` are an empty skeleton of the
  planned services and apps.
- Git history before 2026-12-10 is an earlier, different project
  ("Bibliomania", Go). Do not take facts or patterns from it.
- Ignore the mock-ups. `docs/plan.md` still mentions `mock-ups/`; those files
  are gone and are not to be recreated.

## Where things are

| File | Purpose |
|---|---|
| `docs/plan.md` | The source of truth: every decision, proposal and open question, by topic |
| `docs/CHANGELOG.md` | One line for every change to the plan |
| `docs/design-brief/` | Brief for the outside designer, drawn from `plan.md` |

Read the relevant section of `docs/plan.md` before answering a question about
the product or the architecture. Do not rely on memory of earlier sessions.

## Recording decisions

`docs/plan.md` is organised in dated sections. Each section can have three
parts:

- **Decisions (chosen by the project owner)**: only what the owner has
  clearly agreed to.
- **Proposed (not agreed)**: Claude's suggestions and anything not yet
  confirmed.
- **Explicitly open questions**.

Rules:

- Never move a proposal into Decisions until the owner agrees to it.
- When a decision replaces an earlier proposal, remove or update the old
  line, so the plan never contradicts itself.
- Every change to the plan gets one line at the top of today's entry in
  `docs/CHANGELOG.md`.
- If a decision changes something the designer relies on, also update
  `docs/design-brief/` and say so.

## Firm rules

These are decided. Check `docs/plan.md` for the full list.

- **No TypeScript anywhere.** Next.js apps are written in JavaScript.
- Languages: Java with Spring Boot for most services, Python for
  `recommendations` and `translations`, Rust for heavy engines, Kotlin for
  mobile, Rust for desktop, Go for `scripts/`.
- Services may use different languages. They share only what is in
  `contracts/`, which must stay language-neutral (OpenAPI, message schemas),
  never code in one language.
- Each service owns its database. No service reads another's database.
- Every API is versioned: REST paths, Kafka events and RabbitMQ jobs.
- Folder names are lowercase.

## Writing style

Match the existing documents:

- Plain, short sentences. Sentence case for headings.
- British spelling (organisation, catalogue, licence).
- Explain a technical term the first time it is used in a document meant for
  the designer.
- No currency symbols: the launch country is not chosen.

## Git

Claude does not stage, commit or force-push; `settings.json` blocks these.
The owner commits. Read-only Git commands are allowed.

## Skills

`.claude/skills/` holds the project's skills. Use them for design, API,
database and documentation work. The owner rejected a mock-up that was made
without them.
