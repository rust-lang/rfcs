- Feature Name: `merkle-index`
- Start Date: 2026-11-09
- Authors: Arlo Siemsen
- RFC PR: [rust-lang/rfcs#4040](https://github.com/rust-lang/rfcs/pull/4040)
- Rust Issue: [rust-lang/cargo#0000](https://github.com/rust-lang/cargo/issues/0000)

## Summary
[summary]: #summary

Introduces an extension to the Cargo sparse registry protocol to use a content-addressed
merkle tree.

Adds a root hash to `config.json` that changes each time the tree is modified.
Similar to the `git` index, the root hash identifies a consistent state of the entire
index, which makes it simple to cryptographically sign.

**This RFC is part of a series of RFCs on securing Rust's distribution with TUF:**

- [RFC 4038](https://github.com/rust-lang/rfcs/pull/4038): TUF context
- [RFC 4039](https://github.com/rust-lang/rfcs/pull/4039): Rust Project TUF repository
- RFC 4040: Merkle tree index for sparse registries (this RFC)
- [RFC 4041](https://github.com/rust-lang/rfcs/pull/4041): Signed registry index
- [RFC 4042](https://github.com/rust-lang/rfcs/pull/4042): Channel manifest layout and signing
- [RFC 4043](https://github.com/rust-lang/rfcs/pull/4043): Signed rustup releases and self-update

This RFC does not use TUF itself. It is useful on its own, and RFC 4041 builds on
it.


## Motivation
[motivation]: #motivation

The sparse protocol fetches each index file by a fixed URL based on the crate name. This has several
problems:

- **Tearing.** Since each file is cached separately by the CDN, Cargo can get an inconsistent view of the
  index. To mitigate this, crates.io uses CDN invalidations to keep the window small.
- **Revalidation cost.** On `cargo update`, Cargo fetches every index file to see if a new version
  is available using HTTP conditional requests.
- **Invalidation cost.** When a new crate is published, CDN caches must be invalidated.
- **Nothing to sign.** Adding signatures directly to the sparse index would require re-signing all
  index files frequently, or using long expiration times.
- **No enumeration**. The sparse index cannot enumerate all the crates in the index. Tools that require a
  list of all crates must use crates.io database dumps, or the `git` index (which is close to scaling limits).

A merkle tree solves these issues. The root hash describes one consistent state of
the index. Checking for changes is one request for `config.json`, and
unchanged subtrees are cached by hash.

No CDN invalidations are required, since only the `config.json` file changes. The list
of all crates can be enumerated by walking the tree, starting from the root.

Mirroring tools can also enumerate the tree, and copy any new objects before updating the root hash
in `config.json`. This makes full mirrors of crates.io possible without the `git` index or the crates.io database.

## Guide-level explanation
[guide-level-explanation]: #guide-level-explanation

A registry that supports the new protocol adds a `merkle` key to `config.json`:

```json
{
  "dl": "https://static.crates.io/crates",
  "api": "https://crates.io",
  "merkle": {
    "sha256": "0c5e2f..."
  }
}
```

It serves every tree node and index file by its hash:

```text
https://index.crates.io/merkle/tree/<sha256>
https://index.crates.io/merkle/data/<sha256>
```

To read `se/rd/serde`, Cargo hashes the path, uses bits of the hash to choose
a child at each level of the tree, until it finds the file's hash in a leaf. It
then downloads the file by its hash. Every object is checked against the hash
its parent records, so corrupted objects are rejected.

Users see no difference, except that `cargo update` makes a different number of
requests.

## Reference-level explanation
[reference-level-explanation]: #reference-level-explanation

### Objects
[objects]: #objects

- `merkle/data/<sha256>` is an index file, identical in contents to the file in the existing sparse index, but named by content hash.
- `merkle/tree/<sha256>` is a merkle tree node, named by content hash.

Paths are relative to the index URL. Objects never change, so servers should
serve them with long cache lifetimes, and clients may cache them indefinitely.
A server should also serve objects that are no longer reachable from the current
root for a while, so that clients using an older root continue to
function (see [Retention][retention]). Eventually, a server may clean up old objects.

### Tree node format
[node-format]: #node-format

Tree nodes use [Borsh] encoding. A node is one byte of variant tag followed by its
contents:

- **Index node** (tag 0): a `u32` count `n`, which must be a power of two,
  followed by `n` sized hashes of child nodes. An all-zero sized hash marks an
  empty slot.
- **Leaf node** (tag 1): a `u32` count, followed by that many entries, sorted
  by name in byte order. Each entry is a `u32` length and the UTF-8 name,
  followed by the hash of the index file.

Names are index file paths relative to the index root, as in the sparse
protocol, such as `se/rd/serde` or `3/s/syn`.

[Borsh]: https://borsh.io/

### Lookup
[lookup]: #lookup

To find the data file for a name:

1. Compute the SHA-256 hash of the name as `H`.
2. Start at the root index node.
3. At an index node with `n = 2^b` children, take the low `b` bits of `H` as
   the child's position, and shift `H` right by `b` bits for the next lookup.
   Load the new node and continue. Empty slot indicates the file does not exist.
4. At a leaf, binary search for the name. If it is absent, the file does not
   exist. Otherwise the entry gives the data file's hash.

Before reading any file, its contents are checked against the hash and any mismatch
is an error.

The tree shape is up to the server: the depth of the tree, and number of entries
per node can be changed.

### `config.json`
[config-json]: #config-json

`merkle.sha256` holds the hash of the root node.
The registry updates `config.json` whenever the index changes, after the new objects are uploaded.

When `merkle` is present, Cargo:

- Fetches `config.json` once per update, instead of revalidating each index
  file.
- Reads every index file through the tree.
- Treats `merkle` like `dl` and `api`: a value it cannot parse is an error,
  not a reason to fall back to the per-file paths.

The cache lifetime of `config.json` bounds how quickly a publish becomes
visible. Registries should serve it with a short lifetime or invalidate it on
publish.

### Hashes
[hashes]: #hashes

To guard against servers that send huge amounts of data to overwhelm clients,
the hash listed in the tree is prepended with an extra byte to indicate the
size class. The size class is 0 for an empty object, and otherwise
`floor(log2(length)) + 1`. Clients can then know that the object size is less
than `2^size_class` bytes and issue an error if the server tries to send more
than that amount.

In text, such as `config.json`, a sized hash is 66 lowercase hex digits.

### crates.io
[crates-io]: #crates-io

On every publish, yank or unyank, crates.io:

1. Writes the new file as `merkle/data/<sha256>`.
2. Rewrites the leaf and index nodes on the path from the root to that file
   in `merkle/tree/<sha256>`.
3. Uploads `config.json` with the new root hash.

### Sizes
[sizes]: #sizes

Note: these numbers are based on the current (as of writing) number of 383,000
crates on crates.io. As the number of crates grows, crates.io may decide to increase
the number of nodes in the tree to keep the number of data files per leaf reasonable.

| Depth | Children per index node | Leaves | Data files per leaf | Approximate tree object size
| ---   | ---                     | ---    | ---                  | ---
| 1     | 512                     | 512    | ~748                 | 16KB
| 1     | 1024                    | 1024   | ~374                 | 16KB
| 2     | 64                      | 4,096  | ~93                  | 3KB
| 2     | 128                     | 8,192  | ~47                  | 2KB
| 3     | 32                      | 32,768 | ~11                  | 1KB

Each depth level adds one request on a cold cache. Smaller leaves mean less data per
change. After a publish, a client that already has the tree downloads one node
per level for each changed file it needs.

### Retention
[retention]: #retention

Every publish replaces the index file it changes, and the leaf and index nodes
on the path to it. The old objects become unreachable from the new root. However,
clients using older roots may still need them so they should not be immediately
deleted.

A server must keep unreachable objects for at least the longest time
a client may still use an older root.

Each publish leaves `depth + 1` tree nodes and one index file unreachable.
The storage this costs is roughly:

```text
publishes per day × retention in days × (depth × index node size + leaf size + index file size)
```

### Size estimates over time
[size-estimates]: #size-estimates-over-time

These estimates assume:

- Depth 2, 64 children per index node (4096 leaves).
- 383,000 crates, so about 93 entries per leaf.
- 1 mutation (publish, yank or unyank) per minute, each applied as its own
  tree update: 1,440 a day, about 525,600 a year.

Object sizes:

| Object      | Size |
| ---         | ---  |
| Index node  | ~2.1 KB |
| Leaf        | ~4.6 KB |
| Index file  | ~57 KB mean, ~22 KB median |

Each mutation writes 2 index nodes, 1 leaf and 1 index file, and the previous
versions of the same objects become unreachable:

| Per mutation | Tree nodes | Index file | Total |
| --- | --- | --- | --- |
| New objects | ~8.9 KB | ~57 KB | ~66 KB |

Over time, the objects written add up to:

| Period | Mutations | Tree nodes | Index files | Total |
| --- | --- | --- | --- | --- |
| 1 day | 1,440 | ~13 MB | ~83 MB | ~95 MB |
| 1 week | 10,080 | ~90 MB | ~580 MB | ~670 MB |
| 30 days | 43,200 | ~380 MB | ~2.5 GB | ~2.9 GB |
| 1 year | 525,600 | ~4.7 GB | ~30 GB | ~35 GB |

What this means:

- **The live tree is small.** The root and 64 index nodes are about 138 KB,
  and the 4,096 leaves about 19 MB. The live index files are the same files
  the sparse index serves today.
- **Storage depends on retention.** A server that keeps unreachable objects for
  a retention period R stores about R × 95 MB beyond the live tree: about
  95 MB for one day, 670 MB for a week. A server that never deletes grows by
  about 35 GB a year, mostly in old index files.
- **A mirror that follows every change** downloads about 95 MB a day, almost all
  of it index files.

## Drawbacks
[drawbacks]: #drawbacks

- On a cold cache, an index file costs `depth` additional requests over the sparse index.
- crates.io has to maintain the tree and a second copy of the index.

## Rationale and alternatives
[rationale-and-alternatives]: #rationale-and-alternatives

### Why a Merkle tree?
[why-a-tree]: #why-a-tree

To summarise the whole index in one hash, that hash has to cover every index
file. The simplest way is a single file listing the hash of every index file.
With about 383,000 crates, that file is around 20 MB, and changes on every
publish, so an update would download all of it. A tree splits that list
into nodes, so a client downloads only the nodes on the path to the files it
needs, and a publish changes only nodes on the path.

### Why not store index files in TUF?
[why-not-tuf]: #why-not-tuf

Each index file could be stored using TUF as a TUF target with consistent
snapshots. This creates a very large snapshot role to list all targets. TUF's
[TAP 16] is a proposal to mitigate this issue by storing snapshots in a merkle
tree and using hash binning for the targets. This proposal is still in draft
status. It would require updating all the TUF role files for each state change
in crates.io and prototypes did not meet performance goals.

Additionally, it binds clients to using TUF. This proposal is independent of
signing.

[TAP 16]: https://github.com/theupdateframework/taps/blob/master/tap16.md

### Why not the git index?
[why-not-git]: #why-not-git

The git index is already a merkle tree, and its root commit could be signed
in exactly the same way as proposed here. However the `git` index has been
hitting scalability issues for years on both the client and server sides.
Due to these issues, the `git` index will likely be deprecated.

### Why hash names instead of using the path structure?
[why-hash-names]: #why-hash-names

Hashing spreads names evenly over the tree, so every leaf has about the same
size, and the server can pick a shape for the registry's size. The existing
`se/rd/` directories are very uneven.

Bad actors could select crate names to target specific buckets and create an uneven
tree, but this situation can be detected and mitigated in the same way as any other
crate-spam event.

### Why Borsh?
[why-borsh]: #why-borsh

Keeping performance similar to the existing sparse index is critical for
adoption. The majority of the data delivered in the new protocol is SHA256
hashes, and encoding them with JSON is inefficient.

Even if the borsh crate becomes unmaintained, borsh is deterministic, and simple to
implement in any language. Rather than inventing a new binary format, we used borsh.

### Transparency logs
[transparency-logs]: #transparency-logs

A log such as Go's checksum database proves that the index only grew by
appending. That is stronger than this tree, which proves only a snapshot.
Logs are a good future addition (see
[Future possibilities][future-possibilities]), but a log alone does not give
efficient lookup of the current index file for a name, nor does it work well
for mutable index fields like `yanked`.

## Prior art
[prior-art]: #prior-art

- Git trees, and content-addressed storage in Nix, IPFS and OCI registries.
- [TAP 16]: Merkle trees for TUF snapshot metadata.
- [Go checksum database][go-sumdb].

[go-sumdb]: https://go.dev/ref/mod#checksum-database

## Unresolved questions
[unresolved-questions]: #unresolved-questions

- The initial tree shape for crates.io, chosen from measurements of current and
  projected index size.
- How long crates.io keeps unreachable objects (see [Retention][retention]).

## Future possibilities
[future-possibilities]: #future-possibilities

- **Signing**: RFC 4041 signs `config.json`, covering the whole index.
- **Mirroring**: a mirror copies objects by hash and serves `config.json`
  unchanged.
- **Transparency**: publishing each root hash in an append-only log.
- **Alternative registries**: any sparse registry can adopt the format.