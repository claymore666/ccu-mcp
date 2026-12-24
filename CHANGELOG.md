# Changelog

All notable changes to ccu-mcp are documented here. Each release is a tag
`vX.Y.Z` on `main`.

## v1.11.9 — 2026-12-24

Dependency maintenance, mainly to clear a critical advisory from the container
image. **No code changes**: every tool, flag and configuration variable behaves
exactly as in v1.11.8, and the runtime dependency ranges in `package.json` are
unchanged. npm consumers already resolve the bumps below on a fresh install;
the container image, built from the committed lockfile, picks them up with this
release.

### Security

- `cross-spawn` 7.0.6 → 7.1.2 (GHSA-ghv9-86vm-4v8m, critical;
  GHSA-m6qr-m48x-3xhh and GHSA-w3gc-668g-rf8f, high): command and argument
  injection when spawning processes on Windows. It is pulled in by the MCP SDK,
  which loads it only in its stdio *client*. ccu-mcp is a server and never
  imports that module, so it was not exploitable, but scanners flag the v1.11.8
  image. Lockfile only (#344).
- `hono` 4.13.13 → 4.13.28: four moderate and two low advisories
  (GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-46wx-v44x-9hh2,
  GHSA-4h7h-rv7c-7m2v, GHSA-3gg2-335m-rxc6, GHSA-fchq-xxfc-3c5m) in its router,
  middleware, `css` helper and AWS Lambda adapters. It is also pulled in by the
  MCP SDK; ccu-mcp does not use Hono's routing or middleware. Lockfile only
  (#326, #344, #361).

### Dependencies

- `@modelcontextprotocol/sdk` 1.32.2 → 1.32.3 (#360) and `undici`
  8.12.4 → 8.14.1 (#330, #342, #350), both lockfile only.
- Container base image `node:24-alpine` re-pinned to a current digest
  (#327, #347, #351, #357). It stays on the same Node 24 line.

### Internal

- Dev-only advisories cleared: `semver` 7.8.4 → 7.8.6 and 6.3.1 → 6.3.2
  (GHSA-rfgr-cjwv-66j6, #362), and `tar` 7.5.22 → 8.1.1 through an override
  scoped to `cmake-js` (#344). Both come in through the fuzzer and are not part
  of the npm package or the image.
- Dev tooling: `typescript` 7.0 → 7.1 (#358), `oxlint` 1.92 → 1.98 (#328, #332,
  #341, #349, #354, #356), `vitest` and `@vitest/coverage-v8` 5.1.0 → 5.1.2
  (#329, #338), `fast-check` 4.10 → 4.11 (#334, #340), `@types/node`
  (#339, #352).
- CI: Dependabot auto-merge now runs on `pull_request` and merges directly when
  the PR is already green (#346). Actions bumped: `github/codeql-action` (#331,
  #337, #353, #355), `actions/dependency-review-action` (#333),
  `actions/setup-go` (#336), `ossf/scorecard-action` (#335) and
  `actions/setup-node` (#348).

## v1.11.8 — 2026-11-10

Dependency maintenance, mainly to refresh the container image. **No code
changes**: every tool, flag and configuration variable behaves exactly as in
v1.11.7, and `package.json` ranges are unchanged. npm consumers already resolve
the bumps below on a fresh install; the container image, built from the
committed lockfile, picks them up with this release.

### Security

- `@hono/node-server` 2.0.12 → 2.1.6 (GHSA-rmxm-3fg6-px4f, moderate):
  `serveStatic` decoded the request path twice, so middleware could be bypassed
  on static paths. It is pulled in by the MCP SDK, which uses only
  `getRequestListener` and never `serveStatic`, so ccu-mcp was not exploitable,
  but scanners flagged the v1.11.7 image. Lockfile only (#323).

### Dependencies

- `@modelcontextprotocol/sdk` 1.32.1 → 1.32.2 (#309) and `undici`
  8.12.2 → 8.12.4 (#311, #321), both lockfile only.
- Container base image `node:24-alpine` re-pinned to a current digest
  (#310, #316, #318). It stays on the same Node 24 line.

### Internal

- Dev tooling: `oxlint` 1.88 → 1.92 (#312, #315, #322), `vitest` and
  `@vitest/coverage-v8` 5.0.5 → 5.1.0 (#319).
- CI actions: `github/codeql-action` (#313, #317), `docker/login-action`
  4.6 → 4.8 (#314, #320).

## v1.11.7 — 2026-10-25

Dependency maintenance, with one security-relevant fix, and container images
that verify by tag. **No code changes** — every tool, flag and configuration
variable behaves exactly as in v1.11.6, and the published npm tarball differs
only in its version, since `files` ships `dist/` only. npm consumers already
resolve the bumps below from the unchanged ranges in `package.json`; the
container image, built from the committed lockfile, now picks them up too.

### Security

- `body-parser` 2.3.0 → 2.4.0 (GHSA-27r3-jxmh-p828, high): denial of service
  via trailing bytes after a compressed request body. It sits under the HTTP
  transport (#306, closes #305).

### Fixed

- **`gh attestation verify oci://ghcr.io/claymore666/ccu-mcp:<tag>` now
  works** (#304). Each architecture's image was attested, but a tag resolves
  to the multi-arch index, which nothing attested, so the tag form — the one
  the README gives — returned 404 for every release. The publish run now
  attests the index too, and checks both the tag and each architecture's
  digest verify before it goes green. Images up to v1.11.6 still verify only
  by `@sha256:<arch digest>`.

### Dependencies

- `fast-uri` 3.1.8 → 3.1.9 (four moderate URI-parsing advisories) and
  `ip-address` 10.7.2 → 10.7.5 (GHSA-rxp7-6hxx-x8q5, moderate), plus in-range
  bumps of `content-type`, `iconv-lite` and `qs` pulled along by
  `body-parser`. Lockfile only (#306).

## v1.11.6 — 2026-10-21

Release-pipeline fix. **No code or dependency changes** since v1.11.5 — every
tool, flag and configuration variable behaves exactly as before, and the npm
tarball differs only in its version. This release exists to ship the container
image that v1.11.5 never got.

### Fixed

- The v1.11.5 publish run stopped at its Smithery step: Smithery's API now
  refuses every update (`403 Updating servers has been removed`). npm and the
  MCP registry had already published 1.11.5, but the container image jobs
  depend on that same job and were skipped, so
  `ghcr.io/claymore666/ccu-mcp:1.11.5` does not exist and `latest` stayed on
  1.11.4. `1.11.6` and `latest` now carry everything in v1.11.5, including
  its `hono` advisory fix.

### Internal

- **Smithery is no longer a publish target** (#301). The
  `christian-kamien/ccu-mcp` listing stays at its last published version,
  1.11.4; install from npm, the MCP registry or GHCR instead. The MCPB bundle
  build that only existed to feed it is gone too, and with it the one
  long-lived publish credential the release needed — npm and the MCP registry
  authenticate by OIDC, GHCR with the run's own token.

## v1.11.5 — 2026-10-21

Dependency maintenance, with one security-relevant fix. **No code changes** —
every tool, flag and configuration variable behaves exactly as in v1.11.4, and
the published npm tarball is identical, since `files` ships `dist/` only. npm
consumers already resolve the bumps below from the unchanged ranges in
`package.json`; the container image and the MCPB bundle, built from the
committed lockfile, now pick them up too.

### Security

- `hono` (transitive, via `@modelcontextprotocol/sdk`) 4.13.7 → 4.13.13,
  clearing a medium-severity advisory: `serveStatic` decoded the request path a
  second time, so a double-encoded path could slip past middleware guarding
  static routes (GHSA-5r4p-p66f-jhc7). Neither ccu-mcp nor the SDK serves
  static files — the SDK uses only `@hono/node-server`'s request listener for
  the HTTP transport — so the vulnerable path is not reachable from shipped
  code. This release removes the flagged version from the image regardless.

### Dependencies

- `@modelcontextprotocol/sdk` 1.32.0 → 1.32.1, `undici` 8.11.2 → 8.12.2 and
  `zod` 4.6.5 → 4.6.7 (all production, all in-range).
- Docker base image bump (`node` digest `ebfe2f9` → `44fce69`).
- GitHub Actions pins: `github/codeql-action` (`init`/`analyze`/`upload-sarif`)
  4.38.2 → 4.39.0, `actions/setup-node` 7.0.0 → 7.1.0,
  `actions/upload-artifact` 7.0.1 → 7.0.2, `actions/download-artifact` 8.0.1 →
  8.0.2, `ossf/scorecard-action` 2.4.4 → 2.5.0.
- Dev-only: `oxlint` 1.86.0 → 1.88.0, `@types/node` 24.19.1 → 24.19.2, the
  `vitest` group (5.0.3 → 5.0.5).

### Internal

- CodeQL failed on every run against `dev` from 14 to 21 October: Dependabot
  bumped codeql-action's `init` on its own (#288, #294), and `analyze` refuses
  a configuration written by a different `init` version. `analyze` is caught
  up (#295), and Dependabot now groups all three codeql-action paths into a
  single PR (#298) so they can no longer drift apart.

## v1.11.4 — 2026-10-07

Dependency maintenance, with one security-relevant fix. **No code changes** —
every tool, flag and configuration variable behaves exactly as in v1.11.3, and
the published npm tarball is identical, since `files` ships `dist/` only. npm
consumers already resolve the bumps below from the unchanged ranges in
`package.json`; the container image and the MCPB bundle, built from the
committed lockfile, now pick them up too.

### Security

- `proxy-addr` (transitive, via `@modelcontextprotocol/sdk` → `express`)
  2.0.7 → 2.0.8, clearing a critical-severity advisory: IP spoofing via an
  IPv4-mapped IPv6 trust subnet (GHSA-jqcg-44mw-7w3h). It only matters to code
  that configures Express's `trust proxy`; ccu-mcp does not, so the vulnerable
  path is not reachable from shipped code. This release removes the flagged
  version from the image regardless.

### Dependencies

- `@modelcontextprotocol/sdk` 1.30.1 → 1.32.0 (production, in-range).
- Dev-only: `oxlint` 1.83.0 → 1.86.0, `@types/node` 24.19.0 → 24.19.1, vitest
  group (`vitest` + `@vitest/coverage-v8`).

## v1.11.3 — 2026-09-30

Dependency maintenance, with two security-relevant fixes. **No code changes** —
every tool, flag and configuration variable behaves exactly as in v1.11.2, and
the published npm tarball is identical, since `files` ships `dist/` only. npm
consumers already resolve the production bumps below from the unchanged ranges
in `package.json`; the container image and the MCPB bundle, built from the
committed lockfile, now pick them up too.

### Security

- `ip-address` (transitive, via `@modelcontextprotocol/sdk` →
  `express-rate-limit`) 10.4.0 → 10.7.2, clearing two medium-severity
  advisories in its IPv6 range classifiers: `isLinkLocal()` matched `fe80::/64`
  instead of `fe80::/10` (GHSA-rpw4-54j3-4h4q), and the NAT64 local-use range
  `64:ff9b:1::/48` was not recognised at all (GHSA-2vr4-cq9g-pvrc). Both allow
  SSRF / trust-boundary bypass in code that relies on those checks. ccu-mcp
  does not use `express-rate-limit` or the SDK's auth router — its rate limiter
  is its own — so the vulnerable path is not reachable from shipped code; this
  release removes the flagged version from the image regardless.
- `fast-uri` (transitive, via `@modelcontextprotocol/sdk` → `ajv`) 3.1.7 →
  3.1.8, clearing a medium-severity advisory: host names containing
  percent-encoded octets were not case-normalised consistently, so two URIs
  naming the same host could compare unequal (GHSA-hrr3-gc8f-f4qj). `ajv` uses
  it for URI handling during JSON Schema validation; ccu-mcp makes no
  host-based trust decisions on URIs, so the impact here is minimal.

### Dependencies

- `@modelcontextprotocol/sdk` 1.30.0 → 1.30.1 and `undici` 8.10.2 → 8.11.2
  (both production, both in-range).
- GitHub Actions pins: `github/codeql-action` (`init`/`analyze`/`upload-sarif`)
  4.38.1 → 4.38.2.
- Dev-only: `@types/node` 24.13.5 → 24.19.0, `fast-check` 4.10.1 → 4.10.2,
  `vitest` + `@vitest/coverage-v8` 5.0.1 → 5.0.2.

### Internal

- `publish.yml` is now resumable: the npm and MCP registry steps skip a version
  that is already published, so a run that died after `npm publish` (the
  v1.11.2 failure mode) can be re-dispatched with `release_tag` instead of
  completing the remaining targets by hand.

## v1.11.2 — 2026-09-22

Dependency maintenance, with one security-relevant fix. **No code changes** —
every tool, flag and configuration variable behaves exactly as in v1.11.1, and
the published npm tarball is identical, since `files` ships `dist/` only. The
container image picks up the newer dependencies below.

### Security

- `hono` (transitive, via `@modelcontextprotocol/sdk`) 4.13.0 → 4.13.7,
  clearing three medium-severity advisories: an unbounded dot-notation nesting
  DoS in `parseBody()`, an incomplete fix for CVE-2026-39408 where `toSSG()`
  could still write files outside the output directory, and a query-parser
  fragment-handling differential that affects cache-key/proxy interpretation.
  Only reachable when the HTTP-transport path is in use, not the stdio path.

### Dependencies

- `zod` 4.5.4 → 4.6.5 (production).
- GitHub Actions pins: `docker/build-push-action` 7.3.0 → 7.4.0,
  `docker/setup-buildx-action` 4.3.0 → 4.4.1, `github/codeql-action`
  (`init`/`analyze`/`upload-sarif`) 4.37.9 → 4.38.1.
- Docker base image bump (`node` digest `e67514e` → `ebfe2f9`).
- Dev-only: `oxlint` 1.81.0 → 1.83.0, `@types/node` 24.13.3 → 24.13.5,
  `fast-check` 4.9.0 → 4.10.1, the `vitest` group.

### Internal

- Made the rotation failing-tick test deterministic.

## v1.11.1 — 2026-09-08

Dependency maintenance only. **No code changes** — every tool, flag and
configuration variable behaves exactly as in v1.11.0, and the published npm
tarball is identical, since `files` ships `dist/` and nothing under it moved.
What does change is the **container image**, which is built from the committed
lockfile and therefore picks up the newer production dependencies below.

### Dependencies

- `undici` 8.10.0 → 8.10.2 and `zod` 4.5.1 → 4.5.4 (both production, both
  patch releases). npm consumers already resolved these from the unchanged
  ranges in `package.json`; the image now does too.
- `oxlint` 1.80.0 → 1.81.0, and **`vitest` + `@vitest/coverage-v8` 4.1.11 →
  5.0.0**, moved together. The coverage provider peer-depends on the exact
  vitest version, so Dependabot's two separate proposals could not pass CI
  individually — whichever landed first left the pair mismatched and the
  coverage ratchet without a working provider. `vitest.config.ts` and the tests
  needed no changes, and the per-directory coverage floors were verified
  unchanged across the provider major before the floors were trusted again.
  `.github/dependabot.yml` now groups `vitest` and `@vitest/*` so the next bump
  arrives as one pull request.

## v1.11.0 — 2026-09-02

Setting the thing up.
Until now, configuring ccu-mcp meant hand-writing an env file —
`CCU_PROD_TLS_FINGERPRINT`-style variables included — and finding out at
runtime whether the host was right, whether the certificate was the one you
meant to trust, whether the credentials worked, and whether the user had enough
privileges for the tools you wanted. This release adds two ways to do it
instead: a CLI wizard (`ccu-mcp init` / `ccu-mcp doctor`) for anyone at a shell
or over SSH, and a conversational flow (setup mode and the `setup_*` tools) for
clients where an LLM can drive it. Both run the same probe → pin → test-login →
write core, and neither ever puts the CCU password through the model: that step
is always the local `ccu-mcp secret` prompt, with echo off.

**Nothing existing needs to change.** No new required environment variables, no
changed tool arguments, and a server started the way you start it today behaves
the way it does today. One tool result did change shape in a failure case, and
it is the first entry under Behavior changes below.

### Added

- **`ccu-mcp init` — an interactive setup wizard.** It probes the CCU, detecting
  the port and whether HTTPS is in use; shows the certificate the box actually
  presents and pins its SHA-256 fingerprint on confirmation; tests the login;
  reports whether the configured user is ADMIN- or USER-level (script-based
  tools need ADMIN, and being told that at setup time beats discovering it from
  a failing tool call); and writes a mode-0600 env file — flat variables for a
  single CCU, `CCU_PROFILES` for several. It ends with a ready-to-paste MCP
  client snippet and needs no pre-existing configuration.

  Re-running it on an existing file preserves every line it does not manage
  (`LOG_LEVEL`, `CACHE_DIR`, `MCP_*`) and asks before replacing the CCU
  settings.
- **`ccu-mcp doctor` — validation without starting the server.** Configuration
  errors, reachability, pinned-fingerprint match, login, privilege level, per
  target. It exits non-zero when a check fails, so it also works in scripts;
  run interactively, it offers to refresh the pin after a certificate rotation
  you recognise, which is the one case where "the fingerprint changed" is not
  an incident.
- **`ccu-mcp secret [profile]` — the password path.** A local hidden prompt that
  writes exactly one password key into an env file (mode 0600). It is how the
  guided flow gets a secret without the secret passing through a conversation,
  and it is the rotation path afterwards. It refuses a profile name against a
  flat single-CCU file, and an unknown name against a profile file, so it
  cannot write the wrong key.
- **`--env <path>` for the server.** Loads a dotenv file before configuration,
  so an MCP client entry can point at the file `init` wrote instead of inlining
  credentials in client JSON:

  ```sh
  npx ccu-mcp --stdio --env /path/to/.env
  ```

  Already-set environment variables win, matching node's `--env-file`
  precedence. It is deliberately not called `--env-file`: node's own CLI
  intercepts that flag even after the script path and refuses to start when the
  file does not exist — which is exactly the state a guided setup begins in.
- **Setup mode — the server comes up unconfigured instead of exiting.** Started
  with `--stdio --env <path>` and a missing or invalid configuration, it now
  serves a minimal MCP server exposing only `setup_status`, `setup_probe`,
  `setup_write_profile` and `setup_test`, plus instructions that carry the whole
  flow. The point is that the client entry never changes: register the server
  before it is configured, let the conversation walk through probing the CCU,
  pinning the certificate and writing the file, and reconnect — the identical
  entry then starts it fully configured.

  `setup_write_profile` has no password parameter, by construction. It prints
  the `ccu-mcp secret` command for the user to run in a terminal, and the
  instructions tell the model to refuse the password if it is offered anyway.
  Several CCUs work the same way: the tool takes a `name` and upserts one
  target, preserving the others and their stored passwords.

  Setup mode is stdio-only — an unconfigured, unauthenticated HTTP endpoint
  that writes configuration files is not an acceptable surface — and a start
  without `--env` still fails loudly rather than silently serving setup tools.

### Behavior changes (read before upgrading)

- **`get_system_info` now reports a failed connection as an error.** Its four
  ADMIN-only probes treated every failure as "logged in, not permitted", so
  wrong credentials came back as `version`/`serial`/`address` of `"N/A"`,
  `role: "UNKNOWN"` and no error at all — while the very next read failed with
  `AUTH 501`. This is the tool an agent reaches for to answer "did my setup
  work?", and it answered yes. A probe that fails while the session is valid is
  still a privilege denial and still degrades to `"N/A"` with the USER-level
  note; a probe that fails with no session now fails the call with the real
  error (`AUTH`, `UNREACHABLE`, `TLS_ERROR`). `"N/A"` now means one thing:
  connected, not permitted.
- **An empty `CCU_PASSWORD` is accepted.** A fresh OpenCCU box has no Admin
  password, and `ccu-mcp secret` will store an empty one while saying that is
  normal — but the flat loader then rejected it and the server would not start.
  The rule is presence, not non-emptiness: the variable must be set, its value
  may be empty. An absent variable is still an error, and that is what
  distinguishes "not entered yet" from "chosen to be empty". Named profiles
  already allowed empty and are unchanged.
- **An unknown subcommand exits 2** with `unknown command "frobnicate"
  (ccu-mcp X.Y.Z)` instead of falling through to a normal server start. The
  version in the message is the point: it identifies which install a printed
  command actually reached.

### Fixed

- **Printed commands now invoke the build that printed them.** The guided setup
  told users to run `npx ccu-mcp secret …`, and `secret`/`init` signed off with
  a bare `ccu-mcp doctor …`. `npx` resolves to whatever it finds in the working
  directory or the global prefix — for anyone with an older global install, a
  *different* build, and one with no such subcommand. It did not say so either:
  an unknown first argument fell through to server startup and the flow died on
  `CCU_HOST environment variable is required`, complaining about a variable the
  user had just configured correctly, from a file that binary never read. Every
  printed command now uses `process.argv[1]`, falling back to a version-pinned
  `npx ccu-mcp@<version>`. The client snippet from `init` deliberately keeps
  plain `npx ccu-mcp`, since that entry is durable and argv[1] may point into
  npx's collectable cache.
- **Setup mode no longer ends before every target has a password.** A named
  profile reads an absent `CCU_<NAME>_PASSWORD` as empty, so writing a target's
  host was enough for the next start to load "successfully": the `setup_*` tools
  disappeared mid-flow and every real call failed with `AUTH 501`, with nothing
  left in the conversation to explain it. The gate now asks whether the
  configuration is *finished*, not merely loadable, and names the target plus
  the exact `ccu-mcp secret` run that finishes it. What a loaded configuration
  means is unchanged — an absent key still reads as empty, so a passwordless
  dev target keeps working; write `CCU_<NAME>_PASSWORD=` to declare an empty
  password deliberate.
- **`ccu-mcp secret` on a profile file lists one runnable line per target**
  instead of a `secret '<profile>'` placeholder — the angle brackets were
  shell-quoted, and each target needs its own run anyway.
- **Documentation that did not match the code.** `--env` was described as
  accepted by `init`/`doctor`; `secret` takes it too. The error table said an
  absent password is what keeps a setup-mode server in setup mode, which held
  for the flat form only. The quick start omitted that `CACHE_DIR` defaults to
  the Docker path `/data`, so an npx user gets `cache_save_failed: EACCES` and
  never persists the device-type cache or the session. The profiles section now
  also carries a worked two-CCU session: wizard transcript, the file it writes,
  one `secret` run per target, a `doctor` sweep over both, and the single client
  entry that serves them.

### Dependencies

- **Six advisories cleared in transitive dependencies** of
  `@modelcontextprotocol/sdk`, which is already at its latest release — so the
  fix is a lockfile re-resolve inside the parents' existing ranges.
  `fast-uri` 3.1.5 → 3.1.7 closes four high advisories (host confusion via
  percent-encoded scheme normalization and via skipped IDN canonicalization;
  SSRF via malformed IPv6 normalization and via repeated hostname
  percent-decoding); `qs` 6.15.2 → 6.16.0 closes two moderate ones (array-limit
  bypass via bracket-key comma parsing, and denial of service via an
  attacker-controlled `isBuffer`).
- `zod` 4.4.3 → 4.5.1, plus development and CI action bumps.

### Internal

- **OpenSSF Scorecard runs on a schedule** and reports into code scanning.
- The Docker base image is pinned **by digest as well as tag**, so a rebuild
  cannot silently pick up a different base.
- Dependabot auto-merge degrades gracefully when GitHub refuses a workflow-file
  bump, instead of failing the run.

## v1.10.0 — 2026-08-19

Container images, a release that publishes itself, and a pass over the MCP
surface.
`docker pull ghcr.io/claymore666/ccu-mcp` now works — for `linux/amd64` and
`linux/arm64` — and a single approved GitHub Release publishes every target
(npm, the MCP registry, Smithery, and the image) instead of four commands run
by hand. The rest is project documentation and CI hardening from a sweep
against the OpenSSF Best Practices **silver** criteria.

**No behaviour changes to any tool** — every tool takes the same arguments and
returns the same results. What changed around them is what a client sees on
connect: the server now ships instructions, identifies itself with a display
title, describes its resources in the listing, and can autocomplete prompt
arguments from the live CCU.

### Added

- **Container images on GHCR.** `docker pull ghcr.io/claymore666/ccu-mcp`
  replaces cloning the repository to build one, for `linux/amd64` and
  `linux/arm64` — so the image runs on a Raspberry Pi next to the CCU.
  Published by the release workflow from the same GitHub Release and the same
  single approval as npm, the MCP registry and Smithery.

  Each architecture is built **natively** on a runner of that architecture (no
  QEMU), started and exercised before anything is pushed, and carries a
  [build provenance attestation](https://docs.github.com/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds)
  verifiable with:

  ```sh
  gh attestation verify oci://ghcr.io/claymore666/ccu-mcp:latest --repo claymore666/ccu-mcp
  ```

  `docker-compose.yml` now pulls the published image; swap in `build: .` to run
  a checkout instead.
- **Images know what they were built from.** `get_system_info`'s `build` block
  reported nulls in any container, because `.dockerignore` excludes `.git` and
  the build had no repository to read. `BUILD_COMMIT` / `BUILD_TAG` build args
  now carry the commit and tag in, and the release asserts they arrived rather
  than trusting that they did. A local `docker build` without them behaves as
  before.
- **A release starts the image and waits for it to report healthy** — on each
  architecture before the push, and once more against the published tag
  afterwards. The image's own `HEALTHCHECK` has to go green and `/health` has
  to answer on the *published* port, which is the part an in-container probe
  cannot vouch for. `scripts/smoke-image.sh` holds the assertions, so the
  pre-push and post-publish checks cannot drift apart and you can run the same
  ones against a local build:

  ```sh
  docker build -t ccu-mcp:local . && bash scripts/smoke-image.sh ccu-mcp:local
  ```
- **One Node major, enforced.** `npm run check:node` fails the build when the
  Dockerfile, the workflows' `node-version`, `engines` and `@types/node` stop
  naming the same major. The Node version lives in four files that no single
  change touches and nothing in `build-and-test` builds the Dockerfile, so a
  base-image bump could reach the published image having never run a test —
  which is exactly what #169 did.

- **The MCP registry and Smithery publish from the release workflow** (#160,
  #161), on the same OIDC identity and the same single approval as npm.
  `mcp-publisher login github` — the interactive device-code flow — is no
  longer part of a release; the registry authorises the
  `io.github.claymore666/*` namespace from the repository in the OIDC claim, so
  there is no credential to store. Smithery has no OIDC path, so its API key
  remains as an *environment* secret on `release`, readable only by a job that
  a human approved. Each publish is verified before the run goes green: npm
  must report provenance attestations, the registry must report the new version
  as `isLatest`, and the Smithery listing must answer.
- **Automated lint gate.** `npm run lint` now runs [oxlint](https://oxc.rs)
  over `src`, `test`, `scripts` and `fuzz` before `tsc`, with the ruleset and
  every opt-out recorded in `.oxlintrc.json`. (oxlint rather than
  typescript-eslint because the latter's peer range stops at TypeScript 6 and
  this project builds on TypeScript 7.) The gate was mutation-tested before
  landing.
- **Server instructions.** The `initialize` result now carries a short brief:
  names resolve to addresses for you, reads are safe, writes reach real
  hardware and a protected CCU needs `confirm: true`. It is the only guidance
  that reaches the model without it choosing to call `help` first.
- **Prompt arguments autocomplete** (`completions` capability). The `room`
  arguments of `room-status` / `set-heating` and `device-info`'s `device` are
  answered from the live CCU, so a client offers the rooms and devices this
  installation actually has instead of asking the user to remember how one was
  spelled in the WebUI. The lists are cached for 60 seconds — a burst of typing
  is one CCU call, not one per keystroke — and any CCU failure yields no
  suggestions rather than a failed completion.
- **The server identifies itself.** `serverInfo` gained `title`
  ("HomeMatic CCU"), `websiteUrl` and a `description` that mirrors
  `server.json`, so the registry entry and the live handshake cannot say
  different things. Prompts gained display titles, and resources now declare a
  title and `application/json` on the *registration*, which is what puts them
  in `resources/list` — a client can tell what it is about to fetch without
  fetching it.
- **`CODE_OF_CONDUCT.md`** — Contributor Covenant 2.1.
- **`GOVERNANCE.md`** — decision model, roles, and an honest account of the
  single-maintainer continuity gap.
- **`ROADMAP.md`** — direction for the next year, and an explicit list of what
  the project will not do.
- **`docs/architecture.md`** — components, layers, and the path a tool call
  takes.
- **`docs/assurance-case.md`** — threat model, trust boundaries, secure design
  principles, and the implementation weakness classes countered, each claim
  pointing at the file or test that backs it.
- **Security requirements** section in `SECURITY.md`, stating plainly what
  users can and cannot expect — including that CCU TLS verification is **off by
  default**.
- **DCO** — contributions are now signed off (`git commit -s`) under Developer
  Certificate of Origin 1.1. No CLA, no copyright assignment.
- Named coding standard (Google TypeScript Style Guide, two documented
  deviations) in `CONTRIBUTING.md`.
- **Fuzzing corpus now accumulates between nightly runs** (#155), in an
  `actions/cache` entry rather than in the repository. Each run starts from the
  committed seeds *plus* everything previous runs discovered, so coverage
  compounds instead of resetting every night. Every `PASS` line reports how many
  inputs were carried forward, which is what makes a cache that quietly stopped
  round-tripping visible instead of silent.
- **CodeQL configuration moved into the repository** (#156). It ran as GitHub's
  *default setup* — effective, but configured in repository settings, so a
  file-based survey of the project found no scanner at all. It is now
  `.github/workflows/codeql.yml`: SHA-pinned like every other action and bumped
  by Dependabot, least-privilege permissions, an explicit timeout, and the
  `security-extended` query suite instead of the default one. Default setup was
  disabled in the same change — the two are mutually exclusive.

### Fixed

- **`npm run fuzz` no longer writes into the committed seed corpus.** Given a
  single corpus directory libFuzzer treats it as writable, so every local run
  dropped unreviewed mutation output into `fuzz/corpus/` — inputs that then
  looked like reviewed seeds in the next `git status`. New units now land in
  `.fuzz-corpus/` (gitignored); promote one into `fuzz/corpus/` by hand when it
  is worth keeping. The seeds remain load-bearing and a missing seed corpus is
  still a hard failure, not a clean run.
- Two unit tests asserted nothing at all. `RateLimiter` "allows burst up to max"
  now bounds the elapsed time, and the `ResourcePoller` start/stop test now
  asserts the pending-timer count — previously both passed even if the
  behaviour under test was broken. Found by the new lint gate.
- `readCaCert` now attaches the original error as `cause` when it rethrows.
- **Two CodeQL findings closed at the source.** The `/health` branch ran its
  own token verification *inside* a block guarded by the request path, so an
  attacker-controlled value decided whether credentials were checked at all
  (`js/user-controlled-bypass`). Verification now happens before path routing
  and one verdict serves both the health endpoint and the auth gate —
  behaviour unchanged, one `verify()` where there were two. The HTTPS e2e test
  no longer reads its throwaway certificate back off disk to trust it
  (`js/file-access-to-http`).
- **`resources/subscribe` errors are no longer doubled.** An unknown URI came
  back as `MCP error -32602: MCP error -32602: Unknown resource…`, because
  `McpError` builds that prefix into its message and the client adds it again
  on receipt.
- **Documentation drift.** `docs/architecture.md` called the resource URIs
  `ccu://…` (they are `homematic://…`); the README's `--version` example still
  printed 1.8.1; `ROADMAP.md` listed the CodeQL and fuzzing-corpus work as
  planned after it had shipped. The README now also states which MCP revisions
  the server implements, and `SECURITY.md` records the static bearer token as
  a considered deviation from the specification's OAuth flow rather than
  leaving it unexplained.
- **The MCPB bundle's smoke test pinned `2025-06-18`.** It passed only because
  the server negotiates down, so it never exercised the revision actually
  shipped; it now handshakes at `2025-11-25`.

### Dependencies

- **The container image runs Node 24**, the Active LTS line, matching
  `engines: node >=24` and the version CI runs the tests on. A Dependabot PR
  briefly moved the base to `node:26-alpine` (#169) and was reverted: 26 does
  not reach LTS until October 2026, and nothing in this project had ever
  executed a test on it. Moving Node majors is now one deliberate PR that
  changes all four places together (see *Added*, above).
- `undici` 8.9.0 → 8.10.0, `ip-address` 10.2.0 → 10.4.0 and the transitive
  advisories cleared with it (#163, #164, #166); dev-only bumps to `oxlint`
  (#165, #170). `@types/node` stays on the 24 line for the reason above.
- Dependabot now watches the Dockerfile's base image as well as npm and the
  pinned GitHub Actions — a stale base is something this project ships now, not
  something a user picks up on their next local build. It is configured **not**
  to propose a `node` or `@types/node` major on its own.

## v1.9.1 — 2026-08-01

A supply-chain and verification release. Nothing here changes what the tools do;
it changes what can be trusted about the artifact and what CI will let through.

The three source fixes were all found by testing that did not exist before this
version — property-based tests and a fuzzer, applied to the code that parses
whatever the CCU sends back. None is exploitable, and the values involved are
implausible on real hardware, so this is not an urgent upgrade.

### Behavior changes (read before upgrading)

Both are robustness fixes, and both are only observable if you were relying on
the old failure:

- **`parseValue` returns `null` instead of throwing.** Given an object with no
  usable primitive conversion (`{"toString": false}`), `String()` throws
  `TypeError: Cannot convert object to primitive value`. Because this parses
  JSON-RPC payloads arriving over the network, a malformed response crashed the
  tool call rather than degrading. Anything catching that throw will now see a
  `null` value instead.
- **`normalizeClientIp` returns `"unknown"` for a bare `::ffff:`.** It returned
  an empty string, which matches no fail2ban `<HOST>` rule and collapses every
  such client into a single rate-limit bucket. Not reachable from the network —
  `remoteAddress` comes from the OS — but it contradicted the function's own
  documented contract that it is total.

### Fixed

- **Keys that collide with `Object.prototype` no longer disappear.** Building an
  object with `obj[key] = …`, where the key comes from outside, routes a
  `"__proto__"` key through the prototype setter instead of creating an own
  property — so the field silently vanished. Four sites: log redaction (a field
  dropped out of the log line; redaction itself was never affected), the device
  type cache in two places (a CCU parameter or channel index named `__proto__`
  fell out of the cached schema), and the resolver, which additionally now
  checks `Object.hasOwn` before indexing with a caller-supplied channel index,
  paramset key or parameter name.
- **A trailing-colon address resolves to channel 0.** `"ABC123:"` produced an
  empty channel index in the resolver while the device type cache derived `"0"`
  for the same address. The disagreement was harmless — an unresolved type makes
  a write ineligible for auto-retry, so a one-shot `ACTION` trigger was never at
  risk — but the two now agree.

### Added

- **npm releases are published with provenance.** Publishing moves from a token
  on a maintainer's machine to [npm trusted publishing](https://docs.npmjs.com/trusted-publishers)
  (OIDC) in a GitHub Actions workflow gated on a required approval. There is no
  publish token any more: the package is set to *require two-factor
  authentication and disallow tokens*, so a leaked token cannot publish it. This
  is the first ccu-mcp release whose npm artifact can be cryptographically traced
  back to the commit and workflow that built it.
- **Property-based tests and coverage-guided fuzzing.** `fast-check` with a
  pinned seed runs in the required build, and a nightly Jazzer.js workflow fuzzes
  the parsing and escaping surface. The oracle for HM Script escaping is
  differential — escape, then decode with an independent reader for ReGa's string
  literal — so both under-escaping (injection) and over-escaping (corruption) are
  caught by one property.
- **A per-directory coverage ratchet.** Global thresholds hide local collapse:
  deleting one test file takes `src/http` from 100% to 0% while the global
  statement figure moves only 86.05% → 85.79%, staying clear of its floor — so
  the build passes and nothing reports the loss. Floors are now enforced per
  directory as well as globally.
- **`SECURITY.md` and `CONTRIBUTING.md`**, including a published vulnerability
  reporting process and the project's test policy. ccu-mcp now carries the
  [OpenSSF Best Practices](https://www.bestpractices.dev/projects/13919) badge at
  *passing*.

### Changed

- CI now lints its own workflows (actionlint + shellcheck), gates AI attribution
  in commits and PR bodies, bounds every job's runtime, and blocks pull requests
  that introduce vulnerable or non-permissively-licensed dependencies.
- Tool and environment-variable documentation is guarded by tests: a tool added
  to the server but missing from the README or the in-server `help` text now
  fails the build rather than reaching a user.

## v1.9.0 — 2026-07-31

A correctness release. A sustained review pass over the whole source tree found
two classes of problem worth a version of their own: places where a *failed*
CCU write was reported to the client as success, and places where a malformed
environment variable was silently reinterpreted as something else rather than
rejected. Both fail in the same direction — quietly, and in the direction that
looks like everything worked.

### Behavior changes (read before upgrading)

- **Malformed numeric settings now abort startup instead of being partially
  parsed.** The old code used `parseInt`, which stops at the first non-digit and
  keeps what it has: `CCU_TIMEOUT=30s` became a **30 millisecond** timeout, so
  every call failed and the value that caused it looked entirely reasonable in
  the env file. `30.5` truncated to 30, and `1e4` became 1. All of these are now
  rejected by name. Affects ports, timeouts, `CACHE_TTL`, the rate limits and
  `RESOURCE_POLL_INTERVAL`.
- **Boolean settings are trimmed, and anything that isn't a boolean aborts
  startup.** They were previously compared with `=== "true"` against the raw
  value, so `CCU_PROD_PROTECTED=true ` — one trailing space, invisible in an env
  file — evaluated to *false* and silently switched the write-confirmation gate
  off on the protected target. That trailing space now works as intended. The
  other half of the change: `yes`, `1` and `on` used to mean false and now abort
  instead, for the same reason — a value that reads as "on" must never quietly
  disable a protection. Affects `CCU_HTTPS`, `CCU_TLS_VERIFY`,
  `CCU_<NAME>_PROTECTED`, `CCU_<NAME>_READONLY` and `MCP_ALLOW_PLAINTEXT`.

If either of these stops your server starting, the message names the variable
and shows the value it rejected. The README's *Configuration errors* table lists
all of them.

### Fixed

- **`set_system_variable` and `delete_system_variable` no longer report success
  when the CCU says the write failed.** `SysVar.setBool` and `SysVar.setFloat`
  answer `-1` when the ReGa script engine fails, and `SysVar.deleteSysVarByName`
  answers a boolean — both were being discarded, so a variable that was never
  written or never deleted came back as a clean success. They now raise
  `CCU_ERROR` stating explicitly that the value was **not** written. (One
  deliberate limit: a float legitimately set to exactly `-1` is
  indistinguishable from the failure sentinel and is reported as success — the
  value the CCU would have stored either way.)
- **The HTTP error path no longer writes a JSON body into an already-streaming
  response.** An error raised after an SSE stream had started appended a JSON
  object to the event stream, corrupting it for the connected client. It now
  ends the response cleanly when headers are already sent.
- **System-variable creation validates its arguments** instead of accepting
  input the CCU will reject or silently distort: an `enum` with an empty
  `valueList`, a `float` with `min >= max`, and arguments that are meaningless
  for the chosen type (which were being silently ignored, so a typo'd type left
  you with a variable configured nothing like what you asked for).
- **`put_paramset` rejects an empty `set` object** rather than reporting a
  successful write of nothing.
- The `getValueByName` empty-string error now names both of its causes instead
  of only one; a TLS configuration hint pointed at the wrong variable name for
  profile-based setups; and the device-discovery log line counted devices before
  filtering, so it over-reported.

### Added

- **`--version` and `--help` work without a configured CCU.** Both previously
  needed a complete environment, which made them useless for the case you most
  want them in — checking what you have installed while fixing a config.
- **The README documents every configuration error that aborts startup**, with
  the cause and the reason the exit is deliberate rather than tolerant.
- **`server.json` documents 20 environment variables, up from 10.** The missing
  half included every TLS verification setting — `CCU_TLS_VERIFY`,
  `CCU_TLS_FINGERPRINT`, `CCU_CA_CERT` — so a registry-driven install had no way
  to discover that certificate verification was configurable at all. A test now
  fails when a new stdio-relevant variable is added without a manifest entry.

### Internal

- `DeviceTypeCache`'s paramset-fetch loop was duplicated between `warm()` and
  `doQueryAndCache()` and the copies had already drifted; it is now one shared
  method. A swallowed non-array response from `getParamsetDescription` now
  surfaces as an error, and two dead parameters are gone.
- CI: `pull_request` runs on `dev`, closing a gap where a fork PR into `dev` ran
  **no checks at all**; a concurrency group so superseded runs are cancelled; a
  redundant duplicate build removed; and a coverage floor (85% statements/lines,
  79% branches, 87% functions) so the ratchet can't slip backwards.
- The e2e suites no longer skip themselves silently. Every block was guarded on
  `dist/` existing, so running the tests without a build reported a green run
  that had executed none of them; in CI a missing `dist/` is now a hard failure.
  Fixed e2e port slots replace random allocation, which could collide.
- The fail2ban filter test asserted against a hand-mirrored copy of the log line
  rather than the one `src/index.ts` emits, so the two could drift apart without
  failing. It now runs the real server output through the real filter.
- **`put_paramset`'s value stringification was investigated and is correct** — no
  change. The concern was that `put_paramset` sends `String(value)` where
  `set_value` sends values raw, which looked like it could turn `false` into a
  truthy `"false"`. Settled by loading the CCU's compiled XML-RPC extension
  (`tclrpc.so`) in a lab VM and capturing what it actually emits: `"false"`
  encodes to `<boolean>0</boolean>`, and anything that isn't a boolean is
  *rejected* rather than coerced. Since confirmed against the extension's source,
  published in the meantime as `src/tclrpc/tclrpc.cpp` in `OpenCCU/OpenCCU-Base`:
  the `bool` branch converts with `Tcl_GetBoolean` and propagates its error,
  which is exactly the observed behaviour.

- The `help` tool's per-tool text now states the error contracts this release
  added, so the in-band documentation matches the code: `put_paramset` on an
  empty `set`, the `CCU_ERROR` raised when a system-variable write or delete
  fails, and the widened `INVALID_INPUT` cases in `create_system_variable`.

### Dependencies

- @types/node 26.1.1 → 26.1.2.

## v1.8.1 — 2026-07-28

Security patch release. Clears all six open dependency advisories — two of them
high severity — and fixes the CI gate that had made them unfixable. No source
changes; no behavior changes.

### Security

- **`fast-uri` (high)** — host confusion via literal backslash authority
  delimiter and via failed IDN canonicalization (GHSA-v2hh-gcrm-f6hx,
  GHSA-4c8g-83qw-93j6). Reached as `@modelcontextprotocol/sdk → ajv → fast-uri`;
  resolved to 3.1.4.
- **`postcss` (high)** — path traversal in source-map auto-loading
  (GHSA-r28c-9q8g-f849). A devDependency (`vitest → vite`), so it never shipped;
  fixed anyway.
- **`@hono/node-server` (moderate)** — path traversal in `serve-static` on
  Windows via encoded backslash (GHSA-frvp-7c67-39w9). This one is on the live
  HTTP code path: the SDK's streamable-HTTP transport imports `getRequestListener`
  from it. Resolved to 2.0.12.
- **`hono` (moderate)** — three advisories covering JSX per-request context
  isolation, `cx()` escaping bypass, and API-Gateway header de-duplication. None
  of those surfaces are used here; resolved to 4.12.32 regardless.
- **`body-parser` (moderate)** — denial of service when an invalid `limit`
  silently disables size enforcement (GHSA-v422-hmwv-36x6). Dormant — reachable
  only through SDK modules this server never imports.
- **The floor for `@modelcontextprotocol/sdk` is now `^1.30.0`** (was `^1.29.0`).
  This is the part of the fix that reaches you: `package-lock.json` is not
  published, so an installed copy resolves from the declared ranges. SDK 1.29.0
  pins `@hono/node-server: ^1.19.9`, a range with no non-vulnerable member — only
  1.30.0 widens it to `^1.19.9 || ^2.0.5`. Raising the floor is what makes the
  patched transport binding rather than incidental.

### Internal

- **CI now separates hermetic from non-hermetic checks.** `npm audit` ran inside
  `build-and-test`, a required status check on both branches, but its verdict
  depends on the GitHub Advisory DB rather than on the commit under test. When
  the two transitive advisories landed, every branch went red at 11s — before
  lint, build, or tests ran — and Dependabot, which bumps one direct dependency
  per PR, could not clear a transitive advisory no matter how many PRs it opened.
  `build-and-test` is now hermetic only. Scanning moved to a daily workflow that
  maintains a single tracking issue, plus a `release-audit` gate on PRs into
  `main` where a human is present to act on it.
- The release runbook no longer claims this repo has no changelog.

### Dependencies

- `@modelcontextprotocol/sdk` 1.29.0 → 1.30.0, `@hono/node-server` 1.19.14 →
  2.0.12, `hono` 4.12.25 → 4.12.32, `fast-uri` 3.1.2 → 3.1.4, `postcss` 8.5.16 →
  8.5.24, `body-parser` 2.2.2 → 2.3.0, plus `type-is`, `nanoid`, and a nested
  `content-type` carried along by the re-resolution.
- `undici` 8.8.0 → 8.9.0 (#104) — a routine Dependabot bump, no advisory.

## v1.8.0 — 2026-07-05

Post-1.7.0 audit-fix release: a fresh multi-agent source review (six dimensions,
every finding adversarially verified) found no real bugs, and its handful of
confirmed low/medium items are fixed here. A final review of the fix commit
itself caught — and this release also fixes — a regression it had introduced.

### Security

- **The auto-generated bearer token is no longer echoed to stderr when it was
  persisted 0600** (CWE-532). stderr (journald / `docker logs` / log shippers)
  is retained longer and readable by more principals than the `0600` `.env`, so
  printing the token there defeated storing it restricted. It is now only echoed
  when persistence FAILED — then stderr is the operator's sole copy. Nothing
  changes for an operator-supplied `MCP_AUTH_TOKEN`.
- The redacting logger now recurses into arrays as well as objects, so a
  secret-named key nested inside an array element can no longer log in cleartext.

### Behavior changes (read before upgrading)

- **`list_devices` now returns `NOT_FOUND` for an unknown `room` or `function`
  filter** instead of an empty device list. A typo'd filter name previously
  looked like a genuinely empty room; it now fails loud with the valid names,
  matching the write tools and the documented contract. If you relied on the
  empty-list response for an unknown filter, handle the error instead.

### Fixed

- Session renewal no longer overlaps itself. It moved from `setInterval` to a
  self-rescheduling `setTimeout` (a slow renew/relogin under a raised
  `CCU_TIMEOUT` can't stack calls against a struggling box), guarded on timer
  handle identity so the relogin path can't leak a second, overlapping renewal
  loop.

### Internal

- Shared `tools/fields.ts` for the `targetField` / `confirmField` schemas (they
  had drifted between copies).
- CI: Dependabot PRs into `dev` now auto-merge once `build-and-test` passes;
  `dev` is branch-protected with that required check.
- New regression tests for every fix above (array redaction, `list_devices`
  `NOT_FOUND`, single-renewal-timer-after-relogin, token-not-echoed-when-saved).

### Dependencies

- undici 8.5.0 → 8.6.0, @types/node 25.9.3 → 26.1.0, vitest / @vitest/coverage-v8
  4.1.8 → 4.1.9, actions/checkout 6 → 7.

## v1.7.0 — 2026-07-04

Execution-safety audit release: seven adversarial review rounds plus two
fresh-context regression rounds over the whole codebase (~100 verified fixes),
validated live against a production debmatic CCU (398/398 tests) and an
OpenCCU QA VM. CCU behavior was verified against the OCCU TCL sources, not
assumptions.

### Behavior changes (read before upgrading)

**Config validation now fails startup loudly** where it used to silently
misbehave. Check your env before upgrading:

- `MCP_TRANSPORT` must be exactly `http` or `stdio` (case-insensitive); a typo
  used to silently select HTTP and hang stdio clients.
- `CCU_TLS_FINGERPRINT` / `CCU_CA_CERT` / `CCU_TLS_VERIFY` on a profile with
  `CCU_HTTPS` unset/false is now a startup error — those settings were
  silently ignored while credentials traveled over plaintext.
- `CCU_DEFAULT_PROFILE` without `CCU_PROFILES` is now a startup error (it was
  silently meaningless).
- Profile names that collide on the same env prefix (`prod-a` / `prod.a` both
  read `CCU_PROD_A_*`) are now rejected.

**HTTP multi-client isolation.** The active target (`use_ccu`) and the
protected-target `confirm:true` unlock are now **per MCP session**. One
client's target switch or confirmation no longer affects any other connected
client — every client session confirms its own writes against a protected
target.

**`/health` responses.** Unauthenticated requests get `200 {"status":"ok"}`
(liveness only). The full `healthy`/`degraded` status with checks requires the
bearer token — the old pre-auth response told unauthenticated scanners whether
the configured CCU admin credentials currently work. The Docker HEALTHCHECK is
unaffected. Update external monitors that keyed on the unauthenticated
`degraded`/503 signal to send the token.

**Stricter write validation** (errors instead of silent corruption):

- Bool system variables are transmitted as numeric 0/1 — the CCU's `setbool`
  string-compares `"false" >= 1` lexicographically and stored **true** for
  `false`. Non-boolean values for bool variables are rejected.
- Enum (LIST) variables accept a 0-based index or one of the enum's labels;
  out-of-range or unknown values are rejected (they used to be stored as
  garbage with a success response). Numeric input is always an index.
- Numeric (NUMBER) variables reject non-numeric values (the CCU stored 0 and
  reported success).
- Enum labels containing `;` (the CCU's value-list separator) are rejected in
  `create_system_variable`; `min`/`max` magnitudes that stringify to exponent
  notation are rejected (ReGa cannot parse them).

**ReGa script failures are errors now.** `get_values`,
`get_service_messages`, `acknowledge_service_messages`,
`set_system_variable` (string), and `create_system_variable` used to treat
the CCU's empty/unparseable script output as an empty **success** —
`get_service_messages` could report "no active alarms" during a script
failure. All now return a structured `CCU_ERROR`. Same for `execute_program`
when the CCU answers `false`, and for any CCU list response that is not an
array.

**Retry semantics.** One-shot ACTION datapoints (`PRESS_SHORT`, `STOP`, …)
are never auto-retried on timeout (a delivered-but-slow request could fire
the trigger twice) — including when the device-type cache cannot prove the
parameter is not an ACTION. MASTER paramset writes always retry. Retry
attempts now also consume rate-limiter tokens.

**MCP protocol.**

- Requests with an unknown/expired `Mcp-Session-Id` get the spec-mandated
  `404 Session not found` (was `400`, which clients treated as fatal and never
  re-initialized after idle eviction or a server restart).
- `resources/subscribe` and `resources/unsubscribe` are implemented (per MCP
  session, unknown URIs rejected); content changes are announced via
  `notifications/resources/updated` to subscribers. The semantically wrong
  `list_changed` broadcast for content changes is gone.
- Request bodies over 4 MB are refused with `413`.
- Sessions with an open SSE stream are not idle-evicted; half-open dead
  streams are detected via TCP keep-alive.

**Auth token lifecycle.** With `MCP_AUTH_TOKEN_TTL_DAYS` set, the
auto-generated token now rotates **at runtime** (it used to rotate only at
startup, so a server whose uptime passed the TTL locked out all clients until
a manual restart). Rotation and recovery honor the grace overlap; the token
`.env` file preserves operator-added lines on rewrite.

**Error categories.** A pinned-certificate mismatch surfaces as a dedicated,
non-retriable `TLS_ERROR` with the mismatch detail (it used to collapse into
a retried, generic `UNREACHABLE: fetch failed`). Network errors include the
underlying cause. A CCU login failure surfaces as `AUTH` with a hint covering
both possible causes (wrong credentials / too many sessions); a
privilege-denied call on a valid session reports the missing privilege level
instead of looping through re-login.

**Miscellaneous.**

- The HTTP MCP endpoint is served on `/` (and `/mcp`) only; unknown paths now
  return 404 instead of answering the full protocol. Point clients at the
  bare server URL as documented.
- A persisted CCU session is only restored when the configured credentials
  still match (session.json carries a salted scrypt credential verifier) —
  after a password
  change the server does a fresh login instead of silently renewing the old
  session forever. Existing session files trigger one fresh login after
  upgrade.
- `set_system_variable` verifies bool/float/enum writes found their target
  (one extra read per write): the CCU's setters report success even for a
  variable deleted moments earlier.
- `get_values` now returns datapoint values as native types (bool/number/
  null/string) like the single `get_value` and `get_paramset` do — previously
  the bulk read handed back the raw quoted strings the HM-script emits
  (`"true"`, `"19.000000"`), so the same datapoint read two ways gave
  different types.
- The CCU-backed resources (`homematic://devices`, `rooms`, …) surface a
  malformed/`null` CCU result as an error like the sibling `list_*` tools,
  instead of serving a subscriber the literal text `"null"`.

- Device-type cache format is v2 (enum `valueList` is now a proper label
  array); the old cache is discarded and re-warmed once after upgrade.
- `list_devices` with both `room` and `function` filters as AND (was OR).
- `put_paramset` resolves parameter types against the paramset being written
  (MASTER params were typed against the VALUES schema).
- All read tools accept the per-call `target` argument; the `help` tool now
  documents `target` and `confirm` accurately.
- stdio mode shuts down gracefully on stdin EOF (logs out the CCU session and
  saves caches; it used to leak the session when the client closed the pipe).
- The default DNS-rebinding host allowlist includes `[::1]:<port>`; the
  README documents that `MCP_ALLOWED_HOSTS` is required for remote clients.
- `parseValue` preserves numeric strings that would lose precision as
  strings; values keep exact round-trips.
- Node.js ≥ 24 (documented; `engines` already required it).

### Added

- `resources/subscribe` / `unsubscribe` with `notifications/resources/updated`
  (all CCU-backed list resources are change-polled, including
  `homematic://interfaces`).
- Runtime auth-token rotation with grace overlap and unwritable-data-dir
  recovery.
- `TLS_ERROR` error category.
- Per-call `target` argument on the remaining read tools
  (`list_rooms`, `list_functions`, `list_interfaces`, `list_programs`,
  `list_system_variables`, `list_links`, `get_rssi`,
  `get_service_messages`, `get_system_info`).

### Fixed

Roughly 100 verified defects across seven audit rounds — highlights beyond
the behavior changes above:

- Writing plain bool system variables was impossible (the CCU reports type
  `LOGIC`; the code matched `BOOL`).
- Privilege-denied calls leaked CCU sessions via doomed re-login+retry loops
  (contributing to "too many sessions").
- Idle-evicted HTTP clients could never reconnect without a server restart.
- A TTL'd auth token caused a permanent 401 lockout once uptime passed the
  TTL.
- Multiple shutdown races (in-flight login resurrecting a session after
  logout, rate-limited calls firing into a closing session, force-exit
  preempting `Session.logout`).
- Docker: the image now contains build info; HEALTHCHECK honors `MCP_PORT`
  and native TLS; the README Docker flow works as written
  (`docker build` step, `MCP_ALLOWED_HOSTS`).
- HM-script JSON emitters escape control characters (a newline in a channel
  name or string datapoint no longer breaks `get_values` /
  `get_service_messages` for the whole result).
- Device-type cache: TTL staleness honored (stale caches re-warm on
  `use_ccu`), concurrent disk writes serialized, enum `valueList` tokenized
  from the CCU's TCL list format.

## v1.6.0 and earlier

See the git tags and GitHub release notes.
