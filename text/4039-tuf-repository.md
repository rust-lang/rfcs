- Feature Name: `tuf-repository`
- Start Date: 2026-11-09
- Authors: Arlo Siemsen
- RFC PR: [rust-lang/rfcs#4039](https://github.com/rust-lang/rfcs/pull/4039)
- Rust Issue: N/A

## Summary
[summary]: #summary

Create a TUF repository for the Rust Project. The repository contains toolchain channel
manifests, rustup releases, and the keys crates.io uses to sign its index.

Offline keys are on hardware tokens held by a quorum appointed by the Leadership Council.
There is no single root key: the root role lists the quorum's keys, and a threshold of them sign it.

**This RFC is part of a series of RFCs on securing Rust's distribution with
TUF:**

- [RFC 4038](https://github.com/rust-lang/rfcs/pull/4038): TUF context
- RFC 4039: Rust Project TUF repository (this RFC)
- [RFC 4040](https://github.com/rust-lang/rfcs/pull/4040): Merkle tree index for sparse registries
- [RFC 4041](https://github.com/rust-lang/rfcs/pull/4041): Signed registry index
- [RFC 4042](https://github.com/rust-lang/rfcs/pull/4042): Channel manifest layout and signing
- [RFC 4043](https://github.com/rust-lang/rfcs/pull/4043): Signed rustup releases and self-update

This RFC defines the repository and its top-level roles. RFCs 4041, 4042 and 4043 each
define the delegated roles they use.

[rfcs#3724]: https://github.com/rust-lang/rfcs/pull/3724

## Motivation
[motivation]: #motivation

The TUF context RFC describes why we're using TUF. This RFC covers the initial configuration
of the TUF repository and the TUF roles.

TUF's roles allow flexibility to change policy which keys sign which files.
This RFC sets a starting point. The project expects the policy to change with
experience, so the RFC also says how it changes and who decides
([Changing these rules][changing-rules]).

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

### What clients see
[what-clients-see]: #what-clients-see

The repository is a directory of static files on the project's CDN:

```text
metadata/1.root.json
metadata/2.root.json
metadata/timestamp.json
metadata/<version>.snapshot.json
metadata/<version>.<role>.json
targets/<path>/<hash>.<name>
```

rustup and Cargo ship with a root metadata file. From that root they
follow the chain of newer roots, then the timestamp, snapshot and targets
metadata, to the target they want.

### What maintainers do
[what-maintainers-do]: #what-maintainers-do

The metadata lives in a GitHub repository, `rust-lang/tuf`. Every change is a
**signing event**: a pull request with new versions of the metadata files it
changes, which CI checks and the holders of the affected keys sign (see
[Signing events][signing-events]). Release automation signs its own events
with its online key. People sign with hardware tokens for key and
delegation changes, and yearly renewals.

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

### Repository
[repository]: #repository

- One repository serves all of the project's signed content. TUF version
  1.0.x metadata is used, encoded as JSON.
- Consistent snapshots are enabled. Metadata files other than the timestamp
  are published under versioned names, and targets under hash-prefixed names,
  so that files can be cached forever and a client never sees a mix of
  versions.
- The metadata is the source of truth in a GitHub repository. CI publishes it
  to the CDN, along with the targets added by each event. Clients only
  download from the CDN, not from GitHub.
- The repository is served over HTTPS. Verification does not depend on TLS,
  but HTTPS keeps what users download private.

### Top-level roles
[top-level-roles]: #top-level-roles

| Role | Keys | Threshold | Expiry | Renewed |
| --- | --- | --- | --- | --- |
| root | Root quorum, offline | 5 of 9 | 400 days | Yearly signing event |
| targets | Root quorum, offline | 5 of 9 | 400 days | Yearly signing event |
| snapshot | Online, repository CI | 1 | 14 days | Weekly by CI |
| timestamp | Online, repository CI | 1 | 1 day | Every few hours by CI |

The top-level targets role lists no targets of its own. It only delegates path
patterns to the delegated roles below. The root quorum
decides which key may sign what, and each team's automation decides what to
sign.

### Delegated roles
[delegated-roles]: #delegated-roles

Each delegation is defined by the RFC that uses it. This table summarises them:

| Role | Paths | Keys | Defined in |
| --- | --- | --- | --- |
| `crates` | `crates/*` | Root quorum, offline | RFC 4041 |
| `channels-stable`, `channels-beta`, `channels-nightly` | `channels/stable/*`, `channels/beta/*`, `channels/nightly/*` | Toolchain release automation, online | RFC 4042 |
| `channels-archive-YYYY` | `channels/archive/YYYY/*/*` | Toolchain release automation, online, during year YYYY. Root quorum, offline, from the following January. | RFC 4042 |
| `rustup` | `rustup/*`, `rustup/dist/*/*` | rustup release automation, online | RFC 4043 |
| `rustup-archive` | `rustup/archive/*/*/*` | rustup release automation, online | RFC 4043 |

Path patterns use glob matching on each `/`-separated segment, as in the TUF
specification. Delegations do not overlap, so their order does not matter.

It is simple to change which roles and keys cover which paths in the
repository. As long as everything is properly signed, clients will continue to
work. For example, if the project later decides to sign stable releases with
offline keys, a new quorum can be created.

### Keys
[keys]: #keys

- Offline keys are generated on hardware tokens. The initial production deployment will use
  ECDSA P-384 keys on YubiKeys, with a PIN and a touch required
  for each signature. The choice of hardware and algorithm is a procedure, not
  part of this RFC, so that it can change (for example to post-quantum keys)
  without another RFC.
- Each quorum member holds one hardware token, listed as one key. TUF counts distinct
  keys toward a threshold. A member with a second token listed for
  the same role could therefore count twice, so backup tokens are not listed
  in the repository. A member who loses their hardware token is rotated
  out, and their replacement token is rotated in as needed.
- Online keys live in a cloud key management service (KMS), in hardware
  security modules, and cannot be exported. Each automation has its own key,
  and is the only identity allowed to sign with it. A key can sign only the
  roles delegated to it. See [Identities and access][identities].

### Threat model for keys
[key-threat-model]: #threat-model-for-keys

Procedures for offline keys must ensure that:

- **Remote attackers cannot extract a key.** Keys are generated on the token
  and cannot be exported. Signing needs the token, its PIN and a physical
  touch.
- **Tokens are what they claim to be.** Each key
  comes with the manufacturer's attestation that it was generated on the
  device, and CI checks the attestation when the key is added.
- **Theft is reported and contained.** A stolen token is useless without its
  PIN, and its key is rotated out once the loss is reported. A threshold of 5
  means an attacker needs five tokens and five PINs.
- **Coercion of a few members is not enough.** Members are spread across
  employers and countries (see [Root quorum][root-quorum]).
- **Every signature is visible.** All signing happens in public pull
  requests, so an unexpected signature or key is noticed.

Procedures are proportionate to this threat model. They protect against
outside attackers, lost tokens and mistakes, not against the quorum members,
whom the project already trusts. Because every key can
be rotated, a weakness found in a procedure can be fixed by rotating keys
under a stricter one. The project therefore does not need the ceremony of
systems whose root key cannot easily be replaced.

### Identities and access
[identities]: #identities-and-access

What matters is who can sign with each key, and who can change that. Write
access to storage matters much less. Clients verify every file they download,
so an identity that can only write files can make the repository unavailable,
but cannot make clients accept anything.

#### People

| Identity | Holds | Can | Cannot |
| --- | --- | --- | --- |
| Root quorum member (9) | One offline key on a hardware token. | Sign root, targets, `crates` and frozen `channels-archive-YYYY` metadata, as one of 5. | Change anything alone. |
| Signing team member | Write access to `rust-lang/tuf`. | Open events, such as a change to a key or delegation. Approve changes to CI. | Sign anything, or merge an event that lacks signatures. |
| Administrator of the cloud project, or of `rust-lang/tuf` | Control of KMS access policies, branch protection and CI secrets. | Let any identity sign with an online key, or change what CI runs. | Use offline keys. |

#### Automation

| Identity | Can sign with | Other access | Signs |
| --- | --- | --- | --- |
| Repository CI: the `rust-lang/tuf` workflow, run from `main` in a protected environment | The snapshot and timestamp key | Push to `main`. Write metadata to storage. | Snapshot and timestamp metadata, when it merges an event and on a schedule. |
| Toolchain release automation (`promote-release`) | The `channels` key | Push event branches. Write targets under `channels/`. | `channels-stable`, `channels-beta`, `channels-nightly`, and the current year's `channels-archive-YYYY`. |
| rustup release automation | The `rustup` key | Push event branches. Write targets under `rustup/`. | `rustup` and `rustup-archive`. |
| crates.io's index update job | crates.io's index key | None in the TUF repository. | `config.json` (RFC 4041). This is not TUF metadata. |

These rules hold the table in place:

- **Repository CI signs only from `main`.** Its identity is issued only to
  workflow runs from `main` in the protected environment of `rust-lang/tuf`,
  so a pull request or another branch cannot obtain it.
- **Each key's access policy names one identity.** The KMS logs every
  signature.
- **Automation can only add targets.** An event that only changes targets in
  roles signed by online keys merges once those keys have signed it. Any
  change to keys or delegations needs the root quorum.
- **Each automation renews its own roles**, so that they do not expire
  between releases. Repository CI opens an issue when any role is close to
  expiry.

A delegated key alone does not reach clients. Clients accept a role's new
metadata only if the snapshot lists it, and only repository CI signs
snapshots, after it checks the event. Someone who steals the `channels` key
must also be able to open events, or must also steal the snapshot and
timestamp key. crates.io's key is the exception: `config.json` is outside the
snapshot, so that key alone is enough for anyone who can also serve files to
a client.

### If an identity is compromised
[compromise]: #if-an-identity-is-compromised

| Compromised | What an attacker can do | Recovery |
| --- | --- | --- |
| Fewer than 5 quorum members' tokens and PINs | Nothing. | The quorum signs a root without those keys. |
| 5 or more quorum members' tokens and PINs | Anything. | See [Procedures][procedures]. |
| A signing team member's account | Open unwanted events. Approve a change to CI. | Remove the account's access. |
| An administrator | Grant itself an online key, with the effects listed below for that key. | Revoke the grant, and rotate any key that was used. |
| Repository CI | Withhold updates from clients (a freeze), for as long as the compromise lasts, by re-signing old snapshots. Make the repository fail to verify. It cannot add or change targets, roll clients back to versions they have seen, or change any key. | The quorum signs a root with a new snapshot and timestamp key. |
| Toolchain release automation | Publish any manifest in its roles. A manifest lists component hashes, so this runs the attacker's code on machines that install the toolchain. It cannot change earlier years' archive manifests, rustup releases or crates.io's key. | The quorum delegates the roles to a new key. Release automation republishes correct manifests with higher versions. |
| rustup release automation | Publish a rustup release, which rustup runs on its next self-update. | As above, for the rustup roles. |
| crates.io's index update job, or its key | Sign any index for crates.io: add versions, change dependencies, hide yanks. | The quorum signs a new `crates/trusted-keys.json`. Cargo accepts the new key's configuration even at a lower version (RFC 4041). |
| Write access to storage or the CDN | Delete or corrupt files, so that clients fail to verify and stop. | Publish the metadata again from git, and the targets from their publishers. |

Today, each of these release systems, and anyone who can write to the CDN,
can ship code to users without leaving a record. This RFC does not stop a
compromised release system from signing what it should not. It limits each
system to its own files, records every signature in public, and lets the
project recover without a client release.

### Root quorum
[root-quorum]: #root-quorum

- The Leadership Council appoints the 9 members of the root quorum, from
  trusted individuals in the Rust Project, community and Rust Foundation. The
  position is one of custody, not authority: members sign changes that the
  responsible teams have agreed on, and refuse to sign anything they believe is
  malicious.
- No more than 3 members (the threshold minus 2) should be affiliated with the
  same company or institution, or be residents or citizens of the same
  country.
- If the quorum changes size, grow the membership rather than lower the
  threshold.
- Members serve terms of 2 to 3 years, so that rotating membership does not
  dominate the quorum's work.
- Members report a lost or stolen token to the signing team promptly. The
  quorum then signs a root without that key.

### Signing events
[signing-events]: #signing-events

Every change to the metadata, including routine renewals, is a signing event:

1. Someone with write access to `rust-lang/tuf` proposes the change, which
   creates a branch with new metadata versions and a pull request describing
   them.
2. CI checks the event: the new metadata is valid TUF, versions increase,
   expiry dates are in range, and every new target was uploaded with the listed
   length and hash. It signs with the online keys the event needs.
3. The holders of the offline keys sign with their tokens. The signing tool
   shows each signer what changed in the role they are signing.
4. When every changed role meets its threshold, CI merges the event and
   publishes it. An event signed only by online keys that changes no keys or
   delegations merges automatically.

Publishing refuses anything a client would reject, such as a version going
backwards or a role that does not verify against its delegator. If any job
fails, CI opens an issue.

### Initial ceremony
[initial-ceremony]: #initial-ceremony

The first root is created like any other signing event, so that anyone can
audit it afterwards from the record it leaves in `rust-lang/tuf`:

1. Each quorum member generates a key on their token, and submits the public
   key and the manufacturer's attestation.
2. A signing team member opens the event that creates the first root and
   targets metadata, listing the submitted keys.
3. Each member reviews the event and signs it with their
   token.
4. Once a threshold has signed, the pull request can be merged. CI then
   publishes the repository to the CDN.
5. rustup and Cargo releases embed the signed root metadata document.

### Procedures
[procedures]: #procedures

| Event | Who signs | How |
| --- | --- | --- |
| Yearly renewal of root, targets and frozen roles | Root quorum | Held in January. CI opens the event 30 days before expiry. |
| Root quorum membership change | Old and new root quorum | A new root version, which clients accept only if the old and new thresholds both sign it. |
| A delegated role's key changes | Root quorum (targets role) | A new targets version with the updated delegation. |
| Freezing the previous year's channel archive | Root quorum | In January, as part of the yearly renewal. The year's role moves from the release automation's key to the quorum's keys (RFC 4042). |
| Online key rotation | Root quorum | Scheduled yearly, or immediately on suspected compromise (see [If an identity is compromised][compromise]). |
| Loss or compromise of 5 or more root keys | Remaining members, out of band | Clients can no longer follow the root. The project creates a new root in a new ceremony, announces it through every channel it has, signed by the remaining members, and ships rustup and Cargo releases that trust it. Users must update rustup by hand. |

### Changing these rules
[changing-rules]: #changing-these-rules

The thresholds, expiry times, hardware and procedures in this RFC are where
the project starts, not where it must stay. They change as follows:

| Change | Decided by |
| --- | --- |
| Procedures: hardware, key algorithms, ceremony steps, expiry times | The signing team, in a public pull request to `rust-lang/tuf`. |
| Adding, removing or re-keying a delegated role | The team that owns the publishing system, with the signing team. The root quorum signs it. |
| Root quorum membership | The Leadership Council appoints and replaces members. |
| The quorum's size, threshold and composition rules | The Leadership Council, on the signing team's proposal. |

Every change takes effect through a signing event, so it is public whoever
decides it. Procedures may become stricter over time, such as moving more
roles to offline keys. Rotation makes that possible without a client release.

### Ownership
[ownership]: #ownership

A new team, the signing team, owns the repository, its procedures, and the
tufops and tuffet crates. It may be a subteam of the infra team. The infra team provides
cloud resources, such as KMS keys, storage and the CDN, as it does for other
teams. The root quorum is separate from the signing team: quorum members only
sign.

### Implementations
[implementations]: #implementations

The series uses two crates written for it. The signing team maintains them as
project crates under [RFC 3119]:

- **[tufops]**, the tool that manages the repository. The prototype repository
  already runs on it. It implements the workflow this RFC specifies: signing
  events as pull requests, signing with hardware tokens and KMS keys, and CI
  jobs that check, merge, renew and publish. Targets live in cloud storage,
  and metadata in git. Before publishing, it runs tuffet's client against the
  new repository, so it refuses anything a client would reject.
- **[tuffet]**, a TUF client library. rustup and Cargo verify the repository
  with it, and tufops reads and writes metadata with it. It does no I/O of its
  own, so each tool downloads through its own HTTP stack. It supports both
  RustCrypto and aws-lc-rs, so each tool can use the crypto library it already
  has. It passes the whole [tuf-conformance] suite with no expected failures,
  and forbids `unsafe` code.

The RFCs in this series specify behavior in terms of the TUF specification,
not these crates, so any conformant TUF client can verify the repository. For
why the project wrote its own, see
[tuffet rather than an existing client][tuffet-rationale] and
[tufops rather than tuf-on-ci][tufops-rationale].

[tufops]: https://github.com/rf-signing-experiment/tufops
[tuffet]: https://crates.io/crates/tuffet
[tuf-on-ci]: https://github.com/theupdateframework/tuf-on-ci
[tuf-conformance]: https://github.com/theupdateframework/tuf-conformance

## Drawbacks
[drawbacks]: #drawbacks

- **Operational load**: renewals, rotations and quorum changes are ongoing
  work for the signing team and the quorum. Expired metadata stops every
  client.
- **GitHub dependence**: the signing workflow runs on GitHub. Signatures do not
  depend on GitHub, so the workflow can move, but it would take work.
- **Quorum availability**: some changes need 5 of 9 people. That is a
  deliberate obstacle, but it slows emergency responses.

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

### One repository instead of two
[one-repository]: #one-repository-instead-of-two

[RFC 3724][rfcs#3724], which this series supersedes, proposed separate
repositories for releases and crates, with the release root signing the crates
root. It gave two reasons: crates change far more often than releases, and the
two have different trust.

RFC 4041 removes the first reason. The crates.io index is not a set of TUF
targets. The repository only distributes the keys that sign the index, and
those change rarely. Delegations express the second reason: crates.io's key
can sign only `crates/*`, and release keys cannot sign it. One repository
means one root to ship in clients, one root to rotate, and one process to run.

### No team quorums
[no-team-quorums]: #no-team-quorums

[RFC 3724][rfcs#3724] gave the crates.io and release teams their own
quorums. Reviewers pointed out that this encodes the project's team
structure in the root of trust, and makes joining a team a key ceremony.
If needed, the project could later change the structure to use per-team quorums.

### One key per automation
[key-per-automation]: #one-key-per-automation

Repository CI could hold every online key, as it does in the prototype. That
is simpler: one identity, and CI can renew every role. But then anyone who
can open an event, or change what CI runs, can sign a toolchain or a rustup
release. With one key per automation, the key's access policy enforces each
delegation, independently of GitHub. Compromising repository CI then allows a
freeze, but not new code on users' machines. The cost is that each automation
renews its own roles.

### tufops rather than tuf-on-ci
[tufops-rationale]: #tufops-rather-than-tuf-on-ci

[tuf-on-ci] is the closest existing tool. sigstore uses it, and this RFC's
workflow follows it. It does not fit this repository:

- It stores targets in git. The prototype repository already holds 23 GB of
  manifests and rustup binaries.
- It gives each delegated role the files under one top-level directory. RFC 4042
  delegates by patterns such as `channels/archive/2025/*/*`.

### tuffet rather than an existing client
[tuffet-rationale]: #tuffet-rather-than-an-existing-client

Code that decides whether every Rust user runs a binary should be reviewed and
fixed by the project, on the project's schedule. The existing Rust clients
also did not fit:

- [rust-tuf] matches delegation paths only exactly or as directory prefixes,
  not as glob patterns, and sorts delegated roles by name instead of searching
  them in the order given. It cannot verify a repository that delegates by
  patterns such as `channels/archive/2025/*/*` (RFC 4042), and fixing that would
  break its existing users. It also supports only Ed25519 keys, while the
  prototype's hardware tokens and KMS keys are ECDSA P-256.
- [tough] requires the tokio runtime and aws-lc-rs. Cargo and rustup each have
  their own download stack, and rustup can be built with RustCrypto.

The cost is that the project maintains two security-critical crates. The
signing team owns them (see [Ownership][ownership]).

[rust-tuf]: https://github.com/theupdateframework/rust-tuf
[tough]: https://github.com/awslabs/tough

### Managed TUF services
[managed-tuf]: #managed-tuf-services

[RSTUF] and hosted TUF services could run the repository on the project's
behalf. Because the crates.io index is not in the repository, it changes
rarely and stays small, so a GitHub repository and CI are enough. Hosting
would add a dependency without removing much work.

[RSTUF]: https://github.com/repository-service-tuf/repository-service-tuf

### Thresholds
[thresholds]: #thresholds

5 of 9 tolerates the loss of 4 keys and the compromise of 4. A smaller quorum
is easier to gather but easier to coerce. The number matches [RFC 3724][rfcs#3724] and the review it received.

## Prior art
[prior-art]: #prior-art

- [sigstore root-signing]: a 5-member quorum with hardware tokens, managed
  with tuf-on-ci through pull requests. This RFC follows it closely.
- PyPI's [PEP 458] defines a similar split between offline root and targets
  keys and online snapshot and timestamp keys.
- [rfcs#3579]: the quorum rules in this RFC come from there, by way of
  [RFC 3724][rfcs#3724].

[sigstore root-signing]: https://github.com/sigstore/root-signing
[PEP 458]: https://peps.python.org/pep-0458/
[rfcs#3579]: https://github.com/rust-lang/rfcs/pull/3579

## Unresolved questions
[unresolved-questions]: #unresolved-questions

- Where the repository is served from. `static.rust-lang.org/tuf/` is
  proposed. RFC 4041 may also need it at `index.crates.io/tuf/`.
- Which cloud KMS holds the online keys: AWS, where most project
  infrastructure runs, or another provider.
- Expiry times. The table above is a starting point. The prototype uses much
  shorter lifetimes for offline roles (60 days) to exercise renewals.
- Whether the targets role has its own quorum, smaller than the root quorum,
  so that changing a delegation is cheaper than changing the root.
- Whether the signing team should be part of the new security working group
  (wg-security), or a subteam of infra.
- Which [RFC 3119] category tuffet belongs in: an intentional artifact that
  other projects can rely on, or a crate for the project's internal use.

[RFC 3119]: https://rust-lang.github.io/rfcs/3119-rust-crate-ownership.html

## Future possibilities
[future-possibilities]: #future-possibilities

- Generating quorum membership, or pulling public keys from the `team` repository.
