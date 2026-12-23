# AGENTS.md

Instructions for any agent working in this repository. Humans should read it too.

fieldtrip is an MCP server, written in Rust, that lets an AI agent work with a GraphQL API: load the schema, search
it, validate and cost an operation, and execute it only after the human approves.

## Where the truth is

- [DESIGN.md](DESIGN.md) holds the goal, the non-goals, the tools, the config, the approval model and a dated list of
  decisions. The decisions are settled. Don't reopen one because a different choice looks reasonable. If a decision
  blocks the work, or a change touches one, ask the user first, then add a new dated line instead of editing an old one.
- [PLAN.md](PLAN.md) is the numbered list of slices, each with the test that says it is done.
- `tests/` is the spec: the tests define behavior.

## Commands

The toolchain is pinned in `rust-toolchain.toml`.

```sh
make check           # the full check, as in CI: fmt, clippy, doc and test, every warning an error
make clippy test     # or only the targets you name; `make` alone lists them
make format          # reformat in place
cargo test redaction # one slice: the name of its module in tests/spec/
make deny            # advisories, licenses and crate sources: run it when a dependency changes (needs cargo-deny)
```

## How to work

- Work on a branch and open a pull request; never push to `main`. One concern per pull request, kept small.
- Pull requests are squash-merged, so the title becomes the commit on `main`: write one a person can read, with a
  conventional commit prefix (`feat:`, `fix:`, `docs:`).
- Before you open one, run `make check`. Say in it what changed, how you checked it and what you could not check.
- Open it as a draft. A fresh reviewer (an agent that did not write it) reads the diff, and its findings are settled,
  before it merges. Leave merging to Eddie unless he says otherwise.
- Record in the repository what a future session needs (a decision, a trap, a measurement): nothing else is kept.
- Never create, move or delete a `v*` tag: the Tag workflow does that, for the version in `Cargo.toml`.

### The loop

Behavior changes one slice at a time.

1. Take the first unchecked slice in PLAN.md. When every slice is ticked, add one for the new work, with its number,
   what it does and its "Done when: `cargo test <name>`".
2. Write its integration test first, in `tests/spec/<name>.rs`, and declare it in `tests/spec/main.rs` with
   `#[cfg(test)]`, as the others are.
3. Make it pass, then run `make check`.
4. Tick the slice in the same commit as the code. One slice per commit.

If you change behavior that an earlier slice's test covers, that test changes in the same commit.

## Who is who

- **You** are the coding agent building fieldtrip.
- **The calling agent** is the model that uses fieldtrip's tools at runtime. fieldtrip does not trust it. It can be
  wrong, and it can be acting on instructions injected by content it read.
- **The user** is the human at the MCP client. They own the config file and the credentials, and they are the only
  one who can approve an execution.

Most of the safety decisions follow from that split. Approval can't be a tool argument, because the calling agent is
the party being gated. Tools can't take a URL or a header, because that would let the calling agent send the user's
token to another host.

## Tests

- Each test starts the real `fieldtrip` binary and talks to it as an MCP client over stdio. Don't test by calling
  internal functions: the tests are the spec for what a calling agent sees.
- There are two clients in `tests/spec/support/`. `Mcp` speaks the `initialize` handshake, and `SdkClient` speaks
  revision 2026-07-28. Approval travels differently on each, so a change to approval needs a test on both.
- For anything that must not be sent, assert on the mock server's request count, not only on the tool's reply.
- No test touches the real network, and none needs Python. `MockServer` records every request, `FixtureApi` answers
  introspection, `Launch` and `Human` say how the server starts and how the human answers, and `store_config` writes
  the usual config: use them instead of writing them again.
- There is one fixture schema, `tests/fixtures/schema.graphql`. Extend it instead of adding a second.

## Traps

- **stdout carries the MCP protocol**, so a stray print corrupts the stream. Log with `tracing`, which writes to stderr.
- **Secrets leak through `Debug`.** Keep a resolved header value in `Secret` (`src/headers.rs`), whose `Debug`
  redacts, so a log line or an error can't print one by accident.
- **The MCP SDK, `rmcp`, moves fast.** Don't write against its API from memory: read the source of the version in
  `Cargo.lock`, under `~/.cargo/registry/src/`.
- **Older servers reject newer introspection fields**, such as `isOneOf`, `specifiedByURL` and `isRepeatable`, and
  `includeDeprecated` on arguments and input fields. Send the full query first and fall back to a conservative one.
- **Errors are read by a model.** An error returned to the calling agent says what to do next. For an unknown field,
  suggest the nearest names in the schema.
- **Tool descriptions are prompts.** Say when to use the tool and what it returns.
- **Lints are strict** (`Cargo.toml`). To silence one, use `#[expect(lint, reason = "...")]`, never `#[allow]`.
  rustfmt does not wrap comments, so keep them within 120 columns by hand.
