# Plan

## Technology stack (2026-12-10)

### Context

The project restarted from a clean slate on 2026-12-10. Purpose, product
scope and first version are not agreed yet; the stack was chosen first.

### Decisions (chosen by the project owner)

| Area | Choice |
|---|---|
| Backend | Java, Spring Boot |
| Frontend and web app | Next.js, in JavaScript. No TypeScript anywhere in the project |
| Mobile (Android and iOS) | Kotlin |
| Desktop | Rust |
| Core engines, not yet defined | Rust |
| Recommendation system | Python |
| Translations | Python, with machine learning |
| Databases | PostgreSQL, MongoDB |
| Cache | Redis |
| Event streaming | Kafka |
| Job queue and broker | RabbitMQ, run by custom workers |
| File storage | S3-compatible bucket, self-hosted locally |
| Email | Resend |
| Containers | Kubernetes |
| Monitoring and DevOps | Prometheus, Grafana, Sentry, others to be chosen |
| Discoverability | SEO, AEO |
| API documentation | OpenAPI |
| Tracing and telemetry | OpenTelemetry, OpenTelemetry Collector, Grafana Tempo |

### Explicitly open questions

- What the project is for, and which goal wins in a conflict
- Which product comes first, and what its first version includes
- What the Rust core engines do
- Which data goes in MongoDB rather than PostgreSQL
- Mobile and desktop frameworks
- Service boundaries (proposal below, not agreed)
- Which S3-compatible server to use
- The remaining monitoring and DevOps tools

## Architecture (2026-12-10)

### Decisions (chosen by the project owner)

- Microservices.
- Each service has its own database. No service reads another's database.
- A job queue and broker is part of the system.
- Files live in an S3-compatible bucket, hosted locally.

### Proposed service map (not agreed)

Superseded in part by the project structure below.

| Service | Owns | Storage |
|---|---|---|
| Gateway | Routing, rate limits | Redis |
| Identity | Users, roles, login | PostgreSQL |
| Catalogue | Books, authors, editions | MongoDB |
| Lending | Copies, loans, holds, fines | PostgreSQL |
| Media | File records, access rights | PostgreSQL, S3 bucket |
| Store | Stock for sale, orders, payments | PostgreSQL |
| Notification | Email delivery history | PostgreSQL |
| Recommendation | Activity, suggestions | MongoDB |

### Proposed messaging rule (not agreed)

- Kafka: facts several services may care about ("book returned").
- RabbitMQ: one job for one worker ("send this email").

## Observability (2026-12-10)

### Decisions

- Every service sends telemetry to an OpenTelemetry Collector from its first
  version. Traces go to Grafana Tempo, metrics to Prometheus.
- Java services start with the OpenTelemetry Java agent. Python and Rust use
  the OpenTelemetry SDKs.
- Trace context uses the W3C `traceparent` header across HTTP, Kafka and the
  job queue.
- Each outbox row stores `traceparent`, and the publisher restores it.
  Otherwise the published message starts an unrelated trace.
- Traces start at the Gateway, which ignores `traceparent` from public clients.
- Every log line carries the trace ID.
- No personal data in spans or baggage.
- Sentry handles errors only, tagged with the trace ID.
- Local environments sample every trace; production samples fewer.

### Explicitly open questions

- The production sampling rate
- Where logs are stored

## Project structure (2026-12-10)

### Decisions (chosen by the project owner)

- Top level: `clients/`, `contracts/`, `deploy/`, `infra/`, `services/`.
- Clients: `admin`, `desktop`, `mobile`, `web`, divided by audience as listed
  under Clients and design.
- Services: `analytics`, `audit`, `auth`, `authors`, `awards`, `books`,
  `borrow`, `chat`, `email`, `files`, `gateway`, `inventory`, `invoice`,
  `ledger`, `library`, `marketing`, `media`, `membership`, `notes`,
  `notification`, `payments`, `reading`, `recommendations`, `room`, `search`,
  `store`, `support`, `translations`, `users`, `video`, `voice`.
- `media` is one service with two parts, `media/audio` and `media/video`.
- `borrow` covers all lending. There is no separate lending service.
- Folder names are lowercase.
- Each folder under `services/` is a system on its own.

### Explicitly open questions

- How responsibilities divide between `auth` and `users`
- How `Email` differs from `Notification`
- Who uses `Chat`, and for what
- What `library` does
- Which services are built first
- How `deploy/` differs from `infra/`
- Where the Rust engines live

## Tenancy and authors (2026-12-10)

### Decisions (chosen by the project owner)

- The system serves many separate libraries (multi-tenant).
- Authors have their own accounts, so `authors` stays separate from `books`.
- Libraries do not share a book catalogue; each library has its own.
- Libraries and authors both sell in the store.

### Proposed (not agreed)

- One login per person, with memberships and roles per library.
- Shared tables with a tenant ID, enforced by PostgreSQL row-level security.
- An author account is a tenant too, so a book belongs to one library or one
  author.
- An author profile can exist without an account and be claimed later.

### Explicitly open questions

- Which country the platform launches in (decides the payment provider)
- Whether the platform takes a commission on sales

## Service purposes (2026-12-10)

### Decisions (chosen by the project owner)

| Service | Purpose |
|---|---|
| `files` | Records the location of every document and retrieves them for the admin dashboard |
| `media` | Stores and processes audiobooks (`audio/`) and video books (`video/`) |
| `room` | Virtual book clubs for authors and fans |
| `video` | Video calls, for libraries and authors |
| `voice` | Audio calls, for libraries and authors |
| `notes` | Note taking |
| `reading` | Reading progress, which `awards` depends on |
| `awards` | Rewards regular users for daily progress |
| `translations` | Translates documents into other languages with machine learning, written in Python |

`video` and `voice` stay separate, so one failing does not take down the other.

## Planning agenda (2026-12-10)

### Decisions (chosen by the project owner)

- No coding yet. Every area is planned in depth first.

### Proposed order (not agreed)

1. Purpose, users and revenue
2. Features and rules of each service
3. Data owned by each service
4. APIs, events and jobs
5. Security, privacy and moderation
6. Clients and design
7. Rust engines and recommendations
8. Failure handling and testing
9. Infrastructure, delivery and monitoring
10. SEO and AEO
11. Build order

## Purpose, users and revenue (2026-12-10)

### Decisions (chosen by the project owner)

- Users include internal office staff, besides readers, authors, librarians,
  library owners, platform admins and support staff.
- Main goal: bring the library closer to people by connecting readers,
  libraries and authors in a triangle, each with the other two, and opening
  up resources that people cannot easily reach.
- Access barriers that matter most: distance, rarity, cost, disability.
- Language is handled by machine learning; poor internet by offline access.
- Readers can search across all libraries.
- Delivering physical books is left for later.
- The platform takes a share of reader memberships.
- Both the platform and each library have internal offices.
- Subscriptions are paid both by readers to libraries and by libraries to the
  platform.
- Revenue: commission on sales, and library membership subscriptions.
- The launch country is not decided.

### Proposed (not agreed)

- Until a country is chosen: store a currency with every amount, hide the
  payment provider behind one interface, and make tax rules configurable.
- Chat gives each library one shared inbox; `support` handles problems with
  the platform.
- Staff get access by department, and sensitive actions are logged.
- A `search` service indexes every library's public listings.
- Libraries can buy lending licences for authors' books.
- Translating a book needs the rights holder's permission, unless it is
  public domain or openly licensed.

### Explicitly open questions

## Group A: gateway, auth, users, library (2026-12-10)

### Decisions (chosen by the project owner)

- A library registers itself with a form: number of branches, location, and
  copies of its government registration documents as proof that it exists.
- A library holds a platform licence, monthly or yearly by subscription.
- A library's subscription price depends on its number of memberships, not
  its branches.
- One membership covers all of that library's branches.
- Free and sponsored members do not count towards a library's price.
- Each library chooses whether a family shares one membership.
- The age at which a child's account becomes their own follows the law of
  their country.
- Children can have accounts, linked to a family account. Parents can see
  what their children read.
- A reader searches from their dashboard, sees libraries nearby, and chooses
  which to join. A reader can hold memberships with several libraries.

### Proposed (not agreed)

- Users owns the person. Library owns the organisation, its branches and its
  staff. Membership owns plans, members and renewals.
- Verification (documents) and licence (subscription) are separate statuses.
- A library pays after approval, not before.
- A lapsed licence gets a 14-day grace period, then blocks new loans, sales
  and members. Existing loans and purchases are unaffected.
- Documents are private, encrypted, malware-scanned, and visible only to the
  verification office.
- Member prices come in bands, counting active members only.
- Users owns family links. A child can see that a parent can see their
  reading; private notes stay private.
- Children cannot message or call adults outside the family by default, and
  purchases need a parent's approval.
- Staff tokens are tied to one library. Reader tokens are not, so a reader
  sees their own records across every library.

## Group B: books, authors, files, media, search (2026-12-10)

### Decisions (chosen by the project owner, 2026-12-11)

- An author's book needs platform approval before publication.
- Anyone can join as an author, after an identity check.
- Visitors without an account can see book, author and library pages, and can
  search.
- A free account gets three free reads within one 21-day period. Only books
  whose author or library opts in are included.

### Proposed (not agreed)

- A book has one or more formats (print, e-book, audiobook, video book).
  Borrow owns the loanable copies.
- Every book carries a rights record, age rating and accessibility details.
- Librarians add books by ISBN lookup, bulk import (CSV, MARC) or by hand.
- Withdrawing a book stops new loans and sales; existing ones are unaffected.
- A copyright complaint can hide a book while moderation reviews it.
- Authors can publish under a pen name; only verification sees the legal name.
- Files asks the owning service before issuing a short-lived link.
- Author checks come in stages: email, phone and MFA to join; ID and selfie
  before the first book; bank and tax details before the first payout.
- An outside provider runs the ID check. We store the result, not the ID.
- Each book also gets an authorship check: a signed declaration and a
  plagiarism scan, since an ID does not prove who wrote a book.
- Search groups results by ISBN and shows which libraries have the book.

## Group C: borrow, reading, notes, awards (2026-12-11)

### Decisions (chosen by the project owner)

- Libraries can charge late fines.
- Awards are badges only.
- Librarians can see their members' reading progress.
- Digital books are unlimited by default: members open them with no loan.
  Loans exist only where the author or rights holder sets a limit.

### Proposed (not agreed)

- Each library sets its own loan rules; the platform supplies defaults:
  14-day print loans, 5 books at once, 2 renewals, 3 days to collect a hold.
- Holds are first come, first served. A book with a hold cannot be renewed.
- A digital loan ends automatically.
- Offline reading works with or without a loan.
- Fines are capped at the book's price, never charged to children, and the
  platform takes no share.
- Librarians see progress only for their own library's books, never notes,
  and readers are told.
- Borrow's database guarantees a copy has only one active loan.
- Reading syncs progress across devices and publishes a daily summary.
- Notes are private by default and kept after a loan ends.
- A daily goal earns awards. Children are left out of public rankings.

## Group D: chat, room, video, voice, notification, email, support (2026-12-11)

### Decisions (chosen by the project owner)

- Readers can message each other privately.
- Readers, libraries and authors can all create rooms, including private
  rooms such as student groups.
- Libraries and authors start calls; readers request one.

### Proposed (not agreed)

- Chat carries reader-library, reader-author and library-author
  conversations, and the messages inside rooms.
- Authors choose who can message them.
- A first message from a stranger arrives as a request. Adults cannot message
  children outside their family.
- A child needs a parent's approval to create or join a room.
- Moderators read private messages only when someone reports them.
- Rooms have a current book, a schedule, moderators, and discussion by
  chapter that hides spoilers.
- Video and voice cover private calls, room sessions and live events.
  Recording needs everyone's consent.
- Notification picks the channel (in-app, push, email) and respects
  preferences and quiet hours. Email only sends.
- Urgent and bulk messages use separate queues.
- Support routes tickets to the right office and owns reports of abuse.

## Group E: store, inventory, payments, invoice, ledger, marketing (2026-12-11)

### Decisions (chosen by the project owner)

- The platform earns 10% on every book sold, membership sold and donation.
  It is added on top of the seller's price and paid by the customer: a book
  priced 1,000 costs 1,100.
- The seller's price can be split between library and author by agreement.
- Digital books can be refunded within 7 days if less than 10% was read.
- Printed books are collected from a branch for now.
- The seller's share covers the payment provider's fee.
- Libraries and authors can both receive donations.

### Proposed (not agreed)

- One checkout becomes one order per seller.
- Authors sell digital books only until delivery is added.
- Customers see the full price, including the 10%, from the start.
- A refund returns the 10% too.
- Both sides accept a split agreement. Each order saves a copy of the split,
  so later changes do not affect past sales.
- Money is stored as whole numbers in the currency's smallest unit.
- Digital purchases start on the website, because app stores charge
  commission on digital sales inside mobile apps.
- Checkout holds stock for 15 minutes.
- Payments owns one-off payments, both subscriptions, refunds and payouts.
  It never stores card details.
- The ledger is double-entry and append-only.
- Invoices have sequential numbers and are stored through Files.
- Whoever creates a discount pays for it.

### Explicitly open questions

- Whether the 10% applies to lending licences sold to libraries

## Group F: analytics, recommendations (2026-12-11)

### Decisions (chosen by the project owner)

- Authors see totals only, never individual readers.

### Proposed (not agreed)

- Analytics only listens to events. Readers, authors, libraries and the
  platform each get their own dashboard.
- Recommendations favour books from the reader's own libraries, explain each
  suggestion, and label paid placements.
- Children only get age-appropriate suggestions.

## Data (2026-12-11)

### Decisions (chosen by the project owner)

- `books` uses PostgreSQL instead of the MongoDB proposed earlier, because
  approvals, rights and library isolation need strict rules. Flexible fields
  use JSONB.
- Account deletion waits 30 days, then erases personal data. Financial
  records stay as long as the law requires, without the profile.

### Proposed (not agreed)

| Database | Services |
|---|---|
| PostgreSQL | auth, users, library (with PostGIS), books, authors, files, media, borrow, awards, room, video, voice, email, support, store, inventory, payments, invoice, ledger, marketing, analytics, audit |
| MongoDB | chat, notes, reading, notification, recommendations |
| Redis | gateway |
| Tantivy index | search |

- Every record has a UUIDv7 ID and UTC timestamps. Library-owned records also
  carry a tenant ID.
- Services that publish events have an outbox table, and services that
  consume them record processed event IDs.
- `books` stores details only. The file itself is in the S3 bucket, its
  address is in `files`, and `books` keeps the file ID.
- `books` tables: `books`, `book_formats`, `book_contributors`,
  `book_rights`, `book_approvals`. ISBN belongs to a format, not a book,
  because each format has its own.

## Communication (2026-12-11)

Diagrams of every system, flow and state: `mock-ups/system-map.html`.

### Decisions (chosen by the project owner)

- RabbitMQ is the job queue.
- Every API is versioned: REST paths, Kafka events and RabbitMQ jobs.

### Proposed (not agreed)

- REST versions go in the path, such as `/v1/loans`. Event and job versions
  go at the end of the name, such as `borrow.loan.started.v1`.
- A new version is made only for a breaking change. Adding an optional field
  is not breaking and keeps the version.
- When a version changes, the old one keeps working for at least 6 months
  and is marked deprecated. Responses carry `Deprecation` and `Sunset`
  headers, and the Gateway logs who still calls it.
- A publisher sends both versions of an event until every listener has moved
  to the new one.
- Kafka events and RabbitMQ jobs are defined in Protobuf, in `contracts/`.
  REST stays OpenAPI with JSON.
- Protobuf packages carry the version, such as `bibliotheca.borrow.v1`.
- CI runs `buf lint` and `buf breaking` on every change to `contracts/`, so a
  breaking change without a new version fails.
- Removed Protobuf fields are marked `reserved`; field numbers are never
  reused. Money and other fields where 0 means something use `optional`.
- REST when the caller needs an answer now; Kafka for facts that have
  happened; RabbitMQ for one job done by one worker.
- Event names follow `service.thing.happened.v1`, such as
  `borrow.loan.started.v1`.
- Events carry IDs, not personal data, so erasing an account does not mean
  rewriting Kafka's history.
- Failed jobs retry with growing delays, then move to a dead-letter queue
  that alerts staff.
- REST: 2-second default timeout, idempotency keys on
  payments and orders, RFC 9457 errors, cursor pagination.

| Event | From | Main listeners |
|---|---|---|
| Account registered | auth | users, notification |
| Account suspended or deleted, family link changed | users | every service holding personal data |
| Library approved, licence lapsed | library | borrow, store, search, notification |
| Membership started or ended | library | borrow, analytics, notification |
| Book published or withdrawn | books | search, borrow, store, recommendations |
| Loan started, book returned, hold ready | borrow | notification, search, analytics |
| Daily reading completed | reading | awards, analytics, recommendations |
| Payment succeeded, failed or refunded | payments | store, library, ledger, invoice |
| Order completed | store | inventory, analytics, recommendations |
| Content reported | support | notification |

## Security and privacy (2026-12-11)

### Decisions (chosen by the project owner)

- MFA is required for staff, library owners, librarians and authors, and
  optional for readers.
- Authors choose whether their books are copy-protected. Protected books open
  on up to 5 devices per reader.
- An `audit` service keeps an append-only record of sensitive actions.

### Proposed (not agreed)

- Passwords hashed with Argon2id. Access tokens last 10 minutes; refresh
  tokens change on every use.
- Every service checks role and ownership, and denies by default. The Gateway
  check is never the only one.
- Services authenticate to each other, and Kubernetes allows only the
  connections each one needs.
- Protected books are encrypted with Readium LCP.
- Uploads are checked for type and size and virus-scanned before use.
- Secrets never go in Git.
- Moderation: report, review, then warn, hide, suspend or ban, with one appeal
  to a different reviewer.
- Users can download their data. Support access to a library's data is
  approved, time-limited and logged.

## Clients and design (2026-12-11)

### Decisions (chosen by the project owner)

- Design is handed to an outside designer, using `design-brief/`. The HTML
  mock-ups are no longer being worked on; they stay only as a rough reference.

- Clients are separated by audience, as 11 apps: `admin`; `web/main`,
  `web/user`, `web/library`, `web/author`; and `user`, `library` and `author`
  apps under both `mobile` and `desktop`.
- `web/main` is the company's website and marketing site.
- Readers, libraries and authors can each do the same things on every device.
- Readers' notes work on the web, tablets and wide folding phones.
- `web`, `mobile` and `desktop` each have a `shared` folder.
- The look is warm like an old library, but modern. The
  interface uses glass panels and a modern software-product style. Mock-up:
  `mock-ups/mockups.html`.

### Proposed (not agreed)

- One login works across every app.
- One set of design tokens covers colours, type and spacing in every client.
- Every screen meets WCAG 2.2 AA.
- The book reader offers light, dark and sepia themes, adjustable text, a
  dyslexia-friendly font and read-aloud.

### Explicitly open questions

- How to sell inside mobile apps, where app store fees may exceed the 10%

## Heavy workloads and Rust engines (2026-12-11)

### Decisions (chosen by the project owner)

- A service can be written in any language. Services share only what is in
  `contracts/`.
- Tooling outside `services/` can use another language, such as Go.
- `scripts/` is written in Go.
- No TypeScript anywhere in the project.

### Proposed (not agreed)

- Rust engines, each run as a RabbitMQ worker so bursts form a queue instead
  of a spike:
  - `media`: converts audio and video for streaming. ffmpeg does the
    conversion; Rust controls it and packages the output.
  - `search`: indexing and queries, built on Tantivy.
  - The similar-text check for authorship, run when a book is submitted.
  - `files`: type checks, virus scans, reading EPUB and PDF files, and
    Readium LCP encryption.
  - Bulk catalogue import from CSV and MARC files.
- Calls (`video`, `voice`) use an existing media server, such as LiveKit or
  mediasoup, instead of one built in-house.
- The Gateway starts with an existing proxy, such as Envoy. Rust (Pingora)
  only if that proves too slow.
- `chat` stays in Java, using virtual threads for many open connections.
- `translations`, `recommendations` and read-aloud stay in Python; their load
  is on graphics processors, not the main processors.
