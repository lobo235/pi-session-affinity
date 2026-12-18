# Working on pi-session-affinity (for coding agents)

pi-session-affinity is an extension for the pi coding agent: it adds configured per-session headers to a
session's provider requests, and (experimental) sends one boundary request after each compaction. Human
contributors: [CONTRIBUTING.md](CONTRIBUTING.md) says the same with more context. Behaviour and configuration are
documented in [README.md](README.md); keep it true.

## Commands

```bash
npm ci                 # Node >= 22.19; installs the vendored pi as a devDependency
npm test               # typecheck + unit tests + load smoke + wire smoke; must pass before any commit
npm run typecheck      # tsc only
node --test src/config.test.ts   # one file
npm run smoke -- --verbose       # the wire smoke alone, one line per request (no content)
npm run check-pack     # what npm would publish: nothing test-only, nothing missing
```

## Layout

- `src/index.ts`: the extension entry (events). `src/provider-notices.ts`: the session-start warnings.
- `src/config.ts`: the config file and its validation; `src/config-reader.ts`: fresh reads and reporting once.
- `src/headers.ts`: which headers a request gets. `src/boundary.ts`: the boundary request.
- `src/notice.ts`: how a message reaches the user. `src/test-support.ts`: fakes for the tests (not shipped).
- `scripts/`: the wire smoke (`wire-smoke.ts`, run against the packed and `pi install`ed package by
  `pack-install.ts`), the real-pi driver (`pi-rpc.ts`), its fake model and checks, the real-pi tests
  (`*.test.ts`), and the package check. `load-smoke.mjs`: pi's TypeScript transform on the entry point.

## Invariants (do not break these)

1. **Nothing is sent without configuration.** No default provider, header or boundary request, ever. No
   environment variable or project-level file may add one.
2. **An invalid config file is refused whole** and reported once; the extension then does nothing.
3. **A header already on the request wins**, in any letter case, even when null.
4. **A malformed session id is never sent**, and nothing reaches a header value that is not printable ASCII.
5. **The extension never fails or blocks a request.** Every handler catches; the boundary request is bounded and
   follows the run's abort signal.
6. **Only public pi API.** No imports from pi's internals outside tests; there is no run-time pi version check.
7. **Fixtures are synthetic.** Never commit a real transcript, request, session id, hostname, IP address or key.

## How to change code

- Test first, one behaviour at a time, through the extension's events or an exported function. Use the fakes in
  `src/test-support.ts`, not mocks that assert call order.
- Functions stay under 60 lines and files under 400. Split by responsibility when one grows.
- Update docs in the same change: README (configuration, behaviour) and `CHANGELOG.md` under `## [Unreleased]`.
- Do not bump the version; that is a release step.

## Integration Surface & Consumers

What pi-session-affinity exposes, and who depends on it. The README's *Versioning* section is the SemVer
contract.

**Exposes**

- The npm package `pi-session-affinity`: the pi extension entry `src/index.ts` (`package.json`
  `pi.extensions`). The TypeScript modules are not an importable API.
- The config file `session-affinity.json` in pi's agent dir: its name and location, the `headers` key, the
  `{sessionId}` placeholder, and the validation rules (reserved headers, name and value limits, whole-file
  refusal). No environment variables.
- The HTTP headers it adds to a configured provider's requests, valued from the pi session id.
- The `boundary` key and the boundary request after each compaction: experimental, may change in a minor
  version.

**Consumers**

- pi users who install the package, and the gateways or servers they configure it for (anything that routes by
  a header, such as LiteLLM's session affinity).
- Longhaul's `summarizerHeaders`, which sends the same header shape on the compaction's own calls; the README
  points to it, so a change to the shape is a change there too.
- The maintainer's private operations repo carries an in-tree copy of this extension and a pre-push guard for
  this clone, and the maintainer's own gateway routes by its header; a contract change is also a change there.
- Docs: README (*Configuration*, *The boundary request*, *Versioning*), `CHANGELOG.md`.
