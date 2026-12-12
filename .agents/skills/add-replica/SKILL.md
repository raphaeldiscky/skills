---
name: add-replica
description: Keeps a live, eventually consistent copy of a table another service owns, in a system where each table has one source of truth and other services hold a read model fed by event-carried state. Covers live sync by full-state snapshot events with a version guard, a daily drift check by a manifest of versions from the owner in pages that each carry their key range (so a copy stores no run state), the four kinds of drift (missing, behind, ahead, orphan), targeted repair, orphans that are marked and never deleted, a guard against mass orphaning, and the alerts. Use when a service needs another service's data or starts copying it from events, when a copy is out of sync, when a copy has drifted or lost events, when an operator must resend a key, or when deciding what happens to a copy whose owner row is gone.
---

# Add a replica (an event-fed copy that checks itself)

A service that needs another service's data keeps its own copy, fed by the owner's events. Events get lost: a
consumer bug, a dead-lettered message, a restore from backup, a deploy that dropped a type. A copy with no check
stays wrong until someone notices. This skill adds the check: the owner lists what it has once a day, each copy
compares, and only what drifted is sent again.

Use the project's own outbox, broker and scheduler. Where the project already has a library for this, use it and
skip to the checklist.

## How a copy stays in step

Two parts, and each does one job.

- **Live sync** is the full-state snapshot event. The owner bumps the version and writes the event to its outbox in
  the transaction that made the change; the copy upserts it behind the version guard. A snapshot holds the whole
  state, so the newest one wins whatever order events arrive in, and a repeat changes nothing. That alone makes the
  copy eventually consistent.
- **The daily manifest** is the drift check, for what events cannot guarantee: a lost or dead-lettered message, a
  bug in an old apply, a reset copy.

`synced_at` belongs to the drift check only: it says when the keyed row was last written, so a row written after
the manifest was read is never judged ahead or orphaned by it. It plays no part in live sync; the version guard
never reads it.

## Columns

A copy is one **keyed table** (one row per key the manifest lists) and sometimes more tables under it, written in
the same transaction as the keyed row.

| Table                  | Carries                                  | Why                                                 |
| ---------------------- | ---------------------------------------- | --------------------------------------------------- |
| The keyed table        | the version, `synced_at`, `orphaned_at`  | the guard, the drift check and every read use them  |
| Every other copy table | the version, if its own upsert guards it | nothing else reads a mark there                     |

Never put `synced_at` or `orphaned_at` on a table that is not the keyed one. The check compares and marks the keyed
row only, so there the column would be written and never read, and a column nothing reads should not exist. Reads
refuse an orphaned key by joining the keyed table, never through a second mark.

## The parts

| Part   | Owns                                                                                           |
| ------ | ---------------------------------------------------------------------------------------------- |
| Source | the data, a monotonic version per key, the snapshot event, the daily manifest, resend          |
| Sink   | a copy table, the version-guarded upsert, the comparison, repair requests, the orphan mark     |

## Rules

1. **Full-state snapshots.** Each event carries the key's whole state and its version, published through the
   transactional outbox in the transaction that changed it. Never a delta.
2. **Version guard on every upsert.** `ON CONFLICT ... DO UPDATE ... WHERE copy.version < EXCLUDED.version`, so a
   stale or repeated event changes nothing and order does not matter. The keyed table's upsert also sets
   `synced_at = now()`.
3. **One consumer path.** The copy is written only by the snapshot handler. No second writer, no direct read of
   the owner's schema.
4. **Daily manifest, each page with its key range.** The owner lists every key with its version in key order, a page
   at a time. A page covers the keys after `after_key` (exclusive) through its last entry (inclusive); the first page
   has an empty `after_key`, and the final page is marked `last` and has no upper bound. A full final page is
   followed by one empty `last` page. Every possible key then falls in exactly one page of a run, so a copy can
   judge a page with nothing but the page. Page through a continuation task appended in the same transaction as the
   page, so a crash resumes where it stopped. Send manifest events on a type or subject that other consumers of the
   owner's stream do not dead-letter, and test that.
5. **In-flight keys are not drift.** A key changed in the last few minutes is listed and marked recent; the copy
   does not compare it. A copy row written after the page was read is not compared either.
6. **Four kinds of drift**, counted per run and per kind:

   | Kind    | Meaning                                              | Action                                   |
   | ------- | ---------------------------------------------------- | ---------------------------------------- |
   | missing | listed, not in the copy                              | ask the owner to send it again           |
   | behind  | copy version lower than listed                       | ask the owner to send it again           |
   | ahead   | copy version higher than listed, synced before read  | count and alert; never lower a copy      |
   | orphan  | in the copy, inside a page's range, not listed by it | mark it (rule 8)                         |

7. **Targeted repair does not bump the version.** The owner sends the current snapshot again at its current
   version; the guard lets it in only where the copy is behind or missing. A manual republish (one key, or all,
   paged) does bump, so every copy takes it.
8. **Orphans are marked, never deleted.** Set `orphaned_at`. While it is set, every read and write that decides
   access through that key refuses as it would for someone with no access, and every scheduled sweep or notice
   that joins the copy skips it: nothing is sent, nothing is settled. A later run that lists the key, or a new
   snapshot, clears the mark. Deleting on a missing listing turns one bad manifest into data loss; if the product
   needs deletion, the owner publishes an explicit deleted event.
9. **Sweep each page's own range, and store no run.** An orphan is a copy row inside the page's range that the page
   does not list, last synced before the run started. One query over the copy table answers it. Pages may repeat,
   arrive in any order or go missing: a range whose page never arrives is not swept until the next run, and a failed
   page shows up as a dead letter. Do not add tables for runs, listed keys, totals or a closing event: they model
   nothing in the copying service's domain, and the tools built for this job (pt-table-sync, data-diff, Cassandra
   repair) all compare one key range at a time.
10. **Late pages are safe by two tests.** Mark only rows synced before the run started, so a late page cannot mark a
    row written since. Clear a mark only when it is older than the page's run, and never write a mark older than
    its run, so a late page of an old run cannot restore access a newer run ended.
11. **Both sides order keys the same way.** A `uuid` key as `uuid`; a text key bytewise (`COLLATE "C"` in Postgres),
    never by a locale collation. Test the owner's listing order and the copy's range query against the same keys.
12. **Guard against mass orphaning, per range.** If a page would orphan more than a set share of the copy rows in its
    range (for example 10%, and more than 20 rows), mark nothing, count it and alert. An owner that lists nothing
    sends one empty `last` page whose range is the whole copy, so the guard then covers the whole copy.

## Alerts

- **Drift detected**: any drift counted in the window. It is already repaired when it fires; the alert says events
  are being lost somewhere.
- **Check stale**: no run compared to its last page for longer than the schedule plus slack (26 hours for a daily
  run). A check that stopped running looks the same as a healthy one. If the timestamp lives in the worker's
  memory, read its newest value over several days so a restart does not fire it; it then resolves by itself when
  that window passes, so treat a resolve with no new run as still broken.

## Checklist

- [ ] The snapshot event carries full state and a version, and goes through the outbox.
- [ ] The keyed table has the version, `synced_at` and `orphaned_at`; no other copy table has either mark.
- [ ] The keyed upsert has the version guard, sets `synced_at`, and clears `orphaned_at`; the other tables are
      written only after it changed a row, in the same transaction.
- [ ] One predicate refuses an orphaned key on every read and write that decides access, and on every sweep.
- [ ] Tests: a stale snapshot changes nothing; an orphaned key refuses; nothing is deleted; sweeps hold; a key
      listed again returns. Run a negative control: remove the predicate and watch the refusal test fail.
- [ ] Tests for the run: any delivery order with repeats marks the same rows (a property test); a missing page
      leaves its range unswept; a row synced after the run began is never marked; a page older than a mark does not
      clear it; the mass guard holds; uuid and text keys order the same on both sides.
- [ ] No table for the check: the only stored state is the version, `synced_at` and `orphaned_at` on the keyed rows.
- [ ] A static check, where the stack allows one, that every upsert into a copy table has the guard, and that no
      table but the keyed one has `synced_at` or `orphaned_at`.
- [ ] Both alerts, with rule tests and a runbook that names the republish command.
- [ ] An end-to-end run on the real stack: delete a copy row, set a version back, remove a key at the owner, run
      the manifest, and see each repaired or marked, counted and alerted.

## When to skip it

- The reader can call the owner at the moment it needs the data, the call is rare, and a failure can degrade.
- The copy is a cache that may be wrong for a while and rebuilds itself.
- The copy is an index kept by change data capture, where a reindex is the recovery.
