# wikibot.blood — Roadmap

A pywikibot-alike MediaWiki client framework for [Blood](https://github.com/anomalyco/blood).
Repo: https://github.com/ItsNyoty/wikibot.blood · Wiki: https://github.com/ItsNyoty/wikibot.blood/wiki

**Guiding principles**
- Beginner-first: one obvious way to do a thing, friendly docs + skill.
- Testable without a wiki: every feature has a `Wiki.Fake` path and tests.
- Small, composable helpers over the `Wiki` service (GET + form POST).
- Track Blood pre-alpha (0.0.28) — no back-compat guarantees before 1.0.

**Current version:** 1.0.0 · **Status legend:** ✅ done/shipped · 🟡 partial · ⬜ todo/planned

---

## v0.1.0 — Shipped

- ✅ `Wiki` service (`Wiki.Live` HTTP, `Wiki.Fake` canned) + `request` (GET) and `request_post` (POST form)
- ✅ `site_info`, `page_content`, `edit_page`, `create_page`
- ✅ `edit_token`, `login_token`, `login` (user + BotPasswords)
- ✅ `LoginMethod`, `LoginResult`, `WikiError`
- ✅ Models: `Page`, `PageContent`, `Revision`, `User`, `SiteInfo`, `EditToken`
- ✅ README, `skills/wikibot-blood/SKILL.md`, tests (initial suite; per-release counts are listed under each shipped milestone below)
- 🟡 Session cookies not persisted (cookie jar missing) — carried into v0.4
- 🟡 API-level errors not mapped to `WikiError.ApiError` — fixed in v0.2

---

## v0.2.0 — Solid core (shipped)

Goal: make read/edit reliable and useful on real wikis.

- ✅ **API error parsing** — `decode_body` decodes `{"error":{"code","info"}}` → `WikiError.ApiError { code, info }`; every action uses it. `api_error_of(body)` and `ApiErrorObject` / `ApiErrorEnvelope` are public.
- ✅ **Edit options** — `EditOptions` + `edit_page_with` / `create_page_with`: minor edit, bot flag, watch/unwatch, section, `sectiontitle` (with `section = Some("new")`), `baserevid` (conflict detection), content model. `edit_page` / `create_page` remain as simple wrappers; `create_page` / `create_page_with` send `createonly=1`.
- ✅ **Edits via POST** — `edit_page`, `edit_page_with`, `create_page`, `create_page_with` send `action=edit` as a form-encoded POST through `Wiki.request_post` (MediaWiki rejects edit over GET; `Wiki.request` is GET only, and `login` also uses `request_post`).
- ✅ **Revision history** — `page_revisions(title, limit)` (newest first, `limit` clamped to `1..=500`) and `diff_revisions(from_revid, to_revid)` (HTML diff via `action=compare`).
- ✅ **Page info** — `page_info(title)` returns `PageInfo` (`exists`, `is_redirect`, `ns` (namespace id), `size`, `pageid`, `lastrevid`, `contentmodel`); `size` prefers MediaWiki's `length` field with `size` fallback.
- ✅ **Retry on `badtoken` / edit conflict** — `badtoken` re-fetches the token and retries once; `editconflict` surfaces as `WikiError.EditConflict`.
- ✅ **`nochange` / `missing` / `invalid` parsing** — `EditResult` carries `nochange` and `title`; `nochange: true` maps to `EditOutcome.result == "NoChange"`, and `newrevid` falls back to `oldrevid` (`edit.newrevid ?? edit.oldrevid ?? 0`), so it is `0` only when both are absent; `EditOutcome.title` uses the server title when present. `page_content` / `page_revisions` return `PageNotFound` for `missing: true` and `InvalidTitle` for `invalid: true`; `page_info` returns `exists: false` for either (true only when `pageid > 0`).
- ✅ **URL encoding** — `api_url` percent-encodes query keys and values via `std.url.encode_component`, so titles with `&`, `#`, `+`, spaces or non-ASCII text work.
- ✅ **API shape decided** — title-string helper functions (`page_content("Title")`, `edit_page("Title", ...)`, `page_info("Title")`, …) are the canonical API. The `Page` struct is a plain data model with `Page.new()` and the `Page.label(p)` display helper, and no action methods. Documented in README.
- ✅ README updated (edit options, page info, revisions, diffs, error mapping); suite at release: 46 picked / 46 pass under `blood test --engine vm` (the earlier two `page_content` failures were a malformed fake fixture and were fixed)

**Acceptance:** editing with options works; conflict surfaces as `WikiError.EditConflict`; history listing works against `Wiki.Fake`. ✅

---

## v0.3.0 — Queries & listings (shipped)

Goal: let users find and enumerate content.

- ✅ **Search & titles** — `search(query, limit) -> Vec<SearchResult>` (`list=search`, chunks of 50) and `prefixsearch(prefix, limit) -> Vec<SearchSuggestion>` (chunks of at most 20).
- ✅ **Page listings** — `allpages(prefix, limit) -> Vec<Page>` (main namespace, `apnamespace=0`) and `random_page() -> Page` (fails with `PageNotFound` when the wiki returns no page).
- ✅ **Feeds** — `recent_changes(limit) -> Vec<RecentChange>`, `new_pages(limit) -> Vec<NewPage>` (`list=recentchanges&rctype=new`), `log_events(limit) -> Vec<LogEvent>`, `user_contribs(user, limit) -> Vec<Contribution>`; all newest first.
- ✅ **Graphs** — `category_members(category, limit)`, `embedded_in(template, limit)`, `backlinks(page, limit)`, `links_here(page, limit)` (`prop=linkshere`), `image_usage(file, limit)`, all returning `Vec<Page>`.
- ✅ **Batching + continuation** — every list function that takes `limit` returns at most `limit` items, follows MediaWiki `continue` across requests automatically (string and numeric offsets via `std.json.Value`), uses 500-item chunks except search (50) and prefixsearch (20), caps at 200 rounds, and returns an empty `Vec` without a request for `limit == 0`. `page_info_many(titles)` batches 50 titles per request joined with `|` and reports missing/invalid titles as `exists: false`.
- ✅ **Paging helpers** — `continue_params(body)`, `next_params(base, body)`, `clone_params(params)` in `paging.blood`.
- ✅ **Generator combinations** — pure helpers `intersect_pages(a, b)`, `union_pages(a, b)` (both dedupe by title and preserve order) and `filter_pages(pages, keep)` (keeps pages where `keep` is true, preserves order, no dedupe).
- ✅ **Page props** — `page_props(title)` is a single request (no continuation); `langlinks(title)`, `extlinks(title)` and `coordinates(title)` follow their own continuation loops.
- ✅ **Models** — `SearchResult`, `SearchSuggestion`, `PageProp`, `LangLink`, `ExtLink`, `Coordinate`, `RecentChange`, `NewPage`, `LogEvent`, `Contribution` (all derive `std.Json` and `std.Eq`).
- ✅ README, ROADMAP and skill updated; suite at release: 84 picked / 84 pass under `blood test --engine vm` (no failing tests; the earlier two VM `page_content` failures were a malformed fake fixture and were fixed). Test files: `query_tests.blood` (`Wiki.QueryFake`, `Wiki.QueryEmptyRandomFake`), `props_tests.blood` (`Wiki.PropsFake`), `feed_tests.blood` (`Wiki.FeedFake`), `graph_tests.blood` (`Wiki.GraphFake`).

**Acceptance:** all list helpers paginate via `continue`; tests cover multi-response continuation. ✅

---

## v0.4.0 — Auth & session (shipped)

Goal: real authenticated bots.

- ✅ **Cookie jar session** — `new_cookie_jar()` creates a shared mutex `http.CookieJar`; wire it with `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live }` so login persists, and release afterwards with `std.sync.Shared.release_mutex(move jar)`. Linear: `needs { std.sys.Random } fails { std.sys.IoError }`.
- ✅ **Config-driven live layer** — `Wiki.LiveAt(api_base, user_agent, bearer: Option<str>)` needs only `http.Client` (no `std.sys.Env`); sends `Authorization: Bearer <bearer>` when `bearer` is `Some`. Useful when config is explicit or a layer should not read environment variables.
- ✅ **OAuth 2.0 bearer** — `Wiki.Live` reads `WIKI_ACCESS_TOKEN` (exported-but-empty env vars `WIKI_API_BASE`, `WIKI_USER_AGENT`, `WIKI_ACCESS_TOKEN` count as unset); when set it adds `Authorization: Bearer <token>` to GET and POST requests. `Wiki.LiveAt(..., .Some(token))` does the same without env reads. Pure helper `oauth2_header(token) -> "Bearer <token>"`.
- ✅ **OAuth 1.0a header builder** — `oauth1_header(method, url, params, credentials, nonce, timestamp)` builds an RFC 5849 HMAC-SHA1 `Authorization` header (base URL without query, `params` excluding `oauth_*`) from `OAuth1Credentials`. Pure and tested with fixed vectors; **not auto-wired into `Wiki.Live`** yet.
- ✅ **More tokens** — generic `token(kind) -> EditToken` (`meta=tokens&type=<kind>`, looks up `<kind>token`, missing/empty or MediaWiki's anonymous placeholder `+\` → `WikiError.InvalidToken`). Valid token types include `csrf`, `login`, `patrol`, `watch`, `rollback`. Wrappers: `patrol_token()`, `watch_token()`, `rollback_token()`. MediaWiki has no `delete`/`move`/`import` token types — those actions use the csrf token — so `delete_token()`, `move_token()`, `import_token()` delegate to `edit_token()`.
- ✅ **Login result mapping** — `login` maps MediaWiki `action=login` results: `Success` → `LoggedIn`, `Failed` → `Failed`, `Aborted` / `NeedToken` / `WrongToken` → `Failed` (raw result as `reason`), `UI` → `NeedsInteraction`; legacy `PASS` / `FAIL` fixture values are still accepted for backward compatibility.
- ✅ **Blocked-user detection + auth error mapping** — `UserInfo` + `UserInfo.new()`, `user_info()` (`meta=userinfo&uiprop=blockinfo|groups`; missing `query`/`userinfo` fails `WikiError.ApiError { code: "no-userinfo", info: "response has no userinfo" }`), `is_logged_in()` (`id > 0 && !anon`), `require_login()` (fails `WikiError.NotLoggedIn` when anon or id 0). New `WikiError.UserBlocked { info }`; `api_error_to_wiki_error` / `decode_body` / `edit_impl` map `notloggedin` / `assertuserfailed` / `assertbotfailed` → `NotLoggedIn`, `blocked` / `autoblocked` → `UserBlocked { info }`, `editconflict` → `EditConflict`, other codes → `ApiError`.
- ✅ **2FA completion** — `login_2fa(method, code)` uses MediaWiki AuthManager `action=clientlogin` (obtains a `logintoken`, then POSTs `username`, `password`, `logintoken`, `OATHToken`), decoding `clientlogin.status`: `PASS` → `LoggedIn`, `FAIL` → `Failed` (`reason: "clientlogin-failed"`), `UI` / `REDIRECT` → `NeedsInteraction`, `RESTART` → `Failed` (`reason: "restart"`), other → `Failed` (`reason: "unknown"`).
- ⬜ `authmanagerinfo` token type (still planned)
- ⬜ Automatic re-login / retry on auth failure (still planned)
- ⬜ Cross-wiki / CentralAuth notes (still planned)
- ⬜ Auto-wire OAuth 1.0a signing into `Wiki.Live` (builder is available, wiring is still planned)
- ✅ **Default `Wiki.Fake` fixtures** — `meta=userinfo` (anonymous default) and tokens `login`, `csrf`, `patrol` (`test-patrol-token`), `watch` (`test-watch-token`), `rollback` (`test-rollback-token`); unknown token types return an empty token map (so `token(kind)` fails `InvalidToken`).
- ✅ README, ROADMAP and skill updated; tests at release: 127 picked / 127 pass under `blood test --engine vm` (all passing). New test files: `service_tests.blood` (`Wiki.Fake` fixtures for userinfo/tokens), `tokens_tests.blood` (`Wiki.TokensFake`, `Wiki.TokensAnonFake`), `auth_tests.blood` (`Wiki.AuthUserFake`, `Wiki.AuthAnonFake`, `Wiki.AuthBlockedFake`, `Wiki.AuthNoUserinfoFake`, `Wiki.AuthEmptyQueryFake`, `Wiki.AuthLoginFake`), `oauth_tests.blood` (pure); existing test files updated for `UserBlocked`.

### OAuth grants (scopes) — OAuth 1.0a and OAuth 2.0

Both OAuth 1.0a and OAuth 2.0 consumers choose from the same set of applicable grants when registering the tool. For OAuth 2.0 the resulting access token carries them and `Wiki.Live` sends it as `Authorization: Bearer <token>` when `WIKI_ACCESS_TOKEN` is set; for OAuth 1.0a the same grants apply to the consumer's access token; signing is **not** auto-wired into `Wiki.Live` yet — your own client signs that access token into each request using `oauth1_header`. Document and cover each grant so bot authors know what their token can do:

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

## v0.5.0 — Page management & moderation (shipped)

Goal: let bots clean up and moderate a wiki, not just read and edit.

- ✅ **Delete / undelete** — `delete_page(title, reason) -> str` (POST `action=delete`, CSRF token) and `undelete_page(title, reason) -> str` (POST `action=undelete`); both return the title reported by the API (falling back to the passed title) and fail `ApiError { code: "no-delete-result" | "no-undelete-result" }` when the response lacks the result object.
- ✅ **Move / rename** — `move_page(title, new_title, reason, redirect) -> str` (POST `action=move`; sends `noredirect=1` only when `redirect` is false; returns the destination title) and `rename(title, new_title, reason) -> str` (move leaving no redirect).
- ✅ **Protect / unprotect** — `protect_page(title, reason, spec: ProtectSpec) -> str` with `ProtectSpec { protections, expiry }` (e.g. `"edit=sysop|move=sysop"`, `"infinite"`), and `unprotect_page(title, reason) -> str` (empty protections, infinite expiry).
- ✅ **Patrol / purge** — `patrol_page(revid) -> bool` (POST `action=patrol` with a patrol token) and `purge_page(title) -> bool` (GET `action=purge`, no token).
- ✅ **User details / groups** — `UserDetails { name, id, groups, rights, editcount, blocked }` + `UserDetails.new()`; `user_details(name) -> UserDetails` (`list=users&usprop=groups|rights|editcount|blockinfo`; missing/empty users fails `ApiError { code: "no-user" }`); `user_groups(name) -> Vec<str>`. (User contributions remain in `user_contribs` from v0.3.)
- ✅ **Block / unblock** — `block_user(user, reason, expiry, anon_only) -> bool` (POST `action=block`, CSRF token, `anononly=1` only when `anon_only` is true) and `unblock_user(user, reason) -> bool` (POST `action=unblock`).
- ✅ **Watchlist management** — `watch_page(title) -> bool` (POST `action=watch`, watch token), `unwatch_page(title) -> bool` (`action=watch`, `unwatch=1`), and `watchlist(limit) -> Vec<Page>` (`list=watchlist`, continuation via `next_params`, limit-capped, `limit == 0` makes no request).
- ✅ **Models** — `UserDetails` (derives `std.Json`, `std.Eq`, has `.new()`) and `ProtectSpec` (derives `std.Eq`, struct literal).
- ✅ **Docs** — README and SKILL document the v0.5 actions plus a "Building on wikibot.blood" section (wrappers, own package on top, custom `Wiki` layers, higher-level models; `namespace` is not a dependency alias). Version bumped to `0.5.0` in both `package.blood` files; dependency tag examples use `v0.5.0`. `DEFAULT_USER_AGENT` stays `wikibot.blood/0.4.0` for now.
- ✅ **Tests** — `page_actions_tests.blood` (`Wiki.PageActionFake`, `Wiki.PageActionMoveCheckFake`), `users_tests.blood` (`Wiki.UsersFake`, `Wiki.UsersStaleTokenFake`), `watchlist_tests.blood` (`Wiki.WatchFake`); full suite 161 picked / 161 pass under `blood test --engine vm`.

**Acceptance:** page actions, user administration and watchlist management work through `Wiki.Live` and fakes, with continuation and token handling covered by tests. ✅

---

## v0.6.0 — Wikitext toolkit (shipped)

Goal: let bots work with wikitext directly, without a wiki or network. All helpers below are pure (`needs` no `Wiki`, no `fails`).

- ✅ **Parse models (`wikitext.blood`)** — `Link { target, label }`, `Category { name, sortkey }`, `TemplateParam { name, value }`, `Template { name, params }`, `Parameter { name, default }`, `Section { level, heading, text }`; all derive `std.Json`, `std.Eq` and have `.new()`.
- ✅ **Parse wikitext into `Link`, `Template`, `Category`, `Section`, `Parameter`** — `parse_links(text) -> Vec<Link>` (skips `Category:` / `File:` / `Image:` targets, label defaults to target), `parse_categories(text) -> Vec<Category>`, `parse_parameters(text) -> Vec<Parameter>`, `parse_templates(text) -> Vec<Template>` (top-level only; positional params numbered `"1"`, `"2"`, …; named `k=v`; nested templates stay verbatim in values), `parse_sections(text) -> Vec<Section>` (headings 2..6 `=`; non-empty intro is level 0).
- ✅ **Section extraction/replacement (`wikitext_ops.blood`)** — `extract_section(text, heading) -> Option<str>` (first matching heading; body until next heading of same/higher level) and `replace_section(text, heading, new_body) -> str` (replaces the existing body preserving the heading and the rest; appends `== heading ==` when absent).
- ✅ **Template substitution** — `substitute(text, params) -> str` for `{{{name}}}` / `{{{name|default}}}`; unknown parameters without a default are left as-is; first matching key wins.
- ✅ **Cosmetic changes, diff helpers** — `cosmetic_changes(text) -> str` (trims trailing whitespace per line, normalizes heading spacing `==Title==` → `== Title ==`, collapses 3+ newlines to 2, exactly one trailing newline) and `DiffLine { kind, text }` + `line_diff(old_text, new_text) -> Vec<DiffLine>` (`kind` is `"same"` / `"del"` / `"add"`, LCS-based).
- ✅ **Limitations documented** — simple scanners; no comment / `<nowiki>` / `<pre>` / `<ref>` handling.
- ✅ **Docs** — README ("Wikitext toolkit (v0.6)"), SKILL, ROADMAP updated; models listed; version bumped to `0.6.0` in both `package.blood` files; dependency tag examples use `v0.6.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/0.6.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `wikitext_tests.blood` (52) and `wikitext_ops_tests.blood` (44); at v0.6 release the full suite was 257 picked / 257 pass under `blood test --engine vm` (269 / 269 at v0.7).

**Acceptance:** parsing, section operations, substitution, cosmetic changes and line diff work as pure functions with no `Wiki` service, covered by tests. ✅

---

## v0.7.0 — Files & Commons (shipped, partial; remaining items carried into v1.0)

Goal: let bots inspect files, list file history and usage, and upload files from a URL (Commons terminology). All functions below declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`.

- ✅ **File models** — `FileInfo { title, exists, url, size, width, height, mime, sha1 }` and `FileRevision { timestamp, user, comment, url, size }`; both derive `std.Json`, `std.Eq` and have `.new()` placeholder constructors (`FileInfo.new()`, `FileRevision.new()`).
- ✅ **`file_info(title) -> FileInfo`** — `prop=imageinfo&iiprop=url|size|mime|sha1`; a missing file returns `exists = false` with default fields, and `title` falls back to the passed title when the API omits it.
- ✅ **`file_history(title, limit) -> Vec<FileRevision>`** — `prop=imageinfo&iiprop=timestamp|user|comment|url|size` with `iilimit=50`, follows `iicontinue`, caps at 200 rounds, stops at `limit`, and returns an empty `Vec` with no request for `limit == 0`.
- ✅ **`upload_from_url(filename, source_url, comment, ignore_warnings) -> str`** — POST `action=upload` with `filename`, `url`, `comment` and a CSRF token; sends `ignorewarnings=1` only when `ignore_warnings` is true; returns the filename on a `Success` result; any other result fails `WikiError.ApiError { code: "upload-failed", info: <result> }`, and a response without an `upload` object fails `ApiError { code: "no-upload-result", .. }`.
- ✅ **`file_url(title) -> str`** — `file_info(title)?.url` (`""` for a missing file).
- ✅ **`file_usage(file, limit) -> Vec<Page>`** — Commons-named alias delegating to `image_usage` (same limit/continuation rules).
- ✅ **Docs** — README ("Files & Commons (v0.7)"), SKILL and ROADMAP updated; models listed; version bumped to `0.7.0` in both `package.blood` files; dependency tag examples use `v0.7.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/0.7.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `files_tests.blood` (12 tests, `Wiki.FilesFake`); full suite 269 picked / 269 pass under `blood test --engine vm`.
- ⬜ Chunked upload (still planned)
- ⬜ Upload stash (still planned)
- ⬜ Image rotation (`action=rotate`) (still planned)
- ⬜ Full multipart upload / overwrite beyond `upload_from_url`'s `ignorewarnings` flag (still planned)

**Acceptance:** file metadata, history, URL, upload-from-URL and usage listing work through `Wiki.Fake`; chunked upload, stash and rotate remain for a later milestone. 🟡

---

## v0.8.0 — Wikidata / Lexemes (shipped, partial; remaining items carried into v1.0)

Goal: let bots read Wikidata entity terms and set labels/descriptions. All functions below declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`; call with `Wiki.LiveAt("https://www.wikidata.org/w/api.php", ua, token)` or set `WIKI_API_BASE` to Wikidata's API endpoint.

- ✅ **Models** — `Label { lang, value }`, `Description { lang, value }`, `Alias { lang, value }`, `Sitelink { site, title }`; all derive `std.Json`, `std.Eq` and have `.new()` placeholder constructors (`Label.new()`, `Description.new()`, `Alias.new()`, `Sitelink.new()`).
- ✅ **Reads (`GET action=wbgetentities`)** — `wd_labels(id) -> Vec<Label>` (`props=labels`), `wd_descriptions(id) -> Vec<Description>` (`props=descriptions`), `wd_aliases(id) -> Vec<Alias>` (`props=aliases`, flattened across languages), `wd_sitelinks(id) -> Vec<Sitelink>` (`props=sitelinks`, `site` falls back to the map key). A missing entity returns an empty `Vec`.
- ✅ **Writes (`POST action=wbeditentity` with CSRF token)** — `wd_set_label(id, lang, value) -> bool` sends `data` JSON `{"labels":{"<lang>":{"language":"<lang>","value":"<value>"}}}`; `wd_set_description(id, lang, value) -> bool` does the same with `"descriptions"`. Values are JSON-encoded. Empty `lang` fails `WikiError.ApiError { code: "bad-lang", .. }`; a response without an `entity` fails `ApiError { code: "no-entity", .. }`.
- ✅ **Docs** — README ("Wikidata (v0.8)"), SKILL and ROADMAP updated; models listed; version bumped to `0.8.0` in both `package.blood` files; dependency tag examples use `v0.8.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/0.8.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `wikidata_tests.blood` (12 tests, `Wiki.WikidataFake`); full suite 281 picked / 281 pass under `blood test --engine vm`.
- ⬜ Claims: add/remove/change (still planned)
- ⬜ Qualifiers (still planned)
- ⬜ References (still planned)
- ⬜ Ranks (still planned)
- ⬜ SPARQL queries (planned in v0.8; shipped in v1.0 as `sparql.blood`)
- ⬜ Lexeme / Form / Sense (still planned)
- ⬜ `Item`, `Property` entity models (still planned)

**Acceptance:** entity labels, descriptions, aliases and sitelinks read plus label/description setters work through `Wiki.Fake`; claims, qualifiers, references, ranks, SPARQL and Lexeme/Form/Sense remain for later milestones. 🟡

---

## v0.9.0 — Reliability & scale (shipped, partial)

Goal: give bots reusable resilience building blocks and multi-site helpers without tying them to the single `WIKI_API_BASE` default. The new modules are pure (`needs` no `Wiki`, no `fails`); the retry helpers are not yet wired into `Wiki.Live`.

- ✅ **Retry / backoff helpers (`reliability.blood`, pure)** — `retry_delay_ms(attempt, base_ms, max_ms) -> u64` (exponential `min(max_ms, base_ms * 2^(attempt - 1))`; `attempt` 0 treated like 1; saturating, zero base → 0, `max_ms < base_ms` → `max_ms`) and `retry_plan(attempts, base_ms, max_ms) -> Vec<u64>` (delays for attempts `1..=attempts`; `attempts == 0` → empty `Vec`).
- ✅ **Retryable status + `Retry-After` (`reliability.blood`, pure)** — `is_retryable_status(status: u16) -> bool` (true for 408, 429, 500, 502, 503, 504) and `retry_after_seconds(value: str) -> Option<u64>` (integer-seconds `Retry-After`, trims whitespace and accepts leading zeros; HTTP-date, empty, negative, non-numeric or out-of-range → `.None`).
- ✅ **maxlag check (`reliability.blood`, pure)** — `maxlag_ok(lag_seconds: i64, maxlag_seconds: i64) -> bool` (`lag <= maxlag`; negative lag is ok).
- ✅ **Multi-site / family helpers (`sites.blood`, pure)** — `WikiSite { name, api_base }` + `WikiSite.new()`; `wikipedia(lang) -> WikiSite` (trims `lang`, `https://<lang>.wikipedia.org/w/api.php`), `wikidata()`, `commons()`, `metawiki()`.
- ✅ **API endpoint from page URL (`sites.blood`, pure)** — `api_base_from_page_url(url) -> str`: `https://test.wikipedia.org/wiki/Main_Page` → `https://test.wikipedia.org/w/api.php`; strips the query from `/w/api.php` URLs; `//host/...` becomes `https://host/...`; schemeless input is returned unchanged.
- ✅ **Use with `Wiki.LiveAt`** — `provide { wikibot.blood.Wiki.LiveAt(site.api_base, user_agent, token) }` targets a site without reading `WIKI_API_BASE`.
- ✅ **Docs** — README ("Reliability & scale (v0.9)"), SKILL and ROADMAP updated; `WikiSite` listed in models; version bumped to `0.9.0` in both `package.blood` files; dependency tag examples use `v0.9.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/0.9.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `reliability_tests.blood` (26 tests) and `sites_tests.blood` (15 tests), both pure with no fake layer; full suite 322 picked / 322 pass at v0.9 release (389 picked / 389 pass at v1.0) under `blood test --engine vm`.
- ⬜ Wire retries / backoff / `maxlag` into `Wiki.Live` (still planned)
- ⬜ Throttling / rate limiter (still planned)
- ⬜ User-config-style configuration + logging (still planned)
- ⬜ Richer error taxonomy: `SpamblacklistError`, `CaptchaError`, readonly, rate limit (still planned)

**Acceptance:** pure retry/backoff/Retry-After/maxlag helpers and site/family helpers work with tests; wiring them into `Wiki.Live`, throttling, config/logging and the expanded error taxonomy remain for a later milestone. 🟡

---

## v1.0.0 — Parity & polish (shipped, partial — current)

Goal: round out the pywikibot-alike surface with pure offline helpers, Wikisource ProofreadPage title helpers and SPARQL, and finish docs, skill and tests.

- ✅ **Hashing & simhash (`hashing.blood`, pure)** — `fnv1a64(text) -> u64` (FNV-1a 64; `"hello"` = 11831194018420276491 / `0xa430d84680aabd0b`; `""` = 14695981039346656037), `tokenize(text) -> Vec<str>` (ASCII whitespace, case preserved), `simhash64(text) -> u64` (empty → `0`; single token = `fnv1a64(token)`; tokens weighted ±1), `hamming_distance(a, b) -> u64`, `is_near_duplicate(a, b, max_distance) -> bool`.
- ✅ **Dump reading (`dump.blood`, pure)** — `DumpPage { pageid: u64, ns: u64, title: str, text: str }` + `DumpPage.new()`, `xml_unescape(text) -> str`, `parse_dump(xml) -> Vec<DumpPage>`, `dump_titles(xml) -> Vec<str>`. Limitations: lightweight scanner, not full XML; basic entities only (`&lt;`, `&gt;`, `&quot;`, `&apos;`, `&#039;`, `&amp;`).
- ✅ **Timestamps (`timestamps.blood`, pure)** — `rfc3339_valid(value) -> bool`, `rfc3339_normalize(value) -> Option<str>`, `rfc3339_year(value) -> Option<u64>`, `rfc3339_date(value) -> Option<str>` (shape only, not calendar validation), `mediawiki_timestamp_valid(value) -> bool` (valid RFC 3339 ending in `"Z"`).
- ✅ **ProofreadPage helpers (`proofread.blood`, pure, Wikisource)** — `index_title(index) -> str` (`"Index:" + index`), `page_title(index, page: u64) -> str` (`"Page:<index>/<page>"`), `is_proofread_page(title) -> bool`, `proofread_page_number(title) -> Option<u64>`, `proofread_index_of(title) -> Option<str>`.
- ✅ **SPARQL service (`sparql.blood`)** — `service Sparql default Sparql.Live { fn query(query: str) -> str fails { WikiError } }`; `layer Sparql.Live(endpoint: str): Sparql needs { http.Client } fails { WikiError }` (GET `${endpoint}?query=<encoded>&format=json`, `Accept: application/sparql-results+json`, `User-Agent: DEFAULT_USER_AGENT`); `layer Sparql.Fake` (fails `ApiError { code: "no-fixture", .. }`); structs `SparqlResponse`, `SparqlResults`; `sparql_bindings(json) -> Vec<Map<str, str>> fails { std.json.Bad }`; `sparql_select(query) -> Vec<Map<str, str>> needs { Sparql } fails { WikiError, std.json.Bad }`.
- ✅ **Docs, skill, examples** — README ("v1.0 polish": Hashing & simhash, Dump reading, Timestamps, ProofreadPage, SPARQL), SKILL and ROADMAP updated; `DumpPage` (plus `SparqlResponse` / `SparqlResults`) listed in models; version bumped to `1.0.0` in both `package.blood` files; dependency tag examples use `v1.0.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/1.0.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `hashing_tests.blood` (22), `dump_tests.blood` (17), `timestamps_tests.blood` (13) and `proofread_tests.blood` (9) are pure with no fake layer; `sparql_tests.blood` (6) uses `Wiki.SparqlTestFake` (a canned `Sparql` layer, no network); full suite 389 picked / 389 pass under `blood test --engine vm`. Native engine coverage still depends on Clang + MSVC on the host.
- ⬜ Remaining items from v0.7–v0.9 above: chunked/stashed/rotated uploads and multipart overwrite; Wikidata claims/qualifiers/references/ranks and Lexeme/Form/Sense (plus `Item`/`Property` models); wiring retry/backoff/`maxlag` into `Wiki.Live`; throttling/rate limiting; config/logging; extra error taxonomy (`SpamblacklistError`, `CaptchaError`, readonly, rate limit).
- ⬜ OAuth 1.0a auto-wiring into `Wiki.Live` (builder `oauth1_header` exists)
- ⬜ `authmanagerinfo` token type
- ⬜ Automatic re-login / retry on auth failure
- ⬜ Cross-wiki / CentralAuth notes

**Acceptance:** pure hashing/simhash, dump, timestamp and ProofreadPage helpers, the `Sparql` service and updated docs/skill/tests ship; remaining v0.7–v0.9 gaps and auth/scale wiring stay tracked as post-1.0 work. 🟡

---

## Cross-cutting (every milestone)

- **Docs**: update `README.md`, the wiki, and `skills/wikibot-blood/SKILL.md` with each new action.
- **Tests**: add `Wiki.Fake` canned responses + pure-function tests; keep `blood check` / `blood lint` green (0 findings).
- **Errors**: every new failing path maps to a `WikiError` variant; avoid leaking raw `std.json.Bad` where avoidable.
- **Verification gate**: `blood check`, `blood lint`, `blood test --engine vm` (native when Clang is available).

## Constraints / notes

- Blood is pre-alpha (0.0.28): expect syntax churn; pin `toolchain` in `package.blood`.
- Windows native tests need Clang + MSVC; VM is the fallback (all 389 tests pass under `blood test --engine vm`; the earlier two `page_content` failures were a malformed fake fixture and were fixed).
- Building on the library: Blood has no `import`/`use`; consumers declare the `Dep` + grants, provide a `Wiki` layer, and prefix every library item with `wikibot.blood.`. Wrappers, own packages on top, custom `Wiki` layers and model wrappers are documented in README and SKILL ("Building on wikibot.blood").
- Focus on the library; do not copy pywikibot's `scripts/` bot layer — offer examples instead.
