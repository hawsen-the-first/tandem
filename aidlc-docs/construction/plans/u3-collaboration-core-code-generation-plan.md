# Code Generation Plan: U3 Collaboration core

**This plan is the single source of truth for U3 code generation.**
- Part 2 executes it step by step. Each box is ticked as soon as its step is done, and each story is ticked once its
  functionality is implemented.
- No step is skipped, reordered or extended without updating this plan and saying so in the pull request.

**Workspace root.**
- Application code goes at the repository root, never in `aidlc-docs/`.
- A Markdown summary for each pull request goes in `aidlc-docs/construction/u3-collaboration-core/code/`.

**Project type.** Greenfield and multi-unit. The structure follows the architecture (`unit-of-work.md` §4), not
`src/{unit}`. U1 and U2 code exist and are modified in place: no `_new` or `_v2` files.

## 1. Unit context

### Stories implemented (23)
| Area | Stories |
|---|---|
| Sessions | US-3.1 create a session, US-3.3 managed folder workspace, US-3.4 add members, US-3.5 visibility and isolation, US-3.7 overview, US-3.8 ownership transfer and admin management |
| Conversation | US-5.1 threads, US-5.2 chat channel, US-5.3 replies, US-5.4 references, US-5.5 uploads, US-5.6 thread status |
| Approvals | US-7.1 approve, US-7.2 who and when, US-7.3 revoke |
| Lifecycle | US-11.4 end a session, US-11.6 read-only once ended or archived |
| Awareness | US-12.1 mentions, US-12.2 needs me, US-12.3 presence and unread, US-12.4 reminder settings |
| Safety | US-13.1 limits, US-13.2 safe display |

Stories touched by this unit's design but **not** built here:
- US-11.7 and US-11.8, the closing summary and follow-up session (U4).
- Repository workspaces (U5).
- Plan and task notifications (U6).

### Inputs (all approved)
- **Functional design** (`functional-design/`): entities, BR-22 to BR-34, the logic model with its hooks table, and
  the frontend components.
- **NFR requirements** (`nfr-requirements/`): SC-7 to US-8, and T16 to T24.
- **NFR design** (`nfr-design/`): 14 patterns, LC-35 to LC-46, and assumptions D1 to D5.
- U1 and U2 artifacts and code stand, except where §4 of the logical components says they change.

### Dependencies on other units
- **From U1:** identity, roles and the admin check, the vault, the audit writer, the outbox and job queue, the
  worker, the request pipeline and rate limiter, the WebSocket endpoint, the web shell, and shared components.
- **From U2:** the `outbound` client (for the S3 adapter) and the circuit breaker pattern.
- **Interfaces U3 leaves for later units:**
  - the access decision (LC-36), used by every later unit's routes;
  - the session event store (LC-35), for agent and task events;
  - the hooks `DependencyCheck` (U6), `WorkspaceChangeCheck` (U5) and `AgreedContext` (U4, binding through
    BR-27.8);
  - the `BlobStore` port (LC-39), for U6 artifacts.

### Entities owned
- **Sessions:** Session, Membership, Workspace (managed folder).
- **Conversation:** Channel, Thread, Message, Attachment, Upload, Reference, Mention.
- **Approvals and reading:** Approval, ReadPosition, Notification.
- **Settings:** reminder settings (instance and session) and upload retention.
- **Events:** SessionEvent.

### Decisions fixed for generation (confirm or correct at approval)
- **G1, seven pull requests by layer** (§4), each merged before the next starts. U3 is about twice the size of U2,
  so the web work is split in two.
- **G2, new crate `blobstore`** for LC-39, holding the port, both adapters and the contract suite.
  - **Streaming encryption.** The chunked AES-256-GCM format goes in the existing `vault` crate as a `stream`
    module, so all cryptography stays in one crate.
  - **Pure rules** live in `core`: the access table, the thread and approval state machines, the limits, mention
    parsing, business days and the session lifecycle.
- **G3, S3 client.** It must send every request through `outbound`, as BR-19 and SE-36 require. Step 12 tries
  candidates in this order and records the outcome in the PR summary:
  1. `object_store` with a custom HTTP connector built on `outbound`;
  2. `aws-sdk-s3` with a custom HTTP client;
  3. a small signed-request client of our own (SigV4, with only the five calls the port needs).
- **G4, a streaming mode for `outbound`.** Its 1 MiB response cap and 15 s total timeout suit configuration tests,
  not file transfer. Step 11 adds a streaming request mode, which only the blob store may use:
  - bodies are streamed with no size cap, bounded by the caller;
  - a 5 s connect timeout and a 30 s idle timeout;
  - the address and redirect rules are unchanged.
- **G5, the skeleton chat is retired.**
  - Migration 0006 moves every skeleton chat session into a U3 session with a chat channel, keeping its messages.
    The skeleton creator becomes the owner, and the session is open.
  - The skeleton routes, pages, store code and `MockAgentReply` job are removed. Until U4, no agent replies to
    messages; the hooks table already says author kind `agent` is never written in U3.
  - `skeleton.spec.ts` is replaced by the U3 end-to-end scenarios.
- **G6, `pg_trgm`.** It is a trusted extension (PostgreSQL 13 and later), so the database owner can create it in
  migration 0006 without a superuser. If creating it fails, the migration stops with an error that names the
  extension. The development stack and CI already use PostgreSQL 16.
- **G7, audit names.** The functional design's `settings.updated` is the existing U1 event `settings.changed`, with
  the new fields in its before and after values. That adds 13 new event types, so the catalogue test moves from 28
  to 41.
- **G8, test boundaries.**
  - **S3 contract tests** run against a MinIO container through `testcontainers`. They run in CI and are skipped
    locally when Docker is unavailable, as the PostgreSQL tests already are.
  - **Gateway tests** use a fake listener that can drop, reorder and duplicate notifications.
  - **Delivery latency** (PF-10, T24) is checked by Playwright with two browser contexts.
- **G9, verification for each pull request:**
  - **Rust:** format, clippy with `-D warnings`, tests, `cargo deny`, `cargo audit`, `cargo machete` and
    `just sqlx-check`.
  - **Web:** lint, format, types, tests, build and `check:api`.
  - **End to end:** the full suite from pull request 7, and a smoke run of the existing suite after pull requests 5
    and 6.

## 2. Risks
| ID | Risk | Mitigation |
|---|---|---|
| R1 | The S3 SDK cannot be routed through `outbound` | Fallback order in G3; the outbound lint fails the build if any other HTTP client appears (step 12) |
| R2 | The per-session sequence counter serialises writers in a busy session | D1 measured in the step 29 load test (30 writers, one session); a session holds the row lock only inside the short write transaction |
| R3 | `NOTIFY` is delivered only after commit and may arrive out of order across sessions | Delivery is ordered per session by sequence from the table, never by notification order; fake-listener tests reorder and duplicate (step 33) |
| R4 | A crash between the blob temporary write and the database commit leaves orphans | Write order (temporary put, then commit, then promote) and the orphan sweep (steps 22, 26); crash tests at each point |
| R5 | The skeleton data migration loses or duplicates messages | Migration tests with seeded skeleton rows that check counts, order and authors, plus a down migration that restores the skeleton tables (step 15) |
| R6 | Trusted Types breaks a third-party library | Enforced in development and the end-to-end suite from pull request 6; libraries are checked for `innerHTML` before adoption, and `highlight.js` output is rendered as spans, never as HTML (step 39) |
| R7 | The access cache keeps stale access after a membership change | Cleared by the change's own event before any later event is delivered, with a 60 s backstop. Tests remove a member mid-stream and assert that no later event reaches them (step 33) |
| R8 | The audit catalogue test is pinned at 28 types | Updated to 41 in the same step that adds the types (step 6) |
| R9 | Large web surface | Shared components and the realtime client are written first (steps 38 to 40), then pages are built by separate agents under review, as in U1 and U2 |
| R10 | Playwright latency checks are flaky on shared CI runners | p95 is measured over 50 messages against the 500 ms target, with one retry. The histogram in the smoke performance test is the backstop (step 49) |

## 3. Code layout added or changed in U3
```text
crates/core/src/       collab/ (session, membership, access, thread, approval, message, mention, reference, upload,
                       lifecycle, business_days, limits), audit and job extended; chat.rs removed
crates/vault/src/      stream.rs (chunked AES-256-GCM, version header), `upload` purpose
crates/outbound/src/   streaming request mode (G4)
crates/blobstore/      port, local.rs, s3.rs, breaker wrapper, contract suite
crates/config/src/     blob store and S3 settings
crates/ports/src/      collaboration repositories, event store, blob store re-export
crates/store-postgres/ migrations/0006_collaboration.*, sessions, threads, messages, uploads, approvals, reads,
                       notifications, session_events, reminders; chat.rs removed
crates/app/src/        collab/ (access LC-36, service LC-42, uploads LC-40, reminders LC-43, sweeps LC-44, hooks);
                       chat.rs removed; testing extended
apps/api/src/          routes/sessions.rs, threads.rs, messages.rs, uploads.rs, notifications.rs, admin_sessions.rs;
                       extract/session.rs; gateway/ (LC-37), presence.rs (LC-38), limiter (LC-41); chat.rs removed
apps/worker, apps/cli  reminder loop, sweep jobs, rekey covers uploads
web/src/realtime/      LC-46: socket, resume, batching, cache sync
web/src/markdown/      LC-45: MarkdownView, schema.ts, highlight
web/src/pages/sessions/ list, layout, overview, channel, settings, end; pages/notifications; pages/admin/sessions
web/src/components/    collab/ (Composer, pickers, UploadQueue, MessageItem, StatusBadge reuse, dialogs)
web/e2e/               sessions, conversation, approvals, uploads, notifications, isolation, delivery
```

## 4. Pull requests
| PR | Steps | Contents |
|---|---|---|
| 1 | 1 to 10 | Domain types and rules, audit and jobs, settings, streaming encryption |
| 2 | 11 to 14 | The outbound streaming mode, the `blobstore` crate with both adapters, and the contract suite |
| 3 | 15 to 20 | Migration 0006, repositories, the event store, and in-memory fakes |
| 4 | 21 to 30 | Access, the collaboration service, the upload pipeline, reminders, sweeps, the worker and the CLI |
| 5 | 31 to 37 | API routes, extractors, the gateway, presence, limits, OpenAPI, and the access matrix |
| 6 | 38 to 44 | Web foundations, realtime client, Markdown, session list, layout, channel and composer |
| 7 | 45 to 52 | Approvals, members, settings, notifications and admin web screens; accessibility, end to end, documentation and close-out |

## 5. Steps

### Pull request 1: domain, settings, encryption
- [ ] **Step 1 - Workspace.** Add the `blobstore` crate as an empty library with the shared lints and manifest.
  Register it in `Cargo.toml`, the README layout and the crate list in `docs/development.md`.
- [ ] **Step 2 - `core`: ids and session rules.**
  - Ids: `SessionId`, `ChannelId`, `ThreadId`, `MessageId`, `UploadId`, `ApprovalId` and `NotificationId`.
  - `Session` with visibility (open or private), its state machine (active, ended and archived, never reopened)
    and title and prompt validation.
  - `Membership` with roles (owner or member). The membership rules: any member adds, owner or admin removes,
    ownership transfer, and the owner cannot leave without transferring.
  - `Workspace` status.
  - Table-driven tests. *BR-22, BR-30; US-3.1, 3.3, 3.4, 3.8, 11.4, 11.6.*
- [ ] **Step 3 - `core`: the access table (LC-36 pure core).**
  - `decide(actor, session facts, need)` returns read, quiet read, write, manage or not found, for each role,
    visibility and state, including an admin acting as manager.
  - Exhaustive tests over every combination. *BR-23; US-3.5; MT-13.*
- [ ] **Step 4 - `core`: threads, messages and approvals.**
  - Thread status and its transitions.
  - Approval and revocation rules, including that a required outcome summary takes precedence as agreed context
    (BR-27.8).
  - Message limits: 20,000 characters, one level of replies, and the edit and delete placeholders.
  - Mention parsing and candidate ordering (BR-25.8). Reference kinds, with `artifact` and `workspace_file` refused.
  - Tests. *BR-24, BR-25, BR-27; US-5.1, 5.3, 5.4, 5.6, 7.1 to 7.3, 12.1.*
- [ ] **Step 5 - `core`: uploads, limits and business days.**
  - Upload limits: 25 MiB per file, 10 files per message and 2 GiB per session. The upload states, including
    `expired`.
  - The inline image allow-list.
  - The business-day function: 24 hours counted on working days, in the instance time zone (`chrono-tz`).
  - The three-level reminder period resolution (built-in, instance, session).
  - Tests, including time zone and weekend tables. *BR-26, BR-31; US-5.5, 12.4, 13.1.*
- [ ] **Step 6 - `core`: audit, jobs and permissions.**
  - Add the 13 audit event types (G7) and move the catalogue test from 28 to 41.
  - Add the job kinds `remove_workspace`, `recompute_reminders`, `discard_pending_uploads`,
    `prune_session_events`, `prune_notifications`, `expire_uploads` and `sweep_blob_orphans`. Remove
    `MockAgentReply` (G5).
  - Add permission actions for session administration (admin, full scope). *BR-34.*
- [ ] **Step 7 - `core`: instance settings.** Add the reminder period, time zone and upload retention (1 day up to
  "keep forever", default 180 days) to the settings model, with validation. *US-12.4; RL-18.*
- [ ] **Step 8 - `config`: blob store settings.**
  - `TANDEM_DATA_DIR`, `TANDEM_BLOB_STORE` (`local` or `s3`) and the S3 settings, with keys read from `_FILE`
    paths by preference.
  - Startup validation: S3 settings are required when the store is `s3`, and the endpoint must pass the outbound
    URL rules.
  - Tests. *T16; SE-36.*
- [ ] **Step 9 - `vault`: streaming encryption.**
  - The `stream` module: a version byte, a nonce prefix, 64 KiB AES-256-GCM chunks with a counter and a final-chunk
    flag, and an encryptor and decryptor that work on async streams.
  - The `upload` purpose for sealing data keys.
  - Tests: round trip at sizes on and around chunk boundaries, and rejection of truncation, reordering, a flipped
    bit, a missing final chunk and an unknown version. *T17; SE-29; RL-13.*
- [ ] **Step 10 - Pull request 1 verification and summary.** Run all gates and write
  `code/pr1-foundations-summary.md`. Open pull request 1.

### Pull request 2: outbound streaming and the blob store
- [ ] **Step 11 - `outbound`: streaming mode (G4).**
  - A streaming request builder, restricted by visibility and lint to `blobstore`, that streams request and response
    bodies. It uses a 5 s connect timeout and a 30 s idle timeout, with the address and redirect rules unchanged.
  - Mock server tests: a large body, a stalled server, and a refused address.
- [ ] **Step 12 - `blobstore`: port, adapters and breaker (LC-39).**
  - The port: `put_temp`, `promote`, `get`, `delete`, `head` and `health`, all streaming.
  - `LocalBlobStore`: the `uploads/{session}/{id}` layout, temporary writes in `tmp/` and an atomic rename.
  - `S3BlobStore`, using the client chosen under G3.
  - The circuit breaker: it opens after 5 failures in 30 s and stays open for 30 s. Timeouts, with retries for
    idempotent calls only.
  - Metrics hooks. *T16; RL-12, RL-17; AV-8.*
- [ ] **Step 13 - Contract suite.** One suite runs against the local adapter (a temporary directory) and against S3
  (MinIO through `testcontainers`). It covers put, promote, get, delete, head, missing keys, partial writes, the
  breaker opening and closing, and health. *MT-17.*
- [ ] **Step 14 - Pull request 2 verification and summary.** Run all gates and write
  `code/pr2-blob-store-summary.md`. Open pull request 2.

### Pull request 3: persistence
- [ ] **Step 15 - Migration 0006 (reversible).**
  - **Tables:** `sessions` (with `next_seq`, visibility, state and reserved U4 fields), `memberships`,
    `workspaces`, `channels`, `threads` (with `remind_at` and the reminder override), `messages`, `attachments`,
    `uploads` (with the sealed data key, state and sizes), `references`, `mentions`, `approvals`,
    `read_positions`, `notifications` and `session_events` (keyed by session and sequence).
  - **Indexes:** a `pg_trgm` index on titles (G6), a partial index on `remind_at` for open and reopened threads,
    and a quota sum per session.
  - **Skeleton data** moves as in G5, and the skeleton tables are dropped.
  - **Grants** for the application role (SE-26).
  - A down migration that restores the skeleton tables and data. The schema version expectation moves to 6.
  - *T22; R5.*
- [ ] **Step 16 - `store-postgres`: event store (LC-35).**
  - `append(tx, session, kind, data)` allocates the sequence with `UPDATE … RETURNING` (D1) and sends
    `NOTIFY tandem_session_events` with the session and sequence, which PostgreSQL delivers after commit.
  - `read_after`, `oldest_retained` and pruning.
- [ ] **Step 17 - `store-postgres`: collaboration repositories.**
  - Sessions and the session list ("My sessions", "Other sessions", archived, search).
  - Memberships, workspaces, threads and messages, with `before` and `after` paging.
  - Uploads, with data keys sealed and opened through the vault and bound to the row.
  - References, mentions, approvals, read positions and unread counts, notifications, and the reminder due query
    (`SKIP LOCKED`).
  - The quota sum under the session row lock. Regenerate `.sqlx`.
- [ ] **Step 18 - `ports`: traits and in-memory fakes.** Repository traits and `Tx` accessors, with matching fakes
  in `app::testing`, including sequence allocation, the quota lock and the due-reminder query.
- [ ] **Step 19 - PostgreSQL integration tests.**
  - The migration up and down, with skeleton data (R5).
  - Concurrent appends to one session give gap-free sequences.
  - Two workers never take the same due reminder.
  - Two concurrent uploads cannot both pass the quota.
  - Grants: the application role cannot touch the audit table.
  - Vault round trip for upload keys.
- [ ] **Step 20 - Pull request 3 verification and summary.** Run all gates and write
  `code/pr3-persistence-summary.md`. Open pull request 3.

### Pull request 4: application, worker, CLI
- [ ] **Step 21 - `app`: session access (LC-36).** `access(user, session, need)` over the core table and the
  repositories, and the scoped child lookups, so that another session's ids read as "not found". Tests with the
  fakes. *BR-23; SE-27.*
- [ ] **Step 22 - `app`: upload pipeline (LC-40).**
  - The upload path: size guard, hasher, type sniffer (`infer`), streaming encryption, a temporary put, the row
    insert and quota check in one transaction, then promote.
  - The download path, which verifies every chunk.
  - Failure paths at each step, with crash tests (R4). *BR-26; T17 to T19; SE-29 to SE-31; RL-12, RL-13.*
- [ ] **Step 23 - `app`: collaboration service, sessions and membership (LC-42).**
  - Use cases: create a session (with its workspace and chat channel), update, change visibility (owner or admin,
    audited and posted as a system message, BR-23.1), add and remove members, transfer ownership, an admin joining,
    and leaving.
  - Each runs in one transaction with its session event and audit entry. The access cache events (§1 of the
    patterns) are emitted. *US-3.1, 3.3, 3.4, 3.5, 3.8.*
- [ ] **Step 24 - `app`: threads, messages, references and mentions.**
  - Create a thread and change its status. Post, edit and delete messages, and reply one level deep.
  - Attach uploads, resolve references, and resolve mentions with the "add them as a member?" outcome.
  - Notifications for mentions. *US-5.1 to 5.6, 12.1.*
- [ ] **Step 25 - `app`: approvals and lifecycle.**
  - Approve with a required outcome summary, and revoke with an optional reason. `agreed_context(thread)` is
    implemented and tested (BR-27.8).
  - End, archive and unarchive, with read-only enforcement in every write use case. Workspace removal is queued, and
    the `DependencyCheck` and `WorkspaceChangeCheck` hooks return none.
  - "Needs me" notifications. *US-7.1 to 7.3, 11.4, 11.6, 12.2.*
- [ ] **Step 26 - `app`: reminders and sweeps (LC-43, LC-44).**
  - The reminder scheduler: due threads, notification, and the next `remind_at`. Recompute when a period setting
    changes.
  - Job handlers for workspace removal (retried, never ignored), pending-upload discard, event and notification
    pruning, upload expiry and the orphan sweep. Each works in batches of 500 with a time budget.
  - Tests. *BR-31, BR-30.4; RL-14, RL-18; US-12.2, 12.4.*
- [ ] **Step 27 - `app`: read positions and unread.** Mark read, unread counts per channel, and quiet readers who
  produce no unread or notifications (BR-32). *US-12.3.*
- [ ] **Step 28 - `worker` and `cli`.**
  - The worker registers the new handlers, runs the reminder loop every 5 minutes, and schedules the daily and hourly
    sweeps.
  - `vault rekey` rewraps upload data keys in the same transaction.
  - Tests: an upload opens after a rekey with only the new key, and a due reminder is sent once through the real
    loops.
- [ ] **Step 29 - Concurrency and load tests.**
  - The guard table in §11 of the patterns, one test for each row.
  - A load test of 30 writers in one session, measuring sequence contention for D1 and R2.
- [ ] **Step 30 - Pull request 4 verification and summary.** Run all gates and write
  `code/pr4-application-summary.md`. Open pull request 4.

### Pull request 5: API and gateway
- [ ] **Step 31 - Extractors and routes: sessions, members and lifecycle.**
  - The extractors `SessionRead`, `SessionWrite` and `SessionManage`.
  - Session list, create, read, update and overview. Members, owner, end, archive and unarchive. Search.
    `GET /api/admin/sessions`.
  - Remove the skeleton chat routes. *US-3.1, 3.4, 3.5, 3.7, 3.8, 11.4, 11.6.*
- [ ] **Step 32 - Routes: threads, messages, approvals, uploads, reads and notifications.**
  - Threads, plus messages with `before` and `after` paging, edit and delete, and approvals and revoke.
  - Uploads: a streaming multipart route with the body limit, and downloads with the SE-30 headers (attachment
    disposition, `nosniff`, and inline only for allowed images).
  - Read positions, and notifications with marking them read.
  - *US-5.1 to 5.6, 7.1 to 7.3, 12.1 to 12.3, 13.1.*
- [ ] **Step 33 - Session gateway (LC-37).** This replaces the skeleton event hub.
  - Subscriptions per session, and a per-user channel for notifications (D3).
  - Listening on `tandem_session_events`, with reads from the event store and resume by sequence.
  - The access cache, cleared by events, with a 60 s backstop.
  - Listener reconnect and catch-up, polling every 5 s while disconnected, and "reload" past the replay window.
  - Limits: 10 connections per user, frame limits, a 30 s ping, and a 256-event send queue.
  - Tests with the fake listener (R3, R7). *BR-29; SE-28, SE-33; RL-15; AV-10.*
- [ ] **Step 34 - Presence (LC-38).** Local state, peer announcements on `tandem_presence` every 60 s, a peer
  dropped after 150 s of silence, and `presence.changed` sent to members only. Tests with two gateway instances.
  *BR-32.3; US-12.3.*
- [ ] **Step 35 - Pipeline, limits, health and OpenAPI.**
  - The per-user limiter (LC-41) with its four buckets, and `Retry-After` on refusal.
  - The blob store check in `/readyz`, reported as degraded without failing readiness. Metrics (OB-7, OB-8).
  - `require-trusted-types-for 'script'` added to the CSP.
  - All routes registered and annotated, the pinned route lists updated, and `apps/api/openapi.json` and the web
    types regenerated. *SE-32; AV-8; MT-12.*
- [ ] **Step 36 - API tests.**
  - The generated access matrix (endpoint or event, by actor role, visibility and state) with Docker PostgreSQL
    (MT-13).
  - Anonymous access and CSRF. Private sessions answer "not found" to non-members.
  - Upload limits, quota, the headers, and a blob store outage giving 503 with the agreed text.
  - Rate limits, and audit entries with the admin flag.
  - The gateway end to end over a real socket.
- [ ] **Step 37 - Pull request 5 verification and summary.** Run all gates and a smoke run of the existing end-to-end
  suite (the skeleton spec is removed here). Write `code/pr5-api-gateway-summary.md` and open pull request 5.

### Pull request 6: web foundations and the conversation
- [ ] **Step 38 - Realtime client (LC-46).**
  - Replace `eventsClient` and `useEvents` with one socket per tab, reconnect with backoff, and resume by sequence.
  - A 50 ms batch window for `after` fetches, events applied to TanStack Query caches, and duplicates ignored by
    sequence.
  - Presence pings on input, at most one per 30 s.
  - Tests with a fake socket.
- [ ] **Step 39 - Markdown (LC-45).**
  - `MarkdownView` built on `react-markdown`, `remark-gfm` and `rehype-sanitize`, with the allow-list in
    `markdown/schema.ts`.
  - `highlight.js` tokens rendered as spans, with languages loaded on demand. Images rewritten to this session's
    uploads only.
  - ESLint rules forbid `rehype-raw` and `dangerouslySetInnerHTML`.
  - Hostile input tests from the misuse table, run with Trusted Types enforced. *BR-28; SE-34; US-13.2.*
- [ ] **Step 40 - Shared components.**
  - `collab/` components: `StatusBadge` (reused), `MemberAvatar` with presence, `ReferenceChip`, `AttachmentList`,
    the `MentionPicker` and `ReferencePicker` on the U1 combobox, and `UploadQueue`.
  - The collaboration message catalogue. Component tests with axe.
- [ ] **Step 41 - SessionListPage and NewSessionDialog.** "My sessions", "Other sessions" and the archived filter,
  with search. Remove the skeleton chat pages and update the nav. *US-3.1, 3.5, 11.6.*
- [ ] **Step 42 - SessionLayout, SessionHeader, SessionSidebar and OverviewPage.** The subscription is owned by the
  layout. Join and leave, the thread list with status and unread, and the overview with threads awaiting approval
  first. *US-3.7, 5.6, 12.3.*
- [ ] **Step 43 - ChannelView, MessageList, MessageItem, ReplyPane and Composer.**
  - `@tanstack/react-virtual`, grouping by day, and the new-messages divider. Edit and delete.
  - Replies, references, mentions with `AddMentionedDialog`, uploads with progress and limit errors, and character
    limits.
  - Tests. *US-5.1 to 5.5, 13.1.*
- [ ] **Step 44 - Pull request 6 verification and summary.** Run all gates and a smoke run of the end-to-end suite.
  Write `code/pr6-web-conversation-summary.md` and open pull request 6.

### Pull request 7: remaining screens, end to end, documentation
- [ ] **Step 45 - ThreadHeader, ApproveDialog and RevokeDialog.** An approval record showing who and when, the
  required outcome summary with a preview, and revoke with a reason. *US-7.1 to 7.3.*
- [ ] **Step 46 - MemberPanel, SessionSettingsDialog and EndSessionDialog.**
  - Add and remove members, presence, and transfer ownership.
  - Change visibility (owner or admin), and the session reminder period.
  - End the session. Read-only states throughout. *US-3.4, 3.8, 11.4, 11.6, 12.3, 12.4.*
- [ ] **Step 47 - NotificationBell, NotificationsPage, AdminSessionsPage and SettingsPage additions.**
  - The bell in the app shell, with the per-user channel. The notifications list and marking items read.
  - The admin list of sessions, with join and manage.
  - The instance reminder period, time zone and upload retention. *US-12.1, 12.2, 3.8, 12.4.*
- [ ] **Step 48 - Accessibility pass.** Every page and dialog has an axe check, keyboard walk-through tests and checks
  at 360 px. Live regions for new messages and presence are reviewed. *US-6 to US-8.*
- [ ] **Step 49 - End to end.**
  - Sessions: create open and private sessions, and a non-member gets "not found" for a private one and a quiet
    read of an open one.
  - Membership: add a member, mention a non-member and add them, transfer ownership.
  - Conversation: threads, replies, references, edit and delete.
  - Uploads: upload and download, with limit errors.
  - Approvals: approve and revoke, which changes the status.
  - Lifecycle: end and archive, after which the session is read-only.
  - Notifications, presence and unread across two users.
  - An admin joins a private session, and the action is audited.
  - Delivery p95 under 500 ms with two contexts (R10).
  - Axe on every U3 page in both themes. Trusted Types enforced throughout. *All U3 stories; PF-10.*
- [ ] **Step 50 - Documentation.**
  - README.
  - `docs/development.md`: the blob store settings, MinIO for local S3, and retention.
  - `docs/api.md`: the session routes and the WebSocket frame kinds.
  - A short user guide, `docs/sessions.md`: visibility, members, threads, approvals, uploads and reminders.
- [ ] **Step 51 - Record hooks for later units.** A section in the U3 summary lists the hooks table and the
  binding `agreed_context` rule for U4 (BR-27.8), with links to the code.
- [ ] **Step 52 - Final verification and close-out.**
  - Run every gate and the end-to-end suite.
  - Extend the business-rule-to-test table for BR-22 to BR-34, and tick every story below.
  - Write `code/u3-code-generation-summary.md` and update `aidlc-state.md`.
  - Open pull request 7.

## 6. Story traceability (stories ticked when their steps are done)
| Done | Story | Steps |
|---|---|---|
| [ ] | US-3.1 Create a session | 2, 15, 17, 23, 31, 41, 49 |
| [ ] | US-3.3 Use a managed folder as the workspace | 2, 15, 23, 25, 26, 28 |
| [ ] | US-3.4 Add members to a session | 2, 17, 23, 31, 46, 49 |
| [ ] | US-3.5 Session visibility and workspace isolation | 3, 15, 21, 23, 31, 33, 36, 41, 49 |
| [ ] | US-3.7 Session overview | 17, 31, 42 |
| [ ] | US-3.8 Transfer ownership and admin session management | 2, 3, 6, 23, 31, 46, 47, 49 |
| [ ] | US-5.1 Post and read messages in a thread | 4, 15, 16, 17, 24, 32, 33, 38, 43, 49 |
| [ ] | US-5.2 Session chat channel | 15, 23, 24, 43 |
| [ ] | US-5.3 Reply to and comment on a message | 4, 24, 32, 43, 49 |
| [ ] | US-5.4 Reference artifacts, files and other threads | 4, 17, 24, 32, 40, 43, 49 |
| [ ] | US-5.5 Upload files as context | 5, 9, 12, 13, 17, 22, 32, 40, 43, 49 |
| [ ] | US-5.6 See thread status | 4, 24, 32, 42, 45 |
| [ ] | US-7.1 Approve a thread | 4, 25, 32, 45, 49 |
| [ ] | US-7.2 See who approved and when | 4, 17, 25, 45 |
| [ ] | US-7.3 Revoke an approval | 4, 25, 32, 45, 49 |
| [ ] | US-11.4 End a session | 2, 25, 26, 31, 46, 49 |
| [ ] | US-11.6 Ended and archived sessions are read-only | 2, 3, 25, 31, 36, 41, 46, 49 |
| [ ] | US-12.1 Be notified when mentioned | 4, 24, 32, 47, 49 |
| [ ] | US-12.2 Be notified when something needs me | 25, 26, 47, 49 |
| [ ] | US-12.3 See presence and unread | 27, 34, 38, 42, 46, 49 |
| [ ] | US-12.4 Configure quiet-thread reminders | 5, 7, 26, 46, 47 |
| [ ] | US-13.1 Clear limits on messages and uploads | 4, 5, 22, 32, 35, 43, 49 |
| [ ] | US-13.2 Safe display of untrusted content | 35, 39, 49 |

## 7. Extension compliance (planning)
- **Security Baseline.**
  - Access control: steps 3, 21, 31, 33 and 36 (SE-27, SE-28).
  - Encryption at rest: steps 9, 12 and 22 (SE-29).
  - Download headers: steps 22 and 32 (SE-30).
  - Limits: steps 5, 22, 32 and 35 (SE-31, SE-32).
  - Gateway limits: step 33 (SE-33).
  - Safe rendering and Trusted Types: steps 35, 39 and 49 (SE-34).
  - Outbound rules for S3: steps 8, 11 and 12 (SE-36).
  - Grants: step 15 (SE-26).
  - Audit: steps 6 and 23 to 25 (BR-34).
  - Compliance is evaluated again in the completion message.
- **Resiliency Baseline.**
  - Blob store isolation: steps 12, 13, 35 and 36 (RL-17, AV-8).
  - Write order and orphan sweep: steps 22 and 26 (RL-12).
  - Listener catch-up: step 33 (RL-15).
  - Reminders and sweeps with `SKIP LOCKED` and time budgets: steps 26 and 28 (RL-14, RL-18).
  - Concurrency guards: steps 19 and 29 (RL-16).
- **Property-Based Testing:** N/A (disabled). The exhaustive table tests in steps 3 to 5 stand in for it.
