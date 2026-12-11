# Backlog

The next work on Cadence: gates to repair, bugs to fix and features to build. Each
item names the files it touches and what counts as done, so it can be started
without investigating the problem again.

Priority is **impact if left undone**, not effort. GitHub Issues hold the items
that need outside discussion and are linked where they exist, but this file is
the working queue and the two are not kept in sync by hand.

Status: `open` · `in progress` · `blocked` · `done` (drop done items once the
release that carried them ships).

Facts below were checked against the code and GitHub on 2026-12-10.

---

## P1: able to merge, and safe in public

### B-1 · CI audit gates are red, so nothing can merge

**Status:** done (#77) · **Size:** S · **Touches:** `backend/constraints.txt`
(through `scripts/lock-backend.sh`), `web/package.json`, `web/package-lock.json`

**Resolved:** #77, merged 2026-12-10, re-locked `certifi` 2026.11.20,
`dnspython` 2.9.2, `filelock` 4.5.0 and `msgpack` 1.2.4, and ran
`npm audit fix` on the web lockfile, which by then also cleared a critical
`cross-spawn` advisory and a high one in `react-router`. CI on `main` passed on
the merge commit `acd68f4`.

Advisories published after the last green CI run on `main` (2026-10-20) now
match pinned packages. The PR #67 run on 2026-10-31 had exactly `main`'s backend
packages, and `pip-audit --strict` failed on `certifi` 2026.7.22, `dnspython`
2.8.0, `filelock` 4.0.3 and `msgpack` 1.2.2, all four transitive. In the same run
`npm audit --audit-level=high` failed on high advisories in `vite` 8.2.2 and
`zod`. Branch protection on `main` requires both jobs and is enforced for
admins, so every open PR is blocked, including the Dependabot PRs that fix these
same packages.

**Done when:** the backend is re-locked with
`scripts/lock-backend.sh --upgrade-package certifi --upgrade-package dnspython --upgrade-package filelock --upgrade-package msgpack`,
`npm audit --audit-level=high` passes in `web/`, and a fresh CI run on `main` is
green. Re-run both audits first, because more advisories may have landed since
2026-10-31.

**Risk:** do not get to green by weakening the gates (dropping `--strict`,
raising the npm audit level). That would hide the next real advisory too.

### B-2 · Add a switch to turn off self-registration ([#49](https://github.com/jay739/cadence/issues/49))

**Status:** open · **Size:** S · **Touches:** `backend/app/core/config.py`,
`backend/app/api/routes_auth.py`, `backend/app/api/routes_health.py`,
`web/src/pages/LoginPage.tsx`

`POST /api/auth/register` is always open, and every account can run searches
that reach the Prowlarr indexers, where private trackers ban accounts for API
abuse. The live deployment is protected only by a stopgap rule in its reverse
proxy, which is outside this repo and invisible from the code. Anyone else
running Cadence in public has no protection at all.

**Done when:** an `ALLOW_REGISTRATION` setting (default `true`, so existing
installs keep working) makes the route return 403 with a message naming the
alternative (Navidrome sign-in, or ask the admin); `/api/health` reports
`registration_open`; the login page hides "Create an account" when it is off;
tests cover both states; and the proxy stopgap is removed once a release with
the switch is deployed.

### B-3 · Clear the open Dependabot alerts and PR queue

**Status:** open · **Size:** M · **Touches:** `web/package.json`,
`web/package-lock.json`, `backend/constraints.txt`

3 Dependabot alerts are open, all for the test runner in
`web/package-lock.json`: `@vitest/mocker` (2 medium, fixed in 5.0.3) and
`@vitest/ui` (1 medium, fixed in 5.0.5, PR #65). `vitest` and `@vitest/ui`
require each other at the exact same version, so both have to move to 5.1
together, and `npm audit fix` did not move them. #77 cleared the other 12
alerts, in `react-router`, `undici` and `vite`.

Nine Dependabot PRs are open (#11, #48, #58, #64, #65, #67, #68, #74, #75). They
were opened before #77, so their CI runs still show the old audit failures and
their branches need updating before they can pass.

- #64, #67 and #74 are already covered: `main` now has `vite` 8.4.2, `undici`
  7.30.5 and `react-router` 7.18.7, at or past each PR's target. Close them with
  a comment pointing at #77.
- Issue #22 says the `undici` fix needs jsdom 30. That no longer holds: #77
  moved `undici` to 7.30.5 under the installed jsdom 29.1.1, so close #22 and
  judge #48 (jsdom 30) on its own merits.
- No npm script uses `@vitest/ui`, so removing it is an alternative to bumping
  it.
- #11 (TypeScript 7) was refused on 2026-09-11 because `typescript-eslint` then
  capped `typescript` below 6.1. Check the current cap before merging or closing
  it.
- A Dependabot pip PR (#75) needs `scripts/lock-backend.sh` run on its branch,
  or CI's constraints sync check fails.

**Done when:** `gh api "repos/jay739/cadence/dependabot/alerts?state=open"`
returns no alerts, or each remaining one is dismissed with a written reason, and
every open Dependabot PR is merged or closed with a comment saying why.

---

## P2: requests that fail, and releases that drift

### B-4 · Prowlarr queries use the full artist credit and miss well-seeded releases ([#14](https://github.com/jay739/cadence/issues/14))

**Status:** open · **Size:** M · **Touches:**
`backend/app/services/fulfillment.py` (`_query_for` at line 115, used by the
Prowlarr tier at line 375 and the Soulseek tier at line 685),
`backend/app/services/scoring.py`

`_query_for` joins the full artist credit with the title. Torrents are named
after the primary artist, so a multi-artist credit finds almost nothing. Issue
#14 measured "Daft Punk, Pharrell Williams & Nile Rodgers Get Lucky" at 4
results (best 2 seeders) against 132 results (best 1032 seeders) for "Daft Punk
Get Lucky". Scoring then picks the best of the dead torrents, and the request
fails or falls through to the Soulseek and YouTube tiers.

**Done when:** the Prowlarr tier also queries with the primary artist (the
credit split on `,`, `&`, `feat.` and `ft.`), merges both candidate pools before
scoring, and a test reproduces the Get Lucky case and picks the well-seeded
release.

**Risk:** a broader query lets in more wrong tracks. Keep the similarity
threshold on every candidate. #14's table also shows that no single artist
string ranks every good release well, so score against both forms rather than
swapping one for the other.

### B-5 · Lock the ytdlp-shim's dependencies

**Status:** open · **Size:** S · **Touches:** `ytdlp-shim/requirements.txt`,
`ytdlp-shim/requirements-dev.txt`, `ytdlp-shim/Dockerfile`,
`.github/workflows/ci.yml` (ytdlp-shim job), `scripts/`

The shim has no lock file. CI installs the ranges in `requirements-dev.txt` and
the image installs the ranges in `requirements.txt`, so every run resolves
whatever is newest that day. That is how the backend broke the first v0.1.0
release run, which `backend/constraints.txt` (#53) then fixed. Two smaller drifts
in the same files: the shim caps `mypy` below 2.0 while the backend locks 2.3.1,
and `app/main.py` imports `pydantic` without declaring it (it comes in through
fastapi).

**Done when:** a script like `scripts/lock-backend.sh` generates a constraints
file for the shim, CI and the Dockerfile install with it, CI fails when it is
stale, `pydantic` is declared, and the two mypy ranges agree.

**Note:** decide deliberately how `yt-dlp` is treated. `entrypoint.sh` upgrades
it on every container start on purpose, because YouTube changes break the
extractor, so a pin only fixes the version CI tests and the image starts from.

### B-6 · Cut the next release, with the compose file and checksums attached

**Status:** open · **Size:** S · **Touches:** `CHANGELOG.md`,
`backend/pyproject.toml`, `web/package.json`, `.github/workflows/release.yml`

Seven commits have landed since v0.1.0, including SQLAlchemy 2.1 (#54), the
backend lock (#53) and the dependency security fixes (#77), and the live
deployment still runs the `0.1.0` images. The v0.1.0 GitHub release has no
files attached: the images are on GHCR, but the release itself should carry
`docker-compose.yml` and a `SHA256SUMS.txt`.

**Done when:** the version agrees in `backend/pyproject.toml`,
`web/package.json`, the tag and `CHANGELOG.md`; `release.yml` attaches
`docker-compose.yml` and `SHA256SUMS.txt`; the release notes have one line per
paragraph and list item (GitHub turns every newline in release notes into a line
break); and the live deployment runs the new images with `/api/health`
reporting the new version.

### B-7 · Fix the bootstrap admin's surprises, then close [#15](https://github.com/jay739/cadence/issues/15)

**Status:** open · **Size:** S · **Touches:** `backend/app/services/users.py`
(`bootstrap_admin`, line 87), `README.md` (Configuration reference)

`bootstrap_admin` creates the admin only if no account has that email yet.
Changing `ADMIN_BOOTSTRAP_PASSWORD` does nothing once the account exists, and
changing `ADMIN_BOOTSTRAP_EMAIL` creates a second admin on the next boot and
leaves the first one active. #15 lists both. Most of #15 has shipped since:
Navidrome sign-in (`backend/app/services/navidrome_auth.py`) and a local
password-change endpoint (`backend/app/api/routes_users.py`, line 78).

**Done when:** the behaviour of both variables is decided and documented in the
README configuration reference (bootstrap-only, or applied on every boot); an
email change no longer leaves a silent second admin (it warns, refuses, or
demotes the old account); tests cover both; and #15 is closed with a note of
what shipped where.

---

### B-17 · Apple returned nothing for a track it demonstrably carries

**Status:** open · **Size:** M · **Touches:**
`backend/app/search_sources/apple.py` (`_search`),
`backend/app/services/search.py` (`_run_source_safely`),
`backend/app/core/safe_http.py`

Searching for `Veera Veera` from the 2026 Telugu film `O.M: Operation Mole`
returned nothing from the Apple source on 2026-12-11, while the same track is
plainly in Apple's catalogue. Not yet reproduced with logs attached, so the cause
is unknown. Reproduce first, with `AURRAL`-style live log watching, before
changing anything.

Already ruled out on 2026-12-11, so do not spend time on these again:

- **Not connectivity.** From inside the container, `itunes.apple.com` resolves
  and `GET /search?term=test&entity=song&limit=1` returns `HTTP 200` with
  `resultCount=1`.
- **Not reverse-proxy buffering.** `routes_search.py` already sends
  `X-Accel-Buffering: no` on the SSE response, which nginx honours.
- **Not the missing `country` parameter.** `_search` sends only `term`,
  `media`, `entity` and `limit`, so the API defaults to the US store. For this
  query the US default and `country=IN` return identical results, five each,
  including the exact track. Worth adding a country setting for other reasons,
  but it is not this bug.
- **Not a source exception.** `_run_source_safely` logs
  `search_source_stream_exception` with the source name, and no such line
  appeared.

The likeliest remaining candidates are the `SafeHttpClient` policy, the stream
rate limiter, or the query text not matching what was typed. Note the film ships
under two titles, `O.M: Operation Mole` for Telugu and Hindi and
`OM Chapter 1: Udhiram` for Tamil, with separate albums per language, so a query
built from one title will not match releases filed under the other.

**Done when:** the failure is reproduced with a log line identifying which source
failed and why, the cause is fixed or documented as upstream behaviour, and a
test covers it. If it proves unreproducible, close the item saying so rather
than leaving it open.

---

### B-18 · Navidrome sign-in stopped working

**Status:** open · **Size:** M · **Touches:**
`backend/app/services/navidrome_auth.py` (`verify_credentials`),
`backend/app/services/users.py` (`authenticate`)

Navidrome sign-in worked previously and was reported failing on 2026-12-11.
Three `login_failed` events were recorded; the local admin account then signed in
successfully, so the server and the database were healthy throughout.

Already ruled out, so do not re-check:

- **Navidrome is reachable** from the Cadence container, `HTTP 200` on `/ping`.
- **Its Subsonic auth is healthy.** A salted-token request with a deliberately
  wrong password returns a clean error 40, so the `u`/`t`/`s` form is understood
  and the credential is simply rejected. Navidrome tracks `latest` and had
  reached 0.64.2, so a protocol change there was plausible and is not the cause.
- **The account is present and active**, `auth_provider = NAVIDROME` with
  `external_username = jay739`.

Note `authenticate()` tries the local account first and only then Navidrome, and
`login` deliberately returns one message for both paths to avoid revealing which
accounts are Navidrome-backed. That is correct, but it means a locked-out
operator has nothing to go on, which is what B-19 addresses.

**Done when:** either the failure is reproduced and fixed with a regression test,
or it is confirmed to have been a wrong password and the item is closed saying
so. Whichever it is, the reason a Navidrome sign-in failed must be visible in the
server log without lowering the log level.

---

## P3: features users asked for

### B-8 · Auto-approve as a per-user permission ([#16](https://github.com/jay739/cadence/issues/16))

**Status:** open · **Size:** M · **Touches:** `backend/app/models/user.py`, a
new migration in `backend/alembic/versions/`, `backend/app/api/routes_requests.py`
(`create_request`, line 62), `backend/app/services/requests.py`

Every request lands in the pending queue, including the admin's own, so the
operator approves their own requests. #16 waited on Navidrome sign-in, which has
shipped, so it is unblocked.

**Done when:** a permission on the user row is on by default for admins and can
be granted to other users; `create_request` sets the request approved and hands
it to the fulfillment worker when the requester holds it; the audit trail
records the approval as automatic and names whose permission granted it; and
tests cover both paths.

**Note:** point the new migration's `down_revision` at the current head and
confirm `alembic heads` shows a single head.

### B-9 · Keep self-hosting vocabulary away from regular users ([#19](https://github.com/jay739/cadence/issues/19))

**Status:** open · **Size:** M · **Touches:**
`backend/app/services/fulfillment.py` (the exhaustion message at line 1411),
`backend/app/schemas/request.py` (`failure_reason`), `backend/app/demo/data.py`,
`web/src/pages/RequestDetailPage.tsx`, the admin settings copy

Failure messages name indexers, Soulseek and the attempt budget to every user.
#19 waited on a reliable notion of who is privileged, which Navidrome sign-in
now provides.

**Done when:** every failure has a user form and an admin form and the API
returns the one matching the caller's role; the fulfillment audit trail is
admin-only; and no "torrent", "indexer" or "Soulseek" reaches a non-admin
anywhere in the UI, with a test asserting that for the request detail page.

### B-10 · One search result list with source badges ([#17](https://github.com/jay739/cadence/issues/17))

**Status:** open · **Size:** L · **Touches:** `backend/app/services/search.py`,
`web/src/pages/SearchPage.tsx` (the per-source tabs at line 69),
`web/src/hooks/useSearchStream.ts`, `web/src/components/SourceBadge.tsx`

Search still renders one tab per source, so the user checks several places for
the same song. The hard part is deduplication: match on MusicBrainz recording
ID, then ISRC, then fuzzy title, artist and duration. Results stream in per
source over SSE, so the merge has to happen incrementally without reordering
rows already on screen.

**Done when:** search shows a single ranked list where each row has a badge for
every source that returned it; dedupe tests cover MBID, ISRC and fuzzy matches
and the ISRC conflict below; and rows do not move as later sources arrive.

**Risk:** a wrong merge hides the correct result, which is worse than a
duplicate. Some albums carry corrupt ISRCs (#17), so an ISRC match that
contradicts a clear title, artist or duration mismatch must keep both rows.

---

## P4: quality gates and cleanup

### B-11 · Gate Python formatting in CI ([#45](https://github.com/jay739/cadence/issues/45))

**Status:** open · **Size:** S · **Touches:** `.github/workflows/ci.yml`
(Backend and ytdlp-shim jobs), the Python files in `backend/` and `ytdlp-shim/`

Both Python jobs run `ruff check` but never `ruff format --check`, and #45
measured 84 files that would be reformatted on 2026-09-13. Half of #45's
precondition is now met: the backend's ruff is pinned through
`constraints.txt` (0.16.9). The shim's ruff is still a range, which B-5 fixes.

**Done when:** the reformat lands as its own commit with no behaviour change,
and both jobs run `ruff format --check`.

### B-12 · The e2e admin-queue test skips itself on every run ([#46](https://github.com/jay739/cadence/issues/46))

**Status:** open · **Size:** S · **Touches:** `web/e2e/demo-flow.spec.ts` (the
tests at lines 83 and 101), `backend/app/demo/seed.py`

The test at line 101 skips itself when the pending queue is empty, and the test
at line 83 always approves the only seeded pending request first. The suite
therefore reports "1 skipped" on every run, which teaches everyone to ignore
the skip count.

**Done when:** the queue test has its own pending request (seeded or created by
the test), it runs and passes in CI, and the e2e job reports no skips.

### B-13 · Check whether python-multipart is needed

**Status:** open · **Size:** XS · **Touches:** `backend/pyproject.toml`,
`backend/constraints.txt`

FastAPI needs python-multipart only for form posts and file uploads, and no
`Form`, `File`, `UploadFile` or `OAuth2PasswordRequestForm` appears in
`backend/app/` or `backend/tests/`.

**Done when:** it is removed and re-locked with the full test suite passing, or
kept with a comment in `pyproject.toml` saying why.

### B-14 · Stop using email as the user identity

**Status:** open · **Size:** M · **Touches:** `backend/app/models/user.py`
(`email`, line 45), `backend/app/services/users.py` (line 109),
`backend/app/services/navidrome_auth.py`, the `UserOut` schema, `web/src/`

`users.email` is NOT NULL and is the identity column, but Navidrome does not
require an email, so Navidrome users are stored with an invented
`<username>@navidrome.local` address.

**Done when:** `email` is nullable through a migration, identity rests on the
user id (plus `external_username` for Navidrome users), the invented addresses
are cleared, and `UserOut` and the web client handle a missing email.

**Risk:** this touches the login lookup, and a mistake can lock users out or
merge accounts. Keep the rule that a Navidrome identity never adopts a local
account that shares its email.

---

### B-19 · A quiet failure is indistinguishable from a request that never arrived

**Status:** open · **Size:** S · **Touches:** `backend/app/main.py` (uvicorn
logging configuration), `backend/app/services/search.py` (`stream_source_results`),
`backend/app/api/routes_search.py`

Diagnosing the search failure in B-17 was slow for one avoidable reason: the
server logs nothing for a search that succeeds, and uvicorn access logging is
off, so an empty log is equally consistent with "the request never arrived",
"it arrived and every source returned nothing" and "the browser never opened the
stream". Those need very different fixes, and nothing on the server
distinguished them.

The same gap applies to sign-in. Three `login_failed` lines carry no indication
of which path was tried, so an operator locked out of their own instance cannot
tell a wrong local password from a Navidrome lookup that failed.

Keep the deliberate privacy properties: the HTTP response must stay one generic
message for both auth paths, and nothing logged may reveal which accounts are
Navidrome-backed to an unauthenticated caller. This is about what the operator
can see in their own server log, not what a client is told.

**Done when:** a completed search logs one line naming the query's source count
and each source's result count and ok flag; a failed sign-in logs which provider
path was attempted and why it was refused; uvicorn access logging is on by
default or documented as a deliberate omission with the reason; and the README
or runbook says where an operator looks first when a search returns nothing.

---

## P5: community and showcase

### B-15 · Add Discussions category templates

**Status:** open · **Size:** XS · **Touches:** `.github/DISCUSSION_TEMPLATE/`

Discussions is on but has no category forms, so every new discussion starts
blank. The issue templates and PR template already exist.

**Done when:** a form exists for each enabled category (check the categories in
the repository settings first), and each one renders on GitHub.

### B-16 · Screenshots, a demo recording and the Website field

**Status:** open (the recording needs the owner) · **Size:** S · **Touches:**
`README.md` (Screenshots section), repository settings, the apps landing page

The README's Screenshots section has no screenshots, only a pointer to demo
mode. The repository's Website field is empty, and Cadence has no page on the
apps landing site yet.

**Done when:** the README shows real screenshots from demo mode and a short
recording of search, request and download; Cadence has a landing page; and the
Website field points at it.
