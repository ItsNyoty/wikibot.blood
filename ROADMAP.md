# wikibot.blood — Roadmap

A pywikibot-alike MediaWiki client framework for [Blood](https://github.com/anomalyco/blood).
Repo: https://github.com/ItsNyoty/wikibot.blood · Wiki: https://github.com/ItsNyoty/wikibot.blood/wiki

**Guiding principles**
- Beginner-first: one obvious way to do a thing, friendly docs + skill.
- Testable without a wiki: every feature has a `Wiki.Fake` path and tests.
- Small, composable helpers over the `Wiki` service (GET + form POST).
- Track Blood pre-alpha (0.0.28) — no back-compat guarantees before 1.0.

**Current version:** 1.1.1 · **Release tags:** `v1.1.1` at the current main head, previous `v1.1.0` and `v1.0.0`; `v0.3.0` is the only historical tag (do not move it). v0.4.0-v0.9.0 were roadmap milestone labels, not distinct tagged artifacts; v0.7.0 never existed as a version state. · **Status legend:** ✅ done/shipped

**Current status at a glance:** ✅ complete — every milestone shipped: v0.1.0, v0.2.0, v0.3.0, v0.4.0, v0.5.0, v0.6.0, v0.7.0, v0.8.0, v0.9.0, v1.0.0, v1.1.0 and v1.1.1. **Open backlog: 0 items** — all 18 feature items (v0.7–v0.9 gaps + v0.4 auth items) and all 37 OAuth grant documentation items are complete (see "OAuth grants (scopes)" in v0.4.0 and "Post-1.0 backlog — all completed" in v1.0.0). Test suite: 526 picked / 526 pass under `blood test --engine vm`.

---

## v0.1.0 — Shipped

- ✅ `Wiki` service (`Wiki.Live` HTTP, `Wiki.Fake` canned) + `request` (GET) and `request_post` (POST form)
- ✅ `site_info`, `page_content`, `edit_page`, `create_page`
- ✅ `edit_token`, `login_token`, `login` (user + BotPasswords)
- ✅ `LoginMethod`, `LoginResult`, `WikiError`
- ✅ Models: `Page`, `PageContent`, `Revision`, `User`, `SiteInfo`, `EditToken`
- ✅ README, `skills/wikibot-blood/SKILL.md`, tests (initial suite; per-release counts are listed under each shipped milestone below)
- ✅ Session cookies persisted via cookie jar — cookie jar helper added in v0.4 (`new_cookie_jar`, opt-in via `http.Client.Cookies`)
- ✅ API-level errors mapped to `WikiError.ApiError` — mapping added in v0.2 (`api_error_to_wiki_error` / `decode_body`)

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
- ✅ **OAuth 1.0a header builder** — `oauth1_header(method, url, params, credentials, nonce, timestamp)` builds an RFC 5849 HMAC-SHA1 `Authorization` header (base URL without query, `params` excluding `oauth_*`) from `OAuth1Credentials`; `oauth1_signed_header(method, api_base, action, params, credentials, nonce, timestamp)` signs the full MediaWiki parameter set (`action`, `format=json`, `formatversion=2` plus the effective params). Pure and tested with fixed vectors; used by `Wiki.Live` / `Wiki.LiveConfig` for automatic signing.
- ✅ **More tokens** — generic `token(kind) -> EditToken` (`meta=tokens&type=<kind>`, looks up `<kind>token`, missing/empty or MediaWiki's anonymous placeholder `+\` → `WikiError.InvalidToken`). Valid token types include `csrf`, `login`, `patrol`, `watch`, `rollback`. Wrappers: `patrol_token()`, `watch_token()`, `rollback_token()`. MediaWiki has no `delete`/`move`/`import` token types — those actions use the csrf token — so `delete_token()`, `move_token()`, `import_token()` delegate to `edit_token()`.
- ✅ **Login result mapping** — `login` maps MediaWiki `action=login` results: `Success` → `LoggedIn`, `Failed` → `Failed`, `Aborted` / `NeedToken` / `WrongToken` → `Failed` (raw result as `reason`), `UI` → `NeedsInteraction`; legacy `PASS` / `FAIL` fixture values are still accepted for backward compatibility.
- ✅ **Blocked-user detection + auth error mapping** — `UserInfo` + `UserInfo.new()`, `user_info()` (`meta=userinfo&uiprop=blockinfo|groups`; missing `query`/`userinfo` fails `WikiError.ApiError { code: "no-userinfo", info: "response has no userinfo" }`), `is_logged_in()` (`id > 0 && !anon`), `require_login()` (fails `WikiError.NotLoggedIn` when anon or id 0). New `WikiError.UserBlocked { info }`; `api_error_to_wiki_error` / `decode_body` / `edit_impl` map `notloggedin` / `assertuserfailed` / `assertbotfailed` → `NotLoggedIn`, `blocked` / `autoblocked` → `UserBlocked { info }`, `editconflict` → `EditConflict`, other codes → `ApiError` (later extended by the v0.9 variants: `spamblacklist` → `SpamblacklistError`, `captcha` / `badcaptcha` / `captcha-failed` → `CaptchaError`, `readonly` → `ReadOnly`, `ratelimited` / `maxlag` → `RateLimited`).
- ✅ **2FA completion** — `login_2fa(method, code)` uses MediaWiki AuthManager `action=clientlogin` (obtains a `logintoken`, then POSTs `username`, `password`, `logintoken`, `OATHToken`), decoding `clientlogin.status`: `PASS` → `LoggedIn`, `FAIL` → `Failed` (`reason: "clientlogin-failed"`), `UI` / `REDIRECT` → `NeedsInteraction`, `RESTART` → `Failed` (`reason: "restart"`), other → `Failed` (`reason: "unknown"`).
- ✅ **`authmanagerinfo` token type** — `authmanagerinfo_token()` in `tokens.blood` wraps `token("authmanagerinfo")` (`meta=tokens&type=authmanagerinfo`, looks up `authmanagerinfotoken`); `Wiki.Fake` serves `test-authmanagerinfo-token`; covered in `service_tests.blood`.
- ✅ **Automatic re-login / retry on auth failure** — `Wiki.AutoRelogin(method)` forwarding layer in `relogin.blood` (with pure helpers `needs_relogin_code` / `relogin_auth_failure`, covered by `relogin_tests.blood`; the forwarding layer itself is compile-checked): when a response carries `notloggedin` / `assertuserfailed` / `assertbotfailed`, calls `login(method)` once and retries the request once if login returns `LoggedIn`; if login returns `Failed`/`NeedsInteraction` or raises any error (for example `readonly` or malformed JSON), the original error response is returned unchanged; other errors such as `blocked` pass through without a login attempt. Login cookies persist only with a cookie jar (`new_cookie_jar` + `http.Client.Cookies`).
- ✅ **Cross-wiki / CentralAuth notes** — documented in README/SKILL: sessions and cookies are per wiki; log in once per wiki with a shared cookie jar, or use global OAuth; there is no automatic cross-wiki helper — target each site with `Wiki.LiveAt` / `WikiSite` (`sites.blood`).
- ✅ **Auto-wire OAuth 1.0a signing into `Wiki.Live`** — `Wiki.Live` reads `WIKI_OAUTH1_CONSUMER_KEY`, `WIKI_OAUTH1_CONSUMER_SECRET`, `WIKI_OAUTH1_ACCESS_TOKEN` and `WIKI_OAUTH1_ACCESS_TOKEN_SECRET` from the environment; `Wiki.LiveConfig` signs from `config.oauth1` (populated by `config_from_env` / `config_from_pairs`) and never reads the environment itself; all four or none (an incomplete set fails `WikiError.ApiError { code: "bad-oauth1-config", .. }` before any request). OAuth 1.0a takes precedence over `WIKI_ACCESS_TOKEN`; every GET and POST is signed with a fresh random nonce and wall-clock timestamp per attempt via `oauth1_signed_header`. `Wiki.LiveAt` stays one-shot bearer/anonymous.
- ✅ **Default `Wiki.Fake` fixtures** — `meta=userinfo` (anonymous default) and tokens `login`, `csrf`, `patrol` (`test-patrol-token`), `watch` (`test-watch-token`), `rollback` (`test-rollback-token`), `authmanagerinfo` (`test-authmanagerinfo-token`); unknown token types return an empty token map (so `token(kind)` fails `InvalidToken`).
- ✅ README, ROADMAP and skill updated; tests at release: 127 picked / 127 pass under `blood test --engine vm` (all passing). New test files: `service_tests.blood` (`Wiki.Fake` fixtures for userinfo/tokens), `tokens_tests.blood` (`Wiki.TokensFake`, `Wiki.TokensAnonFake`), `auth_tests.blood` (`Wiki.AuthUserFake`, `Wiki.AuthAnonFake`, `Wiki.AuthBlockedFake`, `Wiki.AuthNoUserinfoFake`, `Wiki.AuthEmptyQueryFake`, `Wiki.AuthLoginFake`), `oauth_tests.blood` (pure); existing test files updated for `UserBlocked`. Post-1.0 auth additions added `authmanagerinfo_token` coverage in `service_tests.blood`, `relogin_tests.blood` (9), expanded `oauth_tests.blood` (16), `config_tests.blood` (20) and `grants_tests.blood` (16); current suite 526 picked / 526 pass under `blood test --engine vm`.

### OAuth grants (scopes) — OAuth 1.0a and OAuth 2.0

Both OAuth 1.0a and OAuth 2.0 consumers choose from the same set of applicable grants when registering the tool. For OAuth 2.0 the resulting access token carries them and `Wiki.Live` sends it as `Authorization: Bearer <token>` when `WIKI_ACCESS_TOKEN` is set; for OAuth 1.0a the same grants apply to the consumer's access token, and `Wiki.Live` / `Wiki.LiveConfig` sign each request when all four `WIKI_OAUTH1_*` variables are set (`oauth1_header` / `oauth1_signed_header` remain available for custom clients). All 37 grants are modelled in `wikibot/grants.blood` (`OAuthGrant`, `oauth_grants`, `oauth_grants_in`, `oauth_grant`, `oauth_grant_by_id`, `oauth_grant_risk`, `oauth_grant_categories`, `oauth_grant_count`), documented in `OAUTH_GRANTS.md`, and covered by `grants_tests.blood` (16 tests):

**Read & basic**
- ✅ Basic rights — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ High-volume (bot) access — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ View your watchlist — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Read my notifications — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Access private information — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`

**Editing**
- ✅ Edit existing pages — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Edit protected pages (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Create, edit, and move pages — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Edit your user CSS/JSON/JavaScript (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Edit your user preferences and JSON configuration (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Edit the MediaWiki namespace and sitewide/user JSON (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Edit sitewide and user CSS/JS (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Edit your watchlist — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`

**Files**
- ✅ Upload new files — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Upload, replace, and move files — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`

**Patrol & moderation**
- ✅ Patrol changes to pages — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Rollback changes to pages — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Block and unblock users (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ View deleted files and pages (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ View restricted log entries (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Delete pages, revisions, and log entries (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Hide users and suppress revisions (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Protect and unprotect pages (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Merge page histories (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Import revisions (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`

**Account & misc**
- ✅ Send email to other users (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Create accounts (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Manage your login sessions — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Create short URLs — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Manage your OAuth clients (risk rating: internal) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Access two-factor authentication (OATH) information for self and others (risk rating: internal) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`

**Global & advanced**
- ✅ Globally block or unblock a user (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Manage global account status (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Forcibly create a local account for a global account (risk rating: vandalism) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Access protected variables in Abuse Filters — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Access checkuser data (risk rating: security) — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`
- ✅ Access checkuser data for temporary accounts — documented in `OAUTH_GRANTS.md`; helpers in `grants.blood`

**Acceptance:** login + edit flow is implemented and covered with fakes (`Wiki.Fake`, `auth_tests.blood`, `oauth_tests.blood`, `service_tests.blood`, `grants_tests.blood`); a live bot-password write run against a real wiki requires test-wiki credentials and has not been performed here. ✅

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
- ✅ **Docs** — README and SKILL document the v0.5 actions plus a "Building on wikibot.blood" section (wrappers, own package on top, custom `Wiki` layers, higher-level models; `namespace` is not a dependency alias). Version bumped to `0.5.0` in both `package.blood` files; dependency examples used the then-current release label (only `v0.3.0` was tagged historically; pin `v1.1.0` for the completed library). `DEFAULT_USER_AGENT` stays `wikibot.blood/0.4.0` for now.
- ✅ **Tests** — `page_actions_tests.blood` (`Wiki.PageActionFake`, `Wiki.PageActionMoveCheckFake`), `users_tests.blood` (`Wiki.UsersFake`, `Wiki.UsersStaleTokenFake`), `watchlist_tests.blood` (`Wiki.WatchFake`); full suite 161 picked / 161 pass under `blood test --engine vm`.

**Acceptance:** page actions, user administration and watchlist management work through `Wiki.Live` and fakes, with continuation and token handling covered by tests. ✅

---

## v0.6.0 — Wikitext toolkit (shipped)

Goal: let bots work with wikitext directly, without a wiki or network. All helpers below are pure (`needs` no `Wiki`, no `fails`).

- ✅ **Parse models (`wikitext.blood`)** — `Link { target, label }`, `Category { name, sortkey }`, `TemplateParam { name, value }`, `Template { name, params }`, `Parameter { name, default }`, `Section { level, heading, text }`; all derive `std.Json`, `std.Eq` and have `.new()`.
- ✅ **Parse wikitext into `Link`, `Template`, `Category`, `Section`, `Parameter`** — `parse_links(text) -> Vec<Link>` (skips `Category:` / `File:` / `Image:` targets, label defaults to target), `parse_categories(text) -> Vec<Category>`, `parse_parameters(text) -> Vec<Parameter>`, `parse_templates(text) -> Vec<Template>` (top-level only; positional params numbered `"1"`, `"2"`, …; named `k=v`; nested templates stay verbatim in values), `parse_sections(text) -> Vec<Section>` (headings 2..6 `=`; non-empty intro is level 0).
- ✅ **Section extraction/replacement (`wikitext_ops.blood`)** — `extract_section(text, heading) -> Option<str>` (first matching heading; body until next heading of same/higher level) and `replace_section(text, heading, new_body) -> str` (replaces the existing body preserving the heading and the rest; appends `== heading ==` when absent).
- ✅ **Template substitution** — `substitute(text, params) -> str` for `{{{name}}}` / `{{{name|default}}}`; unknown parameters without a default are left as-is; first matching key wins.
- ✅ **Cosmetic changes, diff helpers** — `cosmetic_changes(text) -> str` (trims trailing whitespace per line, normalizes heading spacing `==Title==` → `== Title ==`, collapses 3+ newlines to 2, exactly one trailing newline on non-empty output (empty or whitespace-only input returns `""`)) and `DiffLine { kind, text }` + `line_diff(old_text, new_text) -> Vec<DiffLine>` (`kind` is `"same"` / `"del"` / `"add"`, LCS-based).
- ✅ **Limitations documented** — simple scanners; no comment / `<nowiki>` / `<pre>` / `<ref>` handling.
- ✅ **Docs** — README ("Wikitext toolkit (v0.6)"), SKILL, ROADMAP updated; models listed; version bumped to `0.6.0` in both `package.blood` files; dependency examples used the then-current release label (only `v0.3.0` was tagged historically; pin `v1.1.0` for the completed library); `DEFAULT_USER_AGENT` is `wikibot.blood/0.6.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `wikitext_tests.blood` (52) and `wikitext_ops_tests.blood` (44); at v0.6 release the full suite was 257 picked / 257 pass under `blood test --engine vm` (269 / 269 at v0.7).

**Acceptance:** parsing, section operations, substitution, cosmetic changes and line diff work as pure functions with no `Wiki` service, covered by tests. ✅

---

## v0.7.0 — Files & Commons (shipped)

Goal: let bots inspect files, list file history and usage, and upload files from a URL (Commons terminology). All functions below declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }`; multipart upload helpers additionally need the `Upload` service (`upload.blood`).

- ✅ **File models** — `FileInfo { title, exists, url, size, width, height, mime, sha1 }` and `FileRevision { timestamp, user, comment, url, size }`; both derive `std.Json`, `std.Eq` and have `.new()` placeholder constructors (`FileInfo.new()`, `FileRevision.new()`).
- ✅ **`file_info(title) -> FileInfo`** — `prop=imageinfo&iiprop=url|size|mime|sha1`; a missing file returns `exists = false` with default fields, and `title` falls back to the passed title when the API omits it.
- ✅ **`file_history(title, limit) -> Vec<FileRevision>`** — `prop=imageinfo&iiprop=timestamp|user|comment|url|size` with `iilimit=50`, follows `iicontinue`, caps at 200 rounds, stops at `limit`, and returns an empty `Vec` with no request for `limit == 0`.
- ✅ **`upload_from_url(filename, source_url, comment, ignore_warnings) -> str`** — POST `action=upload` with `filename`, `url`, `comment` and a CSRF token; sends `ignorewarnings=1` only when `ignore_warnings` is true; returns the filename on a `Success` result; any other result fails `WikiError.ApiError { code: "upload-failed", info: <result> }`, and a response without an `upload` object fails `ApiError { code: "no-upload-result", .. }`.
- ✅ **`file_url(title) -> str`** — `file_info(title)?.url` (`""` for a missing file).
- ✅ **`file_usage(file, limit) -> Vec<Page>`** — Commons-named alias delegating to `image_usage` (same limit/continuation rules).
- ✅ **Docs** — README ("Files & Commons (v0.7)"), SKILL and ROADMAP updated; models listed. **Release note:** v0.7.0 was a roadmap milestone label, never cut as a version state or git tag - `package.blood` went from `0.6.0` to `0.8.0` in the next commit and no v0.7.0 artifact/tag exists. The file features were later completed and shipped in the v1.0.0 line; pin `v1.1.0`.
- ✅ **Tests** — `files_tests.blood` (12 tests at v0.7 release, later expanded to 24, `Wiki.FilesFake`) and `upload_tests.blood` (5 tests for the multipart helpers and `Upload.Fake`); full suite 269 picked / 269 pass at release (526 after post-1.0 work / v1.1.0) under `blood test --engine vm`.
- ✅ **Chunked upload** — `stash_upload(filename, data, ignore_warnings)`, `upload_chunk(filename, filekey, offset, file_size, data, ignore_warnings)`, `commit_stashed_upload(filekey, filename, comment, ignore_warnings)` and the end-to-end `upload_file_chunked(filename, data, comment, chunk_size, ignore_warnings)` in `files.blood`, posting binary multipart bodies through the `Upload` service (`upload.blood`: `Upload.Live`, `Upload.LiveAt`, `Upload.Fake`, `multipart_body`, `multipart_content_type`). `upload_file_chunked` uses a direct upload when the data fits in one chunk and otherwise stashes, sends ordered chunks, then commits; `ignore_warnings` is forwarded to every chunk, non-final chunks return `Continue` and the final chunk returns `Success` (both accepted), `chunk_size == 0` fails `bad-chunk-size`, missing `filekey` fails `no-filekey`, and any other chunk result (such as `Warning`) or a failed commit fails `upload-failed`; non-final chunks must meet MediaWiki's minimum chunk size.
- ✅ **Upload stash** — `stash_upload` posts multipart `action=upload` with `stash=1`; `commit_stashed_upload` posts `action=upload` with `filekey`, `filename`, `comment`, a fresh CSRF token and optional `ignorewarnings=1` to publish; stash state is the `StashUpload { filekey, offset, filename, result }` model (`StashUpload.new()`).
- ✅ **Image rotation (`action=imagerotate`)** — `rotate_file(title, rotation, tags)` in `files.blood`; note the earlier `action=rotate` label was wrong — MediaWiki core's module is `action=imagerotate`, and it is disabled on Wikimedia wikis (works only on wikis that enable it). Accepts `rotation` 90, 180 or 270 only (otherwise fails `bad-rotation` before any request); posts `titles`, `rotation`, a fresh CSRF token and `tags` only when non-empty; returns `true` on `Success`, failing `rotate-failed` or `no-rotate-result`.
- ✅ **Full multipart upload / overwrite beyond `upload_from_url`'s `ignorewarnings` flag** — `upload_file(filename, data, comment, ignore_warnings)` and `overwrite_file(filename, data, comment)` in `files.blood` send binary multipart POSTs via `Upload` (`upload.blood`, fixed `MULTIPART_BOUNDARY`) with a fresh CSRF token; `upload_file` sends `ignorewarnings=1` only when asked, and `overwrite_file` delegates with `ignore_warnings = true` so an existing file is replaced. `upload_file_chunked` composes the stash/chunk/commit flow for large files.

**Acceptance:** file metadata, history, URL, upload-from-URL and usage listing work through fakes (`Wiki.FilesFake` / `Upload.FilesTestFake` in tests); chunked upload, upload stash, image rotation and full multipart upload/overwrite are implemented in `files.blood` + `upload.blood` and covered by `files_tests.blood` (24 tests) and `upload_tests.blood` (5 tests). ✅

---

## v0.8.0 — Wikidata / Lexemes (shipped)

Goal: let bots read Wikidata entity terms and set labels/descriptions. All functions below declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }`; call with `Wiki.LiveAt("https://www.wikidata.org/w/api.php", ua, token)` or set `WIKI_API_BASE` to Wikidata's API endpoint.

- ✅ **Models** — `Label { lang, value }`, `Description { lang, value }`, `Alias { lang, value }`, `Sitelink { site, title }`; all derive `std.Json`, `std.Eq` and have `.new()` placeholder constructors (`Label.new()`, `Description.new()`, `Alias.new()`, `Sitelink.new()`).
- ✅ **Reads (`GET action=wbgetentities`)** — `wd_labels(id) -> Vec<Label>` (`props=labels`), `wd_descriptions(id) -> Vec<Description>` (`props=descriptions`), `wd_aliases(id) -> Vec<Alias>` (`props=aliases`, flattened across languages), `wd_sitelinks(id) -> Vec<Sitelink>` (`props=sitelinks`, `site` falls back to the map key). A missing entity returns an empty `Vec`.
- ✅ **Writes (`POST action=wbeditentity` with CSRF token)** — `wd_set_label(id, lang, value) -> bool` sends `data` JSON `{"labels":{"<lang>":{"language":"<lang>","value":"<value>"}}}`; `wd_set_description(id, lang, value) -> bool` does the same with `"descriptions"`. Values are JSON-encoded. Empty `lang` fails `WikiError.ApiError { code: "bad-lang", .. }`; a response without an `entity` fails `ApiError { code: "no-entity", .. }`.
- ✅ **Docs** — README ("Wikidata (v0.8)"), SKILL and ROADMAP updated; models listed; version bumped to `0.8.0` in both `package.blood` files; dependency examples used the then-current release label (only `v0.3.0` was tagged historically; pin `v1.1.0` for the completed library); `DEFAULT_USER_AGENT` is `wikibot.blood/0.8.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `wikidata_tests.blood` (12 tests at v0.8 release, later expanded to 16, `Wiki.WikidataFake`), and post-1.0 `wikidata_claims_tests.blood` (12 tests) and `wikidata_lexemes_tests.blood` (6 tests); full suite 281 picked / 281 pass at v0.8 release (526 after post-1.0 work / v1.1.0) under `blood test --engine vm`.
- ✅ **SPARQL queries** — originally planned for v0.8; shipped in v1.0 as `sparql.blood` (`Sparql` service, `Sparql.Live`, `Sparql.Fake`, `sparql_select`) — not part of the backlog
- ✅ **Claims: add/remove/change** — `wikidata_claims.blood`: reads `wd_get_claims(entity)`, `wd_get_claims_for(entity, property)`, `wd_get_claim(claim_id)`; writes `wd_add_claim(entity, property, snak: SnakSpec, summary) -> str` (returns the new claim id), `wd_remove_claim(claim_id, summary) -> bool`, `wd_set_claim_value(claim_id, snak: SnakSpec, summary) -> bool`. Models `Claim` (`Claim.new()`) and `SnakSpec` (`SnakSpec.new()`, `snaktype` `value`/`novalue`/`somevalue` plus `value_json`).
- ✅ **Qualifiers** — `wd_add_qualifier(claim_id, property, snak: SnakSpec, summary)`, `wd_set_qualifier(claim_id, patch: QualifierPatch, summary)`, `wd_remove_qualifier(claim_id, qualifier_hash, summary)` in `wikidata_claims.blood`; model `QualifierPatch` (`QualifierPatch.new()`).
- ✅ **References** — `wd_add_reference(claim_id, snaks_json, summary)`, `wd_set_reference(claim_id, patch: ReferencePatch, summary)`, `wd_remove_reference(claim_id, reference_hash, summary)` in `wikidata_claims.blood`; model `ReferencePatch` (`ReferencePatch.new()`).
- ✅ **Ranks** — `wd_set_claim_rank(claim_id, rank, summary) -> bool` in `wikidata_claims.blood` (fetches the claim, updates its rank and preserves the statement).
- ✅ **Lexeme / Form / Sense** — `wikidata_lexemes.blood`: models `Lexeme` (id, language, lexical category, lemmas, forms, senses), `Form` (id, representations, grammatical features) and `Sense` (id, glosses), each with `.new()`; readers `wd_lexeme(id)`, `wd_form(id)`, `wd_sense(id)`, `wd_lexeme_lemmas(id)`, `wd_lexeme_forms(id)`, `wd_lexeme_senses(id)`.
- ✅ **`Item`, `Property` entity models** — `Item { id, labels, descriptions, aliases, sitelinks }` and `Property { id, datatype, labels, descriptions, aliases, sitelinks }` (both with `.new()`) in `wikidata.blood`, fetched with `wd_item(id)` and `wd_property(id)`.

**Acceptance:** entity labels, descriptions, aliases and sitelinks read plus label/description setters work through `Wiki.Fake`; SPARQL shipped in v1.0 (`sparql.blood`); claims, qualifiers, references, ranks, Lexeme/Form/Sense and the `Item`/`Property` entity models are implemented and covered by `wikidata_tests.blood`, `wikidata_claims_tests.blood` (12 tests) and `wikidata_lexemes_tests.blood` (6 tests). ✅

---

## v0.9.0 — Reliability & scale (shipped)

Goal: give bots reusable resilience building blocks and multi-site helpers without tying them to the single `WIKI_API_BASE` default. The helper modules are pure where possible (`reliability.blood`, `sites.blood`, `logging.blood` and most of `config.blood` / `throttle.blood` need no `Wiki`), and the retry/backoff/maxlag/throttling/config/logging building blocks are wired into `Wiki.Live` and `Wiki.LiveConfig`.

- ✅ **Retry / backoff helpers (`reliability.blood`, pure)** — `retry_delay_ms(attempt, base_ms, max_ms) -> u64` (exponential `min(max_ms, base_ms * 2^(attempt - 1))`; `attempt` 0 treated like 1; saturating, zero base → 0, `max_ms < base_ms` → `max_ms`) and `retry_plan(attempts, base_ms, max_ms) -> Vec<u64>` (delays for attempts `1..=attempts`; `attempts == 0` → empty `Vec`).
- ✅ **Retryable status + `Retry-After` (`reliability.blood`, pure)** — `is_retryable_status(status: u16) -> bool` (true for 408, 429, 500, 502, 503, 504) and `retry_after_seconds(value: str) -> Option<u64>` (integer-seconds `Retry-After`, trims whitespace and accepts leading zeros; HTTP-date, empty, negative, non-numeric or out-of-range → `.None`).
- ✅ **maxlag check (`reliability.blood`, pure)** — `maxlag_ok(lag_seconds: i64, maxlag_seconds: i64) -> bool` (`lag <= maxlag`; negative lag is ok).
- ✅ **Multi-site / family helpers (`sites.blood`, pure)** — `WikiSite { name, api_base }` + `WikiSite.new()`; `wikipedia(lang) -> WikiSite` (trims `lang`, `https://<lang>.wikipedia.org/w/api.php`), `wikidata()`, `commons()`, `metawiki()`.
- ✅ **API endpoint from page URL (`sites.blood`, pure)** — `api_base_from_page_url(url) -> str`: `https://test.wikipedia.org/wiki/Main_Page` → `https://test.wikipedia.org/w/api.php`; strips the query from `/w/api.php` URLs; `//host/...` becomes `https://host/...`; schemeless input is returned unchanged.
- ✅ **Use with `Wiki.LiveAt`** — `provide { wikibot.blood.Wiki.LiveAt(site.api_base, user_agent, token) }` targets a site without reading `WIKI_API_BASE`.
- ✅ **Docs** — README ("Reliability & scale (v0.9)"), SKILL and ROADMAP updated; `WikiSite` listed in models; version bumped to `0.9.0` in both `package.blood` files; dependency examples used the then-current release label (only `v0.3.0` was tagged historically; pin `v1.1.0` for the completed library); `DEFAULT_USER_AGENT` is `wikibot.blood/0.9.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `reliability_tests.blood` (26 tests at v0.9 release, later expanded to 41) and `sites_tests.blood` (15 tests), both pure with no fake layer; full suite 322 picked / 322 pass at v0.9 release (526 picked / 526 pass at 1.0 completion) under `blood test --engine vm`.
- ✅ **Wire retries / backoff / `maxlag` into `Wiki.Live`** — `Wiki.Live` reads `WIKI_MAX_RETRIES` (default 2; 0 disables), `WIKI_RETRY_BASE_MS` (default 500), `WIKI_RETRY_MAX_MS` (default 30000), `WIKI_MAXLAG` (default 0 = off) and `WIKI_MIN_INTERVAL_MS` (default 0 = off); `live_request_retry` retries HTTP statuses where `is_retryable_status` is true (408, 429, 500, 502, 503, 504) and API `maxlag`/`ratelimited` responses using `should_retry_api_code`, `retry_delay_with_after` (honours `Retry-After`) and `maxlag_params`; each attempt is rebuilt with a fresh OAuth 1.0a nonce/timestamp. `Wiki.LiveConfig` feeds the same path from a `WikiConfig`.
- ✅ **Throttling / rate limiter** — `throttle.blood`: `RateLimiter`, `RateLimiter.new(min_interval_ms)`, `RateLimiter.reserve(limiter, now_ms)`, `new_rate_limiter(min_interval_ms)` (`Shared<Mutex<RateLimiter>>`), `sleep_ms(ms)`, and the forwarding `Wiki.Throttled(limiter)` layer for shared spacing across concurrent callers; `WIKI_MIN_INTERVAL_MS` / `WikiConfig.min_interval_ms` add fixed per-request spacing in `Wiki.Live` / `Wiki.LiveConfig`. `throttle_tests.blood` (8 tests) covers the pure limiter.
- ✅ **User-config-style configuration + logging** — `config.blood`: `WikiConfig` (`WikiConfig.new()`), `ENV_*` constants, `config_from_pairs(pairs)`, `config_from_env()`, and the `Wiki.LiveConfig(config)` layer (which logs request lines via `std.sys.Stdio`); `logging.blood`: `log_level_rank`, `log_enabled`, `log_line`, `log_request` with levels `silent`/`error`/`info`/`debug` selected by `WIKI_LOG` (default `silent`). Covered by `config_tests.blood` (20 tests) and `logging_tests.blood` (15 tests).
- ✅ **Richer error taxonomy: `SpamblacklistError`, `CaptchaError`, readonly, rate limit** — `WikiError` (`lib.blood`) adds `SpamblacklistError { info }`, `CaptchaError { info }`, `ReadOnly { info }` and `RateLimited { info }`; `api_error_to_wiki_error` (`rest.blood`) maps `spamblacklist` → `SpamblacklistError`, `captcha` / `badcaptcha` / `captcha-failed` → `CaptchaError`, `readonly` → `ReadOnly`, `ratelimited` / `maxlag` → `RateLimited`.

**Acceptance:** pure retry/backoff/Retry-After/maxlag helpers and site/family helpers work with tests; retries, backoff, `Retry-After`, `maxlag`, throttling, config/logging and the expanded error taxonomy are wired into `Wiki.Live` / `Wiki.LiveConfig` with pure helpers covered by `reliability_tests.blood`, `sites_tests.blood`, `config_tests.blood`, `logging_tests.blood` and `throttle_tests.blood`, and the error mapping covered by `auth_tests.blood`; the live layer wiring itself is compile-checked/static because host-effectful runtime tests are outside the VM-pure lane. ✅

---

## v1.0.0 — Parity & polish (shipped — complete)

Goal: round out the pywikibot-alike surface with pure offline helpers, Wikisource ProofreadPage title helpers and SPARQL, and finish docs, skill and tests.

- ✅ **Hashing & simhash (`hashing.blood`, pure)** — `fnv1a64(text) -> u64` (FNV-1a 64; `"hello"` = 11831194018420276491 / `0xa430d84680aabd0b`; `""` = 14695981039346656037), `tokenize(text) -> Vec<str>` (ASCII whitespace, case preserved), `simhash64(text) -> u64` (empty → `0`; single token = `fnv1a64(token)`; tokens weighted ±1), `hamming_distance(a, b) -> u64`, `is_near_duplicate(a, b, max_distance) -> bool`.
- ✅ **Dump reading (`dump.blood`, pure)** — `DumpPage { pageid: u64, ns: u64, title: str, text: str }` + `DumpPage.new()`, `xml_unescape(text) -> str`, `parse_dump(xml) -> Vec<DumpPage>`, `dump_titles(xml) -> Vec<str>`. Limitations: lightweight scanner, not full XML; basic entities only (`&lt;`, `&gt;`, `&quot;`, `&apos;`, `&#039;`, `&amp;`).
- ✅ **Timestamps (`timestamps.blood`, pure)** — `rfc3339_valid(value) -> bool`, `rfc3339_normalize(value) -> Option<str>`, `rfc3339_year(value) -> Option<u64>`, `rfc3339_date(value) -> Option<str>` (shape only, not calendar validation), `mediawiki_timestamp_valid(value) -> bool` (valid RFC 3339 ending in `"Z"`).
- ✅ **ProofreadPage helpers (`proofread.blood`, pure, Wikisource)** — `index_title(index) -> str` (`"Index:" + index`), `page_title(index, page: u64) -> str` (`"Page:<index>/<page>"`), `is_proofread_page(title) -> bool`, `proofread_page_number(title) -> Option<u64>`, `proofread_index_of(title) -> Option<str>`.
- ✅ **SPARQL service (`sparql.blood`)** — `service Sparql default Sparql.Live { fn query(query: str) -> str fails { WikiError } }`; `layer Sparql.Live(endpoint: str): Sparql needs { http.Client } fails { WikiError }` (GET `${endpoint}?query=<encoded>&format=json`, `Accept: application/sparql-results+json`, `User-Agent: DEFAULT_USER_AGENT`); `layer Sparql.Fake` (fails `ApiError { code: "no-fixture", .. }`); structs `SparqlResponse`, `SparqlResults`; `sparql_bindings(json) -> Vec<Map<str, str>> fails { WikiError }`; `sparql_select(query) -> Vec<Map<str, str>> needs { Sparql } fails { WikiError }`.
- ✅ **Docs, skill, examples** — README ("v1.0 polish": Hashing & simhash, Dump reading, Timestamps, ProofreadPage, SPARQL), SKILL and ROADMAP updated; `DumpPage` (plus `SparqlResponse` / `SparqlResults`) listed in models; version bumped to `1.0.0` in both `package.blood` files; dependency tag examples used `v1.0.0` (the v1.0.0 release tag); `DEFAULT_USER_AGENT` is `wikibot.blood/1.0.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- ✅ **Tests** — `hashing_tests.blood` (22), `dump_tests.blood` (17), `timestamps_tests.blood` (13) and `proofread_tests.blood` (9) are pure with no fake layer; `sparql_tests.blood` (6) uses `Wiki.SparqlTestFake` (a canned `Sparql` layer, no network); full suite 391 picked / 391 pass before post-1.0 work (v1.0 feature commit; the `v1.0.0` tag includes post-1.0 work and has 526). Post-1.0 work added `upload_tests.blood` (5), expanded `files_tests.blood` (12 → 24), `wikidata_claims_tests.blood` (12), `wikidata_lexemes_tests.blood` (6), `config_tests.blood` (20), `logging_tests.blood` (15), `throttle_tests.blood` (8), `relogin_tests.blood` (9), `grants_tests.blood` (16), and expanded `oauth_tests.blood` (16), `service_tests.blood` (8 → 9), `wikidata_tests.blood` (12 → 16), `auth_tests.blood` (18 → 21) and `reliability_tests.blood` (26 → 41); current suite 526 picked / 526 pass under `blood test --engine vm`. Native engine coverage still depends on Clang + MSVC on the host.

**Post-1.0 backlog — all completed (18 feature items + 37 OAuth grant documentation items = 55 completed, 0 open):**

- ✅ Files & Commons (4, from v0.7): chunked upload (`stash_upload`, `upload_chunk`, `commit_stashed_upload`, `upload_file_chunked` in `files.blood`); upload stash (`StashUpload`, `stash_upload`, `commit_stashed_upload`); image rotation (`rotate_file` using `action=imagerotate`, not `action=rotate` — disabled on Wikimedia wikis, accepts 90/180/270); full multipart upload/overwrite (`upload_file`, `overwrite_file` via the `Upload` service in `upload.blood`: `Upload.Live`, `Upload.LiveAt`, `Upload.Fake`, `multipart_body`). Covered by `files_tests.blood` and `upload_tests.blood`.
- ✅ Wikidata (6, from v0.8): claims (add/remove/change) via `wikidata_claims.blood` (`wd_get_claims`, `wd_get_claims_for`, `wd_get_claim`, `wd_add_claim`, `wd_remove_claim`, `wd_set_claim_value`); qualifiers (`wd_add_qualifier`, `wd_set_qualifier`, `wd_remove_qualifier`); references (`wd_add_reference`, `wd_set_reference`, `wd_remove_reference`); ranks (`wd_set_claim_rank`); Lexeme/Form/Sense via `wikidata_lexemes.blood` (`Lexeme`, `Form`, `Sense`, `wd_lexeme`, `wd_form`, `wd_sense`, `wd_lexeme_lemmas`, `wd_lexeme_forms`, `wd_lexeme_senses`); `Item`/`Property` entity models with `wd_item` / `wd_property`. (SPARQL is **not** here — it shipped in v1.0 as `sparql.blood`.) Covered by `wikidata_claims_tests.blood` and `wikidata_lexemes_tests.blood`.
- ✅ Reliability & scale (4, from v0.9): retry/backoff/`maxlag` wired into `Wiki.Live` and `Wiki.LiveConfig` (`WIKI_MAX_RETRIES`, `WIKI_RETRY_BASE_MS`, `WIKI_RETRY_MAX_MS`, `WIKI_MAXLAG`, `WIKI_MIN_INTERVAL_MS`; helpers `should_retry_api_code`, `retry_delay_with_after`, `maxlag_params`); throttling/rate limiting (`throttle.blood`: `RateLimiter`, `new_rate_limiter`, `sleep_ms`, `Wiki.Throttled`); user-config-style configuration + logging (`config.blood`: `WikiConfig`, `ENV_*`, `config_from_pairs`, `config_from_env`; `Wiki.LiveConfig`; `logging.blood`: `log_level_rank`, `log_enabled`, `log_line`, `log_request`); richer error taxonomy (`SpamblacklistError`, `CaptchaError`, `ReadOnly`, `RateLimited` in `lib.blood`, mapped in `rest.blood`). Pure helpers are covered by `reliability_tests.blood`, `config_tests.blood`, `logging_tests.blood` and `throttle_tests.blood`; the new error mappings are covered by `auth_tests.blood`; live layer wiring is compile-checked (host-effectful runtime tests are outside the VM-pure lane).
- ✅ Auth & session (4, from v0.4): automatic OAuth 1.0a signing in `Wiki.Live` (four `WIKI_OAUTH1_*` env vars) and `Wiki.LiveConfig` (`config.oauth1`) (all four or none → `bad-oauth1-config`; OAuth 1.0a precedence over bearer; fresh nonce/timestamp per attempt via `oauth1_signed_header`); `authmanagerinfo` token type (`authmanagerinfo_token()`, `token("authmanagerinfo")`, `Wiki.Fake` fixture); automatic re-login (`Wiki.AutoRelogin(method)` in `relogin.blood`, with `needs_relogin_code` / `relogin_auth_failure`); cross-wiki / CentralAuth notes (sessions/cookies are per wiki; one login per wiki with a shared cookie jar or global OAuth; no automatic cross-wiki helper; `Wiki.LiveAt` / `WikiSite` per site). Covered by `relogin_tests.blood`, `oauth_tests.blood`, `service_tests.blood`, `config_tests.blood`.
- ✅ OAuth grant coverage & documentation (37, from v0.4 "OAuth grants (scopes)"): all 37 grants are modelled in `wikibot/grants.blood` (`OAuthGrant`, `oauth_grants`, `oauth_grants_in`, `oauth_grant`, `oauth_grant_by_id`, `oauth_grant_risk`, `oauth_grant_categories`, `oauth_grant_count`) — Read & basic (5), Editing (8), Files (2), Patrol & moderation (10), Account & misc (6), Global & advanced (6) — documented in `OAUTH_GRANTS.md`, and covered by `grants_tests.blood` (16 tests; includes count 37, category partition 5/8/2/10/6/6, unique names/ids, lookups and risk ratings). All 37 are ✅ in the v0.4.0 section above.

**Acceptance:** pure hashing/simhash, dump, timestamp and ProofreadPage helpers, the `Sparql` service and updated docs/skill/tests ship; all 18 post-1.0 feature items (v0.7–v0.9 gaps + v0.4 auth items) and all 37 OAuth grant documentation items are complete (55 completed / 0 open), and the full suite is 526 picked / 526 pass under `blood test --engine vm`. ✅

---

## v1.1.0 — Single-error model (shipped — complete)

Goal: collapse JSON decode failures into `WikiError` so library callers handle one failure type.

- ✅ **`WikiError.JsonError` is now produced** — `decode_body` maps `std.json.Bad` (malformed JSON or a shape mismatch) to `WikiError.JsonError { message }` with the byte/expected context; `wikidata_claims.blood` maps the same for rank-update claim JSON; `sparql.blood` maps malformed SPARQL JSON to `WikiError.JsonError`.
- ✅ **All API helpers fail only with `WikiError`** — every `fails { WikiError, std.json.Bad }` signature (rest, query, props, feed, graph, files, page_actions, users, watchlist, auth, tokens, wikidata, wikidata_claims, wikidata_lexemes) is now `fails { WikiError }`; `sparql_bindings` and `sparql_select` fail `{ WikiError }` too.
- ✅ **Simpler caller ergonomics** — `try { page_content("Title") ? }` now yields `Result<PageContent, WikiError>`; `README.md`, `SKILL.md` and wiki `Getting-Started.md` use `match try { ... }` instead of the invalid `.Ok/.Err` direct match.
- ✅ **Breaking change documented** — callers that matched `std.json.Bad` should now match `WikiError.JsonError`; version bumped to `1.1.0` in both `package.blood` files and `DEFAULT_USER_AGENT` updated to `1.0.0` -> `1.1.0`.
- ✅ **Tests** — malformed-response assertions now expect `WikiError.JsonError` (still 526 picked / 526 pass under `blood test --engine vm`); exhaustive catches cover the 13 `WikiError` variants only.

## v1.1.1 — Documentation polish (shipped — complete)

Patch release with the same API as v1.1.0, addressing the post-v1.1 audit findings.

- ✅ **Wording** — `SKILL.md` common-mistakes line now says "add it to the `fails` row or handle it" (single `WikiError` failure); README/Home say `WikiError` is the only failure type of the **API helpers** (`new_cookie_jar()` still fails `std.sys.IoError`); wiki Roadmap says error examples use arms over `WikiError` variants plus a `_` catch-all (not exhaustive over all 13).
- ✅ **Test-count history** — clarified 391 tests at the v1.0 feature commit; the `v1.0.0` tag (which includes post-1.0 work) and v1.1.x have 526; current counts stay 526 across README/SKILL/wiki Testing.
- ✅ **API-Reference headings** — module-local duplicate headings renamed to unique names: OAuth grant model, File and upload models, Lexeme models, SPARQL models, Dump page model, Dump scanner limitations, Site models, Wikitext models, Wikitext scanner limitations, Core models.
- ✅ **SKILL troubleshooting** — the two `new_cookie_jar` rows (`std.sys.Random` + `std.sys.IoError`) merged into one.
- ✅ **Comments/docs** — test comments in `page_actions_tests.blood`, `service_tests.blood`, `tokens_tests.blood` use single-error wording; `sparql_bindings` and `wd_set_claim_rank` doc comments note `WikiError.JsonError`.
- ✅ **Release** — version `1.1.1` in both `package.blood` files; `DEFAULT_USER_AGENT` is `wikibot.blood/1.1.1 (https://github.com/ItsNyoty/wikibot.blood)`; quick-start manifests pin `tag: "v1.1.1"`; tests remain 526 picked / 526 pass under `blood test --engine vm`.

**Acceptance:** all v1.1.0 API behavior is unchanged; every v1.1 audit finding is addressed; 526/526 VM tests pass and docs are consistent and UTF-8 clean. ✅

## Cross-cutting (every milestone)

- **Docs**: update `README.md`, `OAUTH_GRANTS.md`, the wiki, and `skills/wikibot-blood/SKILL.md` with each new action.
- **Tests**: add `Wiki.Fake` canned responses + pure-function tests; keep `blood check` / `blood lint` green (0 findings).
- **Errors**: every new failing path maps to a `WikiError` variant; as of v1.1.0 JSON decode failures map to `WikiError.JsonError` inside `decode_body`, and library APIs fail with `WikiError` only.
- **Verification gate**: `blood check`, `blood lint`, `blood test --engine vm` (native when Clang is available).

## Constraints / notes

- Blood is pre-alpha (0.0.28): expect syntax churn; this repo pins `toolchain: "0.0.28"` in `workspace.blood`, and the quick-start consumer manifest pins it in the standalone project's `package.blood` (the field is root-only: use `workspace.blood` when a workspace is present, otherwise root `package.blood`; it cannot live in the member `wikibot/package.blood`).
- Windows native tests need Clang + MSVC; VM is the fallback (all 526 tests pass under `blood test --engine vm`; the earlier two `page_content` failures were a malformed fake fixture and were fixed).
- Building on the library: Blood has no `import`/`use`; consumers declare the `Dep` + grants, provide a `Wiki` layer, and prefix every library item with `wikibot.blood.`. Wrappers, own packages on top, custom `Wiki` layers and model wrappers are documented in README and SKILL ("Building on wikibot.blood").
- Focus on the library; do not copy pywikibot's `scripts/` bot layer — offer examples instead.
