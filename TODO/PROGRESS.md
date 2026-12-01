# Progress

`TODO/INDEX.md` holds 6 entries: 6 open, 0 partial, 0 blocked, 0 done.

This page has the counts, the state, the work order and the questions for
the owner. `docs/HANDOFF.md` has the pins and upstream crate notes. Write
the current state only; git keeps the history.

## State

- Repository is a skeleton on 2026-12-01; no workspace or release exists
  (T-001).
- Open GitHub issues `#1` to `#4` are mapped in `TODO/issues.md` and
  `TODO/github.txt`.
- `.github/workflows/issue-sync.yml` and `scripts/session-start.sh` are
  pinned to `PodUtils/podcrates` `v0.86.0`.

## Work order

Finish each entry, close it in place, update this page in the same commit,
then take the next one.

1. T-001 (P1): Bootstrap Rust workspace, static musl CI, `podsnap-todo`
   member and release workflow.
2. T-002 (P1): Write chunk format, Ed25519 signed manifest schema and test
   vectors (GitHub #4).
3. T-003 (P1): Implement authenticated chunk stream and nine-case
   tampering matrix with planted defects (GitHub #1).
4. T-004 (P1): Implement staged durable restore, versioned claim markers,
   existing-target-wins and `--replace` (GitHub #2).
5. T-005 (P2): Implement queueing-delay byte window controller with
   userspace link model tests (GitHub #3).
6. T-006 (P1): Implement age-encrypted sinks, object-lock retention and
   `podsnap push|verify|restore|prune --json` (GitHub #4).

## Questions for the owner

None blocking on 2026-12-01.
