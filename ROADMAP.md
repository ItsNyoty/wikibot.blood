# wikibot.blood â€” Roadmap

A pywikibot-alike MediaWiki client framework for [Blood](https://github.com/anomalyco/blood).
Repo: https://github.com/ItsNyoty/wikibot.blood Â· Wiki: https://github.com/ItsNyoty/wikibot.blood/wiki

**Guiding principles**
- Beginner-first: one obvious way to do a thing, friendly docs + skill.
- Testable without a wiki: every feature has a `Wiki.Fake` path and tests.
- Small, composable helpers over the `Wiki` service (GET + form POST).
- Track Blood pre-alpha (0.0.28) â€” no back-compat guarantees before 1.0.

**Current version:** 1.0.0 Â· **Status legend:** âœ… done/shipped Â· ðŸŸ¡ partial Â· â¬œ todo/planned

**Current status at a glance:** âœ… complete â€” v0.1.0, v0.2.0, v0.3.0, v0.5.0, v0.6.0. ðŸŸ¡ shipped, partial â€” v0.4.0, v0.7.0, v0.8.0, v0.9.0, v1.0.0. **Open backlog: 18 feature items** (10 file/Wikidata/wiring items carried from v0.7â€“v0.9 + 4 auth/session items + 4 v1.0 open items, counted once each) **plus 37 OAuth grant documentation items** (see "OAuth grants (scopes)" in v0.4.0 and the post-1.0 list in v1.0.0). Test suite: 391 picked / 391 pass under `blood test --engine vm`.

---

## v0.1.0 â€” Shipped

- âœ… `Wiki` service (`Wiki.Live` HTTP, `Wiki.Fake` canned) + `request` (GET) and `request_post` (POST form)
- âœ… `site_info`, `page_content`, `edit_page`, `create_page`
- âœ… `edit_token`, `login_token`, `login` (user + BotPasswords)
- âœ… `LoginMethod`, `LoginResult`, `WikiError`
- âœ… Models: `Page`, `PageContent`, `Revision`, `User`, `SiteInfo`, `EditToken`
- âœ… README, `skills/wikibot-blood/SKILL.md`, tests (initial suite; per-release counts are listed under each shipped milestone below)
- âœ… Session cookies persisted via cookie jar â€” cookie jar helper added in v0.4 (`new_cookie_jar`, opt-in via `http.Client.Cookies`)
- âœ… API-level errors mapped to `WikiError.ApiError` â€” mapping added in v0.2 (`api_error_to_wiki_error` / `decode_body`)

---

## v0.2.0 â€” Solid core (shipped)

Goal: make read/edit reliable and useful on real wikis.

- âœ… **API error parsing** â€” `decode_body` decodes `{"error":{"code","info"}}` â†’ `WikiError.ApiError { code, info }`; every action uses it. `api_error_of(body)` and `ApiErrorObject` / `ApiErrorEnvelope` are public.
- âœ… **Edit options** â€” `EditOptions` + `edit_page_with` / `create_page_with`: minor edit, bot flag, watch/unwatch, section, `sectiontitle` (with `section = Some("new")`), `baserevid` (conflict detection), content model. `edit_page` / `create_page` remain as simple wrappers; `create_page` / `create_page_with` send `createonly=1`.
- âœ… **Edits via POST** â€” `edit_page`, `edit_page_with`, `create_page`, `create_page_with` send `action=edit` as a form-encoded POST through `Wiki.request_post` (MediaWiki rejects edit over GET; `Wiki.request` is GET only, and `login` also uses `request_post`).
- âœ… **Revision history** â€” `page_revisions(title, limit)` (newest first, `limit` clamped to `1..=500`) and `diff_revisions(from_revid, to_revid)` (HTML diff via `action=compare`).
- âœ… **Page info** â€” `page_info(title)` returns `PageInfo` (`exists`, `is_redirect`, `ns` (namespace id), `size`, `pageid`, `lastrevid`, `contentmodel`); `size` prefers MediaWiki's `length` field with `size` fallback.
- âœ… **Retry on `badtoken` / edit conflict** â€” `badtoken` re-fetches the token and retries once; `editconflict` surfaces as `WikiError.EditConflict`.
- âœ… **`nochange` / `missing` / `invalid` parsing** â€” `EditResult` carries `nochange` and `title`; `nochange: true` maps to `EditOutcome.result == "NoChange"`, and `newrevid` falls back to `oldrevid` (`edit.newrevid ?? edit.oldrevid ?? 0`), so it is `0` only when both are absent; `EditOutcome.title` uses the server title when present. `page_content` / `page_revisions` return `PageNotFound` for `missing: true` and `InvalidTitle` for `invalid: true`; `page_info` returns `exists: false` for either (true only when `pageid > 0`).
- âœ… **URL encoding** â€” `api_url` percent-encodes query keys and values via `std.url.encode_component`, so titles with `&`, `#`, `+`, spaces or non-ASCII text work.
- âœ… **API shape decided** â€” title-string helper functions (`page_content("Title")`, `edit_page("Title", ...)`, `page_info("Title")`, â€¦) are the canonical API. The `Page` struct is a plain data model with `Page.new()` and the `Page.label(p)` display helper, and no action methods. Documented in README.
- âœ… README updated (edit options, page info, revisions, diffs, error mapping); suite at release: 46 picked / 46 pass under `blood test --engine vm` (the earlier two `page_content` failures were a malformed fake fixture and were fixed)

**Acceptance:** editing with options works; conflict surfaces as `WikiError.EditConflict`; history listing works against `Wiki.Fake`. âœ…

---

## v0.3.0 â€” Queries & listings (shipped)

Goal: let users find and enumerate content.

- âœ… **Search & titles** â€” `search(query, limit) -> Vec<SearchResult>` (`list=search`, chunks of 50) and `prefixsearch(prefix, limit) -> Vec<SearchSuggestion>` (chunks of at most 20).
- âœ… **Page listings** â€” `allpages(prefix, limit) -> Vec<Page>` (main namespace, `apnamespace=0`) and `random_page() -> Page` (fails with `PageNotFound` when the wiki returns no page).
- âœ… **Feeds** â€” `recent_changes(limit) -> Vec<RecentChange>`, `new_pages(limit) -> Vec<NewPage>` (`list=recentchanges&rctype=new`), `log_events(limit) -> Vec<LogEvent>`, `user_contribs(user, limit) -> Vec<Contribution>`; all newest first.
- âœ… **Graphs** â€” `category_members(category, limit)`, `embedded_in(template, limit)`, `backlinks(page, limit)`, `links_here(page, limit)` (`prop=linkshere`), `image_usage(file, limit)`, all returning `Vec<Page>`.
- âœ… **Batching + continuation** â€” every list function that takes `limit` returns at most `limit` items, follows MediaWiki `continue` across requests automatically (string and numeric offsets via `std.json.Value`), uses 500-item chunks except search (50) and prefixsearch (20), caps at 200 rounds, and returns an empty `Vec` without a request for `limit == 0`. `page_info_many(titles)` batches 50 titles per request joined with `|` and reports missing/invalid titles as `exists: false`.
- âœ… **Paging helpers** â€” `continue_params(body)`, `next_params(base, body)`, `clone_params(params)` in `paging.blood`.
- âœ… **Generator combinations** â€” pure helpers `intersect_pages(a, b)`, `union_pages(a, b)` (both dedupe by title and preserve order) and `filter_pages(pages, keep)` (keeps pages where `keep` is true, preserves order, no dedupe).
- âœ… **Page props** â€” `page_props(title)` is a single request (no continuation); `langlinks(title)`, `extlinks(title)` and `coordinates(title)` follow their own continuation loops.
- âœ… **Models** â€” `SearchResult`, `SearchSuggestion`, `PageProp`, `LangLink`, `ExtLink`, `Coordinate`, `RecentChange`, `NewPage`, `LogEvent`, `Contribution` (all derive `std.Json` and `std.Eq`).
- âœ… README, ROADMAP and skill updated; suite at release: 84 picked / 84 pass under `blood test --engine vm` (no failing tests; the earlier two VM `page_content` failures were a malformed fake fixture and were fixed). Test files: `query_tests.blood` (`Wiki.QueryFake`, `Wiki.QueryEmptyRandomFake`), `props_tests.blood` (`Wiki.PropsFake`), `feed_tests.blood` (`Wiki.FeedFake`), `graph_tests.blood` (`Wiki.GraphFake`).

**Acceptance:** all list helpers paginate via `continue`; tests cover multi-response continuation. âœ…

---

## v0.4.0 â€” Auth & session (shipped, partial)

Goal: real authenticated bots.

Remaining: the four â¬œ auth/OAuth items below and the OAuth grant documentation (37 grants, see "OAuth grants (scopes)" below) are carried into the v1.0 post-1.0 backlog list.

- âœ… **Cookie jar session** â€” `new_cookie_jar()` creates a shared mutex `http.CookieJar`; wire it with `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live }` so login persists, and release afterwards with `std.sync.Shared.release_mutex(move jar)`. Linear: `needs { std.sys.Random } fails { std.sys.IoError }`.
- âœ… **Config-driven live layer** â€” `Wiki.LiveAt(api_base, user_agent, bearer: Option<str>)` needs only `http.Client` (no `std.sys.Env`); sends `Authorization: Bearer <bearer>` when `bearer` is `Some`. Useful when config is explicit or a layer should not read environment variables.
- âœ… **OAuth 2.0 bearer** â€” `Wiki.Live` reads `WIKI_ACCESS_TOKEN` (exported-but-empty env vars `WIKI_API_BASE`, `WIKI_USER_AGENT`, `WIKI_ACCESS_TOKEN` count as unset); when set it adds `Authorization: Bearer <token>` to GET and POST requests. `Wiki.LiveAt(..., .Some(token))` does the same without env reads. Pure helper `oauth2_header(token) -> "Bearer <token>"`.
- âœ… **OAuth 1.0a header builder** â€” `oauth1_header(method, url, params, credentials, nonce, timestamp)` builds an RFC 5849 HMAC-SHA1 `Authorization` header (base URL without query, `params` excluding `oauth_*`) from `OAuth1Credentials`. Pure and tested with fixed vectors; **not auto-wired into `Wiki.Live`** yet.
- âœ… **More tokens** â€” generic `token(kind) -> EditToken` (`meta=tokens&type=<kind>`, looks up `<kind>token`, missing/empty or MediaWiki's anonymous placeholder `+\` â†’ `WikiError.InvalidToken`). Valid token types include `csrf`, `login`, `patrol`, `watch`, `rollback`. Wrappers: `patrol_token()`, `watch_token()`, `rollback_token()`. MediaWiki has no `delete`/`move`/`import` token types â€” those actions use the csrf token â€” so `delete_token()`, `move_token()`, `import_token()` delegate to `edit_token()`.
- âœ… **Login result mapping** â€” `login` maps MediaWiki `action=login` results: `Success` â†’ `LoggedIn`, `Failed` â†’ `Failed`, `Aborted` / `NeedToken` / `WrongToken` â†’ `Failed` (raw result as `reason`), `UI` â†’ `NeedsInteraction`; legacy `PASS` / `FAIL` fixture values are still accepted for backward compatibility.
- âœ… **Blocked-user detection + auth error mapping** â€” `UserInfo` + `UserInfo.new()`, `user_info()` (`meta=userinfo&uiprop=blockinfo|groups`; missing `query`/`userinfo` fails `WikiError.ApiError { code: "no-userinfo", info: "response has no userinfo" }`), `is_logged_in()` (`id > 0 && !anon`), `require_login()` (fails `WikiError.NotLoggedIn` when anon or id 0). New `WikiError.UserBlocked { info }`; `api_error_to_wiki_error` / `decode_body` / `edit_impl` map `notloggedin` / `assertuserfailed` / `assertbotfailed` â†’ `NotLoggedIn`, `blocked` / `autoblocked` â†’ `UserBlocked { info }`, `editconflict` â†’ `EditConflict`, other codes â†’ `ApiError`.
- âœ… **2FA completion** â€” `login_2fa(method, code)` uses MediaWiki AuthManager `action=clientlogin` (obtains a `logintoken`, then POSTs `username`, `password`, `logintoken`, `OATHToken`), decoding `clientlogin.status`: `PASS` â†’ `LoggedIn`, `FAIL` â†’ `Failed` (`reason: "clientlogin-failed"`), `UI` / `REDIRECT` â†’ `NeedsInteraction`, `RESTART` â†’ `Failed` (`reason: "restart"`), other â†’ `Failed` (`reason: "unknown"`).
- â¬œ `authmanagerinfo` token type (still planned)
- â¬œ Automatic re-login / retry on auth failure (still planned)
- â¬œ Cross-wiki / CentralAuth notes (still planned)
- â¬œ Auto-wire OAuth 1.0a signing into `Wiki.Live` (builder is available, wiring is still planned)
- âœ… **Default `Wiki.Fake` fixtures** â€” `meta=userinfo` (anonymous default) and tokens `login`, `csrf`, `patrol` (`test-patrol-token`), `watch` (`test-watch-token`), `rollback` (`test-rollback-token`); unknown token types return an empty token map (so `token(kind)` fails `InvalidToken`).
- âœ… README, ROADMAP and skill updated; tests at release: 127 picked / 127 pass under `blood test --engine vm` (all passing). New test files: `service_tests.blood` (`Wiki.Fake` fixtures for userinfo/tokens), `tokens_tests.blood` (`Wiki.TokensFake`, `Wiki.TokensAnonFake`), `auth_tests.blood` (`Wiki.AuthUserFake`, `Wiki.AuthAnonFake`, `Wiki.AuthBlockedFake`, `Wiki.AuthNoUserinfoFake`, `Wiki.AuthEmptyQueryFake`, `Wiki.AuthLoginFake`), `oauth_tests.blood` (pure); existing test files updated for `UserBlocked`.

### OAuth grants (scopes) â€” OAuth 1.0a and OAuth 2.0

Both OAuth 1.0a and OAuth 2.0 consumers choose from the same set of applicable grants when registering the tool. For OAuth 2.0 the resulting access token carries them and `Wiki.Live` sends it as `Authorization: Bearer <token>` when `WIKI_ACCESS_TOKEN` is set; for OAuth 1.0a the same grants apply to the consumer's access token; signing is **not** auto-wired into `Wiki.Live` yet â€” your own client signs that access token into each request using `oauth1_header`. Document and cover each grant so bot authors know what their token can do:

**Read & basic**
- â¬œ Basic rights
- â¬œ High-volume (bot) access
- â¬œ View your watchlist
- â¬œ Read my notifications
- â¬œ Access private information

**Editing**
- â¬œ Edit existing pages
- â¬œ Edit protected pages (risk rating: vandalism)
- â¬œ Create, edit, and move pages
- â¬œ Edit your user CSS/JSON/JavaScript (risk rating: security)
- â¬œ Edit your user preferences and JSON configuration (risk rating: security)
- â¬œ Edit the MediaWiki namespace and sitewide/user JSON (risk rating: vandalism)
- â¬œ Edit sitewide and user CSS/JS (risk rating: security)
- â¬œ Edit your watchlist

**Files**
- â¬œ Upload new files
- â¬œ Upload, replace, and move files

**Patrol & moderation**
- â¬œ Patrol changes to pages
- â¬œ Rollback changes to pages
- â¬œ Block and unblock users (risk rating: vandalism)
- â¬œ View deleted files and pages (risk rating: vandalism)
- â¬œ View restricted log entries (risk rating: security)
- â¬œ Delete pages, revisions, and log entries (risk rating: vandalism)
- â¬œ Hide users and suppress revisions (risk rating: security)
- â¬œ Protect and unprotect pages (risk rating: vandalism)
- â¬œ Merge page histories (risk rating: vandalism)
- â¬œ Import revisions (risk rating: security)

**Account & misc**
- â¬œ Send email to other users (risk rating: security)
- â¬œ Create accounts (risk rating: security)
- â¬œ Manage your login sessions
- â¬œ Create short URLs
- â¬œ Manage your OAuth clients (risk rating: internal)
- â¬œ Access two-factor authentication (OATH) information for self and others (risk rating: internal)

**Global & advanced**
- â¬œ Globally block or unblock a user (risk rating: vandalism)
- â¬œ Manage global account status (risk rating: security)
- â¬œ Forcibly create a local account for a global account (risk rating: vandalism)
- â¬œ Access protected variables in Abuse Filters
- â¬œ Access checkuser data (risk rating: security)
- â¬œ Access checkuser data for temporary accounts

**Acceptance:** login + edit against a real wiki via a bot password works end-to-end.

---

## v0.5.0 â€” Page management & moderation (shipped)

Goal: let bots clean up and moderate a wiki, not just read and edit.

- âœ… **Delete / undelete** â€” `delete_page(title, reason) -> str` (POST `action=delete`, CSRF token) and `undelete_page(title, reason) -> str` (POST `action=undelete`); both return the title reported by the API (falling back to the passed title) and fail `ApiError { code: "no-delete-result" | "no-undelete-result" }` when the response lacks the result object.
- âœ… **Move / rename** â€” `move_page(title, new_title, reason, redirect) -> str` (POST `action=move`; sends `noredirect=1` only when `redirect` is false; returns the destination title) and `rename(title, new_title, reason) -> str` (move leaving no redirect).
- âœ… **Protect / unprotect** â€” `protect_page(title, reason, spec: ProtectSpec) -> str` with `ProtectSpec { protections, expiry }` (e.g. `"edit=sysop|move=sysop"`, `"infinite"`), and `unprotect_page(title, reason) -> str` (empty protections, infinite expiry).
- âœ… **Patrol / purge** â€” `patrol_page(revid) -> bool` (POST `action=patrol` with a patrol token) and `purge_page(title) -> bool` (GET `action=purge`, no token).
- âœ… **User details / groups** â€” `UserDetails { name, id, groups, rights, editcount, blocked }` + `UserDetails.new()`; `user_details(name) -> UserDetails` (`list=users&usprop=groups|rights|editcount|blockinfo`; missing/empty users fails `ApiError { code: "no-user" }`); `user_groups(name) -> Vec<str>`. (User contributions remain in `user_contribs` from v0.3.)
- âœ… **Block / unblock** â€” `block_user(user, reason, expiry, anon_only) -> bool` (POST `action=block`, CSRF token, `anononly=1` only when `anon_only` is true) and `unblock_user(user, reason) -> bool` (POST `action=unblock`).
- âœ… **Watchlist management** â€” `watch_page(title) -> bool` (POST `action=watch`, watch token), `unwatch_page(title) -> bool` (`action=watch`, `unwatch=1`), and `watchlist(limit) -> Vec<Page>` (`list=watchlist`, continuation via `next_params`, limit-capped, `limit == 0` makes no request).
- âœ… **Models** â€” `UserDetails` (derives `std.Json`, `std.Eq`, has `.new()`) and `ProtectSpec` (derives `std.Eq`, struct literal).
- âœ… **Docs** â€” README and SKILL document the v0.5 actions plus a "Building on wikibot.blood" section (wrappers, own package on top, custom `Wiki` layers, higher-level models; `namespace` is not a dependency alias). Version bumped to `0.5.0` in both `package.blood` files; dependency tag examples use `v0.5.0`. `DEFAULT_USER_AGENT` stays `wikibot.blood/0.4.0` for now.
- âœ… **Tests** â€” `page_actions_tests.blood` (`Wiki.PageActionFake`, `Wiki.PageActionMoveCheckFake`), `users_tests.blood` (`Wiki.UsersFake`, `Wiki.UsersStaleTokenFake`), `watchlist_tests.blood` (`Wiki.WatchFake`); full suite 161 picked / 161 pass under `blood test --engine vm`.

**Acceptance:** page actions, user administration and watchlist management work through `Wiki.Live` and fakes, with continuation and token handling covered by tests. âœ…

---

## v0.6.0 â€” Wikitext toolkit (shipped)

Goal: let bots work with wikitext directly, without a wiki or network. All helpers below are pure (`needs` no `Wiki`, no `fails`).

- âœ… **Parse models (`wikitext.blood`)** â€” `Link { target, label }`, `Category { name, sortkey }`, `TemplateParam { name, value }`, `Template { name, params }`, `Parameter { name, default }`, `Section { level, heading, text }`; all derive `std.Json`, `std.Eq` and have `.new()`.
- âœ… **Parse wikitext into `Link`, `Template`, `Category`, `Section`, `Parameter`** â€” `parse_links(text) -> Vec<Link>` (skips `Category:` / `File:` / `Image:` targets, label defaults to target), `parse_categories(text) -> Vec<Category>`, `parse_parameters(text) -> Vec<Parameter>`, `parse_templates(text) -> Vec<Template>` (top-level only; positional params numbered `"1"`, `"2"`, â€¦; named `k=v`; nested templates stay verbatim in values), `parse_sections(text) -> Vec<Section>` (headings 2..6 `=`; non-empty intro is level 0).
- âœ… **Section extraction/replacement (`wikitext_ops.blood`)** â€” `extract_section(text, heading) -> Option<str>` (first matching heading; body until next heading of same/higher level) and `replace_section(text, heading, new_body) -> str` (replaces the existing body preserving the heading and the rest; appends `== heading ==` when absent).
- âœ… **Template substitution** â€” `substitute(text, params) -> str` for `{{{name}}}` / `{{{name|default}}}`; unknown parameters without a default are left as-is; first matching key wins.
- âœ… **Cosmetic changes, diff helpers** â€” `cosmetic_changes(text) -> str` (trims trailing whitespace per line, normalizes heading spacing `==Title==` â†’ `== Title ==`, collapses 3+ newlines to 2, exactly one trailing newline) and `DiffLine { kind, text }` + `line_diff(old_text, new_text) -> Vec<DiffLine>` (`kind` is `"same"` / `"del"` / `"add"`, LCS-based).
- âœ… **Limitations documented** â€” simple scanners; no comment / `<nowiki>` / `<pre>` / `<ref>` handling.
- âœ… **Docs** â€” README ("Wikitext toolkit (v0.6)"), SKILL, ROADMAP updated; models listed; version bumped to `0.6.0` in both `package.blood` files; dependency tag examples use `v0.6.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/0.6.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- âœ… **Tests** â€” `wikitext_tests.blood` (52) and `wikitext_ops_tests.blood` (44); at v0.6 release the full suite was 257 picked / 257 pass under `blood test --engine vm` (269 / 269 at v0.7).

**Acceptance:** parsing, section operations, substitution, cosmetic changes and line diff work as pure functions with no `Wiki` service, covered by tests. âœ…

---

## v0.7.0 â€” Files & Commons (shipped, partial; remaining items carried into v1.0)

Goal: let bots inspect files, list file history and usage, and upload files from a URL (Commons terminology). All functions below declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`.

- âœ… **File models** â€” `FileInfo { title, exists, url, size, width, height, mime, sha1 }` and `FileRevision { timestamp, user, comment, url, size }`; both derive `std.Json`, `std.Eq` and have `.new()` placeholder constructors (`FileInfo.new()`, `FileRevision.new()`).
- âœ… **`file_info(title) -> FileInfo`** â€” `prop=imageinfo&iiprop=url|size|mime|sha1`; a missing file returns `exists = false` with default fields, and `title` falls back to the passed title when the API omits it.
- âœ… **`file_history(title, limit) -> Vec<FileRevision>`** â€” `prop=imageinfo&iiprop=timestamp|user|comment|url|size` with `iilimit=50`, follows `iicontinue`, caps at 200 rounds, stops at `limit`, and returns an empty `Vec` with no request for `limit == 0`.
- âœ… **`upload_from_url(filename, source_url, comment, ignore_warnings) -> str`** â€” POST `action=upload` with `filename`, `url`, `comment` and a CSRF token; sends `ignorewarnings=1` only when `ignore_warnings` is true; returns the filename on a `Success` result; any other result fails `WikiError.ApiError { code: "upload-failed", info: <result> }`, and a response without an `upload` object fails `ApiError { code: "no-upload-result", .. }`.
- âœ… **`file_url(title) -> str`** â€” `file_info(title)?.url` (`""` for a missing file).
- âœ… **`file_usage(file, limit) -> Vec<Page>`** â€” Commons-named alias delegating to `image_usage` (same limit/continuation rules).
- âœ… **Docs** â€” README ("Files & Commons (v0.7)"), SKILL and ROADMAP updated; models listed; version bumped to `0.7.0` in both `package.blood` files; dependency tag examples use `v0.7.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/0.7.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- âœ… **Tests** â€” `files_tests.blood` (12 tests, `Wiki.FilesFake`); full suite 269 picked / 269 pass under `blood test --engine vm`.
- â¬œ Chunked upload (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ Upload stash (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ Image rotation (`action=rotate`) (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ Full multipart upload / overwrite beyond `upload_from_url`'s `ignorewarnings` flag (still planned â€” carried into v1.0 post-1.0 backlog)

**Acceptance:** file metadata, history, URL, upload-from-URL and usage listing work through `Wiki.Fake`; chunked upload, upload stash, image rotation and full multipart upload/overwrite (beyond `upload_from_url`'s `ignorewarnings` flag) remain for a later milestone. ðŸŸ¡

---

## v0.8.0 â€” Wikidata / Lexemes (shipped, partial; remaining items carried into v1.0)

Goal: let bots read Wikidata entity terms and set labels/descriptions. All functions below declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`; call with `Wiki.LiveAt("https://www.wikidata.org/w/api.php", ua, token)` or set `WIKI_API_BASE` to Wikidata's API endpoint.

- âœ… **Models** â€” `Label { lang, value }`, `Description { lang, value }`, `Alias { lang, value }`, `Sitelink { site, title }`; all derive `std.Json`, `std.Eq` and have `.new()` placeholder constructors (`Label.new()`, `Description.new()`, `Alias.new()`, `Sitelink.new()`).
- âœ… **Reads (`GET action=wbgetentities`)** â€” `wd_labels(id) -> Vec<Label>` (`props=labels`), `wd_descriptions(id) -> Vec<Description>` (`props=descriptions`), `wd_aliases(id) -> Vec<Alias>` (`props=aliases`, flattened across languages), `wd_sitelinks(id) -> Vec<Sitelink>` (`props=sitelinks`, `site` falls back to the map key). A missing entity returns an empty `Vec`.
- âœ… **Writes (`POST action=wbeditentity` with CSRF token)** â€” `wd_set_label(id, lang, value) -> bool` sends `data` JSON `{"labels":{"<lang>":{"language":"<lang>","value":"<value>"}}}`; `wd_set_description(id, lang, value) -> bool` does the same with `"descriptions"`. Values are JSON-encoded. Empty `lang` fails `WikiError.ApiError { code: "bad-lang", .. }`; a response without an `entity` fails `ApiError { code: "no-entity", .. }`.
- âœ… **Docs** â€” README ("Wikidata (v0.8)"), SKILL and ROADMAP updated; models listed; version bumped to `0.8.0` in both `package.blood` files; dependency tag examples use `v0.8.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/0.8.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- âœ… **Tests** â€” `wikidata_tests.blood` (12 tests, `Wiki.WikidataFake`); full suite 281 picked / 281 pass under `blood test --engine vm`.
- âœ… **SPARQL queries** â€” originally planned for v0.8; shipped in v1.0 as `sparql.blood` (`Sparql` service, `Sparql.Live`, `Sparql.Fake`, `sparql_select`) â€” not part of the remaining backlog
- â¬œ Claims: add/remove/change (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ Qualifiers (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ References (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ Ranks (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ Lexeme / Form / Sense (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ `Item`, `Property` entity models (still planned â€” carried into v1.0 post-1.0 backlog)

**Acceptance:** entity labels, descriptions, aliases and sitelinks read plus label/description setters work through `Wiki.Fake`; SPARQL shipped in v1.0 (`sparql.blood`); claims, qualifiers, references, ranks, Lexeme/Form/Sense and the `Item`/`Property` entity models remain for later milestones. ðŸŸ¡

---

## v0.9.0 â€” Reliability & scale (shipped, partial)

Goal: give bots reusable resilience building blocks and multi-site helpers without tying them to the single `WIKI_API_BASE` default. The new modules are pure (`needs` no `Wiki`, no `fails`); the retry helpers are not yet wired into `Wiki.Live`.

- âœ… **Retry / backoff helpers (`reliability.blood`, pure)** â€” `retry_delay_ms(attempt, base_ms, max_ms) -> u64` (exponential `min(max_ms, base_ms * 2^(attempt - 1))`; `attempt` 0 treated like 1; saturating, zero base â†’ 0, `max_ms < base_ms` â†’ `max_ms`) and `retry_plan(attempts, base_ms, max_ms) -> Vec<u64>` (delays for attempts `1..=attempts`; `attempts == 0` â†’ empty `Vec`).
- âœ… **Retryable status + `Retry-After` (`reliability.blood`, pure)** â€” `is_retryable_status(status: u16) -> bool` (true for 408, 429, 500, 502, 503, 504) and `retry_after_seconds(value: str) -> Option<u64>` (integer-seconds `Retry-After`, trims whitespace and accepts leading zeros; HTTP-date, empty, negative, non-numeric or out-of-range â†’ `.None`).
- âœ… **maxlag check (`reliability.blood`, pure)** â€” `maxlag_ok(lag_seconds: i64, maxlag_seconds: i64) -> bool` (`lag <= maxlag`; negative lag is ok).
- âœ… **Multi-site / family helpers (`sites.blood`, pure)** â€” `WikiSite { name, api_base }` + `WikiSite.new()`; `wikipedia(lang) -> WikiSite` (trims `lang`, `https://<lang>.wikipedia.org/w/api.php`), `wikidata()`, `commons()`, `metawiki()`.
- âœ… **API endpoint from page URL (`sites.blood`, pure)** â€” `api_base_from_page_url(url) -> str`: `https://test.wikipedia.org/wiki/Main_Page` â†’ `https://test.wikipedia.org/w/api.php`; strips the query from `/w/api.php` URLs; `//host/...` becomes `https://host/...`; schemeless input is returned unchanged.
- âœ… **Use with `Wiki.LiveAt`** â€” `provide { wikibot.blood.Wiki.LiveAt(site.api_base, user_agent, token) }` targets a site without reading `WIKI_API_BASE`.
- âœ… **Docs** â€” README ("Reliability & scale (v0.9)"), SKILL and ROADMAP updated; `WikiSite` listed in models; version bumped to `0.9.0` in both `package.blood` files; dependency tag examples use `v0.9.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/0.9.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- âœ… **Tests** â€” `reliability_tests.blood` (26 tests) and `sites_tests.blood` (15 tests), both pure with no fake layer; full suite 322 picked / 322 pass at v0.9 release (391 picked / 391 pass at v1.0) under `blood test --engine vm`.
- â¬œ Wire retries / backoff / `maxlag` into `Wiki.Live` (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ Throttling / rate limiter (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ User-config-style configuration + logging (still planned â€” carried into v1.0 post-1.0 backlog)
- â¬œ Richer error taxonomy: `SpamblacklistError`, `CaptchaError`, readonly, rate limit (still planned â€” carried into v1.0 post-1.0 backlog)

**Acceptance:** pure retry/backoff/Retry-After/maxlag helpers and site/family helpers work with tests; wiring them into `Wiki.Live`, throttling, config/logging and the expanded error taxonomy remain for a later milestone. ðŸŸ¡

---

## v1.0.0 â€” Parity & polish (shipped, partial â€” current)

Goal: round out the pywikibot-alike surface with pure offline helpers, Wikisource ProofreadPage title helpers and SPARQL, and finish docs, skill and tests.

- âœ… **Hashing & simhash (`hashing.blood`, pure)** â€” `fnv1a64(text) -> u64` (FNV-1a 64; `"hello"` = 11831194018420276491 / `0xa430d84680aabd0b`; `""` = 14695981039346656037), `tokenize(text) -> Vec<str>` (ASCII whitespace, case preserved), `simhash64(text) -> u64` (empty â†’ `0`; single token = `fnv1a64(token)`; tokens weighted Â±1), `hamming_distance(a, b) -> u64`, `is_near_duplicate(a, b, max_distance) -> bool`.
- âœ… **Dump reading (`dump.blood`, pure)** â€” `DumpPage { pageid: u64, ns: u64, title: str, text: str }` + `DumpPage.new()`, `xml_unescape(text) -> str`, `parse_dump(xml) -> Vec<DumpPage>`, `dump_titles(xml) -> Vec<str>`. Limitations: lightweight scanner, not full XML; basic entities only (`&lt;`, `&gt;`, `&quot;`, `&apos;`, `&#039;`, `&amp;`).
- âœ… **Timestamps (`timestamps.blood`, pure)** â€” `rfc3339_valid(value) -> bool`, `rfc3339_normalize(value) -> Option<str>`, `rfc3339_year(value) -> Option<u64>`, `rfc3339_date(value) -> Option<str>` (shape only, not calendar validation), `mediawiki_timestamp_valid(value) -> bool` (valid RFC 3339 ending in `"Z"`).
- âœ… **ProofreadPage helpers (`proofread.blood`, pure, Wikisource)** â€” `index_title(index) -> str` (`"Index:" + index`), `page_title(index, page: u64) -> str` (`"Page:<index>/<page>"`), `is_proofread_page(title) -> bool`, `proofread_page_number(title) -> Option<u64>`, `proofread_index_of(title) -> Option<str>`.
- âœ… **SPARQL service (`sparql.blood`)** â€” `service Sparql default Sparql.Live { fn query(query: str) -> str fails { WikiError } }`; `layer Sparql.Live(endpoint: str): Sparql needs { http.Client } fails { WikiError }` (GET `${endpoint}?query=<encoded>&format=json`, `Accept: application/sparql-results+json`, `User-Agent: DEFAULT_USER_AGENT`); `layer Sparql.Fake` (fails `ApiError { code: "no-fixture", .. }`); structs `SparqlResponse`, `SparqlResults`; `sparql_bindings(json) -> Vec<Map<str, str>> fails { std.json.Bad }`; `sparql_select(query) -> Vec<Map<str, str>> needs { Sparql } fails { WikiError, std.json.Bad }`.
- âœ… **Docs, skill, examples** â€” README ("v1.0 polish": Hashing & simhash, Dump reading, Timestamps, ProofreadPage, SPARQL), SKILL and ROADMAP updated; `DumpPage` (plus `SparqlResponse` / `SparqlResults`) listed in models; version bumped to `1.0.0` in both `package.blood` files; dependency tag examples use `v1.0.0`; `DEFAULT_USER_AGENT` is `wikibot.blood/1.0.0 (https://github.com/ItsNyoty/wikibot.blood)`.
- âœ… **Tests** â€” `hashing_tests.blood` (22), `dump_tests.blood` (17), `timestamps_tests.blood` (13) and `proofread_tests.blood` (9) are pure with no fake layer; `sparql_tests.blood` (6) uses `Wiki.SparqlTestFake` (a canned `Sparql` layer, no network); full suite 391 picked / 391 pass under `blood test --engine vm`. Native engine coverage still depends on Clang + MSVC on the host.

**Post-1.0 backlog (roll-up â€” 18 feature items + 37 OAuth grant documentation items = 55 open items):**

- â¬œ Files & Commons (4, from v0.7): chunked upload; upload stash; image rotation (`action=rotate`); full multipart upload/overwrite beyond `upload_from_url`'s `ignorewarnings` flag.
- â¬œ Wikidata (6, from v0.8): claims (add/remove/change), qualifiers, references, ranks; Lexeme/Form/Sense; `Item`/`Property` entity models. (SPARQL is **not** here â€” it shipped in v1.0 as `sparql.blood`.)
- â¬œ Reliability & scale (4, from v0.9): wiring retry/backoff/`maxlag` into `Wiki.Live`; throttling/rate limiting; user-config-style configuration + logging; richer error taxonomy (`SpamblacklistError`, `CaptchaError`, readonly, rate limit).
- â¬œ Auth & session (4, from v0.4): automatic OAuth 1.0a signing in `Wiki.Live` (builder `oauth1_header` exists); `authmanagerinfo` token type; automatic re-login / retry on auth failure; cross-wiki / CentralAuth notes.
- â¬œ OAuth grant coverage & documentation (37, from v0.4 "OAuth grants (scopes)"): document and cover each of the 37 grants â€” Read & basic (5), Editing (8), Files (2), Patrol & moderation (10), Account & misc (6), Global & advanced (6). All 37 are â¬œ in the v0.4.0 section below.

**Acceptance:** pure hashing/simhash, dump, timestamp and ProofreadPage helpers, the `Sparql` service and updated docs/skill/tests ship; the 18 remaining feature items (v0.7â€“v0.9 gaps + v0.4 auth items) and 37 OAuth grant documentation items stay tracked as post-1.0 work. ðŸŸ¡

---

## Cross-cutting (every milestone)

- **Docs**: update `README.md`, the wiki, and `skills/wikibot-blood/SKILL.md` with each new action.
- **Tests**: add `Wiki.Fake` canned responses + pure-function tests; keep `blood check` / `blood lint` green (0 findings).
- **Errors**: every new failing path maps to a `WikiError` variant; avoid leaking raw `std.json.Bad` where avoidable.
- **Verification gate**: `blood check`, `blood lint`, `blood test --engine vm` (native when Clang is available).

## Constraints / notes

- Blood is pre-alpha (0.0.28): expect syntax churn; pin `toolchain` in `package.blood`.
- Windows native tests need Clang + MSVC; VM is the fallback (all 391 tests pass under `blood test --engine vm`; the earlier two `page_content` failures were a malformed fake fixture and were fixed).
- Building on the library: Blood has no `import`/`use`; consumers declare the `Dep` + grants, provide a `Wiki` layer, and prefix every library item with `wikibot.blood.`. Wrappers, own packages on top, custom `Wiki` layers and model wrappers are documented in README and SKILL ("Building on wikibot.blood").
- Focus on the library; do not copy pywikibot's `scripts/` bot layer â€” offer examples instead.
