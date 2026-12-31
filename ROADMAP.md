# wikibot.blood — Roadmap

A pywikibot-alike MediaWiki client framework for [Blood](https://github.com/anomalyco/blood).
Repo: https://github.com/ItsNyoty/wikibot.blood · Wiki: https://github.com/ItsNyoty/wikibot.blood/wiki

**Guiding principles**
- Beginner-first: one obvious way to do a thing, friendly docs + skill.
- Testable without a wiki: every feature has a `Wiki.Fake` path and tests.
- Small, composable helpers over the `Wiki` service (GET + form POST).
- Track Blood pre-alpha (0.0.28) — no back-compat guarantees before 1.0.

**Current version:** 0.3.0 · **Status legend:** ✅ done/shipped · 🟡 partial · ⬜ todo/planned

---

## v0.1.0 — Shipped

- ✅ `Wiki` service (`Wiki.Live` HTTP, `Wiki.Fake` canned) + `request` (GET) and `request_post` (POST form)
- ✅ `site_info`, `page_content`, `edit_page`, `create_page`
- ✅ `edit_token`, `login_token`, `login` (user + BotPasswords)
- ✅ `LoginMethod`, `LoginResult`, `WikiError`
- ✅ Models: `Page`, `PageContent`, `Revision`, `User`, `SiteInfo`, `EditToken`
- ✅ README, `skills/wikibot-blood/SKILL.md`, tests (22/24 VM)
- 🟡 Session cookies not persisted (cookie jar missing) — carried into v0.4
- 🟡 API-level errors not mapped to `WikiError.ApiError` — fixed in v0.2

---

## v0.2.0 — Solid core (shipped)

Goal: make read/edit reliable and useful on real wikis.

- ✅ **API error parsing** — `decode_body` decodes `{"error":{"code","info"}}` → `WikiError.ApiError { code, info }`; every action uses it. `api_error_of(body)` and `ApiErrorObject` / `ApiErrorEnvelope` are public.
- ✅ **Edit options** — `EditOptions` + `edit_page_with` / `create_page_with`: minor edit, bot flag, watch/unwatch, section, `sectiontitle` (with `section = Some("new")`), `baserevid` (conflict detection), content model. `edit_page` / `create_page` remain as simple wrappers; `create_page` / `create_page_with` send `createonly=1`.
- ✅ **Edits via POST** — `edit_page`, `edit_page_with`, `create_page`, `create_page_with` send `action=edit` as a form-encoded POST through `Wiki.request_post` (MediaWiki rejects edit over GET; `Wiki.request` is GET only, and `login` also uses `request_post`).
- ✅ **Revision history** — `page_revisions(title, limit)` (newest first, `limit` clamped to `1..=500`) and `diff_revisions(from_revid, to_revid)` (HTML diff via `action=compare`).
- ✅ **Page info** — `page_info(title)` returns `PageInfo` (`exists`, `is_redirect`, namespace, size, pageid, lastrevid, contentmodel); `size` prefers MediaWiki's `length` field with `size` fallback.
- ✅ **Retry on `badtoken` / edit conflict** — `badtoken` re-fetches the token and retries once; `editconflict` surfaces as `WikiError.EditConflict`.
- ✅ **`nochange` / `missing` / `invalid` parsing** — `EditResult` carries `nochange` and `title`; `nochange: true` maps to `EditOutcome.result == "NoChange"` with `newrevid == 0`, and `EditOutcome.title` uses the server title when present. `page_content` / `page_revisions` return `PageNotFound` for `missing: true` and `InvalidTitle` for `invalid: true`; `page_info` returns `exists: false` for either (true only when `pageid > 0`).
- ✅ **URL encoding** — `api_url` percent-encodes query keys and values via `std.url.encode_component`, so titles with `&`, `#`, `+`, spaces or non-ASCII text work.
- ✅ **API shape decided** — title-string helper functions (`page_content("Title")`, `edit_page("Title", ...)`, `page_info("Title")`, …) are the canonical API. The `Page` struct is a plain data model with no first-class page-object methods. Documented in README.
- ✅ README updated (edit options, page info, revisions, diffs, error mapping); tests now 81 picked / 79 pass under `blood test --engine vm` (2 pre-existing VM deep-JSON `page_content` failures)

**Acceptance:** editing with options works; conflict surfaces as `WikiError.EditConflict`; history listing works against `Wiki.Fake`. ✅

---

## v0.3.0 — Queries & listings (shipped, current)

Goal: let users find and enumerate content.

- ✅ **Search & titles** — `search(query, limit) -> Vec<SearchResult>` (`list=search`, chunks of 50) and `prefixsearch(prefix, limit) -> Vec<SearchSuggestion>` (chunks of at most 20).
- ✅ **Page listings** — `allpages(prefix, limit) -> Vec<Page>` (main namespace, `apnamespace=0`) and `random_page() -> Page` (fails with `PageNotFound` when the wiki returns no page).
- ✅ **Feeds** — `recent_changes(limit) -> Vec<RecentChange>`, `new_pages(limit) -> Vec<NewPage>` (`list=recentchanges&rctype=new`), `log_events(limit) -> Vec<LogEvent>`, `user_contribs(user, limit) -> Vec<Contribution>`; all newest first.
- ✅ **Graphs** — `category_members(category, limit)`, `embedded_in(template, limit)`, `backlinks(page, limit)`, `links_here(page, limit)` (`prop=linkshere`), `image_usage(file, limit)`, all returning `Vec<Page>`.
- ✅ **Batching + continuation** — every list function that takes `limit` returns at most `limit` items, follows MediaWiki `continue` across requests automatically (string and numeric offsets via `std.json.Value`), uses 500-item chunks except search (50) and prefixsearch (20), caps at 200 rounds, and returns an empty `Vec` without a request for `limit == 0`. `page_info_many(titles)` batches 50 titles per request joined with `|` and reports missing/invalid titles as `exists: false`.
- ✅ **Paging helpers** — `continue_params(body)`, `next_params(base, body)`, `clone_params(params)` in `paging.blood`.
- ✅ **Generator combinations** — pure helpers `intersect_pages(a, b)`, `union_pages(a, b)`, `filter_pages(pages, keep)` (dedupe by title, preserve order).
- ✅ **Page props** — `page_props(title)`, `langlinks(title)`, `extlinks(title)`, `coordinates(title)` with their own continuation loops.
- ✅ **Models** — `SearchResult`, `SearchSuggestion`, `PageProp`, `LangLink`, `ExtLink`, `Coordinate`, `RecentChange`, `NewPage`, `LogEvent`, `Contribution` (all derive `std.Json` and `std.Eq`).
- ✅ README, ROADMAP and skill updated; tests 81 picked / 79 pass under `blood test --engine vm` (2 pre-existing VM deep-JSON `page_content` failures). Test files: `query_tests.blood` (`Wiki.QueryFake`), `props_tests.blood` (`Wiki.PropsFake`), `feed_tests.blood` (`Wiki.FeedFake`), `graph_tests.blood` (`Wiki.GraphFake`).

**Acceptance:** all list helpers paginate via `continue`; tests cover multi-response continuation. ✅

---

## v0.4 — Auth & session (planned)

Goal: real authenticated bots.

- ⬜ **Cookie jar session** — wire `http.Client.Cookies` (or equivalent) so login persists
- ⬜ **OAuth 1.0a / OAuth 2.0**
- ⬜ More tokens: patrol, watch, delete, move, import, authmanagerinfo
- ⬜ Re-login / retry on auth failure; blocked-user detection
- ⬜ 2FA completion flow (use `LoginResult.NeedsInteraction`)
- ⬜ Cross-wiki / CentralAuth notes

### OAuth grants (scopes) — OAuth 1.0a and OAuth 2.0

Both OAuth 1.0a and OAuth 2.0 consumers choose from the same set of applicable grants when registering the tool. For OAuth 2.0 the resulting access token carries them and `Wiki.Live` sends it as `Authorization: Bearer <token>` when `WIKI_ACCESS_TOKEN` is set; for OAuth 1.0a the same grants apply to the consumer's access token, which is signed into each request (see `oauth1_header`). Document and cover each grant so bot authors know what their token can do:

**Read & basic**
- ⬜ Basic rights
- ⬜ High-volume (bot) access
- ⬜ View your watchlist
- ⬜ Read my notifications
- ⬜ Access private information

**Editing**
- ⬜ Edit existing pages
- ⬜ Edit protected pages (risk rating: vandalism)
- ⬜ Create, edit, and move pages
- ⬜ Edit your user CSS/JSON/JavaScript (risk rating: security)
- ⬜ Edit your user preferences and JSON configuration (risk rating: security)
- ⬜ Edit the MediaWiki namespace and sitewide/user JSON (risk rating: vandalism)
- ⬜ Edit sitewide and user CSS/JS (risk rating: security)
- ⬜ Edit your watchlist

**Files**
- ⬜ Upload new files
- ⬜ Upload, replace, and move files

**Patrol & moderation**
- ⬜ Patrol changes to pages
- ⬜ Rollback changes to pages
- ⬜ Block and unblock users (risk rating: vandalism)
- ⬜ View deleted files and pages (risk rating: vandalism)
- ⬜ View restricted log entries (risk rating: security)
- ⬜ Delete pages, revisions, and log entries (risk rating: vandalism)
- ⬜ Hide users and suppress revisions (risk rating: security)
- ⬜ Protect and unprotect pages (risk rating: vandalism)
- ⬜ Merge page histories (risk rating: vandalism)
- ⬜ Import revisions (risk rating: security)

**Account & misc**
- ⬜ Send email to other users (risk rating: security)
- ⬜ Create accounts (risk rating: security)
- ⬜ Manage your login sessions
- ⬜ Create short URLs
- ⬜ Manage your OAuth clients (risk rating: internal)
- ⬜ Access two-factor authentication (OATH) information for self and others (risk rating: internal)

**Global & advanced**
- ⬜ Globally block or unblock a user (risk rating: vandalism)
- ⬜ Manage global account status (risk rating: security)
- ⬜ Forcibly create a local account for a global account (risk rating: vandalism)
- ⬜ Access protected variables in Abuse Filters
- ⬜ Access checkuser data (risk rating: security)
- ⬜ Access checkuser data for temporary accounts

**Acceptance:** login + edit against a real wiki via a bot password works end-to-end.

---

## v0.5 — Page management & moderation (planned)

- ⬜ `delete_page`, `undelete_page`
- ⬜ `move_page` (with redirect option), `rename`
- ⬜ `protect_page`, `unprotect_page`
- ⬜ `patrol_page`, `purge_page`
- ⬜ User info: groups, rights, contributions, block/unblock
- ⬜ Watchlist management (watch/unwatch, list)

---

## v0.6 — Wikitext toolkit (planned)

- ⬜ Parse wikitext into `Link`, `Template`, `Category`, `Section`, `Parameter`
- ⬜ Section extraction/replacement
- ⬜ Template substitution
- ⬜ Cosmetic changes, diff helpers

---

## v0.7 — Files & Commons (planned)

- ⬜ `FilePage`, `file_info` (size, mime, sha1, url, metadata)
- ⬜ Upload, chunked upload, stash, rotate, overwrite
- ⬜ File usage listing

---

## v0.8 — Wikidata / Lexemes (planned)

- ⬜ `Item`, `Property`, `Lexeme`, `Form`, `Sense`
- ⬜ Claims: add/remove/change, qualifiers, references, ranks
- ⬜ Labels / descriptions / aliases, sitelinks
- ⬜ SPARQL queries

---

## v0.9 — Reliability & scale (planned)

- ⬜ `maxlag`, retry/backoff, throttling/rate limiting
- ⬜ Multi-site / family objects (replace the single `WIKI_API_BASE` assumption)
- ⬜ Logging, configuration (user-config-style)
- ⬜ Error taxonomy: `UserBlocked`, `SpamblacklistError`, `CaptchaError`, readonly

---

## v1.0 — Parity & polish (planned)

- ⬜ Timestamps, hashing/simhash, dump reading (`XmlDumpPageGenerator`)
- ⬜ ProofreadPage (Wikisource)
- ⬜ Comprehensive docs, examples, updated skill
- ⬜ Full test coverage across VM and native engines

---

## Cross-cutting (every milestone)

- **Docs**: update `README.md`, the wiki, and `skills/wikibot-blood/SKILL.md` with each new action.
- **Tests**: add `Wiki.Fake` canned responses + pure-function tests; keep `blood check` / `blood lint` green (0 findings).
- **Errors**: every new failing path maps to a `WikiError` variant; avoid leaking raw `std.json.Bad` where avoidable.
- **Verification gate**: `blood check`, `blood lint`, `blood test --engine vm` (native when Clang is available).

## Constraints / notes

- Blood is pre-alpha (0.0.28): expect syntax churn; pin `toolchain` in `package.blood`.
- Windows native tests need Clang + MSVC; VM is the fallback (deep-JSON `page_content` currently fails in VM — tracked as a Blood issue).
- Focus on the library; do not copy pywikibot's `scripts/` bot layer — offer examples instead.
