- Feature Name: `tuf-channel-manifests`
- Start Date: 2026-11-09
- Authors: Arlo Siemsen
- RFC PR: [rust-lang/rfcs#4042](https://github.com/rust-lang/rfcs/pull/4042)
- Rust Issue: N/A

## Summary
[summary]: #summary

Publish every toolchain channel manifest as a target in the Rust Project's TUF
repository (RFC 4039), under a new layout:

- `channels/stable/`, `channels/beta/` and `channels/nightly/`, one directory
  per channel. Each holds the channel's current manifest, `current.toml`, and
  for stable and beta, the manifest of every version.
- `channels/archive/YYYY/` for manifests by date.

The layout is the core of this RFC. TUF decides which key may sign a file by
its path, so giving each kind of manifest its own directory makes each one a
separate role, with its own key. That keeps the files that change daily
small, lets past years be frozen under offline keys, and lets any kind of
manifest move to different keys later, such as stable releases to offline
keys, by changing one delegation.
Components stay where they are, and are verified through the hashes in the
signed manifests. The existing `dist/` layout does not change.

The main question this RFC asks reviewers is whether this split of manifests
into roles is right, and whether it will hold up as releases and signing
practices change. The details of the release process are implementation
details, and may change without another RFC.

**This RFC is part of a series of RFCs on securing Rust's distribution with
TUF:**

- [RFC 4038](https://github.com/rust-lang/rfcs/pull/4038): TUF context
- [RFC 4039](https://github.com/rust-lang/rfcs/pull/4039): Rust Project TUF repository
- [RFC 4040](https://github.com/rust-lang/rfcs/pull/4040): Merkle tree index for sparse registries
- [RFC 4041](https://github.com/rust-lang/rfcs/pull/4041): Signed registry index
- RFC 4042: Channel manifest layout and signing (this RFC)
- [RFC 4043](https://github.com/rust-lang/rfcs/pull/4043): Signed rustup releases and self-update

[rfcs#3724]: https://github.com/rust-lang/rfcs/pull/3724

## Motivation
[motivation]: #motivation

A channel manifest lists every component of a toolchain with its hash. Signing
the manifests therefore secures every toolchain install, without signing the
tens of thousands of component archives.

The manifests already exist under `static.rust-lang.org/dist/`, but that
layout does not suit TUF well:

- Current manifests (`dist/channel-rust-stable.toml`), versioned manifests
  (`dist/channel-rust-1.90.0.toml`) and beta manifests
  (`dist/channel-rust-1.91-beta.toml`) share one directory, and differ only in
  how their file names are spelled. Delegating them to different roles takes
  patterns that encode version formats (see
  [Keep the `dist/` paths as targets][keep-dist-paths]).
- Dated directories (`dist/2025-01-02/`) mix manifests with components, and
  one role covering every date grows by more than 400 targets a year,
  forever. Every client refresh would download that role's metadata.
- The directory also holds legacy files: v1 manifests, `.sha256` and `.asc`
  files.

TUF serves its targets from its own tree, with hash-prefixed names for
consistent snapshots, so the TUF layout does not have to match `dist/`.

The layout matters because TUF delegates by path. A role is trusted for the
paths that match its patterns, so the directory a manifest lives in decides
which key can sign it. That separation is what keeps the metadata small for
clients, lets historical manifests be protected more strongly than new ones,
and lets the project change how any one kind of manifest is signed without
touching the others.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

Each toolchain name that rustup accepts maps to one target:

| Toolchain | Target |
| --- | --- |
| `stable` | `channels/stable/current.toml` |
| `beta` | `channels/beta/current.toml` |
| `nightly` | `channels/nightly/current.toml` |
| `1.90` | `channels/stable/1.90.toml` |
| `1.90.0` | `channels/stable/1.90.0.toml` |
| `1.91-beta` | `channels/beta/1.91-beta.toml` |
| `1.91.0-beta.2` | `channels/beta/1.91.0-beta.2.toml` |
| `nightly-2025-01-02` | `channels/archive/2025/01-02/nightly.toml` |
| `beta-2025-01-04`, `stable-2025-01-09` | `channels/archive/2025/01-04/beta.toml`, ... |
| `1.90.0-2025-09-18` | `channels/archive/2025/09-18/1.90.0.toml` |

Each file is byte for byte the manifest that `dist/` serves. The release
process keeps publishing `dist/` as today, and adds the targets.

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

### Delegations
[delegations]: #delegations

The top-level targets role (RFC 4039) delegates:

| Role | Paths | Keys | Changes |
| --- | --- | --- | --- |
| `channels-stable` | `channels/stable/*` | Release automation, online | Each stable release |
| `channels-beta` | `channels/beta/*` | Release automation, online | Each beta release |
| `channels-nightly` | `channels/nightly/*` | Release automation, online | Daily |
| `channels-archive-YYYY` | `channels/archive/YYYY/*/*` | Release automation, online, during year YYYY. Root quorum, offline, from the following January. | Daily during YYYY, then never |

- Each archive role covers one calendar year. The role for the next year is
  delegated before the year begins, so that release automation can always
  sign.
- In January, as part of its yearly renewal (RFC 4039), the root quorum signs an
  event that moves the previous year's role to the quorum's offline keys.
  From then on, a stolen online key cannot change that year's manifests. See
  [Offline keys for past years][offline-past-years] for why.
- Each channel is one role, so the channel's current manifest and its
  versioned manifests are signed together. A stable release updates
  `current.toml`, `1.91.0.toml` and `1.91.toml` in one version of
  `channels-stable`.
- Clients download a role's metadata only when its version changes, and only
  for roles on the path to the target they want. Updating `stable` downloads
  `channels-stable` after each stable release and renewal. Updating `nightly`
  downloads `channels-nightly`, which lists one file, every day.

In the prototype, which covers every manifest since 2016, an archive role's
metadata is about 90 KB per year, `channels-stable` 36 KB and
`channels-beta` 51 KB. `channels-nightly` is under 1 KB. (The prototype still
keeps the current manifests in a separate `channels/current/` directory.)

### Release process
[release-process]: #release-process

`promote-release` already uploads manifests to `dist/`. In addition, for each
release, it:

1. Uploads each new manifest to the TUF repository's target storage, under
   its hash-prefixed name.
2. Opens a signing event that adds the targets to the right roles, and signs
   it with the `channels` key. For a nightly, that is
   `channels/nightly/current.toml` and
   `channels/archive/YYYY/MM-DD/nightly.toml`.
3. Repository CI checks that the uploaded files match, then merges and
   publishes the event automatically.

A release is not complete until its event is published.

### Existing `dist/` layout
[existing-dist]: #existing-dist-layout

`dist/` is not replaced. Release automation keeps publishing it as today, for
clients that do not verify through TUF, for mirrors, and for anyone
downloading by hand. There are no immediate plans to remove it.

### Checksums and GPG signatures
[checksums-and-gpg]: #checksums-and-gpg-signatures

This RFC does not change the `.sha256` and `.asc` files in `dist/`, or how the
project signs with GPG. They are not published as TUF targets: clients that
verify through TUF have no need for checksums signed by a weaker key. Whether
the project keeps GPG, or gives Linux distributions a different key to sign
individual files or a checksum file is out of scope.

### Signing keys
[signing-keys]: #signing-keys

- The `channels` key is an online key in KMS. Only the release automation can
  sign with it (RFC 4039). It signs `channels-stable`, `channels-beta`,
  `channels-nightly`, and the current year's archive role.
- The archive roles of earlier years are signed by offline keys: the root
  quorum's hardware tokens. They change only to be renewed.
- The release automation renews its roles on a schedule, so that
  `channels-stable` does not expire between releases.

For now, stable releases are signed with the online key like every other
release (see [Offline keys for stable releases][stable-offline]). That is easy
to change later. Every stable manifest except the dated copies is in
`channels/stable/`, so the root quorum can move `channels-stable` to offline
keys in one signing event. Clients and the layout do not change.

### Components
[components]: #components

Component archives are not targets. rustup downloads them from the dist server
as today, and checks them against the hashes in the verified manifest. This
keeps the repository small: one target per manifest instead of one per
component, target and release.

### Historical manifests
[historical-manifests]: #historical-manifests

Every v2 manifest since 2016 is added once, so that existing toolchains are
verifiable. Manifests from before the current year go into the frozen archive
roles, in a backfill event that the root quorum signs. The
backfill checks each file against the `.sha256` file next to it in `dist/`.
v1 manifests are not added. rustup does not use them when TUF is enabled.

## Drawbacks
[drawbacks]: #drawbacks

- The same manifest is published at two paths, which release tooling and
  mirrors have to keep consistent.
- One more step in every release, which can fail. A release whose event
  fails is invisible to TUF clients, though still visible to older ones.
- Releases reach TUF clients later than they reach `dist/`, by the time it
  takes to check, merge and publish the event.
- Archive roles need a yearly freeze event and renewals.

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

### Keep the `dist/` paths as targets
[keep-dist-paths]: #keep-the-dist-paths-as-targets

TUF patterns could be written against the existing layout. A year's archive
is `dist/2025-*/channel-rust-*.toml`, and the current manifests are three
exact paths. Beta manifests always contain `-beta`:
`dist/channel-rust-1.*-beta.toml` and `dist/channel-rust-1.*-beta.*.toml`.
Stable versions cannot use `*`, because `dist/channel-rust-1.*[0-9].toml`
also matches `1.91.0-beta.2`. They need a pattern for each shape of version
number, such as `dist/channel-rust-1.[0-9][0-9].[0-9].toml`: nine patterns to
cover one- to three-digit minor versions with and without a patch number.

That works, and would avoid publishing each manifest at a second path. But:

- Which key may sign a manifest would depend on character classes being
  disjoint, rather than on its directory. A mistake would let one role sign
  another's files, and would be easy to miss in review.
- Version formats would become part of the root of trust. A new shape of
  version, such as Rust 2.0 or a three-digit patch number, would need a new
  delegation signed by the root quorum before it could be released.

A layout with a directory per role makes each role's authority obvious from
its path, and independent of how versions are spelled. Consistent snapshots
need a hash-prefixed copy of each manifest either way, so the new tree adds no
upload.

### One directory per channel
[directory-per-channel]: #one-directory-per-channel

The current manifests could instead share a `channels/current/` directory and
role. That role would be about 1 KB, but it would change every day with each
nightly, so `stable` users would download it daily.

Putting each current manifest in its channel's directory:

- Makes each channel one role, so that who can sign a channel is one
  delegation. Moving stable releases to offline keys changes only the keys of
  `channels-stable`, rather than splitting a shared role.
- Updates one role per release, rather than two.

The cost is that `stable` and `beta` users download a larger role, 36 KB and
51 KB in the prototype, when it changes, instead of 1 KB every day. For
`stable`, that is about 15 downloads a year, a similar total.

### One role for all manifests
[one-role]: #one-role

The simplest design, but every client refresh would download metadata listing
every manifest since 2016, about 1 MB and growing. A stolen online key could
also rewrite any of them.

### Offline keys for stable releases
[stable-offline]: #offline-keys-for-stable-releases

[RFC 3724][rfcs#3724], which this series supersedes, had the release team
sign stable and beta releases with a 3-of-N quorum. That protects stable
releases from a stolen online key. But the release process is now automated: a release team member
starts a release with one command, cannot change its contents, and has no
access to signing keys. A quorum would make every release need three people
with hardware tokens, and would give those people keys they do not have today.
The release team asked for releases to stay automated.

This RFC therefore signs stable releases with the online key for now. The
layout keeps the other option open: if the project later decides stable
releases need people to sign them, only the delegations change (see
[Signing keys][signing-keys]).

### Offline keys for past years
[offline-past-years]: #offline-keys-for-past-years

A year's manifests never change once the year is over. They still matter:
projects pin dated toolchains, such as `nightly-2024-05-01` in
`rust-toolchain.toml`, and install them on new machines for years. If the
`channels` key signed them forever, anyone who stole it could change any past
toolchain, and users would install the change the next time they set up a
pinned project.

Moving each past year to offline keys bounds what the `channels` key controls
to the current year, and the previous year until the January event. A key
that signs every night cannot rewrite history.

- **Why not offline keys for the current year?** Nightlies are published
  every day without people, and the release team asked for releases to stay
  automated.
- **Why the root quorum?** RFC 4039 has no team quorums. The root quorum already
  meets every January to renew root and targets, so the freeze adds no
  separate event. Signing a frozen year needs no judgment about its contents.
  The quorum confirms only that the role being frozen is the one that was
  published.
- **Why yearly?** A shorter period, such as a month, would leave less online,
  but would need people to sign twelve times a year. A year matches the
  existing renewal.
- **Cost.** Each frozen year is one more role to renew at the yearly event,
  and so one more signature for each quorum member to make.

### Hashed bin delegations
[hashed-bins]: #hashed-bins

TUF's hashed bins spread targets over roles by hash. They bound metadata size,
but say nothing about authority, and they do not allow freezing the past.
Year-based roles do both.

## Prior art
[prior-art]: #prior-art

- PyPI's [PEP 458] uses hashed bin delegations for its projects.

[PEP 458]: https://peps.python.org/pep-0458/

## Unresolved questions
[unresolved-questions]: #unresolved-questions

- Versioned manifests, such as `channels/stable/1.70.0.toml`, stay under the
  online key forever, and `channels-stable` and `channels-beta` grow with
  every release. Should releases from past years move to offline keys as well,
  for example into a frozen role per year? That would also bound the size of
  the roles that `stable` and `beta` users download.
- How pre-release staging (`dev-static.rust-lang.org`) works with TUF: a
  separate staging repository, or staged events in the same one. This is
  mostly a question for the release process, and can be settled during
  implementation.

## Future possibilities
[future-possibilities]: #future-possibilities

- Mirrors of `dist/` that rustup can use without trusting them, verified
  through the signed manifests.
- Signing stable releases with offline keys, by moving `channels-stable` to
  them (see [Signing keys][signing-keys]).
- Signing other release artifacts, such as the source tarball and installers,
  as targets.
- Serving `dist/` from the TUF target tree, so that manifests are published
  only once.
