# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).

## [3.4.1] - 2026-12-03

### Changed

- The cosign key that signs releases comes from this repo's `cosign-signing` environment, which only the default branch and `v*.*.*` tags may use, instead of an org secret (a2198).


### Fixed

- `[tool.sdlc] version-files` lists every other copy of the version (Containerfile, server.json, `__init__.py`, server.py), so the release commit moves them all; the release was refused with the Containerfile unlisted (a2198).

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [3.4.0] - 2026-11-24

### Changed
- Gatehouse triage gets `review_result`, so a PR whose review job died before posting anything is held instead of passing.
- Promote signs the image with the fleet cosign key (`sign: true`), because
  bootc hosts are moving to trust only signed `quay.io/crunchtools` images
  (crunchtools/rhel10-bootc-server#47). Needs the repo's `cosign-signing`
  environment to hold `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed scheduled rebuild
  opens an issue instead of only warning. A `v*` promote now also refuses an
  image whose `version` label names a different release of this repo, so the
  release PR must keep moving the Containerfile label along with the other
  version strings.

## [3.3.2] - 2026-11-17

### Security

- Bump dnspython 2.9.1 to 2.9.2 in `uv.lock` for CVE-2026-128089
  (GHSA-vvf4-9x63-8xvv, CVSS 7.5): unbounded WKS service numbers in
  `from_text()` could exhaust memory and CPU. It arrives transitively
  through email-validator.

## [3.3.1] - 2026-11-10

### Fixed

- The container installed its dependencies from a fresh resolve of
  `pyproject.toml` instead of the committed, Dependabot-maintained
  `uv.lock`. `pip install .` reads only the floor pins, so the image
  shipped whatever had been released that morning -- a dependency set
  no test had ever run against. This is the same bug that shipped
  google-genai 3.0.0 to production in mcp-gemini while CI tested 2.34.0,
  causing an outage there (Part of RT#1564). The builder now exports the
  lock to a requirements file in a dedicated stage and installs from it
  with `--no-deps`, so pip cannot re-resolve anything the lock already
  decided.

## [3.3.0] - 2026-11-09

### Fixed

- **The response cap was checked after the body was already in memory.** All
  three read paths — the API, a content download and the OAuth token exchange —
  compared `len(response.content)` once the whole body had arrived, so the
  memory the limit exists to protect had already been spent by the time it
  looked. All three now read in bounded pieces, measured before each chunk is
  copied in, because `aiter_bytes()` promises nothing about chunk size: one
  chunk can be the whole body. The token exchange gets its own, smaller cap —
  a token response is a handful of JSON fields, and anything page-sized
  answering on that URL is not a token.

- **An error says which site answered, and with what.** `Malformed JSON from
  listfolder` gave a reader nothing to act on, which is the shape that cost an
  afternoon on mcp-wordpress (RT #1596): a Cloudflare challenge page is valid
  HTTP and invalid JSON, and the error blamed the parser. Failures now name the
  method, the full requested URL, the status, the content-type and a bounded
  body snippet.

  A content URL is signed, so naming it is only safe because the signature is
  taken out first: userinfo is dropped and credential-shaped query parameters
  (`code`, `auth`, `access_token`, …) are replaced. The token exchange quotes
  no body at all — it is the one endpoint whose body is a credential.

- **A content download honours the charset it was given.** This path replaced
  `response.text`, which read the declared charset, so a first version that
  decoded as UTF-8 unconditionally would have returned a Latin-1 document with
  replacement characters where its accents were.

- **A transport failure names the request.** `Request to listfolder failed`
  named a method and not a URL, and httpx's own message does not reliably
  carry one.

### Added

- **The client says what it is**, on all three paths:
  `User-Agent: mcp-pcloud-crunchtools/<version> (+<repo url>)`, with the
  version read from installed package metadata so it cannot drift from
  `pyproject.toml`. httpx otherwise sends `python-httpx/<version>`, which is
  what bot protection answers with a challenge page instead of the API.

### Changed

- The suite rides a `MockTransport` rather than patching
  `httpx.AsyncClient.get` and `httpx.Client.post`. A mock standing in for a
  convenience method cannot see the header the client adds or the bounded read
  it performs, and — found while converting it — a patch on a method the code
  no longer calls does not fail, it lets the test reach the real network.

- Constitution pin v1.31.0 → v1.36.0, which is where the machine check for all
  of the above lives (MCP Server profile 1.8.0, Layer 3).

## [3.2.2] - 2026-11-07

### Changed
- `fastmcp` 4.1.4 -> 4.1.6 and `pytest-asyncio` 1.4.1 -> 1.4.1.post1, both
  within their declared ranges (#67, #68).

This is also the first release of this service deployed by the RT `Deploy`
queue rather than by the nightly fleet auto-update. Its unit now carries
`io.crunchtools.deploy=deployer` and no `io.containers.autoupdate` label, so a
change reaches production when a ticket names a commit -- with a maintenance
window, a health probe that has to hold, and one automatic rollback -- and not
because a container happened to restart.

## [3.2.1] - 2026-10-31

### Security

- Upgraded locked dependencies within their declared ranges to clear the
  advisories the fleet dependency audit found (authlib, certifi, dnspython, fastmcp, joserfc, opentelemetry-api, pyjwt).

## [3.2.0] - 2026-10-24

### Fixed

- `pcloud_search` failed at `/` (pCloud error 1101) and on large folders such as
  `/Documents`, where one recursive `listfolder` outgrew the 10 MB response
  limit. It now walks the tree breadth-first with one non-recursive
  `listfolder` per folder. The depth (8) and result (100) bounds are unchanged;
  a new bound of 200 listings stops the walk and tells the caller to narrow the
  path (RT #1542).

## [3.1.0] - 2026-10-20

### Changed

- Container base images pinned to `quay.io/hummingbird/python:3.14*` instead of
  `latest`, which moved to Python 3.15.0 on 2026-10-20 (crunchtools/constitution#66).

## [3.0.1] - 2026-10-16

### Fixed
- `pcloud_search` called `search`, which is not a published pCloud method and
  timed out or matched nothing against the live API. It now lists `path` with
  `listfolder` (`recursive=1`) and matches names case-insensitively by
  substring. The walk is bounded to 8 levels and 100 results; the output says
  when it truncated. The tool name and signature are unchanged.

## [3.0.0] - 2026-10-11

### Changed
- **BREAKING:** `path` is now required on `pcloud_list_folder` and
  `pcloud_search`; it no longer defaults to `/`. Both tools now publish
  `readOnlyHint: true`. A required argument is never dropped by a gateway, so
  an annotated call cannot widen to the whole account.

### Fixed
- `pcloud_read_text_file` called `gettextfile` but parsed a `getfilelink`
  response, so it failed on every call (pCloud rejected the credential with
  "Log in required"). It now calls `getfilelink`, as the code already expected.
- The content download no longer sends the `Authorization: Bearer` header to
  the content host. It uses a separate client with no base URL and no
  credential; the content URL is already signed.

## [2.6.0] - 2026-10-10

### Added
- Six tools that only read (`pcloud_get_file_info`, `pcloud_read_text_file`,
  `pcloud_get_checksum`, `pcloud_get_file_link`, `pcloud_get_user_info`,
  `pcloud_auth_status`) publish `readOnlyHint: true`. A gateway uses it to
  decide whether an invalid optional argument may be dropped or must refuse the
  call (crunchtools/constitution#35). `pcloud_list_folder` and `pcloud_search`
  also only read but stay unannotated: their optional `path` defaults to `/`,
  so a dropped `path` would widen the call to the whole account.
- Tests pin every registered tool into `READ_ONLY` or `WRITES`, and check that
  each read-only tool calls only pCloud API methods from a named read set and
  leaves the token store untouched.

### Changed
- Inherits constitution v1.22.0; the workflow pins move with it.
- Constitution is now a v1.18.0 manifest: only repo-specific facts remain;
  fleet and profile rules apply by reference.
- Constitution validation is pinned via `.github/workflows/constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.

## [2.5.0] - 2026-09-19

### Added
- Browser authorization driven entirely through MCP, with nothing copied by
  hand. Three tools:
  - `pcloud_auth_status` — whether the server holds a usable credential, and
    if not, what is missing. Verifies a stored token against pCloud rather
    than assuming its presence means it works.
  - `pcloud_auth_start` — returns the URL to open. The user approves in a
    browser; pCloud redirects back and the token is stored server-side.
  - `pcloud_auth_result` — what the last redirect did, for when status alone
    is not enough to tell whether one ever arrived.
- A `/callback` route on the server's own HTTP port, registered with FastMCP's
  `custom_route`. This is what removes the copy-and-paste step: the exchange
  happens before the page renders. No second listener and no extra port.
- `PCLOUD_OAUTH_REDIRECT_URI` is now read by the server as well as the CLI,
  since the route needs to know the public URL pCloud was told to use.

### Security
- The CSRF `state` outlives the tool call in a single-slot holder that expires
  after 10 minutes, is single-use, and is superseded rather than duplicated
  when a second authorization starts — two outstanding valid states would be
  two ways in.
- The region reported by a redirect is honoured only when it is a known pCloud
  endpoint, so a redirect cannot aim the client at an arbitrary host.

Tool count is now 18.

## [2.4.0] - 2026-09-19

### Added
- `login --manual`: authorize without a callback listener. No `redirect_uri` is
  sent, so pCloud displays the authorization code on the page and you paste it
  in. Needs no open port and no publicly reachable URL, which is what makes it
  usable from a container on a headless host. pCloud documents `redirect_uri`
  as optional for the code flow precisely for this case.
- `login --redirect-uri` and `PCLOUD_OAUTH_REDIRECT_URI`: override where pCloud
  sends the browser after approval. The default, `http://localhost:<port>/callback`,
  only works when the browser runs on the same machine as the server. Behind a
  reverse proxy, the public callback URL goes here; the listener still binds
  locally and the proxy bridges the two.

### Changed
- `auth.py` split into `_build_authorize_url`, `_resolve_api_host`,
  `_exchange_code` and `_save_and_report`, shared by both login paths. The
  region-validation rule is now in one place rather than inline: a hostname
  reported by a redirect is honoured only if it is a known pCloud endpoint.

## [2.3.0] - 2026-09-19

### Security
- Upgraded FastMCP from 2.14.7 to 4.x, which resolves two advisories that had
  no fix available inside the previous `>=2.0,<3.0` pin (2.14.7 was already the
  newest 2.x). Both are patched in FastMCP 3.2.0:
  - **CVE-2026-32871** (critical) — SSRF and path traversal in the OpenAPI provider
  - **CVE-2026-27124** (high) — missing consent verification in the OAuth proxy callback

  Neither was reachable from this server, which uses plain `FastMCP()` with
  `@mcp.tool()` and neither the OpenAPI provider nor the OAuth proxy. The
  upgrade removes the vulnerable code from the image regardless.

### Changed
- Dependency pin moved from `fastmcp>=2.0,<3.0` to `fastmcp>=4.0,<5.0`.
- Tests updated for the FastMCP 4 API: `get_tools()`, which returned a dict,
  was replaced by `list_tools()`, which returns a sequence of `Tool` objects.
  Only tests called it -- `server.py` does not, so the server itself needed no
  change.

No change to the tool surface, environment variables, or CLI: the same 15
tools, the same configuration, the same commands.

## [2.2.0] - 2026-09-19

### Added
- OAuth 2.0 authorization code flow. `PCLOUD_CLIENT_ID` + `PCLOUD_CLIENT_SECRET`
  select an application, and `mcp-pcloud-crunchtools login` obtains the bearer
  token: localhost callback, constant-time `state` check, code exchanged over
  POST so the client secret never enters a URL.
- Token store at `~/.config/mcp-pcloud/tokens.json`, written 0600, overridable
  with `PCLOUD_TOKEN_STORE_PATH`.
- Region auto-discovery. The authorize redirect reports the account's data
  center; the hostname is validated against the known endpoints and persisted
  with the token, so `PCLOUD_API_HOST` no longer has to be set by hand.
- `TokenUnavailableError`, distinguishing "login has not been run" from
  "pCloud rejected the credential".
- `errors.register_secret()`, so a token loaded from the store is scrubbed from
  error messages even though it never appears in the environment.

### Changed
- `serve` is now an explicit subcommand; running with no subcommand still
  serves, so existing invocations are unaffected.
- Authentication modes are ranked: an OAuth application outranks a static
  access token, which outranks a session token. Both older modes are retained.
- Aligned the pre-commit `ruff` pin with the version the project actually
  builds against; the two had drifted far enough to disagree on lint results.

## [2.1.0] - 2026-09-05

This changelog starts here (RT #1484). The entry below was reconstructed from the
`v2.0.0...v2.1.0` commit range in RT #1485, which released this version.

### Added
- **pCloud session tokens are accepted as a credential** via `PCLOUD_AUTH_TOKEN`
  (and `PCLOUD_AUTH_TOKEN_FILE`), alongside the existing OAuth variables. OAuth
  still wins whenever both are configured.

  pCloud issues session tokens to its own desktop client and rejects them as an
  `access_token` (result 2094), so they cannot be exchanged for OAuth tokens. An
  account with no provisioned OAuth application therefore had no usable credential
  at all.

  The session token is sent as an `auth` field in a POST body, never in a query
  string, preserving the property the no-credentials-in-URL rule actually defends:
  a credential must not land in access logs, proxies or referrers.
  Password-derived authentication remains removed.

### Fixed
- pCloud result 2094 now maps onto `AuthenticationError` rather than surfacing raw.

### Changed
- Repo constitution amended to 1.1.0: Section I.3 widened from "OAuth only" to
  "token-based, OAuth preferred".

## [2.0.0] - 2026-09-05

Tagged the same day as 2.1.0. No release notes recorded.
