# Handoff

Date: 2026-12-01.

## Current state

* Repository status: skeleton only; no Rust workspace or release binary
  exists (T-001).
* GitHub open issues: 4 (`#1` to `#4`). All are mapped in `TODO/issues.md`
  and `TODO/github.txt`.
* `PodUtils/podcrates` pin for watchers and `.github/workflows/issue-sync.yml`:
  `v0.86.0` (`22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`).

## Open GitHub issues

| Issue | Kind | Summary | Entries |
| --- | --- | --- | --- |
| #1 | report | Chunk-format 9-case tampering matrix with planted defects (`replay`, `reorder`, `drop-middle`, `drop-last`, `flip-body`, `flip-header`, `splice`, `wrong-key`, `inflate-limit`) | T-003 |
| #2 | report | Safe staged durable restore: existing target wins, external versioned claim marker, `--replace NAME`, `O_NOFOLLOW` caps, `--dry-run` | T-004 |
| #3 | report | Queueing-delay byte-window flow controller (`arrived_us` stamp + `rtt - min_rtt` fallback, userspace link model tests) | T-005 |
| #4 | tracker | cfb ask A-X-07: age-encrypted append-only backup shipper to S3/Drive/local/podssh, Ed25519 manifest, object lock, `podsnap push|verify|restore|prune --json` | T-002, T-006 |

## Relevant upstream crates in `PodUtils/podcrates` (`v0.86.0`)

* Existing crates ready to consume on bootstrap: `pod-tls`, `pod-proxy`,
  `pod-gzip`, `pod-beneath`, `pod-core`, `pod-manual`, `pod-lab`,
  `pod-todo`, `pod-testkit`, `pod-identity`, `pod-time`.

## First steps for a fresh session

1. Run `sh scripts/session-start.sh` (or `--no-watchers` plus the two
   `--run-watcher` daemon tasks on Antigravity / Gemini Cloud; see
   `docs/hosted-sessions.md`).
2. Load `. ./scripts/cloud-env.sh`.
3. Follow `TODO/PROGRESS.md`: start with `T-001` (workspace bootstrap),
   `T-002` (chunk and Ed25519 manifest specification with test vectors),
   then `T-003` (chunk engine + 9-case tampering matrix and planted
   defects) before sink code.
4. Note donor licence rule on `#2`: `tailsplit` is GPL-3.0-or-later, so
   implement strictly from the clean-room specification in `#2` and never
   copy donor code.

## Open blockers and questions

* No owner ruling blocks any open entry on 2026-12-01.
