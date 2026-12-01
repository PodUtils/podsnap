Workspace setup, build tooling, CI gates and chunk/manifest specification
for `podsnap`.

# T-001: Bootstrap Rust workspace, static musl CI, pod-todo member and release workflow

**Source:** Repository skeleton setup (2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

`PodUtils/podsnap` holds only the skeleton documents and agent hooks. It
needs a Rust 2024 workspace, static musl CI, `podsnap-todo` member crate,
`pod-manual` CLI shell and release/publish workflows (`crates-io =
false`).

## Premise

Read `PodUtils/podcrates:docs/design.md` on 2026-12-01. `PodUtils/podcrates`
`v0.86.0` provides `pod-todo`, `pod-manual`, `pod-lab`, `pod-tls`,
`pod-proxy`, `pod-gzip`, `pod-beneath`, `pod-identity` and `pod-core`.

## Approach

1. Create a Rust 2024 Cargo workspace with `podsnap-core`, `podsnap-cli`
   and `podsnap-todo` (wrapping `pod_todo::main()`), matching the
   toolchain and lint settings of `PodUtils/podcrates` `v0.86.0`.
2. Add CI checks for format, clippy, workspace tests, static musl ELF
   verification (`PT_INTERP` / `DT_NEEDED`), 500-line file cap, commit-msg
   and `cargo todo check`.
3. Add beta release workflow (`SHA256SUMS`, `SHA256SUMS.sigstore.json`,
   `ghcr.io/podutils/podsnap`, POSIX installer) and dry-run `publish.yml`
   with `crates-io = false`.

## Prove

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
```

# T-002: Write chunk format, Ed25519 signed manifest schema and test vectors (GitHub #4)

**Source:** GitHub #4
**Category:** docs
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

cfb ask A-X-07 (GitHub `#4`) and `#1` require a written chunk stream
format (compress-then-encrypt, stream id, strictly increasing counter and
final-chunk flag bound in AAD) and an Ed25519 signed manifest schema with
golden test vectors before sink implementation.

## Premise

Read GitHub `#1` and `#4` on 2026-12-01. No format document exists yet
(2026-12-01, T-002).

## Approach

1. Document the chunk header, AAD binding table, age recipient wrapping,
   Ed25519 manifest fields and error variants (`E_REPLAY`, `E_ORDER`,
   `E_GAP`, `E_TRUNCATED`, `E_AUTH`, `E_STREAM`, `E_LIMIT`).
2. Generate deterministic golden manifest and chunk test vectors verified
   by Rust unit tests.

## Prove

```sh
pod-todo check
```
