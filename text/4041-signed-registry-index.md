- Feature Name: `signed-registry-index`
- Start Date: 2026-11-09
- Authors: Arlo Siemsen
- RFC PR: [rust-lang/rfcs#4041](https://github.com/rust-lang/rfcs/pull/4041)
- Rust Issue: [rust-lang/cargo#0000](https://github.com/rust-lang/cargo/issues/0000)

## Summary
[summary]: #summary

Let crates.io sign its `config.json`. Combined with the merkle tree index of
RFC 4040, `config.json` contains the root hash of the whole index, so one signature
covers every index file. Since each index file also has a `.crate` file hash, it also covers
every `.crate` file.

The signature is made using a key distributed via the Rust Project's TUF repository.

This RFC covers crates.io only. Signing for other registries is a
[future possibility][alternative-registries].

**This RFC is part of a series of RFCs on securing Rust's distribution with
TUF:**

- [RFC 4038](https://github.com/rust-lang/rfcs/pull/4038): TUF context
- [RFC 4039](https://github.com/rust-lang/rfcs/pull/4039): Rust Project TUF repository
- [RFC 4040](https://github.com/rust-lang/rfcs/pull/4040): Merkle tree index for sparse registries
- RFC 4041: Signed registry index (this RFC)
- [RFC 4042](https://github.com/rust-lang/rfcs/pull/4042): Channel manifest layout and signing
- [RFC 4043](https://github.com/rust-lang/rfcs/pull/4043): Signed rustup releases and self-update


## Motivation
[motivation]: #motivation

Cargo currently trusts whatever `index.crates.io` serves over HTTPS.
The threat model in [RFC 4038][rfc4033] lists what an
attacker in that path can do: add or change versions, change dependencies,
hide yanks, or serve an old index. Signing the index prevents these attacks, and
makes it safe to fetch the index and crates from an untrusted mirror.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

### For users
[for-users]: #for-users

Nothing changes when things work. Cargo verifies crates.io's index whenever it
updates it. If verification fails, Cargo stops with an error instead of using
the index:

```text
error: failed to verify the index of `crates.io`

Caused by:
  signed config.json expired at 2026-11-08T12:00:00Z

note: check that the system clock is correct
```

An expired signature means either that something between Cargo and crates.io
is serving stale data, or that the system clock is wrong. Users who cannot
resolve a failure can turn verification off (see
[Configuration and rollout][configuration]).

### For crates.io
[for-crates-io]: #for-cratesio

Adds a "signed" item to `config.json` that contains a TUF-style (signed, signatures) envelope:

```json
{
  "dl": "https://static.crates.io/crates",
  "api": "https://crates.io",
  "signed": {
    "_type": "cargo-registry",
    "version": 18724951,
    "expires": "2026-11-10T12:00:00Z",
    "data": {
      "dl": "https://static.crates.io/crates",
      "api": "https://crates.io",
      "merkle": { "sha256": "0c5e2f..." }
    }
  },
  "signatures": [
    { "keyid": "online-2026-10", "sig": "3045022100..." }
  ]
}
```

Cargo versions that know about signing use only `signed.data`. Older versions
ignore `signed` and `signatures` and use the unsigned fields, which
crates.io keeps for them.

The keys that may sign are listed in a file that the Rust Project's TUF
repository publishes. Rotating a key is a TUF signing event.

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

### The signed configuration
[signed-configuration]: #the-signed-configuration

`config.json` may contain:

- `signed`: an object with:
  - `_type`: the string `"cargo-registry"`.
  - `version`: an integer that increases with every signed configuration.
  - `expires`: an RFC 3339 time after which the configuration must not be
    trusted.
  - `data`: the registry configuration, with the same fields as `config.json`.
- `signatures`: an array of objects with `keyid` (a string) and `sig` (the
  hex-encoded signature).

Each signature covers the canonical JSON of `signed`, as
TUF metadata does, including any fields Cargo does not recognize. Cargo
verifies signatures over `signed` exactly as received, and decodes it only
after they verify. Key types and signature schemes are the same as TUF.

### Trusted keys
[trusted-keys]: #trusted-keys

The Rust Project's TUF repository (RFC 4039) publishes the target
`crates/trusted-keys.json`, which lists the keys trusted to sign crates.io's
`config.json`, in TUF's key format, with a threshold. Where Cargo fetches the
repository from is an [unresolved question][unresolved-questions]. For
example:

```json
{
  "keys": {
    "online-2026-10": {
      "keytype": "ecdsa",
      "scheme": "ecdsa-sha2-nistp256",
      "keyval": { "public": "-----BEGIN PUBLIC KEY-----\n..." }
    }
  },
  "threshold": 1
}
```

Key IDs are labels for looking up keys. Each distinct key counts once toward
the threshold.

### Roots of trust
[roots-of-trust]: #roots-of-trust

Cargo is shipped with the trusted root TUF metadata for the Rust Project embedded
in the binary.

### Verification
[verification]: #verification

When verification is enabled (see [Configuration and rollout][configuration])
and Cargo updates the crates.io index:

1. Load the trusted keys:
   - If Cargo has cached TUF metadata, and every cached metadata file,
     including `timestamp.json`, is unexpired, use the cached metadata and
     `crates/trusted-keys.json` without contacting the TUF repository (see
     [Caching TUF metadata][caching-tuf]).
   - Otherwise, refresh the Rust Project's TUF metadata, and download
     `crates/trusted-keys.json` if it changed.

   Any TUF error is fatal.
2. Download `config.json`, up to a fixed maximum size. If it has no `signed`
   field, fail.
3. Check that a threshold of trusted keys signed `signed`. If they did not,
   and step 1 used cached metadata, refresh the TUF metadata as in step 1 and
   check again. The keys may have been rotated since the metadata was cached.
4. Check `_type`.
5. Check that `version` is not lower than the version of the configuration
   Cargo accepted last. The check is skipped if the trusted keys have changed
   since then, so that rotating a key recovers from a stolen key that signed a
   very high version.
6. Check that `expires` is in the future.
7. Use `signed.data` as the registry configuration. Ignore the unsigned
   fields.
8. Store the configuration as the last accepted one.

Index files are read using the merkle tree protocol (RFC 4040) using the root
in `signed.data`.

When Cargo is not updating the index, it uses the last accepted configuration without checking
expiration. This matches how Cargo already uses its cached index. Expiry
protects against servers replaying old data, which a cached copy cannot do.

### Caching TUF metadata
[caching-tuf]: #caching-tuf-metadata

A full TUF refresh costs at least two requests in sequence, one for the next
root version and one for `timestamp.json`, before Cargo can fetch
`config.json`. The trusted keys change only when crates.io's key is rotated,
so Cargo reuses its verified TUF metadata until any of it expires, and fetches
only `config.json` on each update. This is a departure from the TUF
specification, which has clients download the timestamp on every update.

This does not weaken the guarantees against an attacker in the delivery path.
TUF already lets such an attacker withhold new metadata by replaying the
last `timestamp.json`, which a client accepts until it expires. So even a
client that refreshes on every update may keep trusting a revoked key until
its timestamp expires. Caching until expiry gives the same bound: at most the
timestamp's lifetime, 1 day (RFC 4039).

What changes is the typical case. Suppose an attacker holds a stolen crates.io
key and serves `config.json` from a mirror, but cannot block the TUF
repository. A client that always refreshes would stop trusting the key as soon
as the quorum revokes it. A caching client may keep trusting it for up to a
day. The worst case is unchanged, and the window is bounded either way.

Two rules keep caching safe:

- **Every cached metadata file must be unexpired**, not only the timestamp. If
  any role in the chain to `crates/trusted-keys.json` has expired, Cargo
  refreshes.
- **The window depends on RFC 4039's timestamp lifetime.** If that lifetime grows,
  so does the time a revoked key may be trusted. RFC 4039 should not lengthen it
  without considering this.

When crates.io rotates its key, clients holding cached metadata do not know
the new key. Step 3 of [Verification][verification] handles this: a
`config.json` that the cached keys cannot verify triggers one refresh before
Cargo fails. A refresh only adds information that TUF has verified, so it
cannot be used to make Cargo accept anything it otherwise would not.

### Configuration and rollout
[configuration]: #configuration-and-rollout

Verification applies when Cargo reads crates.io directly with the sparse
protocol. It does not apply when:

- **The git protocol is used** (`registries.crates-io.protocol = "git"`). The
  git index is not signed.
- **crates.io is replaced with another source** through
  `[source.crates-io] replace-with`, such as a vendored directory, a local
  registry, or a proxy registry. Cargo reads the replacement as it does today.
  Checksums in `Cargo.lock` still protect locked dependencies. Verified
  mirrors are a [future possibility][future-possibilities].

Verification can be turned off in Cargo configuration:

```toml
[registries.crates-io]
tuf = false
```

or with the environment variable `CARGO_REGISTRIES_CRATES_IO_TUF=false`.

The opt-out is local configuration, so a server or mirror cannot use it to
downgrade a client. A client that has not opted out still rejects a
`config.json` whose signatures were stripped.

Rollout:

1. Verification is available behind `-Ztuf`, and off by default. The
   prototype is at this stage.
2. Verification is on by default for crates.io, and can be turned off with
   `registries.crates-io.tuf`.
3. Whether the opt-out is later removed is an
   [unresolved question][unresolved-questions]. It could also produce a warning
   when disabled.

### crates.io
[crates-io]: #crates-io

- The Rust Project repository delegates `crates/*` to a `crates` role, held by
  the root quorum (RFC 4039). There is no separate crates.io team quorum.
- The `crates` role signs `crates/trusted-keys.json`, which lists crates.io's
  online signing key. It changes only when that key is rotated.
- That key lives in a cloud KMS, and only the crates.io index update job can
  use it. The job has no access to the TUF repository (RFC 4039).
- Whenever crates.io updates the Merkle root, it signs a new `config.json`
  with a higher version and new expiration. If no crates are published for a
  fixed interval, crates.io re-signs `config.json` anyway, so that it does not
  expire.
- crates.io keeps the unsigned fields in `config.json` for older Cargo
  versions, and keeps serving the per-file sparse index.

### Threats
[threats]: #threats

| Threat | Result |
| --- | --- |
| A server changes an index file, adds a version or changes dependencies. | The file does not match the tree under the signed root. |
| A server changes a `.crate` file. | The file does not match the checksum in a verified index file. |
| A server serves an old `config.json` to hide new versions or yanks. | Rejected if older than the last accepted one, or after the (short) expiration. |
| A server strips the signatures. | Rejected: Cargo requires crates.io's `config.json` to be signed, unless the user has turned verification off. |
| crates.io's online key is stolen. | The attacker can sign an index until the root quorum replaces the key in `trusted-keys.json`, and then for up to one timestamp lifetime (1 day) for clients that cached the old keys ([Caching TUF metadata][caching-tuf]). |
| The `crates` role's keys are stolen. | The root quorum replaces the delegation. |

### TUF properties for the index
[tuf-properties]: #tuf-properties-for-the-index

The index is not stored in the TUF repository, so it does not get TUF's
guarantees automatically. This table shows how each property that TUF gives
its targets applies to the index under this RFC and RFC 4040.

| Property | How TUF provides it for targets | How the index gets it |
| --- | --- | --- |
| Integrity | Targets metadata lists each file's length and hashes. | Tree nodes and index files are named by hash, starting from the root hash in the signed `config.json`. `.crate` files are checked against `cksum`. |
| Correct name | A target's hashes are listed under its path. | A leaf entry pairs a name with its file's hash, and lookup checks the name. |
| No rollback | Metadata versions never decrease. | `config.json`'s `version` never decreases ([Verification][verification] step 5). |
| No indefinite freeze | Metadata expires. | `config.json` expires. |
| No mix-and-match | The snapshot lists one version of every targets metadata file. | One root hash covers the whole tree. |
| No endless data | Metadata lists lengths, and clients limit metadata without one. | Each sized hash bounds its object's size (RFC 4040). Cargo limits the size of `config.json`. |
| Key rotation and revocation | Delegations, and root rotation. | `crates/trusted-keys.json`, signed by the `crates` role, lists the keys. Rotating a key needs no client release. |
| Thresholds | Each role has a threshold. | `trusted-keys.json` has a threshold. |
| Consistency with the rest of the repository | The snapshot ties every metadata file to one state of the repository. | **Not provided.** `config.json` is outside the snapshot. See below. |

TUF's snapshot means a client never combines metadata from different states
of the repository. `config.json` is outside the snapshot, so Cargo cannot tell
which state of the TUF repository a given `config.json` was signed alongside.
What this allows is limited:

- Cargo uses TUF metadata that is unexpired, refreshed or cached
  ([Verification][verification] step 1), so it uses the current trusted keys,
  to within the timestamp's lifetime.
- Once a key is removed from `trusted-keys.json`, a `config.json` it signed is
  rejected, whatever its version.
- A server can serve an older `config.json` that is still unexpired and not
  older than the last one Cargo accepted, which is the same freeze that expiry
  already bounds.

### Why not store the Merkle tree in the TUF repository?
[why-not-tree-in-tuf]: #why-not-store-the-merkle-tree-in-the-tuf-repository

The tree's nodes could be TUF targets of the `crates` role. That would close
the gap above, but:

- Every publish would add `depth + 2` targets, and a new version of the
  `crates` role, snapshot and timestamp, so the repository would change
  thousands of times a day. This is the problem that keeping `config.json` out
  of the repository avoids ([Why not make `config.json` a TUF
  target?][why-not-a-target]).
- The `crates` role would list every node in the tree, and so grow with the
  number of crates.

## Drawbacks
[drawbacks]: #drawbacks

- A wrong system clock makes updates fail. Cargo's error has to make that
  obvious.
- crates.io must sign `config.json` regularly. If it stops, every Cargo
  update fails.
- Another cache directory. Most updates make no extra requests, because Cargo
  reuses its TUF metadata until it expires. About once a day, an update also
  refreshes the TUF metadata, which costs two requests when nothing changed.
- A revoked crates.io key may still be trusted for up to a day by clients that
  cached the TUF metadata before it was revoked.

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

### Why not make `config.json` a TUF target?
[why-not-a-target]: #why-not-make-configjson-a-tuf-target

The configuration changes on every publish. As a TUF target, every publish
would need new targets, snapshot and timestamp metadata, so the repository
would change thousands of times a day. Every client, rustup included, would
download a new snapshot on almost every update, and Cargo would make four
requests in sequence before learning the index's root. [RFC 4038][rfc4033] covers
this in detail.

A self-contained envelope signed by a key that TUF distributes keeps the TUF
repository changing only when keys change. The envelope has its own version
and expiry, so it gets the same rollback and freeze protection.


### Why sign `config.json` instead of the root hash alone?
[why-config]: #why-config

`config.json` also says where to download crates and which API to use. Signing
it all keeps an attacker from redirecting downloads, although the checksums
would catch a modified crate anyway. It also leaves room for future signed
fields.

### Why a short expiry?
[why-short-expiry]: #why-a-short-expiry

Expiry bounds how long a server can hide a yank or a new version. Shorter
expiry means less exposure, and more risk that a crates.io outage stops Cargo.
The exact value is an [unresolved question][unresolved-questions].

### Embedded root or trust on first use for crates.io
[embedded-root]: #embedded-root

The prototype trusts the repository's root on first use. An embedded root
removes the gap before that first use, at the cost of tying Cargo releases to
the repository's root. Root rotation is safe for old clients, because TUF
chains roots.

## Prior art
[prior-art]: #prior-art

- [PEP 458] signs PyPI's index with TUF, with every project as a target.
- [Go's checksum database][go-sumdb] signs a log of module hashes, and the Go
  command trusts a built-in key.
- Debian signs its `Release` file, which lists the hashes of the package
  indexes, and bounds its validity with `Valid-Until`.

[PEP 458]: https://peps.python.org/pep-0458/
[rfc4033]: https://github.com/rust-lang/rfcs/pull/4038
[go-sumdb]: https://go.dev/ref/mod#checksum-database

## Unresolved questions
[unresolved-questions]: #unresolved-questions

- The expiry and re-signing interval for crates.io.
- Which hosts serve the TUF repository, the Merkle tree and the signed
  `config.json` for crates.io. Options include:
  - `index.crates.io` serves all three, with the TUF repository at
    `index.crates.io/tuf/`.
  - Cargo fetches the TUF repository from `static.rust-lang.org/tuf/`.
- Whether users can override where Cargo fetches the TUF repository from, as
  rustup allows with `RUSTUP_TUF_SERVER`, for example behind a proxy.
- Whether the opt-out (`registries.crates-io.tuf = false`) is kept
  permanently, or removed once verification has been on by default for some
  time. Keeping it helps users with broken clocks or unusual network setups.
  Removing it makes the protection universal.

## Future possibilities
[future-possibilities]: #future-possibilities

- **Alternative registries**: the mechanism could be extended to other
  registries, each with its own TUF repository. That would need:
  - A way for Cargo to find a registry's repository, such as serving it below
    the index URL, at `tuf/metadata/` and `tuf/targets/`.
  - A root of trust for each registry: trust on first use, recording the root
    the first time a registry serves a signed `config.json` (as with SSH host
    keys), or a root provided through Cargo configuration.
  - A rule that a registry, once signed, must stay signed, so that a server
    cannot strip the signatures.
  - TUF state in Cargo for each registry, in that registry's cache directory.
  - A way for users to recover when a registry's root is replaced without
    chaining, such as a command to forget a registry's trusted root.
- **Mirrors**: source replacement that fetches crates.io's index and crates
  from a mirror, and verifies them with crates.io's keys.
- **Transparency**: publishing every signed `config.json` in a public log, so
  that misuse of the online key is detectable.

[alternative-registries]: #future-possibilities
