- Feature Name: `tuf-rustup`
- Start Date: 2026-11-09
- Authors: Arlo Siemsen
- RFC PR: [rust-lang/rfcs#4043](https://github.com/rust-lang/rfcs/pull/4043)
- Rust Issue: [rust-lang/rustup#0000](https://github.com/rust-lang/rustup/issues/0000)

## Summary
[summary]: #summary

Build the Rust Project TUF repository's root (RFC 4039) into rustup. rustup then:

- Verifies every channel manifest it uses against the repository (RFC 4042), and
  through the manifest's hashes, every component it installs.
- Verifies its own self-updates against the repository before running them.

rustup releases are published as targets, signed by rustup's release
automation.

**This RFC is part of a series of RFCs on securing Rust's distribution with
TUF:**

- [RFC 4038](https://github.com/rust-lang/rfcs/pull/4038): TUF context
- [RFC 4039](https://github.com/rust-lang/rfcs/pull/4039): Rust Project TUF repository
- [RFC 4040](https://github.com/rust-lang/rfcs/pull/4040): Merkle tree index for sparse registries
- [RFC 4041](https://github.com/rust-lang/rfcs/pull/4041): Signed registry index
- [RFC 4042](https://github.com/rust-lang/rfcs/pull/4042): Channel manifest layout and signing
- RFC 4043: Signed rustup releases and self-update (this RFC)

[rfcs#3724]: https://github.com/rust-lang/rfcs/pull/3724
[rfc4033]: https://github.com/rust-lang/rfcs/pull/4038

## Motivation
[motivation]: #motivation

rustup installs compilers and replaces itself. Both are code that runs with
the user's privileges, fetched today over HTTPS with no signature checks.
Self-update is the most sensitive: a modified `rustup-init` runs immediately.
rustup is also the path by which Cargo, and so the root that RFC 4041 builds
into Cargo, reaches users. Verifying what rustup installs is the base for the
rest of the series.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

For users, nothing changes when things work. `rustup update`,
`rustup toolchain install` and `rustup self update` work as before, and fail
with an error if a manifest or update does not verify:

```text
error: failed to verify 'channels/stable/current.toml' against the TUF repository
  timestamp metadata expired at 2026-11-08T12:00:00Z
```

Mirrors keep working. `RUSTUP_DIST_SERVER` still controls where components
come from. A new variable, `RUSTUP_TUF_SERVER`, controls where TUF metadata
and manifests come from, and can point to an untrusted mirror, because rustup
verifies everything it serves. Neither variable can change the root of trust,
which is built into rustup.

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

### Root of trust
[root-of-trust]: #root-of-trust

- rustup embeds a version of the repository's root metadata at build time.
  Each rustup release embeds the newest root.
- rustup keeps verified metadata in `$RUSTUP_HOME/tuf/`. On every refresh it
  follows the chain of newer roots from the newest one it trusts, so an old
  rustup still reaches the current root, and cannot be rolled back to an older
  one.
- The root cannot be overridden by configuration. Tests use a build-time
  option.
- The first install of rustup, through `rustup-init.sh` or a downloaded
  `rustup-init`, is trusted on first use over HTTPS. Everything after that
  chains to the embedded root.

### Channel manifests
[channel-manifests]: #channel-manifests

To resolve a toolchain name, rustup:

1. Refreshes the TUF metadata from `RUSTUP_TUF_SERVER`, at most once per
   process.
2. Maps the name to a target, as described in RFC 4042.
3. Downloads the target and checks its length and hashes.
4. Downloads components from `RUSTUP_DIST_SERVER` and checks them against the
   manifest, as today.

The `.sha256` and `.asc` files are not used. They stay in `dist/`, and the
project's GPG signing does not change (RFC 4042). v1 manifests are not
supported.

### Implementation
[implementation]: #implementation

rustup verifies with [tuffet], the client library that Cargo also uses.
tuffet downloads through rustup's own download backends. rustup selects
tuffet's crypto backend to match its TLS backend: RustCrypto with native-tls,
and aws-lc-rs with rustls. Verification therefore adds no second crypto
library. RFC 4039 explains the choice of tuffet.

[tuffet]: https://crates.io/crates/tuffet

### Self-update
[self-update]: #self-update

The `rustup` role signs these targets:

| Target | Contents |
| --- | --- |
| `rustup/release-stable.toml` | The current rustup version. |
| `rustup/archive/<version>/<target>/rustup-init[.exe]` | Each release's binaries. |
| `rustup/dist/<target>/rustup-init[.exe]` | The current release's binaries, for the website and `rustup-init.sh`. |
| `rustup/rustup-init.sh` | The install script. |

`rustup self update`, and the update check in `rustup update`:

1. Refresh the TUF metadata.
2. Download and verify `rustup/release-stable.toml`.
3. If it names a newer version, download and verify
   `rustup/archive/<version>/<target>/rustup-init`, and only then run it.

`RUSTUP_UPDATE_ROOT` is ignored for verified downloads. `RUSTUP_VERSION`
still selects a version, which must be in the archive.

### The `rustup` role
[rustup-role]: #rustup-role

The top-level targets role delegates `rustup/*` and `rustup/dist/*/*` to the
`rustup` role, and `rustup/archive/*/*/*` to the `rustup-archive` role. Both
are signed by the `rustup` key, an online key that only the rustup release
automation can use (RFC 4039). That key cannot sign toolchain manifests, and the
toolchain release key cannot sign rustup releases. The release automation
opens a signing event that adds the release's binaries and updates
`release-stable.toml` and `rustup/dist/`, and signs it. rustup releases can be
months apart, so the automation also renews both roles on a schedule.

Self-update runs code immediately, so offline signing was considered (see
[Rationale and alternatives][rationale-and-alternatives]).

The archive of every rustup release since 0.2.0 is about 1,650 targets, so
its metadata is about 370 KB. That is why the archive is a separate role: an
update check reads only the `rustup` role's metadata (about 13 KB), and rustup
downloads the archive's metadata only when it actually installs an update.

### Configuration
[configuration]: #configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `RUSTUP_TUF_SERVER` | `https://static.rust-lang.org/tuf` | Where TUF metadata and targets are downloaded from. |
| `RUSTUP_DIST_SERVER` | `https://static.rust-lang.org` | Where components are downloaded from. Unchanged. |
| `RUSTUP_UPDATE_ROOT` | | No longer used for verified self-updates. |

### Rollout
[rollout]: #rollout

1. Verification is available behind `RUSTUP_TUF_SERVER` and off by default.
   The prototype is at this stage.
2. Verification is on by default, with a way to turn it off, such as
   `RUSTUP_TUF=0`, for mirrors that do not serve the TUF repository yet.

## Drawbacks
[drawbacks]: #drawbacks

- A wrong system clock makes rustup fail. Errors must say so.
- Mirrors that only copy `dist/` need to copy the TUF repository too.
- Extra requests on every update: `timestamp.json`, and other metadata when it
  changes.
- If the repository's metadata expires because of an operational failure,
  every rustup update fails until it is renewed.

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

### State in `$RUSTUP_HOME/tuf` rather than `~/.cargo/tuf`
[state-location]: #state-location

[RFC 3724][rfcs#3724], which this series supersedes, shared one directory
between rustup and Cargo. Each tool has its own update cadence, locking and
lifecycle. Sharing would add coordination without saving more than a few
kilobytes.

### Verify the GPG signatures instead
[gpg]: #gpg

The project already signs artifacts with GPG. Checking those signatures would
protect against modification, but not against rollback or freeze. The key
also could not be rotated without a rustup update. It would also not help
Cargo.

### Offline keys for rustup releases
[offline-rustup]: #offline-rustup

rustup releases are rare, a few a year, so a threshold of people signing each
one would be practical, and would protect self-update from a stolen online
key. But it would give people keys they do not hold today, and rustup is
moving to the same automated process as toolchain releases. A stolen online
key could also sign a toolchain manifest, which runs code just the same. The
two should have the same protection.

### Sign rustup with platform code signing
[code-signing]: #code-signing

Authenticode and Apple notarization protect the first install on those
platforms, and are worth doing anyway. They do not cover Linux, channel
manifests, rollback or freshness.

## Prior art
[prior-art]: #prior-art

- The prototype: rustup's `RUSTUP_TUF_SERVER` support, verifying against the
  prototype repository.
- Bottlerocket updates its OS through TUF, with [tough].
- Datadog's agent verifies integrations through TUF.

[tough]: https://github.com/awslabs/tough

## Unresolved questions
[unresolved-questions]: #unresolved-questions

- Whether `RUSTUP_TUF_SERVER` defaults to a path under `RUSTUP_DIST_SERVER`
  when only the latter is set, so that existing mirror configuration keeps
  working once mirrors copy the repository.
- How long a rustup that has not been updated can go without a newer root.
  TUF allows chaining from an expired root, but the chain must still be
  served.

## Future possibilities
[future-possibilities]: #future-possibilities

- Automatic discovery of verified mirrors, in a later RFC (see the future possibilities
  of [RFC 4038][rfc4033]). Until then, mirrors are
  configured with `RUSTUP_TUF_SERVER` and `RUSTUP_DIST_SERVER`. How rustup
  falls back between several mirrors is left to the implementation.
- Signed installers for the first install on every platform.
