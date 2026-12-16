- Feature Name: `tuf-context`
- Start Date: 2026-11-09
- Authors: Arlo Siemsen
- RFC PR: [rust-lang/rfcs#4038](https://github.com/rust-lang/rfcs/pull/4038)
- Rust Issue: N/A

## Summary

[summary]: #summary

Proposes using [The Update Framework][tuf] (TUF) to cryptographically sign
releases of the Rust toolchain and the crates.io index. This RFC only gives an
overview of the plan to use TUF and explains why TUF was chosen over the many
alternatives that have been proposed or explored. Other RFCs in this series go
into more detail.

[tuf]: https://theupdateframework.io/

## RFC series

This is part of a series of RFCs to adopt The Update Framework for the Rust
Project.

Since adding signing touches areas owned by many teams, splitting the RFC into a
series makes it easier to get the required approvals and helps keep the
discussion focused on the relevant areas.

**This RFC does not propose any changes to code or infrastructure directly.** It
focuses on the motivations for signing, the requirements that any signing system
must meet, and how using TUF meets these goals. The rest of the RFC series
builds on this and goes into detail about the changes needed to implement TUF
for the Rust Project.

- RFC 4038: TUF context (this RFC). (t-security, pending formation)
- [RFC 4039](https://github.com/rust-lang/rfcs/pull/4039): Rust Project TUF
  repository: roles, key custody, the quorum and rotation. (t-infra,
  t-leadership-council for quorum selection)
- [RFC 4040](https://github.com/rust-lang/rfcs/pull/4040): Merkle tree index for
  sparse registries. (t-cargo, t-crates-io)
- [RFC 4041](https://github.com/rust-lang/rfcs/pull/4041): Signed registry
  index: signing crates.io's `config.json`. (t-cargo, t-crates-io)
- [RFC 4042](https://github.com/rust-lang/rfcs/pull/4042): Channel manifest
  layout and signing. (t-release, t-rustup)
- [RFC 4043](https://github.com/rust-lang/rfcs/pull/4043): Signed rustup
  releases and self-update. (t-rustup)

This RFC series was developed as part of the [Implement Verifiable Mirroring
Prototype][project-goal] Project Goal.

[project-goal]: https://goals.rust-lang.org/2026/mirroring.html

## Motivation

[motivation]: #motivation

Clients such as `cargo` and `rustup` currently fully trust the servers and CDNs
when downloading crates from crates.io or releases of the Rust toolchain. While
both these tools do support downloading from unofficial mirrors, the user must
fully trust the source, as there is no way to verify that the contents match
what is being published from official sources.

There are two main initial cases for mirrors: regions with slower access to
official sources (like China), and large CI providers (like GitHub). Adding
mirrors will improve performance for users, and save bandwidth costs for the
Rust Project.

## Goals

[goals]: #goals

These are the key requirements when selecting a signing framework that enables
clients to trust that the content served from a mirror is current and matches
official sources.

1. **Integrity**: Files are delivered exactly as originally published.
2. **Freshness**: No withholding changes.
3. **Consistency**: No mix-and-match, serving content from different points in
   time.
4. **No rollback**: Clients do not accept an older state than what has been
   seen.
5. **Recovery**: Any key can be easily replaced without a new client release.
6. **No single root of trust**: Trust is delegated to a quorum so no one person
   or key can compromise the system.
7. **Performance**: Must be good enough to be enabled by default without a
   significant negative impact for most users. Ideally, performance is improved
   by fast mirrors.

## Threat model

[threat-model]: #threat-model

Attackers can control all data being sent to the client. For example: a
compromised mirror, or a network attacker with a compromised TLS certificate
(the recent eMudhra issue, for example).

Attackers can compromise less than a threshold of hardware keys (for example,
watching a user typing the PIN and then stealing the hardware token).

Compromise of access to an online KMS key should minimize the damage to only
what that specific key is allowed to sign. Quickly rotating the key must be
simple and require no client action.

Out of scope:

- Compromise of the release process, leading to a compromised release.
- Compromise of crates.io, leading to a compromised index.
- Malicious crates published by users to crates.io.
- Initial download of rustup (trusted on first use).
- Compromise of a threshold of root hardware tokens.
- Compromised client.

## Rationale and alternatives

- **HTTPS only (today)**: use the web's PKI to trust the CDN certificates. Once
  a mirror is used, meets none of the goals.
- **Detached signatures**: use GPG or similar signatures on each file. Meets
  integrity requirements, but freshness would require short expirations and
  rapidly re-signing signature files.
- **A purpose-built PKI**: RFC 3579 proposed this. To meet all goals it requires
  re-inventing most of TUF, which is already established.
- **sigstore**: binds artifacts to OIDC identities using a transparency log. It
  is better suited to author signing rather than a central index like crates.io.
  sigstore itself distributes its roots using TUF.
- **Binary transparency**: a signed, append-only log such as Go's checksum
  database. Does not work well for a mutable index like crates.io, which has
  edits such as `yank` events. Usually uses a single online key.

| Goal                    | HTTPS mirror | Detached signatures          | sigstore                      | Binary transparency              | TUF                     |
| ----------------------- | ------------ | ---------------------------- | ----------------------------- | -------------------------------- | ----------------------- |
| Integrity               | No           | Yes                          | Yes                           | Yes                              | Yes                     |
| Freshness               | No           | No, unless short expirations | No                            | Yes, with timed checkpoints      | Yes, timestamp role     |
| Consistency             | No           | No                           | No                            | Yes                              | Yes, snapshot role      |
| No rollback             | No           | No                           | No                            | Yes                              | Yes                     |
| Recovery                | n/a          | No                           | Yes, through its own TUF root | No                               | Yes                     |
| No single root of trust | n/a          | No                           | Yes, through its own TUF root | No, witnesses only detect misuse | Yes, through thresholds |
| Performance             | Yes          | Yes                          | Yes                           | Yes                              | Yes, through RFC 4040   |

## TUF

### Terminology

[terminology]: #terminology

**TUF** is a specification for securing software update systems. A TUF
repository publishes signed metadata for four top-level roles and additional
delegated roles.

**TUF roles:**

- **root role**: TUF metadata document that lists the keys and thresholds for
  all top-level roles. There is no "root key" -- if the root role is signed by a
  threshold of trusted keys, then the role is trusted.
- **snapshot role**: Lists the current version of all roles. Ensures consistency
  and prevents mix-and-match attacks.
- **timestamp role**: Pins the current version of the snapshot role. Has a short
  expiration to ensure freshness.
- **targets role**: Lists targets with their hash and size. Can delegate path
  patterns to delegated roles. Ensures integrity.
- **delegated roles**: Same format as the targets role, listing targets with
  hashes and size. Can sub-delegate to additional delegated roles.

**TUF target**: A single file distributed by TUF.

**Online key**: A signing key held in a cloud key management service (KMS),
usable by automation to sign.

**Offline key**: A key on a person's hardware token such as a YubiKey.

**Quorum**: The group of people holding offline keys. Once a threshold of
members signs a role (such as the root role), it becomes trusted.

**Channel manifest**: All components of a Rust release listed in a `toml` file.
Hosted on `static.rust-lang.org`. Includes hashes of release archives.

**crates.io index**: JSON metadata about all crates published to crates.io.
Hosted on `index.crates.io`. Includes hashes of `.crate` files.

### How TUF is used

[how-tuf-is-used]: #how-tuf-is-used

TUF provides the framework. This is how it's used in order to meet the goals.

- Channel manifest files are stored as TUF targets (RFC 4042). The manifests are
  separated into several delegated roles so the project can control signing
  policy for each role. Since the channel manifest files list all files and
  hashes in the release, the entire release is protected.
- The crates.io index is not stored directly in TUF. Listing all crates directly
  in TUF results in unacceptable performance. Instead this series proposes an
  extension to the sparse registry protocol that uses a merkle tree (RFC 4040).
  The root of the merkle tree is then signed by a key distributed with TUF (RFC
  4041).
- Clients access the TUF repository as static files hosted on a CDN.
- The TUF repository is managed as a GitHub repository, using Pull Requests and
  CI to give visibility into changes (RFC 4039). A new CLI tool (called `tufops`
  in the prototype) is used to interact with the repository.

### Why is the crates.io index not directly in TUF?

Securing crates.io must be done carefully to keep acceptable performance.
Storing the entire crates.io index would require a TUF target for each published
crate, which was unacceptable in prototyping.

- Each publish requires an update of the targets, snapshot, and timestamp roles.
- The targets role becomes very large since it lists each crate and hash. TUF
  has a feature to split the targets role into many delegated roles by path hash
  prefix; however this results in a very large number of delegated roles.
- If using path hash prefixes, the snapshot file becomes large, since it must
  list all delegated role files. There is a proposal (TAP 16) that attempts to
  mitigate this by using a merkle tree, but no implementations exist.
- Additionally, since TUF's default format uses JSON, storing a very large
  number of targets is inefficient.

Separately, crates.io is facing continued scaling issues with the existing git
index. Most clients (like `cargo`) are using the sparse protocol, but clients
that need to enumerate the set of crates, or see what changed since the last
poll, continue to use the git index. The new solution needs to solve both these
issues to help move the git index closer to deprecation.

Using an extension to the sparse protocol where index files are stored in a
content-addressed merkle tree allows the protocol to be efficient, with the
prototype showing less than 20% time overhead for most cases.

The difficult parts of trusted key management and rotation are still handled by
TUF.

### Operating costs

[costs]: #operating-costs

- Additional cloud costs for KMS, storage, and bandwidth.
- YubiKeys for quorum members.
- Time cost of quorum operations: performing at least one offline signing per
  year.
- Ongoing costs for maintaining a TUF client library and repository tool.

## Drawbacks

[drawbacks]: #drawbacks

- Adds complexity to the release process.
- Adds a second index format for crates.io to maintain.
- Introduces ongoing costs for infrastructure, libraries, and people performing
  signing operations.

## Prior art

[prior-art]: #prior-art

### Changes from RFC 3724

[changes]: #changes-from-rfc-3724

This series of RFCs supersedes [RFC 3724][rfcs#3724], which also proposed TUF
but in a single RFC. Feedback from RFC 3724 has been incorporated into this RFC
series.

RFC 3724 used two TUF repositories, one owned by crates.io and one owned by the
release team, each with separate quorums. This RFC series uses a single TUF
repository for the project, with TUF delegations for each team. A single
repository and root means less overhead to manage.

RFC 3724 stored crates.io index files as TUF targets, with the proposed TUF TAP
16 as a solution for keeping the file sizes reasonable. This RFC series
introduces a new content-addressed merkle tree format for the crates.io index
that uses a signed root hash. TUF is used as the mechanism to distribute the
trusted public keys.

RFC 3724 used `tuf-on-ci` to manage the TUF repository. This RFC series uses the
same idea as `tuf-on-ci` of storing the TUF repository in a GitHub repository
and using CI processes to manage it, but replaces `tuf-on-ci` with a new tool
(called `tufops` in the prototype).

RFC 3724 used `rust-tuf` as the client library. This series proposes developing
a new TUF client library (called `tuffet` in the prototype) to be used by
rustup, cargo and crates.io. The `rust-tuf` library does not follow the TUF
specification for handling delegated paths, and only supports ed25519 keys.

### Prior attempts

Multiple attempts have been made at this goal over the past several years within
the Rust Project.

- **[rfcs#2474] (2018)** and **[withoutboats/rfcs#7] (2019)**: key rotation for
  registries, and a draft of TUF for crates.io.
- **[rfcs#3403] (2023)**: sigstore for signing crates, addressing who published
  a crate rather than repository integrity.
- **[rfcs#3579] (2024)**: an X.509 PKI with a quorum-held root.
- **[rfcs#3724] (2024)**: a complete TUF design in one RFC.
- **Project goals** for [2025h1][goal-2025h1] and [2026][goal-2026] (resulted in
  this RFC series).

Outside Rust, prior art includes [PEP 458] (TUF for PyPI, never fully deployed),
TUF for RubyGems (not deployed), Haskell's [Hackage], [sigstore root-signing],
and Go's [checksum database][go-sumdb].

Sigstore uses TUF for distributing trusted root keys, similar to how this RFC
uses TUF for distributing keys for signing crates.io.

[rfcs#2474]: https://github.com/rust-lang/rfcs/pull/2474
[withoutboats/rfcs#7]: https://github.com/withoutboats/rfcs/pull/7
[rfcs#3403]: https://github.com/rust-lang/rfcs/pull/3403
[rfcs#3579]: https://github.com/rust-lang/rfcs/pull/3579
[rfcs#3724]: https://github.com/rust-lang/rfcs/pull/3724
[goal-2025h1]:
  https://rust-lang.github.io/rust-project-goals/2025h1/verification-and-mirroring.html
[goal-2026]: https://goals.rust-lang.org/2026/mirroring.html
[PEP 458]: https://peps.python.org/pep-0458/
[hackage]: https://github.com/haskell/hackage-security
[sigstore root-signing]: https://github.com/sigstore/root-signing
[go-sumdb]: https://go.dev/ref/mod#checksum-database

## Unresolved questions

[unresolved-questions]: #unresolved-questions

This series of RFCs does not cover adding signatures from crate authors,
registries other than crates.io or the existing GPG signatures on release
artifacts. These items can be handled by future RFCs.

## Future possibilities

[future-possibilities]: #future-possibilities

- **Mirror auto discovery**: Using a mirror for cargo or rustup requires manual
  configuration. Mirrors could be auto discovered to enable scenarios like
  hosting a temporary mirror at a conference, or automatic configuration of a
  corporate mirror.
- **Transparency log**: Using a transparency log over the list of merkle roots
  would allow auditing of every state that crates.io has published.
