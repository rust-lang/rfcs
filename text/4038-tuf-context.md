- Feature Name: `tuf-context`
- Start Date: 2026-11-09
- Authors: Arlo Siemsen
- RFC PR: [rust-lang/rfcs#4038](https://github.com/rust-lang/rfcs/pull/4038)
- Rust Issue: N/A

## Summary
[summary]: #summary

The Rust Project distributes toolchains through rustup and crates through
crates.io. Nothing is currently signed and clients trust what the CDN serves.

The goal of this RFC series is to enable everyone to download Rust toolchains
and crates without trusting the server hosting the content, using
[The Update Framework][tuf] (TUF).

This RFC sets out the properties that signed mirroring needs, shows
how those properties led to a design that is TUF-shaped, and explains why the
alternatives were not chosen.

**This RFC does not propose any changes to code or infrastructure directly.**
It asks the project to agree on the [goals][goals] that any design for signed
distribution has to meet, and on TUF as the framework the rest of the series
builds on, including [where the series departs from it][how-the-series-uses-tuf].
Feedback on those choices, such as the threat model, the goals, or the
cryptography, is welcome.

The series:

- RFC 4038: TUF context (this RFC).
- [RFC 4039](https://github.com/rust-lang/rfcs/pull/4039): Rust Project TUF repository: roles, key custody, the quorum and rotation.
- [RFC 4040](https://github.com/rust-lang/rfcs/pull/4040): Merkle tree index for sparse registries.
- [RFC 4041](https://github.com/rust-lang/rfcs/pull/4041): Signed registry index: signing crates.io's `config.json`.
- [RFC 4042](https://github.com/rust-lang/rfcs/pull/4042): Channel manifest layout and signing.
- [RFC 4043](https://github.com/rust-lang/rfcs/pull/4043): Signed rustup releases and self-update.

[tuf]: https://theupdateframework.io/

### Scope
[scope]: #scope

The series covers toolchain distribution (channel manifests and rustup's
self-update), the crates.io index and through its checksums `.crate` files,
and the keys, people and processes that sign both.

It does not cover signatures from crate authors, build provenance,
registries other than crates.io, or the existing GPG signatures. See
[Future possibilities][future-possibilities].

### Teams and approval
[approval]: #approval

| RFC | Change | Proposed approvers |
| --- | --- | --- |
| 4038 | None directly. | The new security team group. |
| 4039 | Infra owns the repository. Security team owns tools. The Leadership Council appoints the root quorum. Infra provides storage, KMS keys and the CDN. | Security, and the Leadership Council for the root quorum. |
| 4040, 4041 | crates.io maintains the Merkle tree and signs `config.json`. Cargo verifies both. | Cargo and crates.io. |
| 4042 | Release automation publishes and signs channel manifests. | Release and rustup. |
| 4043 | rustup verifies manifests and self-updates. | Rustup. |

## Changes from RFC 3724
[changes]: #changes-from-rfc-3724

This series supersedes [RFC 3724][rfcs#3724], which proposed a complete design
in one document.

| RFC 3724 | Now | RFC |
| --- | --- | --- |
| Two TUF repositories, with crates.io and release team quorums. | One repository with delegations ([1][f-one-repo]). Automation keys, not team quorums ([1][f-org-chart], [2][f-release]). | 4039, 4041, 4042 |
| Every index file is a TUF target, with TAP 16 as an open question. | The index is a Merkle tree, and only `config.json`, holding its root hash, is signed ([1][f-tap16], [2][f-consistency]). | 4040, 4041 |
| tuf-on-ci and AWS KMS. | tuf-on-ci's workflow, with [tufops] as the tool. The cloud provider is open. | 4039 |
| Shared state in `~/.cargo/tuf`, and a `cargo-tuf-lib` over `rust-tuf`. | Each tool keeps its own state, and both use a TUF client library owned by the signing team ([1][f-state], [2][f-lib]). | 4039, 4041, 4043 |

Other review feedback, and where it is answered:

- State the goals and compare TUF with binary transparency
  ([1][f-goals]): [Why TUF][why-tuf].
- A PKI is costly, and PyPI did not deploy PEP 458 ([1][f-bt], [2][f-pypi]):
  [Operating costs][costs], and RFC 4039's threat model for keys and owning team.
- Quorum availability, key threat model, catastrophic loss, and ownership
  ([1][f-annual], [2][f-key-threats], [3][f-catastrophe], [4][f-owner]):
  RFC 4039.
- Distributions need a long-lived key ([1][f-distros]): out of scope.
- "Target" already means something in Rust ([1][f-target]):
  [Terminology][terminology].

[f-goals]: https://github.com/rust-lang/rfcs/pull/3724#issuecomment-2456004029
[f-bt]: https://github.com/rust-lang/rfcs/pull/3724#issuecomment-2452147113
[f-pypi]: https://github.com/rust-lang/rfcs/pull/3724#issuecomment-2456015334
[f-one-repo]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1825182609
[f-org-chart]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1937916258
[f-release]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1825189248
[f-tap16]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1939829741
[f-consistency]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1830082853
[f-state]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1825099388
[f-lib]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1825098299
[tufops]: https://github.com/rf-signing-experiment/tufops
[f-annual]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1825169640
[f-key-threats]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1937829355
[f-catastrophe]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1829096351
[f-owner]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1862067372
[f-distros]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1865871804
[f-target]: https://github.com/rust-lang/rfcs/pull/3724#discussion_r1825901043

### Terminology
[terminology]: #terminology

TUF terms follow the [TUF specification][tuf-spec].

- **Role**: a named set of keys and a threshold (how many must sign, as in
  "3-of-5"). *Delegated roles* are trusted for target paths matching patterns.
- **Target**: a file the repository vouches for, by path, length and hashes.
  Compilation targets are called *target triples*.
- **Online key**: a key held in a cloud key management service (KMS), used by
  automation. **Offline key**: a key on a person's hardware token.
- **Quorum**: the people holding a role's offline keys. The *root quorum*
  holds the root role's keys. There is no single root key.

[tuf-spec]: https://theupdateframework.github.io/specification/latest/

## Background
[background]: #background

**Toolchains.** Release automation uploads toolchains to
`static.rust-lang.org`, behind a CDN. A channel manifest, such as
`dist/channel-rust-stable.toml`, lists every component with its SHA-256 hash,
so it is the root of integrity for a toolchain. rustup fetches it over HTTPS.
The `.sha256` file beside it comes from the same server, and rustup does not
check the GPG `.asc` signatures. rustup's self-update downloads and runs a new
`rustup-init` with no signature check.

**Crates.** Cargo reads the crates.io index through the sparse protocol. Each
index file lists a crate's versions with the checksum of each `.crate` file,
so whoever controls the index controls what users build. Each index file is
fetched and cached separately, and nothing ties them to one moment in time.

**TUF** is a specification for securing software updates, used by sigstore,
Datadog, AWS Bottlerocket and others. A TUF repository publishes signed
metadata for four top-level roles:

- **root** lists the keys and thresholds of every top-level role. A client
  ships with a root, and accepts a new one only if a threshold of both the old
  and new keys sign it. The root role is a list of keys held by different
  people, not a single key.
- **targets** lists files by length and hash, and delegates path patterns to
  other roles.
- **snapshot** pins one version of every targets metadata file, and
  **timestamp** names the current snapshot and expires quickly.

Clients check signatures, thresholds, versions (no rollback) and expiry (no
indefinite freeze) at each step.

## Threat model
[threat-model]: #threat-model

**Attackers in the delivery path**, such as a compromised CDN or mirror, a
network attacker with a mis-issued certificate, or a corporate proxy, can serve
any bytes for any URL.

| Threat | Result |
| --- | --- |
| Serve a modified manifest, rustup binary, index file or `.crate` file. | Rejected: every file is checked against signed hashes. |
| Serve an older manifest or index (rollback), for example to hide a yank. | Rejected: versions never decrease. |
| Keep serving the same metadata (freeze). | Bounded: metadata expires. |
| Mix files from different points in time. | Rejected: one signed hash covers the index; TUF snapshots cover the manifests. |
| Serve endless data. | Bounded: clients know each file's size limit. |

**Compromised keys:**

| Threat | Result |
| --- | --- |
| An online key is stolen or misused. | The attacker can sign only that key's roles until the quorum rotates it. Signatures are public. |
| Fewer than a threshold of root keys are lost or stolen. | The remaining quorum rotates them out. |
| A threshold of root keys is lost or stolen. | No automatic recovery. Clients are updated by other means (RFC 4039). |

**Out of scope:** malicious crates published normally (though yanks reach every
client within the expiry window), a compromised crates.io or release system
signing what it is given, a compromised client machine, and the first
download of rustup, which is trusted on first use.

## History
[history]: #history

- **[rfcs#2474] (2018)** and **[withoutboats/rfcs#7] (2019)**: key rotation
  for registries, and a draft of TUF for crates.io.
- **[rfcs#3403] (2023)**: sigstore for signing crates, addressing who
  published a crate rather than repository integrity.
- **[rfcs#3579] (2024)**: an X.509 PKI with a quorum-held root. Reviewers
  asked for an established framework, and it was closed in favour of TUF.
- **[RFC 3724][rfcs#3724] (2024)**: a complete TUF design in one RFC,
  evolved into this series.
- **Project goals** for [2025h1][goal-2025h1] (consensus) and
  [2026][goal-2026] (a trial implementation).

Prior art includes [PEP 458] (TUF for PyPI, never fully deployed), TUF for
RubyGems and Hackage, [sigstore root-signing] (the model for RFC 4039's
process), and Go's [checksum database][go-sumdb].

[rfcs#2474]: https://github.com/rust-lang/rfcs/pull/2474
[withoutboats/rfcs#7]: https://github.com/withoutboats/rfcs/pull/7
[rfcs#3403]: https://github.com/rust-lang/rfcs/pull/3403
[rfcs#3579]: https://github.com/rust-lang/rfcs/pull/3579
[rfcs#3724]: https://github.com/rust-lang/rfcs/pull/3724
[goal-2025h1]: https://rust-lang.github.io/rust-project-goals/2025h1/verification-and-mirroring.html
[goal-2026]: https://goals.rust-lang.org/2026/mirroring.html
[PEP 458]: https://peps.python.org/pep-0458/
[sigstore root-signing]: https://github.com/sigstore/root-signing
[go-sumdb]: https://go.dev/ref/mod#checksum-database

## Motivation
[motivation]: #motivation

- **Integrity without trusting the CDN.** A compromised CDN or
  HTTPS certificate could serve a modified toolchain or index,
  and nothing would detect it. Signing moves that trust to keys the project
  holds, and proves that a toolchain or crate is published by infrastructure
  owned by the project.
- **Mirrors.** Signing enables verifiable mirrors. This lowers costs for the Rust
  Project and can make downloads faster and more reliable.
- **Recovery.** A single key, like today's GPG key, cannot be rotated without
  breaking every client that trusts it. TUF makes rotation routine.

## Why TUF
[why-tuf]: #why-tuf

### Goals
[goals]: #goals

These are the requirements for signed, mirrorable distribution. Any design has
to meet them. The series claims to users of rustup and Cargo:

1. **Integrity**: files are delivered as published by the project.
2. **Freshness**: a client sees near the current state or fails.
3. **Consistency**: a client sees a state that was published as a whole.
4. **No rollback**: a client never accepts an older state than one it has seen.
5. **Recovery**: any key can be replaced without a client release, including
   root keys while fewer than a threshold are lost.
6. **No single point of trust**: the keys that decide which keys are trusted
   are split across a quorum, so no one person can change them by mistake,
   under pressure, or by losing a token. This does not try to protect the
   project from people it already trusts. Because every key can be rotated,
   mistakes can be corrected, so key ceremonies can be proportionate. Nothing
   like the DNSSEC root zone's ceremonies is needed.
7. **Mirrors do not need to be trusted**: clients detect a mirror that alters or withholds
   information.
8. **Performance**: must be good enough to be enabled by default without a significant
   negative impact for most users. Ideally, performance is improved by fast mirrors.

The series does not detect a crates.io compromise or the release system signing
something it shouldn't. Transparency logs could help address those (see
[Future possibilities][future-possibilities]).

### The alternatives
[alternatives]: #the-alternatives

- **HTTPS only (today)** meets none of the security goals once a mirror is
  involved.
- **Detached signatures** (GPG, minisign) give integrity, but freshness,
  consistency and rollback protection must be built on top, and rotating the
  key needs a client release.
- **A purpose-built PKI** ([rfcs#3579]) would have to reinvent rotation,
  thresholds and expiry. Its reviewers asked for an established framework.
- **sigstore** attributes artifacts to OIDC identities. For a repository, the
  signer is always crates.io itself, and freshness, consistency and rollback
  protection are still missing. sigstore itself distributes its roots with
  TUF.
- **Binary transparency**, as in Go's checksum database, signs a growing log
  with one key, and adds auditability that TUF lacks. But it has no
  freshness unless clients enforce checkpoint times, and replacing its single
  online key needs a client release or another way to distribute keys, which
  could be TUF. The index also changes (yanks), where a log only grows. Witnesses
  are extra services to run, and are rarely deployed outside Go
  ([1][c-bt-keys], [2][c-bt-monitoring]).

**TUF** meets goals 1 to 7 as specified, and goal 8 with the changes in
RFCs 4040 and 4041. Thresholds split key material
across a quorum, and root rotation lets that quorum change, which no
alternative provides in a standard form.

| Goal | HTTPS only | Detached signatures | sigstore | Binary transparency | TUF, as in this series |
| --- | --- | --- | --- | --- | --- |
| 1. Integrity | No | Yes | Yes | Yes | Yes |
| 2. Freshness | No | No | No | Only with timed checkpoints | Yes |
| 3. Consistency | No | No | No | Yes | Yes |
| 4. No rollback | No | No | No | Yes | Yes |
| 5. Recovery | n/a | No | Through its own TUF root | No | Yes |
| 6. No single point of trust | n/a | No | Through its own TUF root | No, witnesses only detect misuse | Yes, through thresholds |
| 7. Untrusted mirrors | No | Detects changes, not withholding | Detects changes, not withholding | Detects changes; withholding only with timed checkpoints | Yes |
| 8. Performance | Yes | Yes | Yes | Yes | Yes, through RFCs 4040 and 4041 |
| Auditability | No | No | Yes | Yes | No, but can be added |

[c-bt-keys]: https://github.com/rust-lang/rfcs/pull/3724#issuecomment-2452429670
[c-bt-monitoring]: https://github.com/rust-lang/rfcs/pull/3724#issuecomment-2457292874

### How the series uses TUF
[how-the-series-uses-tuf]: #how-the-series-uses-tuf

- **The crates.io index is not directly in TUF.** crates.io's index is a Merkle tree
  (RFC 4040), and an online key signs `config.json`, which contains its root
  (RFC 4041). TUF is used to distribute the trusted public key. See
  [below][index-not-in-tuf].
- **Toolchain manifests are ordinary TUF targets** (RFC 4042). Release automation
  signs the current year with an online key, and the root quorum's offline
  keys take over each past year.
- **The TUF repository is static files** on the CDN, published from GitHub.

### Why the crates.io index is not in the TUF repository
[index-not-in-tuf]: #why-the-cratesio-index-is-not-in-the-tuf-repository

If the index, or even just its root hash, were a target, every publish would
need new targets, snapshot and timestamp metadata, thousands of times a day.
Every client, rustup included, would download a new snapshot on almost every
update, and Cargo would make four requests in sequence before learning the
index's root.

Instead, `config.json` is a TUF-style envelope with its own version and
expiry, signed by a key that TUF distributes. The cost is a second signed
format, and that its key alone can sign an index (RFC 4041).

### Operating costs
[costs]: #operating-costs

- Additional cloud costs for KMS, storage, bandwidth.
- YubiKeys for quorum members.
- Time for at least one signing ceremony a year, which does not need to be in
  person.
- Maintaining a TUF client library and repository tool. Existing Rust
  implementations did not fit (RFC 4039).

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

**Why a series of RFCs?** The design touches six teams, and each part has a
different audience. A single RFC asked every reviewer to agree on all of it at
once.

**What happens if we do nothing?** Mirrors must be fully trusted, so the project
cannot use them to reduce costs safely.

## Future possibilities
[future-possibilities]: #future-possibilities

- **Mirror discovery and tooling**: a later RFC will cover how clients find
  mirrors, and tools for mirror operators. Until then, mirrors are configured
  locally. Nothing in RFCs 4039 to 4043 may rule out automatic discovery. Fallback
  between mirrors is left to implementations.
- **Signed alternative registries**, each with its own TUF repository (see
  RFC 4041).
- **Transparency**: publishing every signed `config.json` in an append-only
  log co-signed by witnesses, so a misused crates.io key is detectable. TUF
  could distribute the witnesses' keys.
