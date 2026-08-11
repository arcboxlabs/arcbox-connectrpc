# Why this fork exists

`arcbox-connectrpc` is a temporary, tracking fork of
[connectrpc/connect-rust](https://github.com/connectrpc/connect-rust). It exists
for one reason, and it is meant to be deleted.

## The reason

ArcBox is on `buffa` 0.9.x. The newest published `connectrpc` is 0.8.1, which
requires `buffa ^0.8.1` — the move to buffa 0.9 landed upstream in
[#233](https://github.com/connectrpc/connect-rust/pull/233) on 2026-07-20,
eighteen days after v0.8.1 was tagged, and upstream has not cut a release since.

So the only connect-rust that works with ArcBox is unreleased. Depending on a
git revision is fine for building ArcBox, but a crate that does so cannot
express itself on crates.io: `cargo publish` drops the git source and keeps the
`version` requirement, which would publish a dependency graph nobody can
resolve. That blocks publishing the ArcBox Rust SDK.

This fork exists to put that unreleased code on crates.io under a name we own,
so the SDK can ship. Nothing more.

## What is different from upstream

Only packaging. **No functional change to the library.**

- Published package names are prefixed: `connectrpc` → `arcbox-connectrpc`,
  and likewise for `-build`, `-codegen`, `-health`, `-reflection`.
- Each crate carries `[lib] name = "<upstream name>"`, so the *library* target
  keeps its upstream name. Every `use connectrpc::…` — in the 162 code paths the
  code generator emits, in doc examples, in consumers — resolves unchanged.
- `repository` metadata points here; `NOTICE` records the fork point.

That is the whole diff. It is deliberately confined to `Cargo.toml` files: the
smaller the delta, the cheaper it is to rebase, and the cheaper it is to delete.

## How consumers depend on it

Alias it back to the upstream name, so no source file has to know:

```toml
connectrpc = { package = "arcbox-connectrpc", version = "0.8.1" }
```

Switching back to upstream is then deleting `package = "arcbox-connectrpc",`
from that line. Aliasing is optional — `[lib] name` already makes
`use connectrpc::…` work — but keeping it makes the exit a one-line change.

## Tracking upstream

```console
$ git fetch upstream
$ git rebase upstream/main        # the delta is Cargo.toml-only; conflicts are rare
```

Upstream is landing wire-protocol correctness fixes continuously — envelope flag
validation, gRPC-Web trailer gating, trailers-only error metadata, cancellation
safety. Falling behind on those is the standing cost of this fork, and the reason
it should not outlive its purpose.

## How this ends

When upstream publishes a release containing #233, every consumer drops the
`package = …` alias, this repository is archived, and the crates are yanked or
left to rot. The live question upstream is not "when is 0.9.0 ready" — the buffa
move is already on `main` — but whether 0.9.0 can be cut from `main` now, with
the API-cleanup batch in
[#256–#262](https://github.com/connectrpc/connect-rust/pulls) deferred to
0.10.0. If that happens, this fork is obsolete immediately.
