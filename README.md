# podsnap

`podsnap` is an encrypted, append-only backup shipper. It streams
age-encrypted snapshots to S3-compatible stores, Google Drive, local
folders or remote servers over `podssh`, with Ed25519 signed manifests,
integrity verification, queueing-delay pacing and retention over outbound
443.

## Status

Skeleton: design and work record only; no release exists (2026-12-01,
T-001).

## Planned capabilities

* Authenticated chunk stream format and Ed25519 signed manifest schema
  with golden test vectors (GitHub #4, T-002).
* Nine-case tampering test matrix (`replay`, `reorder`, `drop-middle`,
  `drop-last`, `flip-body`, `flip-header`, `splice`, `wrong-key`,
  `inflate-limit`) with distinct error variants and planted defect scripts
  (GitHub #1, T-003).
* Safe staged durable restore with versioned external claim markers,
  "existing target wins" default, explicit `--replace NAME` preservation,
  `O_NOFOLLOW` regular-file caps and `restore --dry-run` (GitHub #2,
  T-004).
* Queueing-delay byte-window flow controller using receiver arrival stamps
  over `podssh` sinks (with `rtt - min_rtt` fallback for HTTP sinks) so
  backups do not bloat interactive uplinks (GitHub #3, T-005).
* Multi-sink streaming (`S3`, Google Drive, local folder, `podssh`),
  conditional writes, object-lock retention reporting and
  `podsnap push|verify|restore|prune --json` (GitHub #4, T-006).

## Relationship to PodUtils

* `PodUtils/podcrates`: provides shared crates (`pod-tls`, `pod-proxy`,
  `pod-gzip`, `pod-beneath`, `pod-core`, `pod-manual`, `pod-lab`,
  `pod-todo`, `pod-testkit`).
* `PodUtils/podkey`: holds age identities and Ed25519 signing keys in
  memory for unattended snapshot signing and decryption.
* `PodUtils/podssh`: carries remote-server backup sinks and shares pacing
  principles with `podssh`.

## Documents

* [Agent rules](AGENTS.md)
* [Session handoff](docs/HANDOFF.md)
* [Owner decisions](docs/decisions.md)
* [Hosted sessions](docs/hosted-sessions.md)
* [Maintenance](docs/maintenance.md)
* [Work progress](TODO/PROGRESS.md)
* [Roadmap](TODO/ROADMAP.md)
* [Security](SECURITY.md)

## License

0BSD (`LICENSE`).
