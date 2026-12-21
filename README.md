# fieldtrip

[![CI](https://github.com/eddieland/fieldtrip/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/eddieland/fieldtrip/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/eddieland/fieldtrip)](https://github.com/eddieland/fieldtrip/releases/latest)
[![License](https://img.shields.io/github/license/eddieland/fieldtrip)](https://github.com/eddieland/fieldtrip/blob/main/LICENSE)

GraphQL introspection and execution over MCP. Agents find real operations, plan and cost them, and run them with your
approval.

<p align="center">
  <img src="https://raw.githubusercontent.com/eddieland/fieldtrip/main/docs/logo.png" width="350" alt="fieldtrip logo"/>
</p>

> **Status: early.** Each release has binaries for Linux, macOS and Windows. The config file and the tools may still
> change before 1.0.

## What it does

A GraphQL schema is usually too large to hand to an agent whole, so agents guess at field names, write operations that
don't validate, or write ones that validate and cost far more than they look. fieldtrip is an MCP server, written in
Rust, that sits between an agent and a GraphQL API and gives the agent four steps:

1. **Load the schema** by introspecting the endpoint, or from a `schema.graphql` file when introspection is turned
   off.
2. **Discover** queries, mutations, types and fields by searching the schema and reading only the parts it needs,
   or start from the [operations your team has saved](#saved-operations). A type comes with what uses it and the
   shortest paths to it from `Query`, so a type found by a search leads to a query that reaches it.
3. **Estimate** by validating an operation against the schema and costing it before anything is sent.
4. **Execute with approval.** You see the exact operation, its variables and its estimated cost, and nothing is sent
   until you approve.

Credentials stay on your side. Headers are defined in your config file, the agent never sees their values, and it
can't point them at a different host.

## Setup

Install the binary. With [uv](https://docs.astral.sh/uv/), on Linux (x86_64, aarch64), macOS and Windows (x64):

```sh
uv tool install fieldtrip
```

The package on PyPI holds only the binary, so it needs no Python at run time. `pipx install fieldtrip` works the
same way, and `uv tool upgrade fieldtrip` updates it.

Without uv, on Linux (x86_64, aarch64) and macOS (Intel, Apple silicon):

```sh
curl -fsSL https://github.com/eddieland/fieldtrip/releases/latest/download/install.sh | sh
```

On Windows (x64, or Arm under emulation), in PowerShell:

```powershell
irm https://github.com/eddieland/fieldtrip/releases/latest/download/install.ps1 | iex
```

The scripts download the archive for your platform from the latest GitHub release, check it against the release's
`SHA256SUMS`, and install `fieldtrip` to `~/.local/bin` (on Windows, `%LOCALAPPDATA%\fieldtrip\bin`, which is added
to your user `PATH`). Set `FIELDTRIP_VERSION=0.1.0` to pin a version or `FIELDTRIP_INSTALL_DIR` to install
elsewhere. Linux binaries are statically linked, so they run on any distribution. Each release asset carries a
build provenance attestation, which you can check with `gh attestation verify <file> --repo eddieland/fieldtrip`.

To build from source instead:

```sh
cargo install --locked --git https://github.com/eddieland/fieldtrip
```

Register it with your MCP client as a stdio server:

```json
{
  "mcpServers": {
    "fieldtrip": {
      "command": "fieldtrip",
      "args": ["--config", "/path/to/fieldtrip.toml"]
    }
  }
}
```

For a step-by-step setup in a specific client, see
[docs/opencode.md](https://github.com/eddieland/fieldtrip/blob/main/docs/opencode.md) for OpenCode. OpenCode accepts
fieldtrip's approval prompts without showing them, so fieldtrip never asks it: use `approval = "client"` there, as the
guide explains.

Without `--config`, fieldtrip reads `~/.config/fieldtrip/config.toml`. For a single endpoint that needs no headers
you can skip the file and pass `--url https://api.example.com/graphql`, optionally with `--schema schema.graphql`.

## Configuration

Each endpoint has a name, a URL, and optionally a description, a schema file and headers:

```toml
[endpoints.acme]
url         = "https://api.acme.example/graphql"
description = "The Acme store API."   # optional: tells the agent what this endpoint is for
schema      = "schemas/acme.graphql"  # optional: read SDL from this file instead of introspecting

[endpoints.acme.headers]
X-Client      = "fieldtrip"
X-Api-Key     = { env = "ACME_API_KEY" }
Authorization = { command = ["python", "-m", "acme_auth", "token"], format = "Bearer {}" }
X-Correlation-Id = { generate = "uuid" }   # a new UUID for each request
```

A header value is a literal, an environment variable, the trimmed stdout of a command, or an ID fieldtrip generates.
`format` wraps the value, so a CLI that prints a bare token becomes `Authorization: Bearer <token>`. The command runs
directly from the argument list, with no shell. Its output is reused for `ttl` seconds (300 unless set), and when the
endpoint answers 401 the command runs again and the request is retried once. If the retry is refused too, the agent is
told that both were, and which program ran, so it can ask you to sign in again. `list_endpoints` tells the agent how
each command's last run went (ok, failed with a reason such as `exit 3`, or not run yet), without running it, so an
expired login is reported as one.

`response_headers` shows an ID the server sends back, but some servers never return one, and a request that times out
gets no response at all. For those, have fieldtrip generate an ID for each request:

```toml
X-Correlation-Id = { generate = "uuid" }        # a new UUID v4 per request
traceparent      = { generate = "traceparent" } # 00-<trace id>-<span id>-01, new per request
```

`execute` shows each value it sent (`sent X-Correlation-Id 1b4e…`), the error shows it when no answer came, and the
audit log records it under `sent`. The retry after a 401 sends the same value, so both attempts share an ID. These
values are not secrets, so they are shown and never redacted. Check which ID your server actually logs before relying
on a generated one: some edge proxies replace an incoming ID with their own (Envoy does with `X-Request-Id` unless told
to trust the client), so use a header name the proxy passes through, and list the server's own ID in
`response_headers` to see the one it used.

| Setting | Default | What it does |
| --- | --- | --- |
| `approval` | `"elicit"` | `"client"` skips fieldtrip's prompt and relies on the MCP client's own tool approval |
| `auto_approve_cost` | none | Queries estimated at or below this run without a prompt. Mutations always prompt |
| `mutations` | `"prompt"` | `"deny"` makes `execute` refuse every mutation, whoever approves. Queries still run |
| `assumed_list_size` | `10` | Items assumed for a list that nothing bounds |
| `timeout` | `30` | Seconds a request may take |
| `response_headers` | none | Response headers `execute` shows, such as `["x-request-id", "traceparent"]` |
| `max_schema_bytes` | 32 MiB | Bytes of an introspection response that are read. Raise it for a larger schema |
| `max_response_bytes` | 8 MiB | Bytes of a response to `execute` that are read. A body cut off here cannot be parsed |
| `max_output_chars` | `40000` | Characters in one tool result, which is what reaches the agent's context |
| `max_inline_chars` | `10000` | The longest response `execute` shows. A longer one goes to a file, with a preview |
| `audit_variables` | `true` | `false` leaves this endpoint's variables out of the audit log, below |
| `schema_ttl` | `86400` | Seconds an introspected schema is kept on disk, across restarts. `0` keeps none |
| `costs` | none | A cost map, below |
| `glossary` | none | Your words for things in the schema, below |

### Glossary

You describe a task in the words of the product you use, and the schema spells them its own way. On GitHub's API,
"PR" means `PullRequest` and "draft" means `PullRequest.isDraft`. Write the mapping down once, in a file named by
`glossary`:

```toml
# acme.glossary.toml
[glossary]
"PR"           = ["PullRequest"]
"draft"        = ["PullRequest.isDraft"]
"org"          = ["Organization"]
"pull request" = ["PullRequest"]
```

A target is a type, or a type and one of its fields, input fields or enum values. `search_schema` then answers a
search for your word with what it stands for, first, marked `draft → PullRequest.isDraft`, and `list_operations`
lists the saved operations that use it. Terms are whole words and ignore case. When the API drops a field a term
points at, `introspect` tells the agent and `fieldtrip check` warns you. A glossary that doesn't parse stops the
server at startup, naming the file and the term.

### Large schemas and responses

A large API, such as GitHub's, has an introspection response of several megabytes. fieldtrip reads up to
`max_schema_bytes` of it, 32 MiB unless you set it, and says so when a schema is larger. A response to `execute` is
read up to `max_response_bytes`, 8 MiB.

What reaches the agent is at most `max_output_chars` per tool result, 40,000 unless you set it. A response to
`execute` is shown whole only up to `max_inline_chars`, 10,000 unless you set it, because one long value can cost more
context than the rest of a task. A longer response is written whole to a file, and the result holds:

- the path and size of the file, next to the HTTP status and any request ID
- `errors`, first and always whole
- a preview of at most 4,000 characters that is still valid JSON: long lists cut to their first items and long strings
  to their first characters, each cut marked with what it dropped, such as `"…(+412 more items)"`
- the shape of the response, one line per path, such as `data.repository.issues.nodes[50].body: string (31,204 chars)`

The file is in `fieldtrip/responses` under your cache directory (`$XDG_CACHE_HOME` or `~/.cache`), in a directory for
that run of the server, and is named after the endpoint. Header values are removed from it as from any response, and
only you can read it. A file is deleted a day after it was written. `result_ttl`, at the top of the config next to
`audit_log`, sets another time in seconds. The agent can also choose what it gets, without changing what you approve:

- `select` picks part of the response with a path such as `data.repository.pullRequests.nodes[*].number`.
- `save` writes the response to a file whatever its size.
- `read_result` returns part of a response that is in a file, by the same kind of path, without sending anything. So
  the agent can look at one part after another of a response it was sent once. It reads only the files fieldtrip
  wrote, under `fieldtrip/responses`, and refuses any other path.

When a connection in the response has `pageInfo.hasNextPage: true`, the result points it out with its cursor, so the
agent pages through it instead of asking for a bigger page.

### Schema cache

An introspected schema is kept in `fieldtrip/schemas` under your cache directory, so a restart doesn't introspect a
large API again. A copy is used for `schema_ttl` seconds, a day unless you set it, and `introspect` with `refresh`
always loads a new one. When the endpoint can't be introspected, an older copy stands in, and the agent is told how
old it is and that it may be out of date. Only you can read the files, and a key in the URL's query isn't written to
them.

### Several instances of one service

Put what dev, staging and prod share in a template, and name it from each endpoint:

```toml
[templates.acme]
costs = "acme.costs.toml"

[templates.acme.headers]
Authorization = { command = ["acme", "auth", "token"], format = "Bearer {}" }

[endpoints.acme-dev]
template = "acme"
url      = "https://dev.acme.example/graphql"
approval = "client"

[endpoints.acme-prod]
template    = "acme"
url         = "https://api.acme.example/graphql"
description = "Production. Real customer data."
schema      = "schemas/acme-prod.graphql"
mutations   = "deny"
```

An endpoint takes `schema`, `headers`, `costs`, `glossary`, `assumed_list_size`, `timeout`, `response_headers`,
the four `max_` limits and `audit_variables` from its template unless it sets them itself. Headers merge by name, and the endpoint's win.
`approval`, `auto_approve_cost`, `url` and `description` are never taken from a template, so an endpoint that forgets
them asks before every operation. `mutations` is the other way round: a template can set `mutations = "deny"`, and an
endpoint that names it can't set it back to `"prompt"`, so forgetting the setting on one endpoint never opens writes.
A shared cost map is checked against each endpoint's own schema, so a rule for a field that only dev has shows up in
prod's `introspect`.

### Audit log

To keep a record of what agents ran, name a file at the top of the config, before any table:

```toml
audit_log = "~/.local/state/fieldtrip/audit.jsonl"
```

fieldtrip then appends one JSON line per `execute` attempt, including the ones that were not sent:

```json
{"at":"2026-11-13T14:02:11Z","session":"5f0c9a1e7d2b4c36","endpoint":"acme-prod","kind":"query",
 "operation":"OrderById","hash":"sha256:…","text":"query OrderById($id: ID!) { … }","variables":{"id":"123"},
 "approval":"accepted","cost":12,"status":200,"ms":812,"errors":0,"sent":{"X-Correlation-Id":"1b4e…"},
 "headers":{"x-request-id":"abc123"}}
```

`approval` says who let it through, `accepted`, `auto` (within `auto_approve_cost`) or `client` (`approval = "client"`),
or why it was not sent: `declined`, `cancelled`, `unavailable` (the client cannot show a prompt), `failed` (the prompt
did) or `denied` (`mutations = "deny"`). Anything but `accepted` comes with a `reason`. A request that got no answer has
an `error` instead of a `status`, and still has its generated IDs under `sent`. An operation that is not valid is not
recorded, since nothing could have been sent. `session` is different for each run of the server.

The log never holds a header value, and a value from an `env` or `command` header that turns up in the operation or
its variables is replaced with `<redacted>`. For an API whose variables are sensitive in themselves, set
`audit_variables = false` on its endpoint or template to leave them out. The file and its folders are created
readable by you alone, fieldtrip never rotates or deletes it, and a log that cannot be opened stops the server.

With an audit log, the agent also gets a read-only `history` tool. It returns the latest attempts from the log, for
the endpoints in your config, so an agent starting a new session can see what was already run or declined before it
repeats anything. Responses are never in the log, only what was sent and how it went. When a response went to a file,
its line has `result`, the file's ID, and `history` lists the files that still exist, which `read_result` can read.

### Checking a config

```sh
fieldtrip check --config /path/to/fieldtrip.toml
```

This prints what each endpoint resolves to, runs every header command, reads every schema file, and checks each
cost map and saved operation against its schema, without printing a header value or sending anything to an endpoint. It exits non-zero
when something is wrong. MCP clients often show only "server failed to start", so run it after any config change.

For an endpoint whose schema comes from introspection, `check` uses the copy fieldtrip keeps in its cache, if there
is one, and says how old it is:

```text
cost map: costs.toml (37 rules): checked against schema cached 97 min ago: ok
```

With no copy it says `not checked against a schema`. To have it fetch the schema, which sends a request with the
endpoint's headers, run `fieldtrip check --introspect`. That also renews the cached copy.

Set `FIELDTRIP_LOG=debug` for more detail on stderr.

[DESIGN.md](https://github.com/eddieland/fieldtrip/blob/main/DESIGN.md) has the full config shape, the tools, and the
approval rules.

## Saved operations

An agent writes better GraphQL when it starts from an operation that is known to work. If your team already has the
operations it trusts, in client code or runbooks, give an endpoint (or a template) a directory of them:

```toml
[templates.acme]
operations = "operations/acme/"   # relative to the config file
```

Each `.graphql` or `.gql` file holds one named query or mutation, plus any fragments it uses. The comment lines at the
top are its description:

```graphql
# Find an order by ID with its line items and payment state.
query OrderById($id: ID!) {
  order(id: $id) { id status lineItems(first: 50) { nodes { sku quantity } } payment { state } }
}
```

Generated clients often keep fragments in files of their own and reuse them across operations. Point `fragments` at
that directory and each operation gets the shared fragments it spreads appended to it, so the files can stay as the
client keeps them:

```toml
[templates.acme]
operations = "client/queries/"
fragments  = "client/queries/fragments/"   # only fragment definitions in these files
```

A fragment defined in an operation's own file wins over a shared one with the same name. The prompt shows the full
text, fragments included, since that is what is sent. `fieldtrip check` counts the fragments and warns about any that
no operation uses.

Code generators often let operations carry directives that only the generator reads, such as `@paginated` or
`@baseClass(name: "OrderBase")`, and strip them before sending. The server's schema doesn't declare them, so these
operations would be listed as broken. Name them in `client_directives` and fieldtrip removes every use of them, on
operations, variables, fields, fragment spreads, inline fragments and fragment definitions, as the files are read:

```toml
[templates.acme]
operations        = "client/queries/"
fragments         = "client/queries/fragments/"
client_directives = ["paginated", "idempotent", "baseClass"]   # names without the `@`
```

What is validated, costed, shown in the prompt and sent has none of them, so the prompt still shows exactly what the
server receives. A directive that is neither listed nor in the schema is still an error, so a typo is caught, and an
operation the agent writes is validated as written. `@skip`, `@include`, `@defer` and `@stream` can't be listed,
since the server acts on them. `fieldtrip check` warns about a listed directive that nothing uses.

A variable that only a removed directive used, such as `$precision` in `@geometryPrecision(digits: $precision)`, is
removed from the operation too, because GraphQL rejects a variable that is declared and never used. If the agent
passes one anyway, fieldtrip leaves it out and says so. A variable that nothing used to begin with is still an error.

`list_operations` shows the agent each one with its description, variables, estimated cost and text, and
`search_schema` lists matching ones first. A library can hold hundreds, so the agent can narrow the list: `query`
matches words in the name or description, `kind` keeps queries or mutations, and `uses` keeps operations that select
a type (`Order`) or a chain of fields written as in a [cost map](#cost-map) (`User.orders`, `Query.order.lineItems`,
`*.payment`), following fragments. When more than five match, each gets one line, and `name` shows one in full. The agent runs one with `execute` and `operation_name`. You approve it as
you would any other operation, and the prompt shows the full text that will be sent.

Every operation is validated against the schema at startup (for a `schema` file) or when the schema is first loaded
(by introspection). One that no longer validates is logged as a warning, listed as broken, and never sent, so a
change to the API shows up instead of failing quietly. `fieldtrip check` warns about them too.

A bad file doesn't stop the server, since the directory may belong to another codebase. A file that is not one named
query or mutation is left out, and so is every file that uses an operation name another file uses too, so a name never
runs a file you didn't mean. In `fragments`, a file that holds anything but fragments is left out, and a fragment
name defined twice is left out with every operation that spreads it. `list_operations` lists what was left out and
why, and `fieldtrip check` and the startup log warn about each. Only a missing directory stops the server.

## Cost map

The estimate uses built-in guesses: a scalar is free, an object costs 1, a list multiplies by `first`, `last` or
`limit`, and a list that nothing bounds is assumed to have 10 items. Where you know better, say so in a cost map and
name it on the endpoint with `costs = "acme.costs.toml"`. The path is relative to the config file.

```toml
"Query.products"      = { multiplier = 500 }      # this list has about 500 items
"Query.viewer.orders" = { multiplier = 2 }        # an exact path from the root
"User.orders"         = { multiplier = "take" }   # the list is sized by its `take` argument
"Query.invoices"      = { multiplier = "first", default = 1000 }   # and holds 1,000 when `first` is left out
"Query.itemsByIds"    = { multiplier = { length = "ids" } }   # one item for each ID passed in
"Query.linksByIds"    = { multiplier = { length = "ids", per = 3 } }   # about three for each
"*.reviews"           = { multiplier = 3 }        # `reviews` on any type
"Mutation.refund"     = { cost = 100 }            # this mutation is expensive
"User.email"          = { cost = 2 }              # so is this scalar
```

- **A pattern** is a type name followed by one or more field names. It matches a field that is reached through that
  chain, starting from a selection on that type. A pattern that starts at `Query` or `Mutation` is therefore an
  exact path, and `User.orders` matches wherever `orders` is selected on a `User`. `*` stands for any one name.
  Aliases play no part, and fragments are followed.
- **`cost`** replaces what the field itself costs: 0 for a scalar, 1 for an object (per item, in a list), 10 for a
  top-level mutation field.
- **`multiplier`** replaces the size of a list. A number wins even over a size the operation gives, so use it for
  lists whose real size you know. A string names the argument that carries the size. On a field that is not a list,
  the multiplier bounds the lists directly inside it, which is how pages and connections work.
  `{ length = "ids" }` takes the size from how many items the list argument `ids` holds, in the operation or in the
  variables, which suits a batch lookup. `per` multiplies it when each item passed in returns several. Without
  variables the length isn't known, so the estimate assumes a size and says so.
- **`default`** goes with a multiplier that names an argument. It is the size when the operation leaves the argument
  out, which is the page size your server applies on its own when the schema doesn't declare one. A default the
  schema does declare still wins. A rule only applies to fields that have the argument, so one line,
  `"*.*" = { multiplier = "first", default = 100 }`, covers every paged field, and a more specific rule can give
  another size to the few that differ.
- **When several rules match**, `cost` and `multiplier` are each taken from the most specific rule that sets them:
  the one with the most parts, then the fewest `*`, then a name nearest the field.

To check a map, run `fieldtrip check`, or call `introspect` after a restart: both report the rules that match nothing
in the schema.
`estimate_cost` lists every rule an estimate used. A map that is not valid stops the server at startup.

The map is read once, at startup, and no tool can change it. It does feed `auto_approve_cost`, so a map that makes
a query look cheap also lets it run without a prompt. Review a map before you trust it with that. Mutations prompt
whatever they cost.

## Where things are

| File | What it holds |
| --- | --- |
| [DESIGN.md](https://github.com/eddieland/fieldtrip/blob/main/DESIGN.md) | Goal, non-goals, tools, config, the header plugs, the cost map, approval, and the dated decisions |
| [PLAN.md](https://github.com/eddieland/fieldtrip/blob/main/PLAN.md) | The ordered checklist of slices, each with a test command that says when it is done |
| `tests/` | The spec. Each slice has an integration test that drives the binary over MCP against a fixture schema |
| [docs/](https://github.com/eddieland/fieldtrip/tree/main/docs) | Setup guides for specific MCP clients |
| [AGENTS.md](https://github.com/eddieland/fieldtrip/blob/main/AGENTS.md) | How to work in this repository |

## Development

The toolchain is pinned in `rust-toolchain.toml` (the MSRV is always the latest stable), so `rustup` picks it up
automatically. Lints are configured in `Cargo.toml` and are warnings locally; CI fails on any warning.

```sh
make            # list the targets
make check      # what CI runs: fmt, clippy, doc and test, with every warning an error
make clippy     # or only the targets you name
make format     # reformat in place, 120 columns
make deny       # advisories, licenses and crate sources, with cargo-deny
```

Every public item needs a doc comment; functions returning `Result` need an `# Errors` section and functions that
can panic need a `# Panics` section. To silence a lint locally, use `#[expect(lint, reason = "...")]` rather than
`#[allow]`.

### Releasing

Bump `version` in `Cargo.toml`, merge, then run the Tag workflow (`.github/workflows/tag.yml`) from the Actions tab with
the matching tag and approve its run, or push one yourself (`git tag v0.1.0 && git push origin v0.1.0`). The Tag
workflow refuses a tag that differs from `Cargo.toml`. The release workflow in `.github/workflows/release.yml` builds
every platform, and publishes the GitHub release with the archives, `SHA256SUMS` and the install scripts from `scripts/`
only once all of them succeed. Then it uploads the wheels and the source distribution to PyPI, from the `pypi`
environment, by trusted publishing. A tag with a suffix, such as `v0.2.0-rc.1`, is published as a prerelease on both.

## License

[MIT](https://github.com/eddieland/fieldtrip/blob/main/LICENSE)
