# @lemon/extract

A TypeScript monorepo `tsconfig` reporter.

> **Published:** `@lemon/extract@0.2.11` is the version on npm. It was last published on
> 2021-10-01; the latest registry modification is 2022-04-06. This checkout is `0.3.0`
> and is **not published**. The GitHub and MCP additions below are source-only.

## What ships

The published package does two jobs:

- identifies every unique `tsconfig` naming convention and counts how many files use each;
- counts and summarises the files a particular `tsconfig` includes.

It reads configuration. It does not change it. The report is the product.

```sh
npx @lemon/extract
```

The published package requires a globally available `tsc` on `PATH`. Its
`engines` field accepts Node.js `>=14`; this source checkout requires Node.js
`>=22.22.2`.

## Why this tool is useful

- Misconfigured `tsconfig` files can slow down the cold start time of your tooling.
- Finding misconfigured `tsconfig` files can be difficult if you have hundreds of them.
- Misconfigured `tsconfig` files can cause out-of-memory exceptions, usually in CI.

It assumes TypeScript (`tsc`) is available globally. It reads configs rather
than changing them, and it stops at the report: deciding which project owns a
fix is left to a person.

## What the source adds — not published

The `0.3.0` checkout adds a GitHub viewer and a read-only MCP surface. Neither is
in the published `0.2.11` package.

### GitHub access

GitHub is authenticated with a token supplied by the caller — for the lab, the
lezz stdio bridge resolves `lezz auth github`'s Keychain item and passes it in
`LEMON_GITHUB_TOKEN`. lemon-extract never stores a credential and never reads
`$GITHUB_TOKEN`.

```sh
LEMON_GITHUB_TOKEN=… lemon-extract github
```

Read [docs/github.md](docs/github.md) for the capability model. Read-only is the
default and cannot be overridden by a request.

### MCP

`lemon-extract-mcp` serves a read-only, tools-only MCP server over stdio:

| Tool | Upstream |
|---|---|
| `lemon.config` | resolved `.lemon-extract.json` |
| `github.viewer` | GraphQL viewer + token capabilities |
| `github.repository.projects` | GraphQL `projectsV2` |

It is meant to be wrapped by a supervisor (the lezz stdio bridge) that owns the
process, the credential and the loopback HTTP endpoint. Running it directly is
fine for a probe:

```sh
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | lemon-extract-mcp
```

The MCP surface is deliberately read-only. It does not expose `scan`, `npm` or
`git`.

## The plan — not shipped

The larger self-configuring tool is a plan, not a description of the published
package or this source checkout. It includes deployment discovery, dependency
version floors, pull requests and automated repair. See
[docs/plan.md](docs/plan.md).

Do not infer those capabilities from this README or from the presence of a
future-facing source module. `npx @lemon/extract` runs `0.2.11`, and `0.2.11`
reports `tsconfig`s.

## Development

Requires Node.js **>=22.22.2** (the floor comes from `@npmcli/arborist`).

```sh
npm ci
npm test
npm run lint
npm run build

# Terminal A
npm run watch

# Terminal B
DEBUG=@lemon/extract:* npm run cli -- --help
```

The Prisma CLI's transitive `deepmerge-ts` is pinned through `overrides` to a
release without the stack-exhaustion advisory. The lockfile still has open
advisories; `npm audit` is not clean.

## Licence

See [LICENSE](LICENSE).
