Authenticated chunk codec, staged restore, queueing-delay pacing and
multi-sink backup CLI for `podsnap`.

# T-003: Implement authenticated chunk stream and nine-case tampering matrix with planted defects (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

GitHub `#1` requires the chunk stream format to authenticate stream id,
strictly increasing counter and final-chunk flag in AAD, compress before
encrypting, emit only verified chunks (reporting the last good index for
resume), and pass a 9-case tampering matrix (`replay`, `reorder`,
`drop-middle`, `drop-last`, `flip-body`, `flip-header`, `splice`,
`wrong-key`, `inflate-limit`) with distinct error variants and one-line
planted defect scripts proving each test catches its bug.

## Premise

Read GitHub `#1` on 2026-12-01. Check cargo-deny licence rules before
selecting AEAD/age dependencies.

## Approach

1. Implement the chunk writer and verifier binding `(stream_id, counter,
   is_final, header)` in AAD with bounded decompression.
2. Write all 9 tampering tests plus zero-chunk, single-chunk, max-chunk,
   premature-final-flag and doc-table-vs-AAD consistency tests.
3. Add planted defect patches under `scripts/` verifying each plant fails
   its named test while all 9 pass on unmodified code.

## Prove

```sh
cargo test -p podsnap-core chunk_matrix
```

# T-004: Implement staged durable restore, versioned claim markers, existing-target-wins and --replace (GitHub #2)

**Source:** GitHub #2
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Restoring an older snapshot onto a live machine must never overwrite newer
state silently or leave a half-restored target looking complete. GitHub
`#2` requires: existing target wins unless explicit `--replace NAME`
(which moves the old directory to `.replaced-<id>`), exclusive mode 0700
staging on the same filesystem, manifest signature and file hash
verification before durable commit (`sync_all` files, rename, parent dir
`sync_all`), an external versioned claim marker (`1
`; unknown or
oversized treated conservatively as owned), `O_NOFOLLOW` regular-file
reads under size caps and `restore --dry-run`.

## Premise

Read GitHub `#2` on 2026-12-01. Clean-room implementation in 0BSD from the
specification in `#2`; do not copy GPL donor code.

## Approach

1. Implement staged restore using `pod-beneath` / `O_NOFOLLOW` with size
   caps, external claim markers and durable directory commit.
2. Implement `--dry-run` restore planning and `--replace NAME` safe
   preservation.
3. Add acceptance tests for existing-target refusal, mid-restore process
   kill cleanup, unknown marker version refusal, marker survival after
   app data wipe, `--replace` preservation, symlink/oversize rejection and
   bad-manifest abort before commit.

## Prove

```sh
cargo test -p podsnap-core restore
```

# T-005: Implement queueing-delay byte window controller with userspace link model tests (GitHub #3)

**Source:** GitHub #3
**Category:** feature
**Milestone:** M2
**Priority:** P2
**Effort:** M
**Status:** open

## Problem

Unpaced snapshot uploads saturate uplink buffers and stall concurrent
interactive `podssh` sessions. GitHub `#3` specifies a byte-window flow
controller using 10 s sliding-window minima (`WindowMin`) for base RTT and
one-way queueing delay (from receiver `arrived_us` stamps on `podssh`
sinks, falling back to `rtt - min_rtt` on HTTP sinks), cutting rate when
queue exceeds 30 ms, rebasing after two ineffective cuts on route shifts,
and enforcing a 20 s ACK stall timeout.

## Premise

Read GitHub `#3` on 2026-12-01. Constants must be tuned and verified for
`podsnap` chunk sizes on a userspace link model with no root required.

## Approach

1. Implement the sans-IO `Window` / `Rate` controller with `WindowMin`,
   `path_changed`, `ACK_TIMEOUT` and optional receiver `arrived_us`
   timestamps.
2. Build a deterministic userspace bottleneck link simulator (with skewed
   receiver clock and concurrent echo probe).
3. Verify clear-path stability, bandwidth drop and recovery, 40 ms route
   shift rebasing, single slow chunk immunity, concurrent echo latency
   bound and stale/future ACK rejection.

## Prove

```sh
cargo test -p podsnap-core flow_control
```

# T-006: Implement age-encrypted sinks, object-lock retention and push, verify, restore and prune CLI (GitHub #4)

**Source:** GitHub #4
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

cfb ask A-X-07 (GitHub `#4`) requires streaming snapshots (files, SQLite
and D1 exports, KV dumps) with age encryption to listed recipients,
content hashes, conditional writes, object-lock retention enforcement
(reporting refusals, never hiding them), Ed25519 signed manifests,
multi-sink fanout (S3-compatible, Google Drive, local folder, remote
`podssh`) over outbound 443 and CLI commands
`podsnap push|verify|restore|prune --json`.

## Premise

Read GitHub `#4` on 2026-12-01. `pod-tls`, `pod-proxy`, `pod-manual` and
`pod-testkit` exist in `PodUtils/podcrates` `v0.86.0`. Live cloud account
secrets are disallowed in CI (ruling Q-A9), so sink tests run against
local stand-ins.

## Approach

1. Define a pluggable `Sink` trait with implementations for local folder,
   S3-compatible HTTP (outbound 443, conditional `If-None-Match` and
   Object Lock headers), Google Drive and remote `podssh`.
2. Wire `podsnap-cli` with `pod-manual` for `push`, `verify`, `restore`,
   `prune` (`--json`) and `man`.
3. Add tests for multi-sink partial failure (one sink fails halfway while
   the other completes), `verify` detecting a mutated byte or missing
   object, and `prune` surfacing object-lock delete refusals explicitly.

## Prove

```sh
cargo test -p podsnap-cli sinks
```
