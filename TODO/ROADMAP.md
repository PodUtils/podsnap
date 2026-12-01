# Roadmap

The milestones of the work record for `podsnap`, in order. Open work is an
entry in `TODO/`.

## M0: Bootstrap, chunk format and manifest specification

The Cargo workspace, `podsnap-todo` member, static musl CI, `publish.yml`
(`crates-io = false`), `pod-manual` CLI shell and the chunk + Ed25519
manifest specification with golden test vectors exist (T-001, T-002).

## M1: Authenticated chunk engine, planted-defect matrix and staged restore

The authenticated chunk codec passes all 9 tampering cases and planted
defect proofs, and safe staged durable restore with versioned claim
markers and `--replace` passes crash-kill and refusal tests (T-003,
T-004).

## M2: Queueing-delay pacing, multi-sink transport and CLI

The queueing-delay byte-window controller passes userspace link-model
tests, and `podsnap push|verify|restore|prune --json` supports local,
S3-compatible, Google Drive and `podssh` sinks with conditional writes and
object-lock reporting (T-005, T-006).

## M3: Release, multi-sink acceptance and blind QA

Multi-sink partial-failure acceptance, `pod-lab` lanes, POSIX `sh`
installer, blind QA pass, `SHA256SUMS.sigstore.json` and
`ghcr.io/podutils/podsnap` publication are verified for the first beta
tag.
