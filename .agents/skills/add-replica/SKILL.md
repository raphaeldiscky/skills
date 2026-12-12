---
name: add-replica
description: Keeps a service's copy of another service's data correct when the copy is fed by events. Covers full-state snapshot events with a version guard, a daily manifest of versions from the owner, the four kinds of drift (missing, behind, ahead, orphan), targeted repair, orphans that are marked and never deleted, a guard against mass orphaning, and the alerts. Use when a service starts copying another service's data from events, when a copy has drifted or lost events, when an operator must resend a key, or when deciding what happens to a copy whose owner row is gone.
---

# Add a replica (an event-fed copy that checks itself)

A service that needs another service's data keeps its own copy, fed by the owner's events. Events get lost: a
consumer bug, a dead-lettered message, a restore from backup, a deploy that dropped a type. A copy with no check
stays wrong until someone notices. This skill adds the check: the owner lists what it has once a day, each copy
compares, and only what drifted is sent again.

Use the project's own outbox, broker and scheduler. Where the project already has a library for this, use it and
skip to the checklist.

## The parts

| Part   | Owns                                                                                           |
| ------ | ---------------------------------------------------------------------------------------------- |
| Source | the data, a monotonic version per key, the snapshot event, the daily manifest, resend          |
| Sink   | a copy table, the version-guarded upsert, the comparison, repair requests, the orphan mark     |

## Rules

1. **Full-state snapshots.** Each event carries the key's whole state and its version, published through the
   transactional outbox in the transaction that changed it. Never a delta.
2. **Version guard on every upsert.** `ON CONFLICT ... DO UPDATE ... WHERE copy.version < EXCLUDED.version`, so a
   stale or repeated event changes nothing and order does not matter. The upsert also sets `synced_at = now()`.
3. **One consumer path.** The copy is written only by the snapshot handler. No second writer, no direct read of
   the owner's schema.
4. **Daily manifest.** The owner publishes every key with its version in pages, then a closing event with the
   total. Page through a continuation task appended in the same transaction as the page, so a crash resumes where
   it stopped. Send manifest events on a type or subject that other consumers of the owner's stream do not
   dead-letter, and test that.
5. **In-flight keys are not drift.** A key changed in the last few minutes is listed and marked recent; the copy
   does not compare it. A copy row written after the page was read is not compared either.
6. **Four kinds of drift**, counted per run and per kind:

   | Kind    | Meaning                                              | Action                                   |
   | ------- | ---------------------------------------------------- | ---------------------------------------- |
   | missing | listed, not in the copy                              | ask the owner to send it again           |
   | behind  | copy version lower than listed                       | ask the owner to send it again           |
   | ahead   | copy version higher than listed, synced before read  | count and alert; never lower a copy      |
   | orphan  | in the copy, absent from a complete run              | mark it (rule 8)                         |

7. **Targeted repair does not bump the version.** The owner sends the current snapshot again at its current
   version; the guard lets it in only where the copy is behind or missing. A manual republish (one key, or all,
   paged) does bump, so every copy takes it.
8. **Orphans are marked, never deleted.** Set `orphaned_at`. While it is set, every read and write that decides
   access through that key refuses as it would for someone with no access, and every scheduled sweep or notice
   that joins the copy skips it: nothing is sent, nothing is settled. A later run that lists the key, or a new
   snapshot, clears the mark. Deleting on a missing listing turns one bad manifest into data loss; if the product
   needs deletion, the owner publishes an explicit deleted event.
9. **Sweep only after a complete run.** Compare the pages received with the closing total. An incomplete run marks
   nothing.
10. **Guard against mass orphaning.** If a run would orphan more than a set share of the copy (for example 10%,
    with a floor such as 20 rows), mark nothing, count it and alert. A broken manifest must not lock everyone out.
11. **Keep only the latest run's bookkeeping.** Run and key tables hold ids and versions, no personal data, and
    older runs are dropped when a newer one is swept.

## Alerts

- **Drift detected**: any drift counted in the window. It is already repaired when it fires; the alert says events
  are being lost somewhere.
- **Check stale**: no completed run for longer than the schedule plus slack (26 hours for a daily run). A check
  that stopped running looks the same as a healthy one.

## Checklist

- [ ] The snapshot event carries full state and a version, and goes through the outbox.
- [ ] The copy table has the version, `synced_at` and, on the keyed table, `orphaned_at`.
- [ ] The upsert has the version guard, sets `synced_at`, and clears `orphaned_at`.
- [ ] One predicate refuses an orphaned key on every read and write that decides access, and on every sweep.
- [ ] Tests: a stale snapshot changes nothing; an orphaned key refuses; nothing is deleted; sweeps hold; a key
      listed again returns. Run a negative control: remove the predicate and watch the refusal test fail.
- [ ] Tests for the run: pages then close; an incomplete run marks nothing; the mass guard holds.
- [ ] A static check, where the stack allows one, that every upsert into a copy table has the guard.
- [ ] Both alerts, with rule tests and a runbook that names the republish command.
- [ ] An end-to-end run on the real stack: delete a copy row, set a version back, remove a key at the owner, run
      the manifest, and see each repaired or marked, counted and alerted.

## When to skip it

- The reader can call the owner at the moment it needs the data, the call is rare, and a failure can degrade.
- The copy is a cache that may be wrong for a while and rebuilds itself.
- The copy is an index kept by change data capture, where a reindex is the recovery.
