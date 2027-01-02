---
name: wikibot-blood
description: Build, change, test or debug a MediaWiki bot with wikibot.blood, the pywikibot-alike client framework for the Blood language. Use when a task touches `wikibot.blood.page_content`, `wikibot.blood.edit_page_with`, `wikibot.blood.EditOptions`, `wikibot.blood.page_info`, `wikibot.blood.page_revisions`, `wikibot.blood.diff_revisions`, `wikibot.blood.search`, `wikibot.blood.allpages`, `wikibot.blood.recent_changes`, `wikibot.blood.category_members`, `wikibot.blood.delete_page`, `wikibot.blood.move_page`, `wikibot.blood.protect_page`, `wikibot.blood.patrol_page`, `wikibot.blood.purge_page`, `wikibot.blood.user_details`, `wikibot.blood.block_user`, `wikibot.blood.watchlist`, `wikibot.blood.parse_links`, `wikibot.blood.parse_categories`, `wikibot.blood.parse_templates`, `wikibot.blood.parse_parameters`, `wikibot.blood.parse_sections`, `wikibot.blood.extract_section`, `wikibot.blood.replace_section`, `wikibot.blood.substitute`, `wikibot.blood.cosmetic_changes`, `wikibot.blood.line_diff`, `wikibot.blood.file_info`, `wikibot.blood.file_history`, `wikibot.blood.file_url`, `wikibot.blood.upload_from_url`, `wikibot.blood.file_usage`, `wikibot.blood.wd_labels`, `wikibot.blood.wd_descriptions`, `wikibot.blood.wd_aliases`, `wikibot.blood.wd_sitelinks`, `wikibot.blood.wd_set_label`, `wikibot.blood.wd_set_description`, `wikibot.blood.Label`, `wikibot.blood.Description`, `wikibot.blood.Alias`, `wikibot.blood.Sitelink`, `wikibot.blood.Wiki`, `wikibot.blood.WikiError`, `wikibot.blood.Wiki.Fake`, `wikibot.blood.UserInfo`, `wikibot.blood.UserDetails`, `wikibot.blood.ProtectSpec`, `wikibot.blood.Link`, `wikibot.blood.Template`, `wikibot.blood.Category`, `wikibot.blood.Section`, `wikibot.blood.Parameter`, `wikibot.blood.DiffLine`, `wikibot.blood.FileInfo`, `wikibot.blood.FileRevision`, `wikibot.blood.retry_delay_ms`, `wikibot.blood.retry_plan`, `wikibot.blood.is_retryable_status`, `wikibot.blood.retry_after_seconds`, `wikibot.blood.maxlag_ok`, `wikibot.blood.WikiSite`, `wikibot.blood.wikipedia`, `wikibot.blood.wikidata`, `wikibot.blood.commons`, `wikibot.blood.metawiki`, `wikibot.blood.api_base_from_page_url`, `wikibot.blood.fnv1a64`, `wikibot.blood.tokenize`, `wikibot.blood.simhash64`, `wikibot.blood.hamming_distance`, `wikibot.blood.is_near_duplicate`, `wikibot.blood.DumpPage`, `wikibot.blood.xml_unescape`, `wikibot.blood.parse_dump`, `wikibot.blood.dump_titles`, `wikibot.blood.rfc3339_valid`, `wikibot.blood.rfc3339_normalize`, `wikibot.blood.rfc3339_year`, `wikibot.blood.rfc3339_date`, `wikibot.blood.mediawiki_timestamp_valid`, `wikibot.blood.index_title`, `wikibot.blood.page_title`, `wikibot.blood.is_proofread_page`, `wikibot.blood.proofread_page_number`, `wikibot.blood.proofread_index_of`, `wikibot.blood.Sparql`, `wikibot.blood.Sparql.Live`, `wikibot.blood.Sparql.Fake`, `wikibot.blood.sparql_select`, `wikibot.blood.sparql_bindings`, `wikibot.blood.SparqlResponse`, `wikibot.blood.SparqlResults`, `wikibot.blood.login_2fa`, `wikibot.blood.new_cookie_jar`, `wikibot.blood.token`, `wikibot.blood.oauth1_header` or `wikibot.blood.oauth2_header`, `wikibot.blood.authmanagerinfo_token`, `wikibot.blood.oauth1_signing_params`, `wikibot.blood.oauth1_signed_header`, `wikibot.blood.Wiki.AutoRelogin`, `wikibot.blood.Wiki.Throttled`, `wikibot.blood.Wiki.LiveConfig`, `wikibot.blood.Upload.Live`, `wikibot.blood.Upload.LiveAt`, `wikibot.blood.Upload.Fake`, `wikibot.blood.StashUpload`, `wikibot.blood.rotate_file`, `wikibot.blood.stash_upload`, `wikibot.blood.upload_chunk`, `wikibot.blood.commit_stashed_upload`, `wikibot.blood.upload_file`, `wikibot.blood.overwrite_file`, `wikibot.blood.upload_file_chunked`, `wikibot.blood.Item`, `wikibot.blood.Property`, `wikibot.blood.wd_item`, `wikibot.blood.wd_property`, `wikibot.blood.Claim`, `wikibot.blood.SnakSpec`, `wikibot.blood.QualifierPatch`, `wikibot.blood.ReferencePatch`, `wikibot.blood.wd_get_claims`, `wikibot.blood.wd_add_claim`, `wikibot.blood.wd_set_claim_rank`, `wikibot.blood.Lexeme`, `wikibot.blood.Form`, `wikibot.blood.Sense`, `wikibot.blood.wd_lexeme`, `wikibot.blood.wd_lexeme_lemmas`, `wikibot.blood.OAuthGrant`, `wikibot.blood.oauth_grants`, `wikibot.blood.oauth_grant`, `wikibot.blood.should_retry_api_code`, `wikibot.blood.retry_delay_with_after`, `wikibot.blood.maxlag_params`, `wikibot.blood.WikiConfig`, `wikibot.blood.config_from_pairs`, `wikibot.blood.config_from_env`, `wikibot.blood.log_line`, `wikibot.blood.RateLimiter`, `wikibot.blood.new_rate_limiter`, `wikibot.blood.WikiError.ReadOnly`, `wikibot.blood.WikiError.SpamblacklistError`.
---

# wikibot.blood

A MediaWiki client framework for [Blood](https://github.com/anomalyco/blood), inspired by pywikibot. Read, create and edit pages on any MediaWiki site, with a fake layer so you can test without a real wiki or an account.

Blood is early pre-alpha (no backward compatibility before 1.0). Use `wikibot.blood` for learning, experiments and personal bots.

## The loop

```sh
blood check                                # types, ownership, and the wiki commands
blood test --engine vm                     # runs without a real wiki (native engine needs Clang)
blood lint                                 # style and naming
```

Tests provide `Wiki.TestFake` / `wikibot.blood.Wiki.Fake` (an in-memory fake that returns canned MediaWiki JSON), so no network and no account are needed; the v0.3 list tests use their own fakes (`Wiki.QueryFake`, `Wiki.QueryEmptyRandomFake`, `Wiki.PropsFake`, `Wiki.FeedFake`, `Wiki.GraphFake`), `rest_tests.blood` defines `Wiki.TestFake`, `core_tests.blood` has no `Wiki` layer (pure model/decoder tests), and `v02_tests.blood` uses `Wiki.V02Fake`; the v0.4 tests add `Wiki.TokensFake` / `Wiki.TokensAnonFake` (`tokens_tests.blood`), `Wiki.AuthUserFake` / `Wiki.AuthAnonFake` / `Wiki.AuthBlockedFake` / `Wiki.AuthNoUserinfoFake` / `Wiki.AuthEmptyQueryFake` / `Wiki.AuthLoginFake` (`auth_tests.blood`), the pure `oauth_tests.blood`, and `service_tests.blood` (the default `Wiki.Fake` fixtures). The v0.5 tests add `Wiki.PageActionFake` / `Wiki.PageActionMoveCheckFake` (`page_actions_tests.blood`), `Wiki.UsersFake` / `Wiki.UsersStaleTokenFake` (`users_tests.blood`) and `Wiki.WatchFake` (`watchlist_tests.blood`). The v0.6 tests are pure string tests with no `Wiki` layer: `wikitext_tests.blood` (52 tests) and `wikitext_ops_tests.blood` (44 tests). The v0.7 tests use `Wiki.FilesFake` plus `Upload.FilesTestFake` (`files_tests.blood`, 24 tests) and `Upload.Fake` (`upload_tests.blood`, 5 tests, pure multipart-body helpers). The v0.8 tests use `Wiki.WikidataFake` (`wikidata_tests.blood`, 16 tests), and the completed Wikidata suites add `Wiki.ClaimsFake` (`wikidata_claims_tests.blood`, 12 tests) and `Wiki.LexemeFake` (`wikidata_lexemes_tests.blood`, 6 tests). The v0.9 tests are pure (no `Wiki` layer): `reliability_tests.blood` (41 tests) and `sites_tests.blood` (15 tests). The completed reliability/config suites are pure: `config_tests.blood` (20 tests, with `std.sys.Env` test layers `ConfigTestEnvOAuth` / `ConfigTestEnvPartial` for `config_from_env`), `logging_tests.blood` (15 tests), `throttle_tests.blood` (8 tests), `relogin_tests.blood` (9 tests) and `grants_tests.blood` (16 tests, OAuth grant catalogue). The v1.0 tests add pure offline suites with no `Wiki` layer or fake — `hashing_tests.blood` (22 tests), `dump_tests.blood` (17 tests), `timestamps_tests.blood` (13 tests) and `proofread_tests.blood` (9 tests) — plus `sparql_tests.blood` (6 tests), which provides `Wiki.SparqlTestFake` (a canned `Sparql` layer, no network). `oauth_tests.blood` now has 16 tests, `tokens_tests.blood` 11, `auth_tests.blood` 21 and `service_tests.blood` 9. Production provides `Wiki.Live` (real HTTP to the wiki API, environment-configured), `Wiki.LiveConfig(config)` (explicit config, no env reads) or `Wiki.LiveAt` (explicit config, no env reads), plus `Upload.Live` / `Upload.LiveAt` for multipart uploads. At v1.0, `blood test --engine vm` picks 526 tests: all 526 pass.

## A new bot

`blood new mywiki`, then replace `package.blood` and run `blood pkg lock`. `http` is a direct dependency because the code names `http.ClientFetch` / `http.DnsLookup` in `provide`; do not add a separate `via: ["wikibot.blood", "http"]` grant (a direct dependency's authority stays on its `Dep` edge):

```rust
Package {
    name: "mywiki"
    version: "0.1.0"
    toolchain: "0.0.28"
    entry: "mywiki.main"
    deps: [
        Dep {
            name: "wikibot.blood"
            source: .Git { url: "https://github.com/ItsNyoty/wikibot.blood", tag: "v1.1.0", path: "wikibot" }
            caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls", source: .Blood, caps: [.Fs] }
        Dep { name: "tls.awslc", source: .Blood, allow_ffi: true, caps: [.Fs, .Random] }
    ]
    grants: [
        Grant { source: .Blood, via: ["wikibot.blood", "http", "schedule"], caps: [.Clock] }
        Grant { source: .Blood, via: ["wikibot.blood", "http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Keep `toolchain`: another Blood may refuse this version of the library. Point the client at another wiki with the `WIKI_API_BASE` environment variable (defaults to English Wikipedia). `Wiki.Live` sends `User-Agent: wikibot.blood/1.1.0 (https://github.com/ItsNyoty/wikibot.blood)`; override it with `WIKI_USER_AGENT` (name, version and contact, as Wikimedia's User-Agent policy asks). `Wiki.Live` treats exported-but-empty `WIKI_*` variables as unset, so `WIKI_ACCESS_TOKEN=` does not break requests. `Wiki.Live` reads everything through `config_from_env()` on each request (see "Reliability, config, logging and throttling" below):

- **Auth:** all four `WIKI_OAUTH1_CONSUMER_KEY`, `WIKI_OAUTH1_CONSUMER_SECRET`, `WIKI_OAUTH1_ACCESS_TOKEN`, `WIKI_OAUTH1_ACCESS_TOKEN_SECRET` → every GET/POST is signed with OAuth 1.0a (fresh nonce + timestamp per attempt, wins over bearer); some-but-not-all → fails `WikiError.ApiError { code: "bad-oauth1-config", .. }`; none → `WIKI_ACCESS_TOKEN` as `Authorization: Bearer` when non-empty; otherwise anonymous.
- **Canonical API base URL:** OAuth 1.0a signs `api_base` as given, so use lowercase scheme/host and omit default ports (`https://en.wikipedia.org/w/api.php`) for signatures to verify per RFC 5849.
- **Retries / maxlag / throttle:** `WIKI_MAX_RETRIES` (default 2, 0 disables), `WIKI_RETRY_BASE_MS` (500), `WIKI_RETRY_MAX_MS` (30000), `WIKI_MAXLAG` (0 = off), `WIKI_MIN_INTERVAL_MS` (0 = off). Invalid/empty numbers fall back to defaults. `WIKI_LOG` is parsed by the shared config but ignored by `Wiki.Live`.

For explicit configuration without env reads, provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer: Option<str>)` — it needs only `http.Client` (no `std.sys.Env`, no `Clock`/`Random`), sends `Authorization: Bearer <bearer>` when `bearer` is `.Some(token)`, and is deliberately Bearer-only and one-shot (no OAuth 1.0a, retries, maxlag, throttling or logging). `wikibot.blood.Wiki.LiveConfig(config)` takes a `WikiConfig`, never reads `std.sys.Env`, and honors OAuth 1.0a / bearer, retries, maxlag, `min_interval_ms` and config-driven logging (to stderr). Multipart uploads use a separate `Upload` service: `Upload.Live` (env-configured, Bearer-only, no OAuth 1.0a/retries/throttle/logging), `Upload.LiveAt(api_base, user_agent, bearer)` (explicit, Bearer-only) or `Upload.Fake`.

Blood has no imports, so in your own package every library item is prefixed with the package name: `wikibot.blood.page_content(...)`, `wikibot.blood.EditOptions.new()`, `wikibot.blood.Wiki.Live` / `wikibot.blood.Wiki.LiveAt` / `wikibot.blood.Wiki.LiveConfig` / `wikibot.blood.Wiki.Fake`, `wikibot.blood.Upload.Live` / `wikibot.blood.Upload.LiveAt` / `wikibot.blood.Upload.Fake`, `wikibot.blood.WikiError`. The examples below already use that form. Prose sometimes uses the short name (`Wiki.Live`, `Upload.Live`, `WikiError`) for readability; in code always write the `wikibot.blood.` prefix.

## Building on wikibot.blood

Blood has no `import` or `use` statements. "Importing" the framework means: declare the `Dep` on `wikibot.blood` in `package.blood` (plus the matching `grants`), provide a `Wiki` layer (`wikibot.blood.Wiki.Live` in production, `wikibot.blood.Wiki.Fake` in tests, or your own), and write the package namespace `wikibot.blood.` in front of every item. `namespace` only organizes your own items — it is **not** an alias for a dependency; `namespace wikibot.blood` in your own file does not expose the library's names.

**1. Thin wrapper functions in your own namespace** — short, task-shaped names that keep `needs { wikibot.blood.Wiki }` and forward the same errors:

```rust
namespace mybot.wiki

pub fn read(title: str) -> str needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError } {
    let c = wikibot.blood.page_content(title) ?
    c.text
}
```

Callers write `mybot.wiki.read("Main Page")` and still provide a `Wiki` layer.

**2. Your own package on top** — make `mybot.wiki` a package depending on `wikibot.blood` that exposes higher-level helpers. Consumers depend on your package and call `mybot.wiki.*`; if they also want raw access they add a direct `Dep` on `wikibot.blood` (dependencies are not re-exported).

**3. Substituting behavior** — implement your own layer `layer MyCachedWiki: wikibot.blood.Wiki { ... }` (caching, logging, rate limiting, or a canned fake) and `provide { MyCachedWiki }`; or use the shipped `wikibot.blood.Wiki.Live`, `wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer)`, `wikibot.blood.Wiki.LiveConfig(config)`, `wikibot.blood.Wiki.Fake`, and the forwarding layers `wikibot.blood.Wiki.AutoRelogin(method)` (re-login and retry once on auth failure) and `wikibot.blood.Wiki.Throttled(limiter)` (shared sliding rate limiter). Multipart uploads use a second effect service, `wikibot.blood.Upload`, with `Upload.Live`, `Upload.LiveAt(api_base, user_agent, bearer)` and `Upload.Fake`; the multipart upload functions need `{ wikibot.blood.Wiki, wikibot.blood.Upload }`:

```rust
layer MyCachedWiki: wikibot.blood.Wiki {
    fn request(action: str, params: Vec<(str, str)>) -> wikibot.blood.ApiResponse fails { wikibot.blood.WikiError } {
        // cache/log/fake GET responses
    }
    fn request_post(action: str, params: Vec<(str, str)>) -> wikibot.blood.ApiResponse fails { wikibot.blood.WikiError } {
        // cache/log/fake POST responses
    }
}

provide { MyCachedWiki } {
    let content = mybot.wiki.read("Main Page") ?
}
```

**4. Higher-level models** — `Page` is a plain data model; wrap it in your own struct + methods that call library functions:

```rust
namespace mybot.wiki

pub struct Article {
    pub page: wikibot.blood.Page,
}

pub fn Article.text(a: Article) -> str needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError } {
    let c = wikibot.blood.page_content(a.page.title) ?
    c.text
}
```

## Read, create and edit

**v1.1.0 single-error model:** every API helper fails with `WikiError` only. `decode_body` maps malformed/shape-mismatched JSON (`std.json.Bad`) to `WikiError.JsonError { message }`, so `try { wikibot.blood.page_content("Title") ? }` yields `Result<PageContent, WikiError>` and `catch`/`match` arms only need `WikiError` variants (a breaking change from 1.0.0, which also exposed `std.json.Bad`).

```rust
namespace mywiki

/// Fetch the wikitext of "Blood" and print it.
pub fn main() -> u8 fails { wikibot.blood.WikiError, std.sys.IoError } {
    provide { wikibot.blood.Wiki.Live, http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys } {
        let content = wikibot.blood.page_content("Blood") ?
        std.sys.Stdio.write_out(std.bytes.of_str(content.text)) ?
    }
    0
}
```

| You want to... | Write |
|---|---|
| Read a page's wikitext | `wikibot.blood.page_content("Title")` → `wikibot.blood.PageContent { pageid, title, revid, text }` |
| Edit an existing page | `wikibot.blood.edit_page("Title", "new text", "fix typo")` |
| Edit with options (minor, bot, watch, section, sectiontitle, baserevid) | `wikibot.blood.edit_page_with("Title", "text", options)` → `wikibot.blood.EditOutcome` |
| Create a new page | `wikibot.blood.create_page("Title", "text", "new page")` (fails if the title exists) |
| Create with options | `wikibot.blood.create_page_with("Title", "text", options)` → `wikibot.blood.EditOutcome` |
| Check whether a page exists / is a redirect / its size | `wikibot.blood.page_info("Title")` → `wikibot.blood.PageInfo` |
| List a page's recent revisions | `wikibot.blood.page_revisions("Title", 10)` → `Vec<Revision>` (newest first) |
| Diff two revisions | `wikibot.blood.diff_revisions(from_revid, to_revid)` → HTML diff `str` |
| Search the wiki | `wikibot.blood.search("query", 10)` → `Vec<SearchResult>` |
| Suggest titles for a prefix | `wikibot.blood.prefixsearch("Blo", 10)` → `Vec<SearchSuggestion>` |
| List pages by prefix | `wikibot.blood.allpages("Blood", 10)` → `Vec<Page>` |
| Get one random page | `wikibot.blood.random_page()` → `wikibot.blood.Page` (fails `PageNotFound` if none) |
| Look up info for many titles | `wikibot.blood.page_info_many(titles)` → `Vec<PageInfo>` (batches of 50) |
| Read page props / langlinks / extlinks / coordinates | `wikibot.blood.page_props("Title")`, `wikibot.blood.langlinks("Title")`, `wikibot.blood.extlinks("Title")`, `wikibot.blood.coordinates("Title")` |
| Watch recent changes / new pages / logs | `wikibot.blood.recent_changes(10)`, `wikibot.blood.new_pages(10)`, `wikibot.blood.log_events(10)` |
| List a user's contributions | `wikibot.blood.user_contribs("Alice", 10)` → `Vec<Contribution>` |
| List category members / template transclusions | `wikibot.blood.category_members("Category:Science", 10)`, `wikibot.blood.embedded_in("Template:Stub", 10)` |
| List backlinks / links here / file usage | `wikibot.blood.backlinks("Title", 10)`, `wikibot.blood.links_here("Title", 10)`, `wikibot.blood.image_usage("File:Example.png", 10)` |
| Combine two page lists | `wikibot.blood.intersect_pages(a, b)`, `wikibot.blood.union_pages(a, b)`, `wikibot.blood.filter_pages(pages, keep)` |
| Log in as a user | `wikibot.blood.login(.User { username, password })` |
| Log in as a bot | `wikibot.blood.login(.Bot { username: "User@botname", bot_password })` |
| Log in with a 2FA code | `wikibot.blood.login_2fa(method, "123456")` → `wikibot.blood.LoginResult` |
| Refresh the login token | `wikibot.blood.login_token()` |
| Current user / login check / require login | `wikibot.blood.user_info()` → `wikibot.blood.UserInfo`, `wikibot.blood.is_logged_in()` → `bool`, `wikibot.blood.require_login()` → `wikibot.blood.UserInfo` (fails `NotLoggedIn`) |
| Persist session cookies | `wikibot.blood.new_cookie_jar()` + `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys }`; release with `std.sync.Shared.release_mutex(move jar)` |
| Fetch any token kind | `wikibot.blood.token("csrf")` → `wikibot.blood.EditToken` (valid kinds: `csrf`, `login`, `patrol`, `watch`, `rollback`; fails `InvalidToken` if missing/empty or `+\`) |
| Fetch patrol / watch / rollback tokens | `wikibot.blood.patrol_token()`, `wikibot.blood.watch_token()`, `wikibot.blood.rollback_token()` |
| Fetch an AuthManager info token | `wikibot.blood.authmanagerinfo_token()` → `wikibot.blood.EditToken` (same as `wikibot.blood.token("authmanagerinfo")`) |
| Fetch delete / move / import tokens | `wikibot.blood.delete_token()`, `wikibot.blood.move_token()`, `wikibot.blood.import_token()` — these return the csrf token (MediaWiki has no delete/move/import token types) |
| OAuth 2.0 bearer header / env token | `wikibot.blood.oauth2_header(token)` → `"Bearer <token>"`; set `WIKI_ACCESS_TOKEN` for `Wiki.Live`, or provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, .Some(token))` |
| OAuth 1.0a for `Wiki.Live` | set all four `WIKI_OAUTH1_CONSUMER_KEY`, `WIKI_OAUTH1_CONSUMER_SECRET`, `WIKI_OAUTH1_ACCESS_TOKEN`, `WIKI_OAUTH1_ACCESS_TOKEN_SECRET` (or `WikiConfig.oauth1`) — auto-signed, wins over bearer; partial config fails `bad-oauth1-config` |
| Build an OAuth 1.0a `Authorization` header | `wikibot.blood.oauth1_header(method, url, params, credentials, nonce, timestamp)` → `str`; MediaWiki variant `wikibot.blood.oauth1_signed_header(method, api_base, action, params, credentials, nonce, timestamp)` over `wikibot.blood.oauth1_signing_params(action, params)` |
| Auto re-login on session expiry | provide `wikibot.blood.Wiki.AutoRelogin(.Bot { username, bot_password })` over another `Wiki` layer (needs a cookie jar; retries once) |
| Throttle requests | `wikibot.blood.new_rate_limiter(min_interval_ms)` + provide `wikibot.blood.Wiki.Throttled(limiter)` over another `Wiki` layer |
| Explicit config / logging | `wikibot.blood.Wiki.LiveConfig(config)` with `wikibot.blood.WikiConfig.new()` (or `config_from_pairs` / `config_from_env`) |
| OAuth grants / scopes catalogue | `wikibot.blood.oauth_grants()` → `Vec<wikibot.blood.OAuthGrant>`, `wikibot.blood.oauth_grant("Edit existing pages")`, `wikibot.blood.oauth_grant_by_id("edit-existing-pages")` |
| Inspect a site | `wikibot.blood.site_info()` → `wikibot.blood.SiteInfo` |
| Delete / undelete a page | `wikibot.blood.delete_page(title, reason)`, `wikibot.blood.undelete_page(title, reason)` → `str` (title) |
| Move / rename a page | `wikibot.blood.move_page(title, new_title, reason, redirect)`, `wikibot.blood.rename(title, new_title, reason)` → `str` |
| Protect / unprotect a page | `wikibot.blood.protect_page(title, reason, spec)`, `wikibot.blood.unprotect_page(title, reason)` → `str` |
| Patrol a revision / purge a page | `wikibot.blood.patrol_page(revid)`, `wikibot.blood.purge_page(title)` → `bool` |
| Look up another user's details / groups | `wikibot.blood.user_details(name)` → `wikibot.blood.UserDetails`, `wikibot.blood.user_groups(name)` → `Vec<str>` |
| Block / unblock a user | `wikibot.blood.block_user(user, reason, expiry, anon_only)`, `wikibot.blood.unblock_user(user, reason)` → `bool` |
| Watch / unwatch a page | `wikibot.blood.watch_page(title)`, `wikibot.blood.unwatch_page(title)` → `bool` |
| List watched pages | `wikibot.blood.watchlist(limit)` → `Vec<Page>` |
| Parse links / categories / templates / parameters / sections | `wikibot.blood.parse_links(text)`, `wikibot.blood.parse_categories(text)`, `wikibot.blood.parse_templates(text)`, `wikibot.blood.parse_parameters(text)`, `wikibot.blood.parse_sections(text)` |
| Extract / replace a section | `wikibot.blood.extract_section(text, heading)` → `Option<str>`, `wikibot.blood.replace_section(text, heading, new_body)` → `str` |
| Substitute `{{{parameters}}}` | `wikibot.blood.substitute(text, params)` → `str` |
| Cosmetic cleanup / line diff | `wikibot.blood.cosmetic_changes(text)` → `str`, `wikibot.blood.line_diff(old_text, new_text)` → `Vec<DiffLine>` |
| Get file metadata (url, size, mime, sha1) | `wikibot.blood.file_info("File:Example.jpg")` → `wikibot.blood.FileInfo` |
| List a file's upload history | `wikibot.blood.file_history("File:Example.jpg", 10)` → `Vec<wikibot.blood.FileRevision>` |
| Get a file's direct URL | `wikibot.blood.file_url("File:Example.jpg")` → `str` |
| Upload a file from a URL | `wikibot.blood.upload_from_url("File:Example.jpg", source_url, "comment", false)` → `str` (filename) |
| Upload local bytes (multipart) | `wikibot.blood.upload_file(filename, data, comment, ignore_warnings)` → `str`; `wikibot.blood.overwrite_file(filename, data, comment)` → `str` (needs `Wiki` + `Upload`) |
| Stash / chunk / commit an upload | `wikibot.blood.stash_upload(filename, data, ignore_warnings)` → `wikibot.blood.StashUpload`; `wikibot.blood.upload_chunk(filename, filekey, offset, file_size, data, ignore_warnings)` → `StashUpload`; `wikibot.blood.commit_stashed_upload(filekey, filename, comment, ignore_warnings)` → `str`; `wikibot.blood.upload_file_chunked(filename, data, comment, chunk_size, ignore_warnings)` → `str` |
| Rotate an image | `wikibot.blood.rotate_file(title, rotation, tags)` → `bool` (`action=imagerotate`; `rotation` 90/180/270; core-only, disabled on Wikimedia) |
| List pages using a file (Commons alias) | `wikibot.blood.file_usage("File:Example.jpg", 10)` → `Vec<wikibot.blood.Page>` |
| Read Wikidata labels / descriptions / aliases / sitelinks | `wikibot.blood.wd_labels("Q42")` → `Vec<wikibot.blood.Label>`, `wikibot.blood.wd_descriptions("Q42")` → `Vec<wikibot.blood.Description>`, `wikibot.blood.wd_aliases("Q42")` → `Vec<wikibot.blood.Alias>`, `wikibot.blood.wd_sitelinks("Q42")` → `Vec<wikibot.blood.Sitelink>` |
| Set a Wikidata label / description | `wikibot.blood.wd_set_label("Q42", "en", "Douglas Adams")`, `wikibot.blood.wd_set_description("Q42", "en", "English writer and humorist")` → `bool` |
| Fetch a full Wikidata item / property | `wikibot.blood.wd_item("Q42")` → `Option<wikibot.blood.Item>`, `wikibot.blood.wd_property("P31")` → `Option<wikibot.blood.Property>` |
| Read claims | `wikibot.blood.wd_get_claims("Q42")`, `wikibot.blood.wd_get_claims_for("Q42", "P31")` → `Vec<wikibot.blood.Claim>`; `wikibot.blood.wd_get_claim(claim_id)` → `Option<Claim>` |
| Add / remove / change claims | `wikibot.blood.wd_add_claim(entity, property, snak, summary)` → `str` (GUID); `wikibot.blood.wd_remove_claim(claim_id, summary)`, `wikibot.blood.wd_set_claim_value(claim_id, snak, summary)` → `bool` |
| Qualifiers / references / rank | `wikibot.blood.wd_add_qualifier(claim_id, property, snak, summary)`, `wikibot.blood.wd_set_qualifier(claim_id, patch, summary)`, `wikibot.blood.wd_remove_qualifier(claim_id, qualifier_hash, summary)`, `wikibot.blood.wd_add_reference(claim_id, snaks_json, summary)`, `wikibot.blood.wd_set_reference(claim_id, patch, summary)`, `wikibot.blood.wd_remove_reference(claim_id, reference_hash, summary)`, `wikibot.blood.wd_set_claim_rank(claim_id, rank, summary)` → `bool` |
| Lexemes / forms / senses | `wikibot.blood.wd_lexeme("L1")` → `Option<wikibot.blood.Lexeme>`, `wikibot.blood.wd_form("L1-F1")` → `Option<wikibot.blood.Form>`, `wikibot.blood.wd_sense("L1-S1")` → `Option<wikibot.blood.Sense>`, `wikibot.blood.wd_lexeme_lemmas("L1")`, `wikibot.blood.wd_lexeme_forms("L1")`, `wikibot.blood.wd_lexeme_senses("L1")` |

## Edit options

`edit_page` / `create_page` are thin wrappers with just a summary. For anything more, build `EditOptions` and call `edit_page_with` (or `create_page_with`, which sends `createonly=1`). All four edit helpers send `action=edit` as a form-encoded POST through `Wiki.request_post` (MediaWiki rejects edit over GET; `Wiki.request` is GET only):

```rust
let opts = wikibot.blood.EditOptions.new()
opts.summary = "fix typo"
opts.minor = true
opts.bot = true
opts.watch = .Some(true)        // Some(true)=watch, Some(false)=unwatch, None=leave
// opts.section = .Some("2")    // edit a single section (text is that section's body)
// opts.section = .Some("new")
// opts.sectiontitle = .Some("New section") // title for a new section (with section = Some("new"))
// opts.baserevid = .Some(revid) // detect edit conflicts against this revision
// opts.content_model = .Some("wikitext")
let outcome = wikibot.blood.edit_page_with("Title", "new text", opts) ?
std.sys.Stdio.write_out(std.bytes.of_str("${outcome.newrevid} ${outcome.result}")) ?
```

`EditOutcome` holds `pageid`, `title`, `oldrevid`, `newrevid`, `result` (`"Success"` or `"NoChange"`). `title` is the title returned by the server when present. When MediaWiki reports `{"edit":{"result":"Success","nochange":true,...}}` (same text, no `newrevid`), the library maps it to `result == "NoChange"`; `newrevid` falls back to `oldrevid`, or to `0` only when the response has neither `newrevid` nor `oldrevid`. On a rejected CSRF token (`badtoken`), `edit_page_with` / `create_page_with` fetch a fresh token and retry once. An `editconflict` error becomes `WikiError.EditConflict` (pass `baserevid` to request conflict detection).

## Page info, history and diffs

```rust
let info = wikibot.blood.page_info("Title") ?            // PageInfo { pageid, ns, title, exists, is_redirect, size, lastrevid, contentmodel }
let revs = wikibot.blood.page_revisions("Title", 10) ?   // Vec<Revision>, newest first
let html = wikibot.blood.diff_revisions(100, 101) ?      // HTML diff between revid 100 and revid 101
```

`page_revisions` returns revisions with `revid`, `parentid`, `user`, `timestamp`, `comment`; `diff_revisions` returns the HTML diff body from `action=compare`.

- `page_revisions(title, limit)` clamps `limit` to `1..=500` (MediaWiki's per-request cap for anonymous callers).
- `page_content` and `page_revisions` fail with `WikiError.PageNotFound` for a missing page and `WikiError.InvalidTitle { title }` for an invalid title.
- `page_info` returns `exists: false` for missing or invalid titles (`exists` is true only when `pageid > 0`); `size` prefers MediaWiki's `length` field and falls back to `size`.
- `api_url` percent-encodes query keys and values (`std.url.encode_component`), so titles with `&`, `#`, `+`, spaces or non-ASCII text work.

## Queries and listings

v0.3 adds list/query helpers. The list helpers return a `Vec` (empty on no match), while `random_page()` returns a single `Page`. All declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }`:

```rust
let hits = wikibot.blood.search("blood language", 5) ?            // Vec<SearchResult>
let pages = wikibot.blood.allpages("Blood", 10) ?                  // Vec<Page>, main namespace
let members = wikibot.blood.category_members("Category:Science", 20) ?  // Vec<Page>
let changes = wikibot.blood.recent_changes(10) ?                   // Vec<RecentChange>, newest first
let infos = wikibot.blood.page_info_many(["Foo", "Missing"]) ?     // Vec<PageInfo>, batches of 50
let random = wikibot.blood.random_page() ?                         // Page (fails PageNotFound if none)
let props = wikibot.blood.page_props("Title") ?                    // Vec<PageProp>
let langs = wikibot.blood.langlinks("Title") ?                     // Vec<LangLink>
let links = wikibot.blood.extlinks("Title") ?                      // Vec<ExtLink>
let coords = wikibot.blood.coordinates("Title") ?                  // Vec<Coordinate>
let newpages = wikibot.blood.new_pages(10) ?                       // Vec<NewPage>
let logs = wikibot.blood.log_events(10) ?                          // Vec<LogEvent>
let contribs = wikibot.blood.user_contribs("Alice", 10) ?          // Vec<Contribution>
let embedded = wikibot.blood.embedded_in("Template:Stub", 10) ?    // Vec<Page>
let back = wikibot.blood.backlinks("Title", 10) ?                  // Vec<Page>
let here = wikibot.blood.links_here("Title", 10) ?                 // Vec<Page> (prop=linkshere)
let used = wikibot.blood.image_usage("File:Example.png", 10) ?     // Vec<Page>
```

- **`limit` + continuation:** every list function taking `limit` returns at most `limit` items and follows MediaWiki `continue` across requests automatically. Chunks: search 50, prefixsearch ≤20, most lists 500. Capped at **200 rounds**. `limit == 0` returns an empty `Vec` with **no request**.
- **`page_info_many(titles)`:** batches 50 titles per request joined with `|`; missing/invalid titles come back with `exists: false`. Results are in **API response order** (not guaranteed to match the input order), so match by `title` rather than indexing by input position. `size` is read from `length` only (`length ?? 0`); unlike `page_info`, there is no fallback to `size`.
- **Pure helpers:** `intersect_pages(a, b)` (in `a` order, deduped), `union_pages(a, b)` (deduped by title, first-seen order), `filter_pages(pages, keep)` where `keep: fn(Page) -> bool`. No `Wiki` needed.
- **Paging helpers** (`paging.blood`) for custom list queries: `continue_params(body) -> Option<Vec<(str, str)>>`, `next_params(base, body) -> Option<Vec<(str, str)>>`, `clone_params(params)`. Handles string and numeric continuation values (`sroffset`/`psoffset`) via `std.json.Value`.

## Page management & moderation (v0.5)

v0.5 adds page actions, user administration and watchlist management. Every function below declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }`. Edit-like actions fetch a CSRF token (`edit_token()`) themselves; `patrol_page` uses the patrol token and `watch_page` / `unwatch_page` use the watch token.

### Page actions (`page_actions.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Delete a page | `wikibot.blood.delete_page(title, reason)` | `str` (response title, falling back to `title`) |
| Undelete a page | `wikibot.blood.undelete_page(title, reason)` | `str` (response title, falling back to `title`) |
| Move a page | `wikibot.blood.move_page(title, new_title, reason, redirect)` | `str` (destination title, falling back to `new_title`) |
| Rename (move, no redirect) | `wikibot.blood.rename(title, new_title, reason)` | `str` |
| Protect a page | `wikibot.blood.protect_page(title, reason, spec)` | `str` |
| Unprotect a page | `wikibot.blood.unprotect_page(title, reason)` | `str` |
| Patrol a revision | `wikibot.blood.patrol_page(revid)` | `bool` |
| Purge a page | `wikibot.blood.purge_page(title)` | `bool` |

- `delete_page(title, reason)` — POST `action=delete` with a CSRF token; returns the title reported by the API (falling back to `title`). Missing `delete` object → `WikiError.ApiError { code: "no-delete-result", .. }`.
- `undelete_page(title, reason)` — POST `action=undelete` with a CSRF token; returns the title. Missing `undelete` object → `ApiError { code: "no-undelete-result", .. }`.
- `move_page(title, new_title, reason, redirect)` — POST `action=move` (`from`, `to`, `reason`, CSRF token); sends `noredirect=1` when `redirect` is `false`. Returns the destination title. Missing `move` object → `ApiError { code: "no-move-result", .. }`.
- `rename(title, new_title, reason)` — `move_page(title, new_title, reason, false)`, i.e. a move leaving no redirect.
- `protect_page(title, reason, spec)` — POST `action=protect` (`title`, `protections`, `expiry`, `reason`, CSRF token). `spec` is `wikibot.blood.ProtectSpec { protections, expiry }`, e.g. `ProtectSpec { protections: "edit=sysop|move=sysop", expiry: "infinite" }`. Missing `protect` object → `ApiError { code: "no-protect-result", .. }`.
- `unprotect_page(title, reason)` — `protect_page` with empty protections and infinite expiry (`ProtectSpec { protections: "", expiry: "infinite" }`).
- `patrol_page(revid)` — POST `action=patrol` (`revid`, patrol token from `patrol_token()`); returns `true`. Missing `patrol` object → `ApiError { code: "no-patrol-result", .. }`.
- `purge_page(title)` — GET `action=purge` (`titles=<title>`, no token); returns `true`. Missing `purge` list → `ApiError { code: "no-purge-result", .. }`.

```rust
let deleted = wikibot.blood.delete_page("Sandbox", "cleanup") ?
let moved = wikibot.blood.move_page("Draft", "Article", "promote", true) ?
let renamed = wikibot.blood.rename("Old name", "New name", "rename") ?
let protected = wikibot.blood.protect_page("Main Page", "vandalism", wikibot.blood.ProtectSpec { protections: "edit=sysop|move=sysop", expiry: "infinite" }) ?
let unprotected = wikibot.blood.unprotect_page("Main Page", "no longer needed") ?
let patrolled = wikibot.blood.patrol_page(12345) ?
let purged = wikibot.blood.purge_page("Main Page") ?
```

### Users (`users.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Details about another user | `wikibot.blood.user_details(name)` | `wikibot.blood.UserDetails` |
| A user's groups | `wikibot.blood.user_groups(name)` | `Vec<str>` |
| Block a user | `wikibot.blood.block_user(user, reason, expiry, anon_only)` | `bool` |
| Unblock a user | `wikibot.blood.unblock_user(user, reason)` | `bool` |

- `user_details(name)` — `list=users&usprop=groups|rights|editcount|blockinfo` → `UserDetails { name, id, groups, rights, editcount, blocked }`; `blocked` is true when `blockid > 0` or `blockedby` is present. A missing/empty `query.users` (no `query`, no `users`, or empty list) fails `WikiError.ApiError { code: "no-user", info: "response has no user" }`.
- `user_groups(name)` — convenience wrapper returning `user_details(name).groups`.
- `block_user(user, reason, expiry, anon_only)` — POST `action=block` (`user`, `reason`, `expiry`, CSRF token); adds `anononly=1` only when `anon_only` is `true`. Returns `true`. Missing `block` object → `ApiError { code: "no-block", .. }`.
- `unblock_user(user, reason)` — POST `action=unblock` (`user`, `reason`, CSRF token); returns `true`. Missing `unblock` object → `ApiError { code: "no-unblock", .. }`.

```rust
let details = wikibot.blood.user_details("Alice") ?
// details.name, details.id, details.groups, details.rights, details.editcount, details.blocked
let groups = wikibot.blood.user_groups("Alice") ?
let blocked = wikibot.blood.block_user("192.0.2.1", "vandalism", "24 hours", true) ?
let unblocked = wikibot.blood.unblock_user("192.0.2.1", "appeal accepted") ?
```

### Watchlist (`watchlist.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Watch a page | `wikibot.blood.watch_page(title)` | `bool` |
| Unwatch a page | `wikibot.blood.unwatch_page(title)` | `bool` |
| List watched pages | `wikibot.blood.watchlist(limit)` | `Vec<Page>` |

- `watch_page(title)` — POST `action=watch` (`title`, watch token from `watch_token()`); returns `true`.
- `unwatch_page(title)` — POST `action=watch` (`title`, `unwatch=1`, watch token); returns `true`.
- `watchlist(limit)` — `list=watchlist` (`wlprop=ids|title|flags`, 500 per request), follows continuation via `next_params`, returns at most `limit` `Page` values, caps at 200 rounds, and returns an empty `Vec` with **no request** when `limit == 0`.

```rust
let watched = wikibot.blood.watch_page("Main Page") ?
let unwatched = wikibot.blood.unwatch_page("Main Page") ?
let pages = wikibot.blood.watchlist(50) ?
```

## Wikitext toolkit (v0.6)

v0.6 adds pure wikitext parsing and string helpers in `wikitext.blood` and `wikitext_ops.blood`. **No `Wiki` service, no network, no `needs`/`fails`** — just deterministic functions over strings. Call them on text from `wikibot.blood.page_content("Title").text` or on any string.

### Parsing (`wikitext.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Parse wiki links | `wikibot.blood.parse_links(text)` | `Vec<wikibot.blood.Link>` (`target`, `label`); skips `Category:` / `File:` / `Image:` targets |
| Parse category links | `wikibot.blood.parse_categories(text)` | `Vec<wikibot.blood.Category>` (`name`, `sortkey`) |
| Parse parameter references | `wikibot.blood.parse_parameters(text)` | `Vec<wikibot.blood.Parameter>` (`name`, `default`) |
| Parse template invocations | `wikibot.blood.parse_templates(text)` | `Vec<wikibot.blood.Template>` (`name`, `params: Vec<TemplateParam>`) |
| Parse sections | `wikibot.blood.parse_sections(text)` | `Vec<wikibot.blood.Section>` (`level`, `heading`, `text`) |

- `parse_links`: `Link { target, label }` for `[[Target]]` / `[[Target|Label]]`; label defaults to target. `Category:`, `File:` and `Image:` prefixes matched case-insensitively are skipped.
- `parse_categories`: `Category { name, sortkey }` for `[[Category:Name]]` / `[[Category:Name|SortKey]]`; `sortkey` is `""` without a pipe.
- `parse_parameters`: `Parameter { name, default }` for `{{{name}}}` / `{{{name|default}}}`; `default` is `""` without a pipe.
- `parse_templates`: top-level templates only. Positional params are numbered `"1"`, `"2"`, …; named params keep `k=v`; pipes inside nested templates or `[[links]]` are preserved and nested templates stay verbatim in the parameter value.
- `parse_sections`: headings are 2..6 `=` on each side with matching counts and non-empty trimmed text. `text` is the body lines joined with `"\n"` (heading lines excluded). The introduction before the first heading is a level-0 section with `heading: ""`, included only when non-empty.

```rust
let text = "== History ==\nBorn in [[Paris|the capital]].\n[[Category:Cities|Paris]]\n{{Infobox|name=Blood|1|nested={{X|y}}}}\n{{{author|anon}}}"
let links = wikibot.blood.parse_links(text)        // [{ target: "Paris", label: "the capital" }]
let cats = wikibot.blood.parse_categories(text)    // [{ name: "Cities", sortkey: "Paris" }]
let templates = wikibot.blood.parse_templates(text)
// [{ name: "Infobox", params: [{ name: "name", value: "Blood" }, { name: "1", value: "1" }, { name: "nested", value: "{{X|y}}" }] }]
let params = wikibot.blood.parse_parameters(text)  // [{ name: "author", default: "anon" }]
let sections = wikibot.blood.parse_sections(text)  // [{ level: 2, heading: "History", text: "..." }]
```

**Limitations:** simple scanners, not a full MediaWiki parser. Comments (`<!-- ... -->`), `<nowiki>`, `<pre>` and `<ref>` are not handled (markup inside them is scanned like any text); links inside templates are still reported by `parse_links` / `parse_categories`; unbalanced single braces can confuse nesting; unclosed `[[`, `{{{` and `{{` are ignored.

### Section operations, substitution, cosmetics and diff (`wikitext_ops.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Extract a section body | `wikibot.blood.extract_section(text, heading)` | `Option<str>` |
| Replace or append a section | `wikibot.blood.replace_section(text, heading, new_body)` | `str` |
| Substitute template parameters | `wikibot.blood.substitute(text, params)` | `str` |
| Apply cosmetic normalization | `wikibot.blood.cosmetic_changes(text)` | `str` |
| Line-level diff | `wikibot.blood.line_diff(old_text, new_text)` | `Vec<wikibot.blood.DiffLine>` (`kind`, `text`) |

- `extract_section(text, heading)` — first heading whose trimmed title equals the trimmed `heading`; returns the body up to the next heading of the same or higher level (or end of text), joined with `"\n"`, or `.None` when no heading matches. One trailing empty body line (for example a blank line before the next heading, or the final newline) is dropped.
- `replace_section(text, heading, new_body)` — replaces the existing section body with `new_body`, preserving the heading line's own formatting and everything before/after it. If the heading is absent, makes the text end with a newline and appends `\n== <heading> ==\n\n<new_body>\n`.
- `substitute(text, params)` — replaces `{{{name}}}` / `{{{name|default}}}` left to right. Keys and names are compared trimmed; first matching key wins; unknown with a non-empty default uses the default; unknown without a default is left as-is. Values are not rescanned; `{{...}}` templates are untouched.
- `cosmetic_changes(text)` — trims trailing spaces/tabs per line, normalizes heading spacing (`==Title==` → `== Title ==`, level preserved), collapses 3+ newlines to 2, and ends with exactly one trailing newline (empty/whitespace-only input → `""`).
- `line_diff(old_text, new_text)` — LCS-based (O(m·n)) diff; a trailing newline on either input is ignored. Each `DiffLine` has `kind` (`"same"` | `"del"` | `"add"`) and `text` without its newline; on replacement the `"del"` comes before the `"add"`.

```rust
let page = "== History ==\nOld body\n\n== See also ==\n* [[A]]\n"
let body = wikibot.blood.extract_section(page, "History") ?? ""   // "Old body"
let updated = wikibot.blood.replace_section(page, "History", "New body")
let added = wikibot.blood.replace_section(page, "Notes", "A note")  // appends == Notes == section

let filled = wikibot.blood.substitute("Hello {{{name|world}}}!", [("name", "Blood")])  // "Hello Blood!"
let kept = wikibot.blood.substitute("{{{unknown}}}", [("name", "Blood")])               // "{{{unknown}}}"

let clean = wikibot.blood.cosmetic_changes("==Title==  \n\n\n\ntext  \n\n")  // "== Title ==\n\ntext\n"
let diff = wikibot.blood.line_diff("a\nb\n", "a\nc\n")  // [same "a", del "b", add "c"]
```

## Files & Commons (v0.7)

v0.7 adds file metadata, history, URL, upload-from-URL and usage helpers in `files.blood`; local-byte uploads (multipart, stash, chunks) and image rotation were added on top of the same module plus the `Upload` service in `upload.blood`. Query/form helpers declare `needs { wikibot.blood.Wiki }`; multipart upload helpers declare `needs { wikibot.blood.Wiki, wikibot.blood.Upload }` (noted per function below). All declare `fails { wikibot.blood.WikiError }`. Pass the file title (e.g. `"File:Example.jpg"`).

```rust
let info = wikibot.blood.file_info("File:Example.jpg") ?   // wikibot.blood.FileInfo
// info.title, info.exists, info.url, info.size, info.width, info.height, info.mime, info.sha1
let revs = wikibot.blood.file_history("File:Example.jpg", 10) ?  // Vec<wikibot.blood.FileRevision>
let url = wikibot.blood.file_url("File:Example.jpg") ?           // direct URL ("" if missing)
let uploaded = wikibot.blood.upload_from_url("File:Example.jpg", "https://example.org/example.jpg", "Upload test", false) ?  // filename
let users = wikibot.blood.file_usage("File:Example.jpg", 10) ?   // Vec<wikibot.blood.Page>
```

| You want to... | Write | Returns |
|---|---|---|
| File metadata | `wikibot.blood.file_info("File:Example.jpg")` | `wikibot.blood.FileInfo` |
| File upload history (newest first) | `wikibot.blood.file_history("File:Example.jpg", 10)` | `Vec<wikibot.blood.FileRevision>` |
| Direct file URL | `wikibot.blood.file_url("File:Example.jpg")` | `str` |
| Upload from a URL | `wikibot.blood.upload_from_url("File:Example.jpg", source_url, comment, ignore_warnings)` | `str` (filename) |
| Pages using a file | `wikibot.blood.file_usage("File:Example.jpg", 10)` | `Vec<wikibot.blood.Page>` |

- `file_info(title)` — `prop=imageinfo&iiprop=url|size|mime|sha1`. A missing file returns `exists = false` with default fields (`""` / `0`); `title` falls back to the title you passed when the API omits it.
- `file_history(title, limit)` — `prop=imageinfo&iiprop=timestamp|user|comment|url|size` with `iilimit=50`; follows `iicontinue`, caps at 200 rounds, stops once `limit` revisions are collected, and returns an empty `Vec` with **no request** when `limit == 0`.
- `upload_from_url(filename, source_url, comment, ignore_warnings)` — POSTs `action=upload` with `filename`, `url`, `comment` and a fresh CSRF `token` (`edit_token()`); adds `ignorewarnings=1` **only** when `ignore_warnings` is `true`. Returns the filename on a `Success` result; any other result (e.g. `Warning`) fails `wikibot.blood.WikiError.ApiError { code: "upload-failed", info: <result> }`; a response with no `upload` object fails `ApiError { code: "no-upload-result", .. }`. Uses only `Wiki` (form-encoded POST); unchanged.
- `file_url(title)` — `file_info(title)?.url`; `""` for a missing file.
- `file_usage(file, limit)` — Commons-named alias delegating to `image_usage(file, limit)` (same `Vec<Page>`, `limit` and continuation rules).

### Uploading local bytes: multipart, stash, chunks, rotation

`Wiki.request_post` only sends form-encoded bodies, so binary uploads go through a second effect service, `Upload` (`upload.blood`), which POSTs `multipart/form-data` with form fields plus one binary file part (`Content-Type: application/octet-stream`):

```rust
service Upload default Upload.Live {
    fn post_multipart(action: str, fields: Vec<(str, str)>, file_field: str, filename: str, data: Vec<u8>) -> ApiResponse fails { WikiError };
}
```

**Layers** (separate from `Wiki`; all three are **Bearer-only** — no OAuth 1.0a signing, no retries/backoff, no `maxlag`, no throttling and no logging):

| Layer | Needs | Behaviour |
|---|---|---|
| `wikibot.blood.Upload.Live` | `http.Client`, `std.sys.Env` | Reads `WIKI_API_BASE`, `WIKI_USER_AGENT` and `WIKI_ACCESS_TOKEN` from the environment (empty values count as unset); sends `Authorization: Bearer` when the token is non-empty. Ignores `WIKI_OAUTH1_*`, retry, maxlag, throttle and log variables. |
| `wikibot.blood.Upload.LiveAt(api_base, user_agent, bearer: Option<str>)` | `http.Client` | Explicit config with no env reads; `Some("")` behaves like `None` (no `Authorization` header). |
| `wikibot.blood.Upload.Fake` | none | Always fails `WikiError.ApiError { code: "no-fixture", info: "no multipart fixture for $action" }`; tests define their own `Upload` layer (see `Upload.FilesTestFake` in `files_tests.blood`). |

Live error mapping mirrors `Wiki`: transport errors → `HttpError { status: 0, .. }`, response-read errors → `HttpError { status, body }` with the response status, non-2xx → `HttpError { status, body }`, invalid header → `ApiError { code: "bad-header", .. }`.

**Pure multipart helpers** (`upload.blood`, no service, no `needs`/`fails`):

| You want to... | Write | Returns |
|---|---|---|
| Fixed boundary string | `wikibot.blood.MULTIPART_BOUNDARY` | `str` (`"wikibot-blood-boundary-7MA4YWxkTrZu0gW"`) |
| `Content-Type` header value | `wikibot.blood.multipart_content_type()` | `"multipart/form-data; boundary=wikibot-blood-boundary-7MA4YWxkTrZu0gW"` |
| Build a multipart body | `wikibot.blood.multipart_body(fields, file_field, filename, data)` | `Vec<u8>` |

`multipart_body(fields: Vec<(str, str)>, file_field: str, filename: str, data: Vec<u8>) -> Vec<u8>` writes each form field as its own part in order, then one binary file part named `file_field` with `filename`, and closes with `--<boundary>--\r\n`; the boundary is a fixed constant so bodies are deterministic. In `Content-Disposition` names and filenames, `\` and `"` are backslash-escaped and CR/LF are dropped (no header injection).

**Upload functions** (`files.blood`; all declare `fails { wikibot.blood.WikiError }`, fetch a fresh CSRF token via `edit_token()` for every call):

| You want to... | Write | Needs | Returns |
|---|---|---|---|
| Upload local bytes | `wikibot.blood.upload_file(filename, data: Vec<u8>, comment, ignore_warnings)` | `{ Wiki, Upload }` | `str` (filename) |
| Overwrite/ignore warnings | `wikibot.blood.overwrite_file(filename, data, comment)` | `{ Wiki, Upload }` | `str` (calls `upload_file(..., true)`) |
| Stash a complete upload | `wikibot.blood.stash_upload(filename, data, ignore_warnings)` | `{ Wiki, Upload }` | `wikibot.blood.StashUpload` |
| Send one chunk | `wikibot.blood.upload_chunk(filename, filekey, offset: u64, file_size: u64, data, ignore_warnings: bool)` | `{ Wiki, Upload }` | `StashUpload` |
| Commit a stash / filekey | `wikibot.blood.commit_stashed_upload(filekey, filename, comment, ignore_warnings)` | `Wiki` | `str` (filename) |
| Upload, chunking automatically | `wikibot.blood.upload_file_chunked(filename, data, comment, chunk_size: u64, ignore_warnings)` | `{ Wiki, Upload }` | `str` (filename) |
| Rotate an image | `wikibot.blood.rotate_file(title, rotation: u64, tags)` | `Wiki` | `bool` |

- `wikibot.blood.StashUpload { filekey: str, offset: u64, filename: str, result: str }` — state of a stashed or in-progress chunked upload; `offset` is the next byte offset the server expects; derives `std.Json`, `std.Eq`; has `StashUpload.new()`.
- `upload_file(filename, data, comment, ignore_warnings)` — multipart `action=upload` with fields `filename`, `comment`, `token`, optional `ignorewarnings=1` (only when `ignore_warnings` is `true`), and `data` as the `file` part. Returns the uploaded filename on `Success`; any other result fails `ApiError { code: "upload-failed", info: <result> }`; a response without `upload` fails `ApiError { code: "no-upload-result", .. }`.
- `overwrite_file(filename, data, comment)` — `upload_file(filename, data, comment, true)`: sends `ignorewarnings=1` so an existing file (or other warnings) does not abort the upload.
- `stash_upload(filename, data, ignore_warnings)` — multipart `action=upload` with fields `filename`, `token`, `stash=1`, optional `ignorewarnings=1`, `data` as the `file` part. Does not publish; returns `StashUpload` carrying the server's `filekey`, `offset`, `filename` and `result` (missing fields default to `""` / `0`; `filename` falls back to the argument). Same `upload-failed` / `no-upload-result` errors.
- `upload_chunk(filename, filekey, offset, file_size, data, ignore_warnings)` — multipart `action=upload` with fields `filename`, `token`, `filesize` (total size), `offset`, and `ignorewarnings=1` only when `ignore_warnings` is true; when `filekey` is empty it sends `stash=1` (first chunk, stashing the upload) and otherwise sends `filekey=<filekey>` (continuation). The bytes go in the `chunk` part. MediaWiki returns `result == "Continue"` for non-final chunks and `result == "Success"` for the final chunk; both are accepted and return `StashUpload` with `filekey` falling back to the passed `filekey`, `offset` falling back to `offset + data.len()`, `filename` falling back to the argument, and `result`. Any other result (e.g. `Warning`) fails `upload-failed`; a missing `upload` object fails `no-upload-result`. Non-final chunks must meet MediaWiki's minimum chunk size (`$wgMinUploadChunkSize`, commonly 1024 bytes).
- `commit_stashed_upload(filekey, filename, comment, ignore_warnings)` — form-encoded `Wiki.request_post("upload", ...)` with `filename`, `filekey`, `comment`, `token`, optional `ignorewarnings=1`. Returns the uploaded filename on `Success`; same `upload-failed` / `no-upload-result` errors.
- `upload_file_chunked(filename, data, comment, chunk_size, ignore_warnings)` — `chunk_size == 0` fails `ApiError { code: "bad-chunk-size", .. }` before any request. When `data.len() <= chunk_size` it is a single direct `upload_file(...)`. Otherwise it sends chunks from offset `0` in order (`upload_chunk` with empty `filekey` first, then with the returned `filekey`), forwarding `ignore_warnings` to each chunk, accepting `Continue` for non-final chunks and `Success` for the final chunk, advancing the local offset by each chunk's length (not the server-reported offset), then commits with `commit_stashed_upload(filekey, filename, comment, ignore_warnings)`. Fails `ApiError { code: "no-filekey", .. }` when no `filekey` has been returned yet (for example the first chunk response has none), and `upload-failed` when a chunk returns another result (e.g. `Warning`) or the commit returns a non-`Success` result.
- `rotate_file(title, rotation, tags)` — POST `action=imagerotate` with `titles`, `rotation`, a fresh CSRF token, and `tags` only when non-empty. `rotation` must be `90`, `180` or `270`; any other value fails `ApiError { code: "bad-rotation", info: "rotation must be 90, 180 or 270" }` before any request. Returns `true` when the first `imagerotate` entry has `result == "Success"`; another/empty result fails `ApiError { code: "rotate-failed", info: <result or "Failure"> }`, and a missing or empty `imagerotate` list fails `ApiError { code: "no-rotate-result", .. }`. MediaWiki core provides `imagerotate`, but the module is disabled on Wikimedia wikis, so this only works where it is enabled.

```rust
// Multipart functions need BOTH layers. Reuse the layers from "A new bot" /
// "Read, create and edit" and add Upload.Live (or Upload.LiveAt / a test layer).
provide { wikibot.blood.Wiki.Live, wikibot.blood.Upload.Live, http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys } {
    let data = std.bytes.of_str("PNG bytes")
    let name = wikibot.blood.upload_file("File:Example.png", data, "upload", false) ?
    // large files: wikibot.blood.upload_file_chunked("File:Big.bin", big, "upload", 4194304, false) ?
    // manual stash: let st = wikibot.blood.stash_upload("File:Example.png", data, true) ?
    // commit: wikibot.blood.commit_stashed_upload(st.filekey, "File:Example.png", "upload", true) ?
}
// stash / chunk / upload_file_chunked live in files.blood but need { Wiki, Upload };
// commit_stashed_upload, rotate_file and upload_from_url need only { Wiki }.
```

A test providing only `Wiki` cannot call `upload_file` / `stash_upload` / `upload_chunk` / `upload_file_chunked` / `overwrite_file`; provide both `wikibot.blood.Wiki.FilesFake` and `wikibot.blood.Upload.FilesTestFake` (as `files_tests.blood` does) or your own pair.

## Wikidata (v0.8)

v0.8 adds Wikidata entity term reads and label/description setters in `wikidata.blood`; full item/property reads, statements/claims (with qualifiers, references and ranks) in `wikidata_claims.blood`, and Lexeme/Form/Sense reads in `wikidata_lexemes.blood` complete the Wikidata surface. Every function declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }`. Call with `Wiki.LiveAt("https://www.wikidata.org/w/api.php", ua, token)` (or `Wiki.LiveConfig` / `config.oauth1` for OAuth 1.0a writes) or set `WIKI_API_BASE` to Wikidata's API URL.

```rust
provide { wikibot.blood.Wiki.LiveAt("https://www.wikidata.org/w/api.php", "mybot/1.0 (me@example.org)", .None), http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys } {
    let labels = wikibot.blood.wd_labels("Q42") ?              // Vec<wikibot.blood.Label>
    let descriptions = wikibot.blood.wd_descriptions("Q42") ?  // Vec<wikibot.blood.Description>
    let aliases = wikibot.blood.wd_aliases("Q42") ?            // Vec<wikibot.blood.Alias>, flattened across languages
    let sitelinks = wikibot.blood.wd_sitelinks("Q42") ?        // Vec<wikibot.blood.Sitelink>
    let ok = wikibot.blood.wd_set_label("Q42", "en", "Douglas Adams") ?
    let ok2 = wikibot.blood.wd_set_description("Q42", "en", "English writer and humorist") ?
}
```

| You want to... | Write | Returns |
|---|---|---|
| Entity labels (all languages) | `wikibot.blood.wd_labels("Q42")` | `Vec<wikibot.blood.Label>` (`lang`, `value`) |
| Entity descriptions (all languages) | `wikibot.blood.wd_descriptions("Q42")` | `Vec<wikibot.blood.Description>` (`lang`, `value`) |
| Entity aliases (flattened across languages) | `wikibot.blood.wd_aliases("Q42")` | `Vec<wikibot.blood.Alias>` (`lang`, `value`) |
| Entity sitelinks | `wikibot.blood.wd_sitelinks("Q42")` | `Vec<wikibot.blood.Sitelink>` (`site`, `title`) |
| Set a label | `wikibot.blood.wd_set_label("Q42", "en", "Douglas Adams")` | `bool` |
| Set a description | `wikibot.blood.wd_set_description("Q42", "en", "English writer and humorist")` | `bool` |
| Full item | `wikibot.blood.wd_item("Q42")` | `Option<wikibot.blood.Item>` (`id`, `labels`, `descriptions`, `aliases`, `sitelinks`) |
| Full property | `wikibot.blood.wd_property("P31")` | `Option<wikibot.blood.Property>` (same plus `datatype`) |

- **Reads** (`GET action=wbgetentities`): `props=labels`, `props=descriptions`, `props=aliases` (flattened across languages), `props=sitelinks` (`site` falls back to the map key). A missing entity returns an empty `Vec`.
- **Entity reads**: `wd_item(id)` fetches `props=labels|descriptions|aliases|sitelinks`; `wd_property(id)` also requests `datatype`. Both return `.None` when the entity is missing from the response (or marked `missing`), and otherwise an entity with every field defaulted (`id` falls back to the argument, `datatype` to `""`).
- **Writes** (`POST action=wbeditentity` with a CSRF token): `wd_set_label` sends `data` JSON `{"labels":{"<lang>":{"language":"<lang>","value":"<value>"}}}`; `wd_set_description` sends the same with `"descriptions"`. Values are JSON-encoded. Empty `lang` fails `WikiError.ApiError { code: "bad-lang", .. }`; a response without an `entity` fails `WikiError.ApiError { code: "no-entity", .. }`. Both return `true` on success.

### Wikidata claims, qualifiers, references and ranks (`wikidata_claims.blood`)

All claim functions declare `needs { Wiki } fails { WikiError }`. Writes fetch a CSRF token with `edit_token()`, append `token`, and send the summary only when non-empty. A write "success" check accepts `success: true`, a positive number, or a non-empty string other than `"0"`; a missing/false `success` fails `ApiError { code: <fail-code>, .. }` (per function below).

| Model | Fields |
|---|---|
| `wikibot.blood.Claim` | `id`, `property`, `rank`, `snaktype`, `value` (JSON-encoded `mainsnak.datavalue.value`, `""` for `novalue`/`somevalue`), `datatype` (`datavalue.type`, `""` if none), `qualifiers_json` (compact JSON object, `"{}"` if absent), `references_json` (compact JSON array, `"[]"` if absent), `raw_json` (complete claim JSON, usable with `wbsetclaim`) |
| `wikibot.blood.SnakSpec` | `snaktype` (`"value"` \| `"novalue"` \| `"somevalue"`), `value_json` (required when `snaktype == "value"`, ignored otherwise) |
| `wikibot.blood.QualifierPatch` | `snakhash` (target qualifier hash), `snaktype` (empty leaves type unchanged), `value_json` (empty sends no `value`) |
| `wikibot.blood.ReferencePatch` | `reference_hash`, `snaks_json` (JSON object mapping property IDs to snak arrays) |

All four models derive `std.Json`, `std.Eq` and have `.new()`.

| You want to... | Write | Returns |
|---|---|---|
| All claims of an entity | `wikibot.blood.wd_get_claims(entity)` | `Vec<wikibot.blood.Claim>` |
| Claims of one property | `wikibot.blood.wd_get_claims_for(entity, property)` | `Vec<Claim>` |
| One claim by GUID | `wikibot.blood.wd_get_claim(claim_id)` | `Option<Claim>` |
| Add a claim | `wikibot.blood.wd_add_claim(entity, property, snak: SnakSpec, summary)` | `str` (new claim GUID) |
| Remove a claim | `wikibot.blood.wd_remove_claim(claim_id, summary)` | `bool` |
| Change the main snak | `wikibot.blood.wd_set_claim_value(claim_id, snak: SnakSpec, summary)` | `bool` |
| Add a qualifier | `wikibot.blood.wd_add_qualifier(claim_id, property, snak: SnakSpec, summary)` | `bool` |
| Update a qualifier | `wikibot.blood.wd_set_qualifier(claim_id, patch: QualifierPatch, summary)` | `bool` |
| Remove a qualifier | `wikibot.blood.wd_remove_qualifier(claim_id, qualifier_hash, summary)` | `bool` |
| Add a reference | `wikibot.blood.wd_add_reference(claim_id, snaks_json, summary)` | `bool` |
| Replace a reference | `wikibot.blood.wd_set_reference(claim_id, patch: ReferencePatch, summary)` | `bool` |
| Remove a reference | `wikibot.blood.wd_remove_reference(claim_id, reference_hash, summary)` | `bool` |
| Set a rank | `wikibot.blood.wd_set_claim_rank(claim_id, rank, summary)` | `bool` |

- **Reads** (`GET action=wbgetclaims`): `wd_get_claims(entity)` sends `entity` + `props=references`; `wd_get_claims_for` adds `property`; `wd_get_claim(claim_id)` sends `claim` + `props=references`. Claims are flattened across properties in map iteration order and accept a single claim object (as well as arrays) and a top-level `claim` field; a missing claim gives an empty `Vec` / `.None`. `Claim.property` falls back to the map key when the main snak omits it.
- **`wd_add_claim(entity, property, snak, summary)`** — POST `action=wbcreateclaim` with `entity`, `snaktype`, `property`, and `value=<snak.value_json>` only when `snaktype == "value"`. Validation before any request: `snaktype` not `value`/`novalue`/`somevalue` → `ApiError { code: "bad-snaktype" }`; `snaktype == "value"` with blank `value_json` → `ApiError { code: "bad-value" }`. A response without a non-empty `claim.id` → `ApiError { code: "no-claim" }`. Returns the GUID.
- **`wd_remove_claim`** — POST `action=wbremoveclaims` with `claim`; fail code `remove-failed`.
- **`wd_set_claim_value(claim_id, snak, summary)`** — POST `action=wbsetclaimvalue` with `claim`, `snaktype`, `value` only for `value`; same `bad-snaktype` / `bad-value` validation; fail code `set-value-failed`.
- **`wd_add_qualifier(claim_id, property, snak, summary)`** — POST `action=wbsetqualifier` with `claim`, `property`, `snaktype`, `value` only for `value`; same validation; fail code `add-qualifier-failed`.
- **`wd_set_qualifier(claim_id, patch, summary)`** — POST `action=wbsetqualifier` with `claim`, `snakhash`; sends `snaktype` only when non-empty (then it must be valid, else `bad-snaktype`) and `value` only when non-empty; fail code `set-qualifier-failed`.
- **`wd_remove_qualifier(claim_id, qualifier_hash, summary)`** — POST `action=wbremovequalifiers` with `claim` and `qualifiers=<qualifier_hash>`; fail code `remove-qualifier-failed`.
- **`wd_add_reference(claim_id, snaks_json, summary)`** — POST `action=wbsetreference` with `statement` and `snaks=<snaks_json>` (JSON object mapping property IDs to snak arrays); fail code `add-reference-failed`.
- **`wd_set_reference(claim_id, patch, summary)`** — POST `action=wbsetreference` with `statement`, `reference=<reference_hash>` and `snaks=<snaks_json>`; fail code `set-reference-failed`.
- **`wd_remove_reference(claim_id, reference_hash, summary)`** — POST `action=wbremovereferences` with `statement` and `references=<reference_hash>`; fail code `remove-reference-failed`.
- **`wd_set_claim_rank(claim_id, rank, summary)`** — `rank` must be `preferred`, `normal` or `deprecated` (else `ApiError { code: "bad-rank" }`). Fetches the claim with `wd_get_claim`, decodes `raw_json`, replaces (or adds) its `rank` field while preserving mainsnak, qualifiers and references, and POSTs `action=wbsetclaim` with `claim=<updated JSON>`. Missing claim → `ApiError { code: "no-claim", info: "claim not found" }`; failed/absent `success` → `ApiError { code: "set-rank-failed" }`.

```rust
let snak = wikibot.blood.SnakSpec { snaktype: "value", value_json: r#"{"entity-type":"item","numeric-id":5,"id":"Q5"}"# }
// or: let snak = wikibot.blood.SnakSpec.new(); snak.snaktype = "value"; snak.value_json = "..."
let guid = wikibot.blood.wd_add_claim("Q42", "P31", snak, "add instance of") ?
let claims = wikibot.blood.wd_get_claims_for("Q42", "P31") ?
let ok = wikibot.blood.wd_set_claim_rank(guid, "preferred", "rank") ?
let q = wikibot.blood.QualifierPatch { snakhash: "abc123", snaktype: "value", value_json: r#"{"entity-type":"item","numeric-id":5,"id":"Q5"}"# }
// let ok2 = wikibot.blood.wd_set_qualifier(guid, q, "") ?
let r = wikibot.blood.ReferencePatch { reference_hash: "refhash", snaks_json: r#"{"P854":[{"snaktype":"value","property":"P854","datavalue":{"value":"https://example.org","type":"string"}}]}"# }
// let ok3 = wikibot.blood.wd_set_reference(guid, r, "") ?
// let removed = wikibot.blood.wd_remove_claim(guid, "cleanup") ?
```

### Wikidata Lexemes, Forms and Senses (`wikidata_lexemes.blood`)

All lexeme functions declare `needs { Wiki } fails { WikiError }`. They call `GET action=wbgetentities&ids=<id>` **without** `props` (per-entity lexeme props are not accepted; the full lexeme comes back).

| Model | Fields |
|---|---|
| `wikibot.blood.Lexeme` | `id: str`, `language: str` (language item ID), `lexical_category: str` (item ID), `lemmas: Vec<Label>`, `forms: Vec<Form>`, `senses: Vec<Sense>` |
| `wikibot.blood.Form` | `id: str` (`L...-F...`), `representations: Vec<Label>`, `grammatical_features: Vec<str>` (item IDs) |
| `wikibot.blood.Sense` | `id: str` (`L...-S...`), `glosses: Vec<Label>` |

All three derive `std.Json`, `std.Eq` and have `.new()`. Lemmas, representations and glosses reuse `wikibot.blood.Label` (`lang`, `value`), with `lang` falling back to the map key.

| You want to... | Write | Returns |
|---|---|---|
| Fetch a lexeme | `wikibot.blood.wd_lexeme(id)` | `Option<wikibot.blood.Lexeme>` |
| Fetch one form directly | `wikibot.blood.wd_form(id)` | `Option<wikibot.blood.Form>` |
| Fetch one sense directly | `wikibot.blood.wd_sense(id)` | `Option<wikibot.blood.Sense>` |
| Lemmas of a lexeme | `wikibot.blood.wd_lexeme_lemmas(id)` | `Vec<Label>` |
| Forms of a lexeme | `wikibot.blood.wd_lexeme_forms(id)` | `Vec<Form>` |
| Senses of a lexeme | `wikibot.blood.wd_lexeme_senses(id)` | `Vec<Sense>` |

`wd_lexeme` / `wd_form` / `wd_sense` return `.None` when the entity is missing from the response or marked `missing`; missing sub-fields default to `""` / empty `Vec`, and entity `id` falls back to the argument. `wd_lexeme_lemmas` / `_forms` / `_senses` return an empty `Vec` when the lexeme is missing.

```rust
let lex = wikibot.blood.wd_lexeme("L1") ?                 // Option<Lexeme>
let lemmas = wikibot.blood.wd_lexeme_lemmas("L1") ?        // Vec<Label>
let forms = wikibot.blood.wd_lexeme_forms("L1") ?          // Vec<Form>
let senses = wikibot.blood.wd_lexeme_senses("L1") ?        // Vec<Sense>
let form = wikibot.blood.wd_form("L1-F1") ?                // Option<Form>
let sense = wikibot.blood.wd_sense("L1-S1") ?              // Option<Sense>
```

## Reliability & scale (v0.9)

v0.9 adds pure resilience helpers in `reliability.blood` and multi-site / family helpers in `sites.blood`. Both modules are plain deterministic functions: **no `Wiki` service, no `needs`, no `fails`, no `provide`**. The pure helpers remain available for custom loops or layers; `Wiki.Live` and `Wiki.LiveConfig` now wire retries/backoff/`Retry-After`/`maxlag`/throttling in automatically (see "Reliability, config, logging and throttling" below).

### Retry, backoff, `Retry-After` and maxlag (`reliability.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Delay before retry `attempt` | `wikibot.blood.retry_delay_ms(attempt, base_ms, max_ms)` | `u64` (milliseconds) |
| A whole retry plan | `wikibot.blood.retry_plan(attempts, base_ms, max_ms)` | `Vec<u64>` |
| Is an HTTP status retryable? | `wikibot.blood.is_retryable_status(status)` | `bool` |
| Parse a `Retry-After` header | `wikibot.blood.retry_after_seconds(value)` | `Option<u64>` (seconds) |
| Is replication lag within `maxlag`? | `wikibot.blood.maxlag_ok(lag_seconds, maxlag_seconds)` | `bool` |
| Is an API error code retryable? | `wikibot.blood.should_retry_api_code(code)` | `bool` |
| Delay with `Retry-After` floor | `wikibot.blood.retry_delay_with_after(attempt, base_ms, max_ms, retry_after: Option<str>)` | `u64` (ms) |
| Add `maxlag` to request params | `wikibot.blood.maxlag_params(params, maxlag_seconds)` | `Vec<(str, str)>` |

- `retry_delay_ms(attempt: u64, base_ms: u64, max_ms: u64) -> u64` — `min(max_ms, base_ms * 2^(attempt - 1))`; 1-based (attempt 0 treated like 1); saturating (large attempts clamp to `max_ms`); zero base gives 0; `max_ms < base_ms` returns `max_ms`.
- `retry_plan(attempts: u64, base_ms: u64, max_ms: u64) -> Vec<u64>` — delays for attempts `1..=attempts` (e.g. `retry_plan(3, 1000, 60000)` = `[1000, 2000, 4000]`); `attempts == 0` → empty `Vec`.
- `is_retryable_status(status: u16) -> bool` — true only for `408`, `429`, `500`, `502`, `503`, `504`.
- `retry_after_seconds(value: str) -> Option<u64>` — integer-seconds `Retry-After`; trims whitespace, accepts leading zeros; HTTP-date, empty, negative, non-numeric or out-of-range → `.None`.
- `maxlag_ok(lag_seconds: i64, maxlag_seconds: i64) -> bool` — `lag_seconds <= maxlag_seconds`; negative lag is ok.
- `should_retry_api_code(code: str) -> bool` — true only for MediaWiki API error codes `"maxlag"` and `"ratelimited"`; `"readonly"`, auth errors and everything else are false.
- `retry_delay_with_after(attempt: u64, base_ms: u64, max_ms: u64, retry_after: Option<str>) -> u64` — `retry_delay_ms(attempt, base_ms, max_ms)` raised to a floor of `min(seconds * 1000, max_ms)` when `retry_after` is `Some` and parses via `retry_after_seconds` (saturating); result never exceeds `max_ms`; absent or unparsable `Retry-After` (e.g. HTTP-date) leaves the backoff unchanged.
- `maxlag_params(params: Vec<(str, str)>, maxlag_seconds: u64) -> Vec<(str, str)>` — copy of `params` with `("maxlag", "${maxlag_seconds}")` appended when `maxlag_seconds > 0` and no `maxlag` key is already present; `0` disables and returns the params unchanged; an existing `maxlag` key is never duplicated or overwritten.

```rust
let plan = wikibot.blood.retry_plan(5, 1000, 60000)          // [1000, 2000, 4000, 8000, 16000]
let delay = wikibot.blood.retry_delay_ms(2, 1000, 60000)     // 2000
let capped = wikibot.blood.retry_delay_ms(100, 1000, 60000)  // 60000

if wikibot.blood.is_retryable_status(503) {
    match wikibot.blood.retry_after_seconds("5") {
        .Some(secs) => std.sys.Stdio.eprintln("retry after ${secs}s"),
        .None => std.sys.Stdio.eprintln("no integer Retry-After; use backoff"),
    }
}

let ok = wikibot.blood.maxlag_ok(lag_seconds, 5)
```

### Sites and families (`sites.blood`)

| You want to... | Write | Returns |
|---|---|---|
| A Wikipedia site | `wikibot.blood.wikipedia("en")` | `wikibot.blood.WikiSite` |
| Wikidata | `wikibot.blood.wikidata()` | `wikibot.blood.WikiSite` |
| Wikimedia Commons | `wikibot.blood.commons()` | `wikibot.blood.WikiSite` |
| Meta-Wiki | `wikibot.blood.metawiki()` | `wikibot.blood.WikiSite` |
| API endpoint from a page URL | `wikibot.blood.api_base_from_page_url(url)` | `str` |
| Empty placeholder site | `wikibot.blood.WikiSite.new()` | `wikibot.blood.WikiSite` |

- `WikiSite { name: str, api_base: str }` (derives `std.Json`, `std.Eq`; `wikibot.blood.WikiSite.new()` gives `name == ""`, `api_base == ""`).
- `wikipedia(lang)` trims `lang` and returns `name = "<lang>.wikipedia.org"`, `api_base = "https://<lang>.wikipedia.org/w/api.php"`.
- `wikidata()`, `commons()`, `metawiki()` → `www.wikidata.org`, `commons.wikimedia.org`, `meta.wikimedia.org` with `https://<host>/w/api.php`.
- `api_base_from_page_url(url)` keeps scheme+host and appends `/w/api.php` (`https://test.wikipedia.org/wiki/Main_Page` → `https://test.wikipedia.org/w/api.php`); strips the query from existing `/w/api.php` URLs; `//host/...` is treated as `https://host/...`; a schemeless URL (no `://`) is returned trimmed of surrounding whitespace.

```rust
let site = wikibot.blood.wikipedia("en")
let wd = wikibot.blood.wikidata()     // https://www.wikidata.org/w/api.php
let c = wikibot.blood.commons()       // https://commons.wikimedia.org/w/api.php
let meta = wikibot.blood.metawiki()   // https://meta.wikimedia.org/w/api.php

let base = wikibot.blood.api_base_from_page_url("https://test.wikipedia.org/wiki/Main_Page")
// "https://test.wikipedia.org/w/api.php"

provide { wikibot.blood.Wiki.LiveAt(site.api_base, "mybot/1.0 (me@example.org)", .None), http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys } {
    let content = wikibot.blood.page_content("Main Page") ?
}
```

### Reliability in production: config, logging, throttling (`config.blood`, `logging.blood`, `throttle.blood`)

Retries, backoff, `Retry-After`, `maxlag`, OAuth 1.0a signing and throttling are wired into `Wiki.Live` (and `Wiki.LiveConfig`) — you do not have to write your own retry loop. All of it is configured through the `WIKI_*` environment variables or an explicit `WikiConfig`.

**Environment variables** (`config.blood` exports each name as an `ENV_*` constant; `config_from_env()` reads exactly these 13 keys. Exported-but-empty values count as unset; invalid, negative or overflowing numbers fall back to defaults):

| Constant | Variable | Default | Effect |
|---|---|---|---|
| `ENV_API_BASE` | `WIKI_API_BASE` | `DEFAULT_API_BASE` (English Wikipedia API) | API endpoint |
| `ENV_USER_AGENT` | `WIKI_USER_AGENT` | `DEFAULT_USER_AGENT` (`wikibot.blood/1.1.0 (...)`) | `User-Agent` header |
| `ENV_ACCESS_TOKEN` | `WIKI_ACCESS_TOKEN` | none | OAuth 2.0 bearer token (used only when OAuth 1.0a is not configured) |
| `ENV_OAUTH1_CONSUMER_KEY` | `WIKI_OAUTH1_CONSUMER_KEY` | none | OAuth 1.0a consumer key |
| `ENV_OAUTH1_CONSUMER_SECRET` | `WIKI_OAUTH1_CONSUMER_SECRET` | none | OAuth 1.0a consumer secret |
| `ENV_OAUTH1_ACCESS_TOKEN` | `WIKI_OAUTH1_ACCESS_TOKEN` | none | OAuth 1.0a access token |
| `ENV_OAUTH1_ACCESS_TOKEN_SECRET` | `WIKI_OAUTH1_ACCESS_TOKEN_SECRET` | none | OAuth 1.0a access token secret |
| `ENV_MAX_RETRIES` | `WIKI_MAX_RETRIES` | `2` | retries after the first attempt (`0` disables retries) |
| `ENV_RETRY_BASE_MS` | `WIKI_RETRY_BASE_MS` | `500` | base backoff in ms |
| `ENV_RETRY_MAX_MS` | `WIKI_RETRY_MAX_MS` | `30000` | maximum backoff (and `Retry-After`) in ms |
| `ENV_MAXLAG` | `WIKI_MAXLAG` | `0` | MediaWiki `maxlag=<seconds>` when `> 0`; `0` = off |
| `ENV_MIN_INTERVAL_MS` | `WIKI_MIN_INTERVAL_MS` | `0` | fixed sleep in ms before every request; `0` = off |
| `ENV_LOG` | `WIKI_LOG` | `"silent"` | `silent` \| `error` \| `info` \| `debug`; unknown values become `"silent"`. Parsed by `Wiki.Live` but **ignored** there; use `Wiki.LiveConfig` for logging |

**`WikiConfig`** (`config.blood`; derives `std.Json`, `std.Eq`; `WikiConfig.new()` returns the defaults):

```rust
pub struct WikiConfig {
    pub api_base: str,                 // DEFAULT_API_BASE
    pub user_agent: str,               // DEFAULT_USER_AGENT
    pub access_token: Option<str>,     // .None
    pub oauth1: Option<OAuth1Credentials>, // .None
    pub oauth1_incomplete: bool,       // false
    pub max_retries: u64,              // 2
    pub retry_base_ms: u64,            // 500
    pub retry_max_ms: u64,             // 30000
    pub maxlag_seconds: u64,           // 0
    pub min_interval_ms: u64,          // 0
    pub log_level: str,                // "silent"
}
```

| You want to... | Write | Returns |
|---|---|---|
| Default config | `wikibot.blood.WikiConfig.new()` | `WikiConfig` |
| Config from key/value pairs | `wikibot.blood.config_from_pairs(pairs)` | `WikiConfig` (pure; no `Env`) |
| Config from the environment | `wikibot.blood.config_from_env()` | `WikiConfig` (`needs { std.sys.Env }`) |
| Wiki layer from config | `wikibot.blood.Wiki.LiveConfig(config)` | `Wiki` layer (`needs { http.Client, std.sys.Clock, std.sys.Random, std.sys.Stdio }`) |

- `config_from_pairs(pairs: Vec<(str, str)>) -> WikiConfig` — recognizes the 13 `WIKI_*` keys above; values are applied in order and the **last non-empty value wins** (an empty value counts as unset and does not erase an earlier value); numeric values allow surrounding whitespace and `0`; invalid numbers fall back to defaults; unknown `WIKI_LOG` values become `"silent"` (whitespace trimmed). OAuth 1.0a is all-or-nothing: all four non-empty → `oauth1` is `.Some(OAuth1Credentials)`; none → `.None`; some-but-not-all → `oauth1` stays `.None` and `oauth1_incomplete` is `true`. When `oauth1` is `.Some`, OAuth 1.0a signing **takes precedence** over `access_token`; otherwise a non-empty `access_token` is sent as `Bearer`; otherwise anonymous.
- `config_from_env() -> WikiConfig` reads the 13 `WIKI_*` variables with `std.sys.Env.var_non_empty` and builds the config via `config_from_pairs`.
- `wikibot.blood.Wiki.LiveConfig(config: WikiConfig): Wiki needs { http.Client, std.sys.Clock, std.sys.Random, std.sys.Stdio } fails { WikiError }` — never reads `std.sys.Env`. If `config.oauth1_incomplete` it fails `WikiError.ApiError { code: "bad-oauth1-config", info: "set all four WIKI_OAUTH1_* variables or none" }`. Same retry/backoff/maxlag/auth path as `Wiki.Live`; sleeps `config.min_interval_ms` before each request; when `config.log_level` enables `info`, writes `"[info] GET action"` / `"[info] POST action"` to stderr (`std.sys.Stdio.eprintln`) before each request. Provide it with `http.ClientFetch(http.ClientFetchConfig.default())`, `http.DnsLookup`, `std.sys.Host`, `tls.awslc.Live` and `tls.awslc.Sys`.

**How `Wiki.Live` / `Wiki.LiveConfig` retry** (per request, all settings read on each call):

- Each attempt builds a fresh request; with OAuth 1.0a each attempt gets a fresh random nonce (16 bytes from `std.sys.Random`, lowercase hex; a random failure becomes `ApiError { code: "oauth1-nonce", .. }`) and a fresh wall-clock timestamp (`std.sys.Clock.wall().ns / 1_000_000_000`, clamped at 0). The signed parameter set is `action`, `format=json`, `formatversion=2` plus the effective request params (after `maxlag_params`, i.e. including `maxlag` when enabled).
- Up to `max_retries` retries after the first attempt, sleeping `retry_delay_with_after(attempt, retry_base_ms, retry_max_ms, Retry-After)` before retry `attempt` (1-based), on: HTTP status where `is_retryable_status` is true (408/429/500/502/503/504), and HTTP 2xx responses whose body carries a top-level MediaWiki API error whose code passes `should_retry_api_code` (`maxlag`, `ratelimited`).
- Non-retryable HTTP statuses, transport/read failures and header failures fail immediately (`HttpError` / `ApiError { code: "bad-header" }`). If retries are exhausted for a retryable HTTP status, the final status fails `HttpError { status, body }`; if exhausted for a retryable API error, the final 2xx body is returned unchanged so the caller's `decode_body` maps it (`maxlag` / `ratelimited` → `WikiError.RateLimited { info }`).
- `maxlag_seconds > 0` appends `("maxlag", "<seconds>")` to every request (unless the caller already supplied `maxlag`); `0` leaves requests untouched.
- `min_interval_ms` is a fixed sleep before every request (tool note: that spaces a sequential caller by at least the interval; for a shared sliding limiter across concurrent callers use `Wiki.Throttled`).

```rust
// Explicit config with logging, maxlag and retries; no env reads.
let cfg = wikibot.blood.WikiConfig.new()
cfg.api_base = "https://www.wikidata.org/w/api.php"
cfg.user_agent = "mybot/1.0 (me@example.org)"
cfg.log_level = "info"
cfg.maxlag_seconds = 5
provide { wikibot.blood.Wiki.LiveConfig(cfg), http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys } {
    let item = wikibot.blood.wd_item("Q42") ?
}
```

**Logging helpers** (`logging.blood`, pure — no `Wiki`, no effects):

| You want to... | Write | Returns |
|---|---|---|
| Rank of a level name | `wikibot.blood.log_level_rank(level)` | `u64` (`silent` 0, `error` 1, `info` 2, `debug` 3; anything else 0) |
| Is a message level enabled? | `wikibot.blood.log_enabled(config, level)` | `bool` |
| Format a log line | `wikibot.blood.log_line(config, level, message)` | `Option<str>` (`"[level] message"` when enabled) |
| Format a request log line | `wikibot.blood.log_request(config, method, action)` | `Option<str>` (`"[info] METHOD action"` when info is enabled) |

`log_enabled(config, level)` requires `level` to be `error`, `info` or `debug` (unknown/empty message levels are never enabled, even under `debug`) and its rank `<= log_level_rank(config.log_level)` — `error` logs only errors, `info` logs errors + info, `debug` logs all three, `silent`/unknown config logs nothing. `Wiki.LiveConfig` writes `log_request` lines to stderr; `Wiki.Live` does not log. The helpers are useful if you want matching log lines in your own layer.

**Rate limiting / throttling** (`throttle.blood`):

| You want to... | Write | Returns |
|---|---|---|
| Limiter state | `wikibot.blood.RateLimiter.new(min_interval_ms)` | `wikibot.blood.RateLimiter { min_interval_ms, next_allowed_ms }` (derives `std.Eq`, `Copy`) |
| Reserve a slot | `wikibot.blood.RateLimiter.reserve(limiter, now_ms)` | `u64` ms to wait (mutates `limiter.next_allowed_ms`) |
| Shared limiter | `wikibot.blood.new_rate_limiter(min_interval_ms)` | `std.sync.Shared<std.sync.Mutex<RateLimiter>>` |
| Sleep helper | `wikibot.blood.sleep_ms(ms)` | unit (`needs { std.sys.Clock }`; `0` returns at once; huge values capped) |
| Throttle layer | `wikibot.blood.Wiki.Throttled(limiter)` | `Wiki` layer (`needs { Wiki, std.sys.Clock } fails { WikiError }`) |

`RateLimiter.reserve(mut limiter: RateLimiter, now_ms: u64) -> u64`: slot start is `max(now_ms, next_allowed_ms)`; the wait is `start - now_ms` (`0` if free); `next_allowed_ms` becomes `start + min_interval_ms` saturating at `u64.MAX`. With `min_interval_ms == 0` and no future reservation the wait is `0` (a manually constructed limiter with a future `next_allowed_ms` still waits until that slot). Back-to-back calls reserve successive intervals from the previous reservation, not from `now_ms`. `Wiki.Throttled(limiter)` wraps the enclosing `Wiki` layer: each `request` / `request_post` reserves against `std.sys.Clock.now() / 1_000_000` ms, sleeps the returned wait, then forwards to the inner `Wiki` layer.

```rust
// Layers as in the first script, with Wiki.Live wrapped by AutoRelogin (outer)
// and/or Throttled; both forward to the inner Wiki layer supplied in the block.
provide { std.sys.Host } {
    let jar = wikibot.blood.new_cookie_jar() ?
    defer std.sync.Shared.release_mutex(move jar)
    provide {
        wikibot.blood.Wiki.AutoRelogin(.Bot { username: "MyName@mybot", bot_password: "secret" }),
        http.Client.Cookies(jar),
        wikibot.blood.Wiki.Live,
        http.ClientFetch(http.ClientFetchConfig.default()),
        http.DnsLookup,
        tls.awslc.Live,
        tls.awslc.Sys,
    } {
        let content = wikibot.blood.page_content("Main Page") ?
    }

    // Shared sliding limiter (independent of the AutoRelogin example above):
    let limiter = wikibot.blood.new_rate_limiter(500)  // at least 500 ms between request starts
    provide {
        wikibot.blood.Wiki.Throttled(limiter),
        wikibot.blood.Wiki.Live,
        http.ClientFetch(http.ClientFetchConfig.default()),
        http.DnsLookup,
        tls.awslc.Live,
        tls.awslc.Sys,
    } {
        // requests are throttled by the shared limiter; retries/maxlag/log-free
        // OAuth1/bearer come from Wiki.Live's environment config
    }
}
```

Note: `Wiki.Throttled` and `Wiki.AutoRelogin` only wrap `Wiki` calls; `Upload.Live` / `Upload.LiveAt` are separate and not throttled, retried, auto-relogged or OAuth 1.0a-signed (Bearer-only).

### OAuth grants / scopes (`grants.blood`, pure)

A pure data catalogue of the **37** OAuth grants a MediaWiki OAuth consumer (1.0a or 2.0) can request, grouped into **6** categories, with conservative descriptions, risk ratings and the nearest `wikibot.blood` helpers. Full reference, per-grant explanations and the OAuth 1.0a vs 2.0 comparison: [OAUTH_GRANTS.md](../../OAUTH_GRANTS.md) (relative to this skill file). **Grant ids are slugs derived from the display name, not official internal MediaWiki grant IDs.** Grants only limit what a token may attempt; they never grant on-wiki user rights.

| You want to... | Write | Returns |
|---|---|---|
| All grants | `wikibot.blood.oauth_grants()` | `Vec<wikibot.blood.OAuthGrant>` (37, in category/documentation order) |
| The six categories | `wikibot.blood.oauth_grant_categories()` | `Vec<str>`: `"Read & basic"`, `"Editing"`, `"Files"`, `"Patrol & moderation"`, `"Account & misc"`, `"Global & advanced"` |
| Grants in one category | `wikibot.blood.oauth_grants_in(category)` | `Vec<OAuthGrant>` (empty for unknown/empty category) |
| Grant by display name | `wikibot.blood.oauth_grant(name)` | `Option<OAuthGrant>` (exact name) |
| Grant by slug id | `wikibot.blood.oauth_grant_by_id(id)` | `Option<OAuthGrant>` |
| Risk rating by display name | `wikibot.blood.oauth_grant_risk(name)` | `Option<str>` (`Some("")` when the grant has no risk rating, `.None` when unknown) |
| Grant count | `wikibot.blood.oauth_grant_count()` | `u64` (`37`) |

`wikibot.blood.OAuthGrant` is `{ id: str, category: str, name: str, risk: str, description: str, functions: Vec<str> }` (derives `std.Json`, `std.Eq`, has `OAuthGrant.new()`). All grant functions are pure — no `Wiki`, no `needs`, no `fails`, no `provide`.

```rust
let all = wikibot.blood.oauth_grants()                       // 37 grants
let cats = wikibot.blood.oauth_grant_categories()            // 6 categories
let files = wikibot.blood.oauth_grants_in("Files")           // grants for one category
let edit = wikibot.blood.oauth_grant("Edit existing pages")  // Option<OAuthGrant>
let by_slug = wikibot.blood.oauth_grant_by_id("edit-existing-pages")
let risk = wikibot.blood.oauth_grant_risk("Edit protected pages") // Some("vandalism")
let n = wikibot.blood.oauth_grant_count()                    // 37
```

## v1.0 polish

v1.0 adds pure offline helpers in `hashing.blood`, `dump.blood`, `timestamps.blood` and `proofread.blood`, plus a `Sparql` effect service in `sparql.blood`. The four helper modules are plain deterministic functions: **no `Wiki` service, no `needs`, no `fails`, no `provide`**. SPARQL is the one v1.0 module with an effect service (`Sparql`) and does not use `Wiki`.

### Hashing & simhash (`hashing.blood`, pure)

| You want to... | Write | Returns |
|---|---|---|
| 64-bit FNV-1a hash | `wikibot.blood.fnv1a64(text)` | `u64` |
| Whitespace tokens | `wikibot.blood.tokenize(text)` | `Vec<str>` |
| 64-bit SimHash | `wikibot.blood.simhash64(text)` | `u64` |
| Differing bits between hashes | `wikibot.blood.hamming_distance(a, b)` | `u64` |
| Near-duplicate check | `wikibot.blood.is_near_duplicate(a, b, max_distance)` | `bool` |

- `fnv1a64(text)` — FNV-1a 64 over UTF-8 bytes (offset basis `14695981039346656037`, prime `1099511628211`, wrapping). `fnv1a64("hello") == 11831194018420276491` (`0xa430d84680aabd0b`); `fnv1a64("") == 14695981039346656037`.
- `tokenize(text)` — splits on ASCII space/tab/newline/CR runs, collapses runs, preserves case; empty/whitespace-only → empty `Vec`.
- `simhash64(text)` — `tokenize` then `fnv1a64` each token; per bit position add `+1` when the token bit is set and `-1` when clear; output bit `i` is 1 when counter `i > 0`. Empty/whitespace-only → `0`; a single token → `fnv1a64(token)`; duplicate tokens count separately (weight ±1 each).
- `hamming_distance(a, b)` — population count of `a ^ b` (0..=64). `is_near_duplicate(a, b, max_distance)` — `hamming_distance(a, b) <= max_distance`.

```rust
let h = wikibot.blood.fnv1a64("hello")                  // 11831194018420276491
let tokens = wikibot.blood.tokenize("the quick  fox")   // ["the", "quick", "fox"]
let a = wikibot.blood.simhash64("the quick brown fox jumps over the lazy dog")
let b = wikibot.blood.simhash64("the quick brown fox jumps over the sleepy dog")
let distance = wikibot.blood.hamming_distance(a, b)
let duplicate = wikibot.blood.is_near_duplicate(a, b, 16)
```

### Dump reading (`dump.blood`, pure)

Lightweight MediaWiki XML dump page extractor — a small scanner, **not** a full XML parser.

| You want to... | Write | Returns |
|---|---|---|
| Pages from an XML dump | `wikibot.blood.parse_dump(xml)` | `Vec<wikibot.blood.DumpPage>` |
| Titles of all pages | `wikibot.blood.dump_titles(xml)` | `Vec<str>` |
| Decode basic XML entities | `wikibot.blood.xml_unescape(text)` | `str` |
| Empty `DumpPage` placeholder | `wikibot.blood.DumpPage.new()` | `wikibot.blood.DumpPage` |

- `wikibot.blood.DumpPage` is `{ pageid: u64, ns: u64, title: str, text: str }` (derives `std.Json`, `std.Eq`; `DumpPage.new()` gives zero/empty fields).
- `parse_dump(xml)` — scans `<page> ... </page>` blocks in dump order (opening tag attributes accepted); missing numeric fields default to `0`, missing title/text to `""`; the first `<id>` in a page block is `pageid`; self-closing `<text ... />` yields `""`. `dump_titles(xml)` returns the decoded titles in order.
- `xml_unescape(text)` — single-pass decode of `&lt;`, `&gt;`, `&quot;`, `&apos;`, `&#039;`, `&amp;` (`&amp;lt;` → `&lt;`, not `<`); unknown entities and hex numeric references stay as-is.
- **Limitations:** not full XML — nested/commented `<page>` tags are not understood; content outside `<page>` blocks (including `<siteinfo>`) is ignored; tag names are matched case-sensitively and literally; markup inside `<text>` that looks like `</text>` ends the text early; an unclosed `<page>` is skipped and scanning stops there; basic entities only.

```rust
let xml = "<page><title>A &amp; B</title><ns>0</ns><id>42</id><text>Hello &lt;world&gt;</text></page>"
let pages = wikibot.blood.parse_dump(xml)          // [DumpPage { pageid: 42, ns: 0, title: "A & B", text: "Hello <world>" }]
let titles = wikibot.blood.dump_titles(xml)        // ["A & B"]
let decoded = wikibot.blood.xml_unescape("&quot;hi&quot;")  // "\"hi\""
```

### Timestamps (`timestamps.blood`, pure)

| You want to... | Write | Returns |
|---|---|---|
| Valid RFC 3339 instant? | `wikibot.blood.rfc3339_valid(value)` | `bool` |
| Normalize to UTC RFC 3339 | `wikibot.blood.rfc3339_normalize(value)` | `Option<str>` |
| Leading four-digit year | `wikibot.blood.rfc3339_year(value)` | `Option<u64>` |
| `YYYY-MM-DD` prefix | `wikibot.blood.rfc3339_date(value)` | `Option<str>` |
| MediaWiki UTC timestamp? | `wikibot.blood.mediawiki_timestamp_valid(value)` | `bool` |

- `rfc3339_valid(value)` — delegates to `std.time.parse_rfc3339`; **no trimming** (surrounding whitespace makes it invalid).
- `rfc3339_normalize(value)` — parses and formats in UTC (`Z`), converting offsets and trimming fractional seconds (`2024-01-01T02:00:00+02:00` → `.Some("2024-01-01T00:00:00Z")`, `.500Z` → `.5Z`); malformed/out-of-range → `.None`.
- `rfc3339_year(value)` — first four ASCII digits followed by `-`; `rfc3339_date(value)` — first ten bytes with `YYYY-MM-DD` shape. Both are **shape-only**, not calendar validation (`rfc3339_date("2024-99-99T00:00:00Z")` → `.Some("2024-99-99")`); use `rfc3339_valid` to check reality.
- `mediawiki_timestamp_valid(value)` — `rfc3339_valid(value) && value.ends_with("Z")`; offsets, lowercase `z`, and trailing whitespace are rejected.

```rust
let ok = wikibot.blood.rfc3339_valid("2024-06-15T12:30:45+02:00")             // true
let utc = wikibot.blood.rfc3339_normalize("2024-06-15T12:30:45+02:00")         // .Some("2024-06-15T10:30:45Z")
let year = wikibot.blood.rfc3339_year("2024-06-15T12:30:45Z")                  // .Some(2024)
let date = wikibot.blood.rfc3339_date("2024-06-15T12:30:45Z")                  // .Some("2024-06-15")
let mw = wikibot.blood.mediawiki_timestamp_valid("2024-06-15T12:30:45Z")       // true
let bad = wikibot.blood.mediawiki_timestamp_valid("2024-06-15T12:30:45+02:00") // false
```

### ProofreadPage (`proofread.blood`, pure, Wikisource)

Title-string helpers for the Wikisource ProofreadPage extension; no wiki or service needed.

| You want to... | Write | Returns |
|---|---|---|
| Index page title | `wikibot.blood.index_title(index)` | `str` (`"Index:<index>"`) |
| Page title | `wikibot.blood.page_title(index, page)` | `str` (`"Page:<index>/<page>"`) |
| Looks like a ProofreadPage page? | `wikibot.blood.is_proofread_page(title)` | `bool` |
| Page number from title | `wikibot.blood.proofread_page_number(title)` | `Option<u64>` |
| Index name from title | `wikibot.blood.proofread_index_of(title)` | `Option<str>` |

- `index_title("Example.djvu")` → `"Index:Example.djvu"`; `page_title("Example.djvu", 5)` → `"Page:Example.djvu/5"`.
- `is_proofread_page(title)` — exact `"Page:"` prefix and a `"/"` after it (`"Index:Example.djvu"` is false).
- `proofread_page_number(title)` — after `"Page:"`, the bytes after the **last** `"/"` must be a non-empty unsigned decimal `u64` (`"Page:Example.djvu/05"` → `.Some(5)`; `"Page:Example.djvu/abc"` / `"-1"` → `.None`).
- `proofread_index_of(title)` — text between `"Page:"` and the **last** `"/"`; `.None` for non-`Page:` titles, no slash, or empty index; the suffix need not be numeric (`"Page:Example.djvu/not-a-number"` → `.Some("Example.djvu")`; `"Page:Foo/Bar/7"` → `.Some("Foo/Bar")`).

```rust
let title = wikibot.blood.page_title("Example.djvu", 5)      // "Page:Example.djvu/5"
let index = wikibot.blood.index_title("Example.djvu")        // "Index:Example.djvu"
let is_page = wikibot.blood.is_proofread_page(title)         // true
let number = wikibot.blood.proofread_page_number(title)      // .Some(5)
let book = wikibot.blood.proofread_index_of(title)           // .Some("Example.djvu")
```

### SPARQL (`sparql.blood`)

A `Sparql` effect service (separate from `Wiki`), a live HTTP layer, an empty fake layer, and SELECT/JSON helpers:

```rust
service Sparql default Sparql.Live {
    fn query(query: str) -> str fails { WikiError };
}
```

| You want to... | Write | Returns |
|---|---|---|
| Run a SELECT query and get rows | `wikibot.blood.sparql_select(query)` | `Vec<Map<str, str>>` |
| Decode SPARQL JSON results | `wikibot.blood.sparql_bindings(json)` | `Vec<Map<str, str>>` |
| Raw JSON body via the service | `wikibot.blood.Sparql.query(query)` | `str` (JSON) |

- `sparql_select(query) -> Vec<Map<str, str>>` — `needs { Sparql } fails { WikiError }`; calls `Sparql.query(query)` and decodes with `sparql_bindings`.
- `sparql_bindings(json) -> Vec<Map<str, str>>` — `fails { WikiError }`. Maps each variable name to its binding's `value` string; a binding without a string `value` maps to `""`. Missing `results`/`bindings` → empty `Vec`; malformed JSON → `WikiError.JsonError`.
- `wikibot.blood.SparqlResponse` (`results: Option<SparqlResults>`) and `wikibot.blood.SparqlResults` (`bindings: Option<Vec<Map<str, std.json.Value>>>`) are the public decode structs (`@derive(std.Json)`).
- `layer Sparql.Live(move endpoint: str): Sparql needs { http.Client } fails { WikiError }` — `GET ${endpoint}?query=<percent-encoded>&format=json` with `Accept: application/sparql-results+json` and `User-Agent: DEFAULT_USER_AGENT` (`wikibot.blood/1.1.0 (https://github.com/ItsNyoty/wikibot.blood)`). Non-2xx/transport/read errors fail `WikiError.HttpError { status, body }`; bad headers fail `ApiError { code: "bad-header", .. }`.
- `layer Sparql.Fake` — fails `WikiError.ApiError { code: "no-fixture", info: "no SPARQL fixture for $query" }`. Tests define their own `layer ... : Sparql` returning canned JSON (see `sparql_tests.blood`, `Wiki.SparqlTestFake`).

`Sparql.Live` needs `http.Client`, so provide the same live HTTP/TLS stack as the quick start: `http.ClientFetch(http.ClientFetchConfig.default())`, `http.DnsLookup`, `std.sys.Host`, `tls.awslc.Live` and `tls.awslc.Sys`:

```rust
provide { http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys, wikibot.blood.Sparql.Live("https://query.wikidata.org/sparql") } {
    let rows = wikibot.blood.sparql_select("SELECT ?item WHERE { ?item wdt:P31 wd:Q5 } LIMIT 5") ?
    for row in rows {
        let item = row.lookup("item") ?? ""
        std.sys.Stdio.eprintln(item)
    }
}
```

`Sparql.Live` is GET-only and does not read `WIKI_API_BASE` / `WIKI_USER_AGENT`. Tests need no network: define your own `Sparql` layer (or provide `wikibot.blood.Sparql.Fake`, which always fails `no-fixture`).

**Not yet implemented (planned):** POST queries / updates, SPARQL `head` metadata helpers, and automatic retries for endpoint rate limits.

## Logging in

`login` runs the two-step MediaWiki flow: fetch a `logintoken` (`query&meta=tokens&type=login`), then POST `action=login` with form-encoded credentials. It returns a `LoginResult`:

```rust
let result = wikibot.blood.login(.User { username: "MyName", password: "my-password" }) ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username"),
    .Failed { reason, message } => std.sys.Stdio.eprintln("failed: $reason — $message"),
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message"),
}
```

For a bot, use BotPasswords (`Special:BotPasswords`) — the username is `YourUsername@botpasswordname` and the password is the generated secret:

```rust
let result = wikibot.blood.login(.Bot { username: "MyName@mybot", bot_password: "the-generated-secret" }) ?
```

| `wikibot.blood.LoginResult` | Meaning |
|---|---|
| `LoggedIn { username }` | Authentication succeeded (MediaWiki `Success`) |
| `Failed { reason, message }` | Rejected: MediaWiki `Failed` (e.g. `wrongpassword`, `badtoken`, `throttled`), or `Aborted` / `NeedToken` / `WrongToken` with the raw result as `reason`; legacy `FAIL` fixture values are still accepted |
| `NeedsInteraction { message, url }` | Manual action required first — MediaWiki `UI` (2FA, CAPTCHA) |

MediaWiki's `action=login` returns `Success` / `Failed` / `NeedToken` / `WrongToken` / `Aborted` (not `PASS` / `FAIL` / `UI`). `login` maps `Success` → `LoggedIn`, `Failed` → `Failed`, `Aborted` / `NeedToken` / `WrongToken` → `Failed` (reason = that result), and `UI` → `NeedsInteraction`; it still accepts legacy `PASS` / `FAIL` values for backward-compatible test fixtures.

**Sessions:** successful login sets session cookies. A cookie store (e.g. `http.Client.Cookies`) must be wired into the HTTP client or later requests are anonymous. The login POST is sent through `Wiki.request_post` (form-urlencoded). See "Session cookie jar" below for the v0.4 helper.

### Two-factor login (v0.4)

If the account has 2FA, `login` returns `.NeedsInteraction`; finish with `login_2fa`. It uses the AuthManager `action=clientlogin` flow: fetch a `logintoken`, then POST `action=clientlogin` with `username`, `password`, `logintoken` and `OATHToken=<code>`. It decodes `clientlogin.status`: `PASS` → `LoggedIn`, `FAIL` → `Failed { reason: "clientlogin-failed" }`, `UI` / `REDIRECT` → `NeedsInteraction` (`url: None`), `RESTART` → `Failed { reason: "restart" }`, any other value → `Failed { reason: "unknown" }`. A response without a `clientlogin` object fails `WikiError.ApiError { code: "no-clientlogin-result", info: "response has no clientlogin object" }`:

```rust
let result = wikibot.blood.login_2fa(.User { username: "MyName", password: "my-password" }, "123456") ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username"),
    .Failed { reason, message } => std.sys.Stdio.eprintln("failed: $reason — $message"),
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message"),
}
```

`login_2fa(method, code)` accepts the same `.User` / `.Bot` `LoginMethod` as `login`. Declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }`.

### User info and blocked accounts (v0.4)

```rust
let me = wikibot.blood.user_info() ?          // meta=userinfo&uiprop=blockinfo|groups → UserInfo { id, name, anon, groups, blocked }
if wikibot.blood.is_logged_in() ? {         // id > 0 && !anon
    std.sys.Stdio.eprintln("logged in as ${me.name}")
}
let user = wikibot.blood.require_login() ?    // fails wikibot.blood.WikiError.NotLoggedIn if anon or id == 0
if user.blocked {                             // blockid > 0 or blockedby present
    std.sys.Stdio.eprintln("account is blocked")
}
```

- Anonymous callers have `id == 0`, `anon == true`, their IP as `name`, and `blocked == false`; `groups` comes from the response (`info.groups ?? []`). MediaWiki and `Wiki.Fake` return `["*"]` for anonymous callers, so `groups` is empty only when the API omits the field.
- `require_login()` returns the `UserInfo` or fails **`wikibot.blood.WikiError.NotLoggedIn`**.
- `blocked` is true when the `userinfo` response carries a non-zero `blockid` or a `blockedby` string.
- A response with no `query` or no `userinfo` object fails with **`WikiError.ApiError { code: "no-userinfo", info: "response has no userinfo" }`**.

### Session cookie jar (v0.4)

`wikibot.blood.new_cookie_jar()` creates a linear `std.sync.Shared<std.sync.Mutex<http.CookieJar>>` (`needs { std.sys.Random } fails { std.sys.IoError }`). Create it inside `provide { std.sys.Host }` (for `std.sys.Random`), `defer` its release, and provide it alongside `wikibot.blood.Wiki.Live`:

```rust
provide { std.sys.Host } {
    let jar = wikibot.blood.new_cookie_jar() ?
    defer std.sync.Shared.release_mutex(move jar)
    provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, tls.awslc.Live, tls.awslc.Sys } {
        let result = wikibot.blood.login(.Bot { username: "MyName@mybot", bot_password: "secret" }) ?
        // subsequent requests in this provide block reuse the session cookies
    }
}
```

Because the jar is linear, you cannot create it in one function and ignore it: either pass it into `provide { http.Client.Cookies(jar), ... }` (which consumes it) and release it with `defer std.sync.Shared.release_mutex(move jar)` inside a `provide { std.sys.Host }` block, or thread it through your own signatures.

### Token types (v0.4)

`wikibot.blood.token(kind)` calls `action=query&meta=tokens&type=<kind>` and looks up the `<kind>token` key in `query.tokens`. Valid token types include `csrf`, `login`, `patrol`, `watch`, `rollback` and `authmanagerinfo`. If `query.tokens` is absent, the key is missing, the value is empty (MediaWiki's answer for an unknown type), or the value is MediaWiki's anonymous placeholder `+\`, it fails with **`wikibot.blood.WikiError.InvalidToken`**. Wrappers:

```rust
let csrf     = wikibot.blood.token("csrf") ?      // generic kind
let patrol   = wikibot.blood.patrol_token() ?     // type=patrol
let watch    = wikibot.blood.watch_token() ?      // type=watch
let rollback = wikibot.blood.rollback_token() ?   // type=rollback
let authinfo = wikibot.blood.authmanagerinfo_token() ? // type=authmanagerinfo (AuthManager flows)
let del      = wikibot.blood.delete_token() ?     // csrf token (no type=delete)
let mv       = wikibot.blood.move_token() ?       // csrf token (no type=move)
let imp      = wikibot.blood.import_token() ?     // csrf token (no type=import)
// each returns wikibot.blood.EditToken { token }
```

MediaWiki does not accept `delete`, `move` or `import` as token types — those actions use the csrf token — so `delete_token()`, `move_token()` and `import_token()` delegate to `edit_token()`. All declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }`. `edit_token()` / `login_token()` still exist for the `csrf` / `login` kinds. `authmanagerinfo_token()` is `token("authmanagerinfo")` — used by AuthManager flows that query authentication requests; `Wiki.Fake` serves it as `test-authmanagerinfo-token`.

### OAuth 2.0 bearer (v0.4)

`Wiki.Live` reads the `WIKI_ACCESS_TOKEN` environment variable (exported-but-empty env vars count as unset, so `WIKI_ACCESS_TOKEN=` does not break requests). When it is set and OAuth 1.0a is not configured (the four `WIKI_OAUTH1_*` variables take precedence), every GET and POST request gets `Authorization: Bearer <token>` (via `with_bearer`), including `login` and `edit` POSTs. When neither OAuth 1.0a nor a bearer token is set, no `Authorization` header is added. For explicit config, `wikibot.blood.Wiki.LiveAt(api_base, user_agent, .Some(token))` sends the same header with no env reads (it needs only `http.Client`); `Wiki.LiveConfig(config)` uses `config.oauth1` first, then `config.access_token`; `Upload.Live` / `Upload.LiveAt` are Bearer-only. Pure helper `wikibot.blood.oauth2_header(token)` builds the header value.

```sh
WIKI_ACCESS_TOKEN="your-oauth2-bearer-token" blood run
```

Pure helper: `wikibot.blood.oauth2_header("abc") == "Bearer abc"` (no `Wiki` needed; useful if you build requests yourself). OAuth 2.0 tokens are registered on Wikimedia with OAuth grants/scopes; see [OAUTH_GRANTS.md](../../OAUTH_GRANTS.md) and the `wikibot.blood.oauth_grants()` catalogue below.

### OAuth 1.0a signing (`Wiki.Live`, `Wiki.LiveConfig`) and header builders

**Auto-wired in `Wiki.Live`:** when all four environment variables `WIKI_OAUTH1_CONSUMER_KEY`, `WIKI_OAUTH1_CONSUMER_SECRET`, `WIKI_OAUTH1_ACCESS_TOKEN`, `WIKI_OAUTH1_ACCESS_TOKEN_SECRET` are non-empty, every GET and POST is signed with OAuth 1.0a (`Authorization: OAuth ...`). Set **all four or none**: if only some are set (or some are exported-but-empty), the request fails `wikibot.blood.WikiError.ApiError { code: "bad-oauth1-config", info: "set all four WIKI_OAUTH1_* variables or none" }`. OAuth 1.0a takes **precedence over `WIKI_ACCESS_TOKEN`** (bearer is ignored while OAuth 1.0a is configured). Each attempt — including each retry — gets a fresh random nonce (16 bytes from `std.sys.Random`, lowercase hex; random failure → `ApiError { code: "oauth1-nonce", .. }`) and a fresh wall-clock timestamp (Unix seconds from `std.sys.Clock`). The signed parameter set is `action`, `format=json`, `formatversion=2` plus the exact effective request parameters (including `maxlag` when enabled), over `api_base` with the HTTP method. `Wiki.LiveConfig(config)` signs from `config.oauth1` when `.Some(...)` and fails `bad-oauth1-config` when `config.oauth1_incomplete`. **`Wiki.LiveAt`, `Upload.Live` and `Upload.LiveAt` are Bearer-only** and never sign OAuth 1.0a; `Upload` also does not retry.

```sh
WIKI_OAUTH1_CONSUMER_KEY="..." WIKI_OAUTH1_CONSUMER_SECRET="..." \
WIKI_OAUTH1_ACCESS_TOKEN="..." WIKI_OAUTH1_ACCESS_TOKEN_SECRET="..." blood run
```

**Pure header builders** (`oauth.blood`, no `Wiki`, no network):

- `wikibot.blood.oauth1_header(method, url, params, credentials, nonce, timestamp) -> str` builds an RFC 5849 `Authorization: OAuth ...` header signed with HMAC-SHA1 (`std.crypto.hmac_sha1_into`, base64, percent-encoded). Use this directly only for non-MediaWiki requests or custom signing.
- `wikibot.blood.oauth1_signing_params(action: str, params: Vec<(str, str)>) -> Vec<(str, str)>` returns the complete parameter set a MediaWiki API request signs: `("action", action)`, `("format", "json")`, `("formatversion", "2")`, then every entry of `params` in order (repeated keys kept).
- `wikibot.blood.oauth1_signed_header(method, api_base, action, params, credentials, nonce, timestamp) -> str` — convenience over `oauth1_header` that signs the MediaWiki parameter set via `oauth1_signing_params`; `api_base` is the endpoint URL without a query string, `params` are the query (GET) or form (POST) parameters without the fixed `action`/`format`/`formatversion` triple, and `method` is `"GET"` or `"POST"`.

```rust
let creds = wikibot.blood.OAuth1Credentials {
    consumer_key: "consumer-key",
    consumer_secret: "consumer-secret",
    access_token: "access-token",
    access_token_secret: "access-token-secret",
}
let params: Vec<(str, str)> = [("action", "query"), ("titles", "Blood"), ("format", "json")]
let header = wikibot.blood.oauth1_header(
    "GET",
    "https://en.wikipedia.org/w/api.php",   // base URL, no query string
    params,                                  // query/form params, excluding oauth_*
    creds,
    "abc123",                                // nonce
    "1700000000",                            // timestamp (Unix seconds)
)
// header = OAuth oauth_consumer_key="consumer-key", oauth_nonce="abc123",
//          oauth_signature_method="HMAC-SHA1", oauth_timestamp="1700000000",
//          oauth_token="access-token", oauth_version="1.0", oauth_signature="..."
```

- `url` is the base URL **without** a query string; the whole URL is percent-encoded into the signature base string.
- `params` are the request query/form parameters **excluding** any `oauth_*` parameters; the builder adds the six OAuth 1.0a parameters itself, sorts encoded pairs by key then value (byte order, RFC 5849), and joins them with `&`.
- `nonce` and `timestamp` are strings you supply, so fixed inputs give a deterministic header (see `oauth_tests.blood` fixed HMAC-SHA1 vectors; `oauth_tests.blood` also covers `oauth1_signing_params` and `oauth1_signed_header`).
- `wikibot.blood.OAuth1Credentials` is a plain struct (`consumer_key`, `consumer_secret`, `access_token`, `access_token_secret`; derives `std.Json`, `std.Eq`) with no `.new()`; build it as a struct literal.

### Auto re-login (`Wiki.AutoRelogin`)

`wikibot.blood.Wiki.AutoRelogin(method: LoginMethod)` is a forwarding layer that wraps another `Wiki` layer. When a response body carries a MediaWiki API error code `notloggedin`, `assertuserfailed` or `assertbotfailed`, it calls `login(method)` once through the enclosing layer; if login returns `.LoggedIn`, it retries the original request **once** and returns the retry's response. If login returns `.Failed` or `.NeedsInteraction`, or raises any error while logging in, the **original error response is returned unchanged** and no loop is attempted. Successful requests and other errors (for example `blocked`) pass through without logging in. Declares `needs { Wiki } fails { WikiError }`; works with any inner `Wiki` layer (`Wiki.Live`, `Wiki.LiveAt`, `Wiki.LiveConfig`, a fake).

```rust
provide { std.sys.Host } {
    let jar = wikibot.blood.new_cookie_jar() ?
    defer std.sync.Shared.release_mutex(move jar)
    provide { wikibot.blood.Wiki.AutoRelogin(.Bot { username: "MyName@mybot", bot_password: "secret" }), http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, tls.awslc.Live, tls.awslc.Sys } {
        let content = wikibot.blood.page_content("Main Page") ?
        // on notloggedin/assertuserfailed/assertbotfailed, AutoRelogin logs in and retries once
    }
}
```

- **A cookie jar is required** (`new_cookie_jar()` + `http.Client.Cookies(jar)`) or the re-login cookies are not stored and the single retry is typically anonymous again.
- Any error while logging in (including a malformed login response `WikiError.JsonError`, or a `WikiError` such as `ReadOnly`) makes `Wiki.AutoRelogin` return the original error response unchanged; there is no `relogin-json` code.
- Pure helpers: `wikibot.blood.needs_relogin_code(code) -> bool` (true only for exactly `notloggedin`, `assertuserfailed`, `assertbotfailed`) and `wikibot.blood.relogin_auth_failure(body) -> bool` (true when `api_error_of(body)` returns one of those codes; false for `blocked`, `badtoken`, `readonly`, malformed JSON, etc.). These are what `relogin_tests.blood` covers; the forwarding layer itself is compile-checked there.

### Cross-wiki sessions and CentralAuth

Sessions and cookies are **per-wiki**. A successful login on one wiki does not authenticate requests to another wiki, even with a CentralAuth/SUL account: you need one login per wiki. There is no automatic cross-wiki login helper.

- To act on several wikis, log in once per wiki with a shared cookie jar (or one jar per wiki) and an HTTP client that stores cookies per host, or use a global OAuth token (a complete `WIKI_OAUTH1_*` set or `WIKI_ACCESS_TOKEN`) whose grants cover the wikis you need.
- `wikibot.blood.Wiki.LiveAt` and `wikibot.blood.WikiSite` target one site individually; use `wikibot.blood.Wiki.LiveConfig` / `Wiki.LiveAt` per wiki or switch `WIKI_API_BASE`. `wikibot.blood.wikipedia(lang)`, `wikidata()`, `commons()`, `metawiki()` and `api_base_from_page_url(url)` build per-site endpoints.
- `wikibot.blood.Wiki.AutoRelogin` re-authenticates only the wiki served by its inner `Wiki` layer; it does not log in to other wikis for you.

Every action declares `needs { wikibot.blood.Wiki }` and `fails { WikiError }`. Handle what matters:

```rust
match try { wikibot.blood.page_content("No such page xyzzy") ? } {
    .Ok(c) => std.sys.Stdio.write_out(std.bytes.of_str(c.text))?,
    .Err(e) => match e {
        wikibot.blood.WikiError.PageNotFound { title } => std.sys.Stdio.eprintln("missing: $title"),
        wikibot.blood.WikiError.ApiError { code, info } => std.sys.Stdio.eprintln("api $code: $info"),
        wikibot.blood.WikiError.JsonError { message } => std.sys.Stdio.eprintln("bad JSON: $message"),
        _ => std.sys.Stdio.eprintln("other error"),
    },
}
```

## Models

| Model | Holds |
|---|---|
| `wikibot.blood.Page` | `pageid`, `ns`, `title` |
| `wikibot.blood.PageContent` | `pageid`, `title`, `revid`, `text` (the wikitext) |
| `wikibot.blood.Revision` | `revid`, `parentid`, `user`, `timestamp`, `comment` |
| `wikibot.blood.User` | `name`, `id`, `groups` |
| `wikibot.blood.SiteInfo` | `sitename`, `server`, `wikiid`, `generator` |
| `wikibot.blood.EditToken` | `token` (any token kind returned by `token(kind)` / `edit_token()` / `login_token()` / wrappers) |
| `wikibot.blood.UserInfo` | `id: u64`, `name: str`, `anon: bool`, `groups: Vec<str>`, `blocked: bool` (from `meta=userinfo&uiprop=blockinfo\|groups`; has `UserInfo.new()`) |
| `wikibot.blood.UserDetails` | `name: str`, `id: u64`, `groups: Vec<str>`, `rights: Vec<str>`, `editcount: u64`, `blocked: bool` (from `list=users`; has `UserDetails.new()`) |
| `wikibot.blood.ProtectSpec` | `protections: str`, `expiry: str` (struct literal, e.g. `ProtectSpec { protections: "edit=sysop\|move=sysop", expiry: "infinite" }`) |
| `wikibot.blood.OAuth1Credentials` | `consumer_key`, `consumer_secret`, `access_token`, `access_token_secret` (struct literal, no `.new()`; derives `std.Json`, `std.Eq`) |
| `wikibot.blood.WikiConfig` | `api_base`, `user_agent`, `access_token: Option<str>`, `oauth1: Option<OAuth1Credentials>`, `oauth1_incomplete: bool`, `max_retries`, `retry_base_ms`, `retry_max_ms`, `maxlag_seconds`, `min_interval_ms`, `log_level` (derives `std.Json`, `std.Eq`; has `WikiConfig.new()`) |
| `wikibot.blood.OAuthGrant` | `id` (slug), `category`, `name`, `risk`, `description`, `functions: Vec<str>` (derives `std.Json`, `std.Eq`; has `OAuthGrant.new()`) |
| `wikibot.blood.RateLimiter` | `min_interval_ms: u64`, `next_allowed_ms: u64` (derives `std.Eq`, `Copy`; has `RateLimiter.new(min_interval_ms)`) |
| `wikibot.blood.EditOptions` | `summary`, `minor`, `bot`, `watch: Option<bool>`, `section`, `sectiontitle`, `baserevid`, `content_model` |
| `wikibot.blood.EditOutcome` | `pageid`, `title`, `oldrevid`, `newrevid`, `result` (`Success` or `NoChange`; `nochange: true` maps to `NoChange`, and `newrevid` falls back to `oldrevid`, then `0` if the response has neither) |
| `wikibot.blood.PageInfo` | `pageid`, `ns`, `title`, `exists`, `is_redirect`, `size`, `lastrevid`, `contentmodel` |
| `wikibot.blood.SearchResult` | `title`, `ns`, `pageid`, `size`, `wordcount`, `timestamp`, `snippet` |
| `wikibot.blood.SearchSuggestion` | `title`, `ns`, `pageid` |
| `wikibot.blood.PageProp` | `name`, `value` |
| `wikibot.blood.LangLink` | `lang`, `title` |
| `wikibot.blood.ExtLink` | `url` |
| `wikibot.blood.Coordinate` | `lat`, `lon`, `primary`, `globe`, `name` |
| `wikibot.blood.RecentChange` | `rcid`, `revid`, `old_revid`, `ns`, `title`, `pageid`, `user`, `timestamp`, `comment`, `size` |
| `wikibot.blood.NewPage` | `pageid`, `ns`, `title`, `revid`, `user`, `timestamp`, `comment`, `size` |
| `wikibot.blood.LogEvent` | `logid`, `ns`, `title`, `pageid`, `logtype`, `logaction`, `user`, `timestamp`, `comment` |
| `wikibot.blood.Contribution` | `revid`, `parentid`, `user`, `timestamp`, `comment`, `ns`, `title`, `pageid`, `size` |
| `wikibot.blood.Link` | `target`, `label` (from `parse_links`; has `Link.new()`) |
| `wikibot.blood.Category` | `name`, `sortkey` (from `parse_categories`; has `Category.new()`) |
| `wikibot.blood.TemplateParam` | `name`, `value` (one parameter of a `Template`; has `TemplateParam.new()`) |
| `wikibot.blood.Template` | `name`, `params: Vec<TemplateParam>` (from `parse_templates`; has `Template.new()`) |
| `wikibot.blood.Parameter` | `name`, `default` (from `parse_parameters`; has `Parameter.new()`) |
| `wikibot.blood.Section` | `level`, `heading`, `text` (from `parse_sections`; intro is level 0 with empty heading; has `Section.new()`) |
| `wikibot.blood.DiffLine` | `kind` (`"same"`, `"del"`, `"add"`), `text` (from `line_diff`; derives `std.Json`, `std.Eq`) |
| `wikibot.blood.FileInfo` | `title`, `exists`, `url`, `size`, `width`, `height`, `mime`, `sha1` (from `file_info`; derives `std.Json`, `std.Eq`; has `FileInfo.new()`) |
| `wikibot.blood.FileRevision` | `timestamp`, `user`, `comment`, `url`, `size` (one entry from `file_history`; derives `std.Json`, `std.Eq`; has `FileRevision.new()`) |
| `wikibot.blood.StashUpload` | `filekey: str`, `offset: u64`, `filename: str`, `result: str` (state of a stashed or in-progress chunked upload from `stash_upload` / `upload_chunk`; derives `std.Json`, `std.Eq`; has `StashUpload.new()`) |
| `wikibot.blood.Label` | `lang`, `value` (one Wikidata label from `wd_labels`; derives `std.Json`, `std.Eq`; has `Label.new()`) |
| `wikibot.blood.Description` | `lang`, `value` (one Wikidata description from `wd_descriptions`; derives `std.Json`, `std.Eq`; has `Description.new()`) |
| `wikibot.blood.Alias` | `lang`, `value` (one Wikidata alias from `wd_aliases`; derives `std.Json`, `std.Eq`; has `Alias.new()`) |
| `wikibot.blood.Sitelink` | `site`, `title` (one Wikidata sitelink from `wd_sitelinks`; derives `std.Json`, `std.Eq`; has `Sitelink.new()`) |
| `wikibot.blood.Item` | `id`, `labels: Vec<Label>`, `descriptions: Vec<Description>`, `aliases: Vec<Alias>`, `sitelinks: Vec<Sitelink>` (from `wd_item`; derives `std.Json`, `std.Eq`; has `Item.new()`) |
| `wikibot.blood.Property` | `id`, `datatype`, `labels`, `descriptions`, `aliases`, `sitelinks` (from `wd_property`; derives `std.Json`, `std.Eq`; has `Property.new()`) |
| `wikibot.blood.Claim` | `id`, `property`, `rank`, `snaktype`, `value`, `datatype`, `qualifiers_json`, `references_json`, `raw_json` (one Wikidata statement from `wd_get_claims` / `wd_get_claim`; derives `std.Json`, `std.Eq`; has `Claim.new()`) |
| `wikibot.blood.SnakSpec` | `snaktype` (`value` \| `novalue` \| `somevalue`), `value_json` (required for `value`) (derives `std.Json`, `std.Eq`; has `SnakSpec.new()`) |
| `wikibot.blood.QualifierPatch` | `snakhash`, `snaktype`, `value_json` (update for one existing qualifier; derives `std.Json`, `std.Eq`; has `QualifierPatch.new()`) |
| `wikibot.blood.ReferencePatch` | `reference_hash`, `snaks_json` (update for the reference identified by `reference_hash`; derives `std.Json`, `std.Eq`; has `ReferencePatch.new()`) |
| `wikibot.blood.Lexeme` | `id`, `language`, `lexical_category`, `lemmas: Vec<Label>`, `forms: Vec<Form>`, `senses: Vec<Sense>` (from `wd_lexeme`; derives `std.Json`, `std.Eq`; has `Lexeme.new()`) |
| `wikibot.blood.Form` | `id`, `representations: Vec<Label>`, `grammatical_features: Vec<str>` (one lexeme form from `wd_form` / `wd_lexeme_forms`; derives `std.Json`, `std.Eq`; has `Form.new()`) |
| `wikibot.blood.Sense` | `id`, `glosses: Vec<Label>` (one lexeme sense from `wd_sense` / `wd_lexeme_senses`; derives `std.Json`, `std.Eq`; has `Sense.new()`) |
| `wikibot.blood.WikiSite` | `name`, `api_base` (from `sites.blood`: `wikipedia`, `wikidata`, `commons`, `metawiki`; derives `std.Json`, `std.Eq`; has `WikiSite.new()`) |
| `wikibot.blood.DumpPage` | `pageid: u64`, `ns: u64`, `title: str`, `text: str` (one page from `parse_dump`; derives `std.Json`, `std.Eq`; has `DumpPage.new()`) |
| `wikibot.blood.SparqlResponse` | `results: Option<SparqlResults>` (top-level SPARQL JSON results shape; derives `std.Json`; no `.new()`) |
| `wikibot.blood.SparqlResults` | `bindings: Option<Vec<Map<str, std.json.Value>>>` (SPARQL `results` block; derives `std.Json`; no `.new()`) |

Models derive `@derive(std.Json, std.Eq)`, so you can decode API responses yourself with `std.json.decode`. Exceptions: `EditOptions` and `ProtectSpec` derive only `std.Eq` (they are plain structs built as literals or with `EditOptions.new()`); `SparqlResponse` and `SparqlResults` derive only `std.Json`; `RateLimiter` derives `std.Eq, Copy` (not `std.Json`) and is created with `RateLimiter.new(min_interval_ms)`. Every model has an `.new()` placeholder constructor except `SearchResult`, `SearchSuggestion`, `PageProp`, `LangLink`, `ExtLink`, `Coordinate`, `RecentChange`, `NewPage`, `LogEvent`, `Contribution`, `DiffLine`, `SparqlResponse`, `SparqlResults`, `ProtectSpec` and `OAuth1Credentials` (the last two are struct-literal only). Models with `.new()`: `UserInfo`, `FileInfo`, `FileRevision`, `StashUpload`, `Page`, `PageContent`, `Revision`, `User`, `SiteInfo`, `EditToken`, `EditOptions`, `PageInfo`, `EditOutcome`, `WikiSite`, `DumpPage`, `UserDetails`, `Label`, `Description`, `Alias`, `Sitelink`, `Item`, `Property`, `Claim`, `SnakSpec`, `QualifierPatch`, `ReferencePatch`, `Lexeme`, `Form`, `Sense`, `Link`, `Category`, `TemplateParam`, `Template`, `Parameter`, `Section`, `WikiConfig`, `OAuthGrant`. The v0.6 wikitext models (`Link`, `Category`, `TemplateParam`, `Template`, `Parameter`, `Section`, `DiffLine`) are pure data structs. The v0.7 file models (`wikibot.blood.FileInfo`, `wikibot.blood.FileRevision`, `wikibot.blood.StashUpload`) are data structs with `.new()`, `std.Json` and `std.Eq`. The v0.8 and completed Wikidata models (`wikibot.blood.Label`, `wikibot.blood.Description`, `wikibot.blood.Alias`, `wikibot.blood.Sitelink`, `Item`, `Property`, `Claim`, `SnakSpec`, `QualifierPatch`, `ReferencePatch`, `Lexeme`, `Form`, `Sense`) are data structs with `.new()`, `std.Json` and `std.Eq`. The v0.9 `wikibot.blood.WikiSite` model (`sites.blood`) is a data struct with `WikiSite.new()`, `std.Json` and `std.Eq`. The v1.0 `wikibot.blood.DumpPage` model (`dump.blood`) is a data struct with `DumpPage.new()`, `std.Json` and `std.Eq`; `wikibot.blood.SparqlResponse` and `wikibot.blood.SparqlResults` (`sparql.blood`) derive `std.Json` only. `wikibot.blood.WikiConfig`, `OAuthGrant` and `RateLimiter` live in `config.blood`, `grants.blood` and `throttle.blood`. `Page` is a plain data model only; the action functions take page titles as strings.

High-level actions are title-string functions. Lower-level decode targets such as `ApiPage`, `ApiCompare`, `CompareData` and `EditResult` are public too, as are `api_error_of`, `ApiErrorObject` and `ApiErrorEnvelope` if you need to inspect a raw response body yourself.

## Errors

| Variant | When |
|---|---|
| `PageNotFound { title }` | The page does not exist (`missing: true` on `wikibot.blood.page_content` / `wikibot.blood.page_revisions`) |
| `InvalidTitle { title }` | The title is invalid for this wiki (`invalid: true` on `wikibot.blood.page_content` / `wikibot.blood.page_revisions`) |
| `ApiError { code, info }` | MediaWiki returned an API error (`{"error":{"code","info"}}`) for a code without a dedicated variant; `wikibot.blood.decode_body` maps known codes to the variants below. Also used by library helpers for their own codes (e.g. `no-userinfo`, `no-upload-result`, `upload-failed`, `no-rotate-result`, `rotate-failed`, `bad-rotation`, `bad-lang`, `no-entity`, `bad-snaktype`, `bad-value`, `no-claim`, `bad-rank`, `bad-oauth1-config`, `oauth1-nonce`, `bad-header`, `no-fixture`, ...) |
| `NotLoggedIn` | The action needs a logged-in account. Mapped from API codes `notloggedin`, `assertuserfailed`, `assertbotfailed`; also returned by `wikibot.blood.require_login()` when the caller is anonymous (`anon` or `id == 0`) |
| `UserBlocked { info }` | The account is blocked from editing. Mapped from the API codes `blocked` and `autoblocked`; `info` is the API error `info` text |
| `SpamblacklistError { info }` | The edit was rejected by the SpamBlacklist extension (`spamblacklist`); `info` is the API error `info` text |
| `CaptchaError { info }` | A CAPTCHA answer is required or wrong; mapped from `captcha`, `badcaptcha` and `captcha-failed`; `info` is the API error `info` text |
| `ReadOnly { info }` | The wiki is in read-only mode (`readonly`); `info` is the API error `info` text. Not retried by `Wiki.Live` (needs a longer wait than a short backoff) |
| `RateLimited { info }` | The request was rate limited or lagged; mapped from `ratelimited` and `maxlag`; `info` is the API error `info` text. `Wiki.Live` / `Wiki.LiveConfig` retry these codes first and return the final body after retries are exhausted, so `decode_body` surfaces `RateLimited` |
| `EditConflict` | An edit was rejected with `editconflict` (page changed since `baserevid`) |
| `HttpError { status, body }` | The HTTP request failed (non-2xx status; transport failure uses `status: 0`, response-read failure keeps the response status; header construction failures map to `ApiError { code: "bad-header" }`) |
| `JsonError { message }` | The response could not be decoded as JSON (malformed JSON or shape mismatch); `decode_body` maps `std.json.Bad` here, so API calls fail only with `WikiError` |
| `InvalidToken` | A token is missing or invalid: `token(kind)`, `edit_token()` or `login_token()` found an empty/missing token or MediaWiki's anonymous placeholder `+\` |

That is all **13** `WikiError` variants: `InvalidTitle`, `PageNotFound`, `ApiError`, `NotLoggedIn`, `UserBlocked`, `SpamblacklistError`, `CaptchaError`, `ReadOnly`, `RateLimited`, `EditConflict`, `HttpError`, `JsonError`, `InvalidToken`.

`wikibot.blood.api_error_to_wiki_error` maps an `ApiErrorObject` to a typed `WikiError`:

| API `code` | Variant |
|---|---|
| `notloggedin`, `assertuserfailed`, `assertbotfailed` | `NotLoggedIn` |
| `blocked`, `autoblocked` | `UserBlocked { info }` |
| `spamblacklist` | `SpamblacklistError { info }` |
| `captcha`, `badcaptcha`, `captcha-failed` | `CaptchaError { info }` |
| `readonly` | `ReadOnly { info }` |
| `ratelimited`, `maxlag` | `RateLimited { info }` |
| `editconflict` | `EditConflict` |
| anything else | `ApiError { code, info }` |

`user_info()` fails `ApiError { code: "no-userinfo", info: "response has no userinfo" }` when the response has no `query` or no `userinfo`. `decode_body<T>` checks the response for a MediaWiki `error` object before decoding and uses that mapping. `edit_impl` (behind all four edit helpers) also calls `api_error_of` and maps the result with `api_error_to_wiki_error`, but `api_error_of` inspects only top-level `{"error":{"code","info"}}` or `{"errors":[...]}` bodies — not a nested `{"edit":{"error":...}}` object. So a top-level API error surfaces as the mapped variant rather than a JSON decode failure. A `badtoken` rejection is retried once with a fresh token inside `edit_page_with` / `create_page_with`; if the retry still fails, the error is returned. `Wiki.Live` / `Wiki.LiveConfig` retry `maxlag` / `ratelimited` (and HTTP 408/429/500/502/503/504) before the error reaches the caller; see "Reliability, config, logging and throttling".

## Testing without a wiki

Provide `Wiki.Fake` (or `Wiki.TestFake`) and register nothing — it answers canned responses for `query` (siteinfo, tokens, page content) and `edit`:

```rust
test "page_content reads wikitext" {
    provide { wikibot.blood.Wiki.Fake } {
        let content = wikibot.blood.page_content("Main Page") ?
        assert content.title == "Main Page"
        assert content.text == "Hello world"
    }
}
```

`Wiki.Fake` fixtures: `meta=userinfo` returns the anonymous default (`id: 0`, `name: "127.0.0.1"`, `anon: true`, `groups: ["*"]`); tokens are `login` → `test-login-token`, `csrf` → `test-csrf-token`, `patrol` → `test-patrol-token`, `watch` → `test-watch-token`, `rollback` → `test-rollback-token`, `authmanagerinfo` → `test-authmanagerinfo-token`; unknown token types return an empty token map (so `token(kind)` fails with `InvalidToken`; `Wiki.Fake` does not serve file, Wikidata or multipart upload fixtures); `request_post("login", ...)` answers PASS / FAIL / UI based on `lgname` for the existing login fixtures; `edit` returns a success outcome. For custom fixtures (errors, `badtoken`, edit conflicts, missing `userinfo`, `clientlogin` statuses, moderation actions) define your own layer as shown in `rest_tests.blood` (`Wiki.TestFake`), `v02_tests.blood` (`Wiki.V02Fake`), `tokens_tests.blood` (`Wiki.TokensFake`, `Wiki.TokensAnonFake`), `auth_tests.blood` (`Wiki.AuthUserFake`, `Wiki.AuthAnonFake`, `Wiki.AuthBlockedFake`, `Wiki.AuthNoUserinfoFake`, `Wiki.AuthEmptyQueryFake`, `Wiki.AuthLoginFake`), `page_actions_tests.blood` (`Wiki.PageActionFake`, `Wiki.PageActionMoveCheckFake`), `users_tests.blood` (`Wiki.UsersFake`, `Wiki.UsersStaleTokenFake`) and `watchlist_tests.blood` (`Wiki.WatchFake`). `service_tests.blood` has no custom layer — it exercises the default `Wiki.Fake`; `core_tests.blood` has no `Wiki` layer at all (pure model/decoder tests). The v0.6 wikitext tests (`wikitext_tests.blood` 52 tests, `wikitext_ops_tests.blood` 44 tests) are pure — no `Wiki.Fake` / `provide` needed at all. The v0.7 file tests (`files_tests.blood`, 24 tests) use `Wiki.FilesFake` together with `Upload.FilesTestFake` (a fake `Upload` layer) for `upload`, `stash`, chunk and `imagerotate` fixtures; `upload_tests.blood` (5 tests) exercises the pure `multipart_content_type` / `multipart_body` helpers and `Upload.Fake`'s `no-fixture` failure. The v0.8 Wikidata tests (`wikidata_tests.blood`, 16 tests) use `Wiki.WikidataFake`, which answers `wbgetentities` by entity id and props, checks the CSRF token and exact `data` payload on `wbeditentity` POSTs, and covers missing entities, `bad-lang` / `no-entity` errors and API error mapping; `wikidata_claims_tests.blood` (12 tests) uses `Wiki.ClaimsFake` for claims/qualifiers/references/ranks and `wikidata_lexemes_tests.blood` (6 tests) uses `Wiki.LexemeFake` for lexemes/forms/senses. The v0.9 and completed reliability/config tests are pure (no `Wiki` layer): `reliability_tests.blood` (41 tests), `sites_tests.blood` (15 tests), `logging_tests.blood` (15 tests), `throttle_tests.blood` (8 tests), `relogin_tests.blood` (9 tests, `needs_relogin_code` / `relogin_auth_failure` only — the `Wiki.AutoRelogin` layer is compile-checked there), `grants_tests.blood` (16 tests) and `config_tests.blood` (20 tests; `config_from_env` tests provide test `std.sys.Env` layers `ConfigTestEnvOAuth` / `ConfigTestEnvPartial` and `std.sys.Env.Empty`). `oauth_tests.blood` (16 tests) covers the OAuth header builders including `oauth1_signing_params` / `oauth1_signed_header`. The v1.0 tests add pure offline suites — `hashing_tests.blood` (22 tests), `dump_tests.blood` (17 tests), `timestamps_tests.blood` (13 tests) and `proofread_tests.blood` (9 tests) with no `Wiki` layer or fake — plus `sparql_tests.blood` (6 tests), which defines `Wiki.SparqlTestFake` (a canned `Sparql` layer returning bindings, empty results, missing-value rows and a `bad-query` error; no network). All 526 tests pass under `blood test --engine vm`; `page_content` also works there now (the earlier two VM failures were a malformed fake fixture and were fixed).

## What the compiler means

| It says | Write |
|---|---|
| this call needs `http.Client` or `std.sys.Env` | `needs { wikibot.blood.Wiki }` on the function; provide `wikibot.blood.Wiki.Live` in `main` (or `Wiki.LiveAt(api_base, user_agent, bearer)`, which needs only `http.Client` and no `std.sys.Env`; or `Wiki.LiveConfig(config)`, which needs `http.Client`, `std.sys.Clock`, `std.sys.Random`, `std.sys.Stdio` and no `std.sys.Env`) |
| this call needs `wikibot.blood.Upload` | `needs { wikibot.blood.Wiki, wikibot.blood.Upload }` on the function; provide `wikibot.blood.Upload.Live` (needs `http.Client` + `std.sys.Env`) or `Upload.LiveAt(api_base, user_agent, bearer)` (needs only `http.Client`) alongside the `Wiki` layer; `Upload.Fake` fails `no-fixture` |
| `this call needs std.sys.Stdio` after switching to `Wiki.LiveConfig` | `LiveConfig` logs request lines to stderr through `std.sys.Stdio`; provide `std.sys.Stdio` (or keep `Wiki.Live`, which does not log) |
| `Wiki.AutoRelogin` / `Wiki.Throttled` cannot find an inner `Wiki` | provide the forwarding layer in the same block as an inner `Wiki` layer, e.g. `provide { wikibot.blood.Wiki.AutoRelogin(.Bot { .. }), wikibot.blood.Wiki.Live, http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys }` (and a cookie jar for AutoRelogin; `std.sys.Clock` for Throttled) |
| `Wiki.Live` fails `ApiError { code: "bad-oauth1-config", .. }` | either set all four `WIKI_OAUTH1_*` variables or unset all of them (empty counts as unset); clear `WIKI_ACCESS_TOKEN` only if you want anonymous instead of bearer |
| malformed JSON is not handled | API functions fail `{ WikiError }`; `decode_body` maps malformed JSON to `WikiError.JsonError` - handle that variant |
| `wikibot.blood.WikiError` variant is not handled | `WikiError` has 13 variants; handle them all or end with a catch-all: `match e { WikiError.PageNotFound { title } => .., WikiError.InvalidTitle { title } => .., WikiError.EditConflict => .., WikiError.NotLoggedIn => .., WikiError.UserBlocked { info } => .., WikiError.SpamblacklistError { info } => .., WikiError.CaptchaError { info } => .., WikiError.ReadOnly { info } => .., WikiError.RateLimited { info } => .., WikiError.InvalidToken => .., WikiError.ApiError { code, info } => .., WikiError.HttpError { status, body } => .., WikiError.JsonError { message } => .. }` (see the exhaustive catches in `upload_tests.blood`) |
| no impl of `std.Eq` for a model | add `@derive(std.Eq)` to the model struct |
| field of `wikibot.blood.PageInfo` / `wikibot.blood.EditOutcome` not set | build with `wikibot.blood.PageInfo.new()` / `wikibot.blood.EditOutcome.new()`, then assign fields, or supply every field (every `EditOptions` field has a default, so `EditOptions.new()` or a partial literal is fine) |
| `this call needs std.sys.Random` / `std.sys.IoError` is not handled (from `new_cookie_jar`) | add `needs { std.sys.Random } fails { std.sys.IoError }` to your function; call `wikibot.blood.new_cookie_jar() ?` |
| cannot move / use `jar` after `provide` (linear value) | `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys } { .. }` consumes it; release the mutex with `std.sync.Shared.release_mutex(move jar)` after the block |
| `OAuth1Credentials` has no `.new()` | build `wikibot.blood.OAuth1Credentials { consumer_key: .., consumer_secret: .., access_token: .., access_token_secret: .. }` directly |
| calling `wikibot.blood.oauth1_header` inside a `provide { Wiki.Live }` block for no reason | it is pure (no `needs`, no `fails`); call it without providing `Wiki` |
| `std.sys.IoError` is not handled (from `new_cookie_jar`) | add `std.sys.IoError` to the function's `fails` row and use `?` after `wikibot.blood.new_cookie_jar()` |
| `this call needs wikibot.blood.Wiki` on `parse_links` / `parse_templates` / `parse_sections` / `extract_section` / `replace_section` / `substitute` / `cosmetic_changes` / `line_diff` | those v0.6 helpers are pure (no `needs`, no `fails`); call them directly without `provide { Wiki.Live }` and without `?` |
| `extract_section` result used as `str` | it returns `Option<str>`: `let body = wikibot.blood.extract_section(text, heading) ?? ""` or `match` on `.Some(b)` / `.None` |
| `Section.new()` / `Link.new()` etc. not found | the six scanner models (`Link`, `Category`, `TemplateParam`, `Template`, `Parameter`, `Section`) have `.new()`; `DiffLine`, `SparqlResponse` and `SparqlResults` have none — build `wikibot.blood.DiffLine { kind: "same", text: "..." }` as a literal if you need one |
| `this call needs wikibot.blood.Sparql` on `sparql_select` | provide a `Sparql` layer: `wikibot.blood.Sparql.Live("https://query.wikidata.org/sparql")` with `http.ClientFetch(http.ClientFetchConfig.default())`, `http.DnsLookup`, `std.sys.Host`, `tls.awslc.Live`, `tls.awslc.Sys` in production, or your own `layer ... : Sparql` / `wikibot.blood.Sparql.Fake` in tests |
| `sparql_bindings` / `sparql_select` fails `WikiError` | handle `WikiError` (invalid SPARQL JSON is `WikiError.JsonError`) |

Names from pywikibot that don't exist here:

| Not | But |
|---|---|
| `site.pages["Title"]` | `wikibot.blood.page_content("Title")` (or `wikibot.blood.page_info("Title")` for existence/metadata) |
| `page.text = ".."; page.save(summary)` | `wikibot.blood.edit_page("Title", "text", "summary")` |
| `page.save(summary, minor=True, bot=True, watch=...)` | `wikibot.blood.EditOptions.new()` + `wikibot.blood.edit_page_with("Title", "text", opts)` |
| `wikibot.blood.Page.save(createonly=True)` | `wikibot.blood.create_page` / `wikibot.blood.create_page_with` |
| explicit wiki config without env vars | `provide { wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer) }` (needs only `http.Client`) |
| `page.exists()` / `page.isRedirectPage()` | `wikibot.blood.page_info("Title").exists` / `.is_redirect` |
| `page.revisions()` / `page.history()` | `wikibot.blood.page_revisions("Title", limit)` (newest first) |
| comparing revisions | `wikibot.blood.diff_revisions(from_revid, to_revid)` |
| `pywikibot.Site().login()` | `wikibot.blood.login(.User { username, password })` or `wikibot.blood.login(.Bot { username, bot_password })` |
| `pywikibot.Site().userinfo` / `is_blocked()` | `wikibot.blood.user_info()` → `.blocked`, `.groups`, `.id`, `.name`, `.anon`; `wikibot.blood.require_login()` fails `NotLoggedIn` when anonymous |
| `pywikibot.Site().tokens[...]` | `wikibot.blood.token(kind)` (or `patrol_token()`, `watch_token()`, `rollback_token()`, `delete_token()` / `move_token()` / `import_token()` which return the csrf token, `edit_token()`, `login_token()`) |
| OAuth 2.0 login | set `WIKI_ACCESS_TOKEN` (sent by `Wiki.Live` as `Authorization: Bearer <token>`) or provide `Wiki.LiveAt(api_base, user_agent, .Some(token))` |
| OAuth 1.0a signing | set all four `WIKI_OAUTH1_*` variables and `Wiki.Live` / `Wiki.LiveConfig` signs automatically; or call `wikibot.blood.oauth1_signed_header(method, api_base, action, params, creds, nonce, timestamp)` / `wikibot.blood.oauth1_header(method, url, params, creds, nonce, timestamp)` yourself |
| upload a local file (`site.upload(...)`) | `wikibot.blood.upload_file(filename, data, comment, ignore_warnings)` or `upload_file_chunked(...)` from `files.blood` (needs `Wiki` + `Upload`); `upload_from_url` for a URL |
| watchdog re-login | provide `wikibot.blood.Wiki.AutoRelogin(method)` over `Wiki.Live` with a cookie jar |
| retry / rate limit / throttle loop | built into `Wiki.Live` (`WIKI_MAX_RETRIES`, `WIKI_MAXLAG`, `WIKI_MIN_INTERVAL_MS`) or `Wiki.LiveConfig`; shared limiter via `wikibot.blood.Wiki.Throttled(wikibot.blood.new_rate_limiter(ms))` |
| 2FA / OATH login | `wikibot.blood.login_2fa(method, code)` |
| `wikibot.blood.Page.save()` | `wikibot.blood.edit_page` (create: `wikibot.blood.create_page`; full control: `wikibot.blood.edit_page_with` / `wikibot.blood.create_page_with`) |

Note the API shape difference: pywikibot mutates a `Page` object (`page.text = ...; page.save()`), while wikibot.blood passes the title string directly (`edit_page_with(title, text, options)`). `Page` exists only as a data model.

## Common mistakes

- Every wiki action `fails { WikiError }` — add both to the `fails` row or handle them.
- `Wiki.Live` hits `https://en.wikipedia.org/w/api.php` by default; set `WIKI_API_BASE` for another wiki. Set `WIKI_USER_AGENT` to your bot's `name/version (contact)` for Wikimedia. Empty exported env vars are treated as unset. For explicit config (and no env reads), provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer)`: it needs only `http.Client` and sends `Authorization: Bearer <bearer>` when `bearer` is `.Some(token)`.
- **Login is not the same as edit authentication:** `login` authenticates the session, but the session cookies only persist if a cookie store (`http.Client.Cookies`) is wired into the HTTP client — use `wikibot.blood.new_cookie_jar()` and `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.ClientFetch(http.ClientFetchConfig.default()), http.DnsLookup, std.sys.Host, tls.awslc.Live, tls.awslc.Sys }`, then `std.sync.Shared.release_mutex(move jar)`; otherwise later calls are treated as anonymous. `edit_page` / `create_page` still fetch a fresh `csrftoken`.
- `login` never throws on a wrong password — it returns `.Failed { reason, message }`. Check the `LoginResult` variant; don't assume success. MediaWiki `action=login` results are `Success` / `Failed` / `NeedToken` / `WrongToken` / `Aborted` (mapped to `LoggedIn` / `Failed` / `Failed` / `Failed` / `Failed`), with `UI` → `NeedsInteraction`; legacy `PASS` / `FAIL` fixtures are still accepted. If the account has 2FA, finish with `wikibot.blood.login_2fa(method, code)`, which POSTs `action=clientlogin` with `username`, `password`, `logintoken` and `OATHToken=<code>` and decodes `clientlogin.status` (`PASS` → `LoggedIn`, `FAIL` → `Failed`, `UI` / `REDIRECT` → `NeedsInteraction`, `RESTART` → `Failed`).
- OAuth 2.0 bearer is environment-driven in `Wiki.Live`: set `WIKI_ACCESS_TOKEN` and it sends `Authorization: Bearer <token>` on GET and POST (an empty value counts as unset). For explicit config without env reads, provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, .Some(token))`, which needs only `http.Client`. `wikibot.blood.oauth2_header(token)` builds the same header value. OAuth 1.0a is auto-wired into `Wiki.Live` and `Wiki.LiveConfig`: set **all four** `WIKI_OAUTH1_CONSUMER_KEY`, `WIKI_OAUTH1_CONSUMER_SECRET`, `WIKI_OAUTH1_ACCESS_TOKEN`, `WIKI_OAUTH1_ACCESS_TOKEN_SECRET` (or `config.oauth1 = .Some(creds)`), and every GET/POST is signed with a fresh nonce + timestamp per attempt; OAuth 1.0a wins over `WIKI_ACCESS_TOKEN`. Partial OAuth 1.0a config fails `ApiError { code: "bad-oauth1-config", .. }`; unset all four or set all four. `Wiki.LiveAt`, `Upload.Live` and `Upload.LiveAt` stay Bearer-only.
- `wikibot.blood.oauth1_header` takes the base URL **without** a query string and `params` **without** any `oauth_*` pairs; pass `nonce` and `timestamp` as strings (e.g. `"1700000000"`).
- API auth/block errors are typed now: `notloggedin` / `assertuserfailed` / `assertbotfailed` → `wikibot.blood.WikiError.NotLoggedIn`, `blocked` / `autoblocked` → `wikibot.blood.WikiError.UserBlocked { info }`, `spamblacklist` → `SpamblacklistError { info }`, `captcha` / `badcaptcha` / `captcha-failed` → `CaptchaError { info }`, `readonly` → `ReadOnly { info }`, `ratelimited` / `maxlag` → `RateLimited { info }`, `editconflict` → `EditConflict`, other codes → `ApiError { code, info }`. Match `NotLoggedIn` and `UserBlocked` instead of catching `ApiError` for those. `user_info()` with no `query`/`userinfo` object fails `ApiError { code: "no-userinfo", info: "response has no userinfo" }`.
- `wikibot.blood.token(kind)` fails with `InvalidToken` when the response lacks a `<kind>token`, the token is empty (e.g. an unknown type), or the value is MediaWiki's anonymous placeholder `+\`. Valid token kinds are `csrf`, `login`, `patrol`, `watch`, `rollback`, `authmanagerinfo` (use `authmanagerinfo_token()`); `delete_token()` / `move_token()` / `import_token()` return the csrf token because MediaWiki has no delete/move/import token types.
- `Wiki.Live` retries by default: `WIKI_MAX_RETRIES` defaults to 2 (set `0` to disable), `WIKI_RETRY_BASE_MS` 500, `WIKI_RETRY_MAX_MS` 30000; `Wiki.LiveAt` and `Upload.Live`/`Upload.LiveAt` do **not** retry. `Wiki.Live` honors `WIKI_MAXLAG` and `WIKI_MIN_INTERVAL_MS` but ignores `WIKI_LOG`; use `Wiki.LiveConfig(config)` for `WIKI_LOG`-style request logging (it writes `[info] METHOD action` to stderr and needs `std.sys.Stdio`). `config_from_pairs` / `config_from_env` are pure / env-only and never touch the network; `config_from_pairs` takes the last non-empty value and treats empty as unset. `RateLimiter.reserve` mutates `next_allowed_ms` and returns the wait in ms; `Wiki.Throttled(new_rate_limiter(ms))` is the shared sliding limiter, `WIKI_MIN_INTERVAL_MS` is only a fixed pre-request sleep.
- `Wiki.AutoRelogin(method)` retries a `notloggedin` / `assertuserfailed` / `assertbotfailed` response at most **once** after a successful `login(method)` through the enclosing `Wiki` layer; if login fails it returns the original error response (the caller still gets `NotLoggedIn` after `decode_body`), and it never loops. It needs a cookie jar (`new_cookie_jar()` + `http.Client.Cookies(jar)`) or the re-login cookies are lost. Cross-wiki note: sessions are per-wiki, even with CentralAuth — log in once per wiki with a shared jar per host or use global OAuth (all four `WIKI_OAUTH1_*` or `WIKI_ACCESS_TOKEN`); there is no automatic cross-wiki login helper, `Wiki.LiveAt` / `WikiSite` target one site each, and `AutoRelogin` re-authenticates only its inner layer's wiki.
- `new_cookie_jar()` is linear and falls under `std.sys.Random` / `std.sys.IoError`; don't drop the jar, pass it to `http.Client.Cookies(jar)` and release with `std.sync.Shared.release_mutex(move jar)` after the `provide` block.
- `edit_page_with` / `create_page_with` take `EditOptions` by value; build with `EditOptions.new()` and assign fields before the call (`opts.minor = true`), don't try struct-literal construction with every field.
- To handle an edit conflict, match `WikiError.EditConflict`; for any other API rejection match `WikiError.ApiError { code, info }`. A `badtoken` is already retried once for you.
- `create_page_with` sends `createonly=1`: MediaWiki rejects the edit if the title exists (an API error, not a silent overwrite).
- Edits are form-encoded POSTs (`Wiki.request_post("edit", ...)`); `Wiki.request` is GET only. Use `request_post` in a custom fake layer for edits and login.
- `page_revisions` returns revisions newest first and clamps `limit` to `1..=500`; to diff the latest change pass the previous revision's `revid` as `from_revid` and the newest as `to_revid`.
- v0.3 list functions already follow `continue` for you: pass a `limit` and don't slice or loop. `limit == 0` makes no request; the loop stops after 200 rounds. `intersect_pages` / `union_pages` / `filter_pages` are pure (no `Wiki` needed). `page_info_many` takes a `Vec<str>` and batches 50 titles per request joined with `|`.
- v0.5 moderation helpers are ordinary `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }` functions: `delete_page`, `undelete_page`, `move_page(title, new_title, reason, redirect)`, `rename`, `protect_page(title, reason, ProtectSpec { protections, expiry })`, `unprotect_page`, `patrol_page(revid)`, `purge_page(title)`, `user_details(name)`, `user_groups(name)`, `block_user(user, reason, expiry, anon_only)`, `unblock_user(user, reason)`, `watch_page(title)`, `unwatch_page(title)`, `watchlist(limit)`. `ProtectSpec` is built as a struct literal (no `.new()`); `UserDetails` has `UserDetails.new()`. `move_page` sends `noredirect=1` only when `redirect` is `false`; `block_user` sends `anononly=1` only when `anon_only` is `true`; `user_details` fails `ApiError { code: "no-user" }` when the response has no user. `watchlist(limit)` follows continuation and makes no request for `limit == 0`.
- v0.6 wikitext helpers are **pure** (`wikitext.blood`, `wikitext_ops.blood`): no `Wiki` service, no `needs`, no `fails`, no `provide`. `parse_templates` returns only top-level templates (nested ones stay verbatim in parameter values; positional params are named `"1"`, `"2"`, …); `parse_links` skips `Category:` / `File:` / `Image:`; `parse_sections` emits a level-0 intro section only when non-empty. `extract_section` returns `Option<str>` (`.None` when missing) and `replace_section` appends a new `== heading ==` section when absent. `substitute` leaves unknown parameters without a default untouched and the first matching key wins. `cosmetic_changes` trims trailing whitespace, normalizes `==Title==` → `== Title ==`, collapses 3+ newlines to 2 and ends with exactly one newline. `line_diff` returns `Vec<DiffLine>` with `kind` `"same"` / `"del"` / `"add"` (deletion before addition) and ignores a trailing newline. These are simple scanners — no comment / `<nowiki>` / `<pre>` / `<ref>` handling.
- v0.7 file helpers (`files.blood`) are ordinary `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }` functions: `file_info(title)`, `file_history(title, limit)`, `file_url(title)`, `upload_from_url(filename, source_url, comment, ignore_warnings)`, `file_usage(file, limit)`. `file_info` returns `exists = false` with default fields for a missing file and does not fail; `file_url` returns `""` for a missing file; `file_history` follows `iicontinue`, caps at 200 rounds and makes no request for `limit == 0` (`iilimit=50` per request). `upload_from_url` sends `ignorewarnings=1` only when `ignore_warnings` is `true`, returns the filename on `Success`, and fails `ApiError { code: "upload-failed", info: <result> }` for any other result (e.g. `Warning`) or `ApiError { code: "no-upload-result", .. }` when the response has no `upload` object. `file_usage` is the Commons alias for `image_usage`.
- Multipart uploads (`files.blood` + `upload.blood`): `upload_file(filename, data, comment, ignore_warnings)`, `overwrite_file(filename, data, comment)`, `stash_upload(filename, data, ignore_warnings)`, `upload_chunk(filename, filekey, offset, file_size, data, ignore_warnings)` and `upload_file_chunked(filename, data, comment, chunk_size, ignore_warnings)` declare `needs { wikibot.blood.Wiki, wikibot.blood.Upload }` — providing only `Wiki` is a compile error. `commit_stashed_upload(filekey, filename, comment, ignore_warnings)` and `rotate_file(title, rotation, tags)` need only `Wiki`. Always provide both layers in production (`Wiki.Live` + `Upload.Live`, or `Wiki.Fake` + your fake `Upload`; `Upload.Fake` always fails `no-fixture`) — `Upload.Live` reads only `WIKI_API_BASE`, `WIKI_USER_AGENT`, `WIKI_ACCESS_TOKEN` (Bearer), has no OAuth 1.0a, no retries, no maxlag/throttle/log hooks, and `Upload.LiveAt(api_base, user_agent, bearer)` is explicit-config Bearer-only. `upload_file_chunked` falls back to a single `upload_file` when `data.len() <= chunk_size`, fails `bad-chunk-size` for `chunk_size == 0`, advances offsets by local chunk length, and fails `no-filekey` if no `filekey` comes back. `rotate_file` is `action=imagerotate` with rotation `90`/`180`/`270` only (`bad-rotation` otherwise; `rotate-failed` / `no-rotate-result` on failure) and the module is disabled on Wikimedia wikis. Direct/stash/commit uploads raise `upload-failed` for any non-`Success` `upload.result` and `no-upload-result` when the `upload` object is absent; chunk uploads accept `Continue` (non-final) and `Success` (final), rejecting other results, and non-final chunks must meet `$wgMinUploadChunkSize`.
- v0.8 Wikidata helpers (`wikidata.blood`) are ordinary `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError }` functions: `wd_labels(id)`, `wd_descriptions(id)`, `wd_aliases(id)`, `wd_sitelinks(id)`, `wd_set_label(id, lang, value)`, `wd_set_description(id, lang, value)`. Point the layer at Wikidata with `Wiki.LiveAt("https://www.wikidata.org/w/api.php", ua, token)` or `WIKI_API_BASE`. Reads use `action=wbgetentities` and a missing entity returns an empty `Vec`; aliases are flattened across languages; `wd_sitelinks` falls back to the map key for `site`. Writes use `action=wbeditentity` with a CSRF token and JSON-encoded `data`; empty `lang` fails `ApiError { code: "bad-lang" }` and a response without `entity` fails `ApiError { code: "no-entity" }`. Entity reads: `wd_item(id)` / `wd_property(id)` return `Option<Item>` / `Option<Property>` (`.None` when missing; `Property` adds `datatype`).
- Wikidata claims (`wikidata_claims.blood`, all `needs { Wiki } fails { WikiError }`): reads `wd_get_claims(entity)`, `wd_get_claims_for(entity, property)`, `wd_get_claim(claim_id)` (`props=references`, returns `Vec<Claim>` / `Option<Claim>`). Writes (CSRF token, `summary` sent only when non-empty): `wd_add_claim(entity, property, snak: SnakSpec, summary) -> str` (GUID), `wd_remove_claim(claim_id, summary) -> bool`, `wd_set_claim_value(claim_id, snak: SnakSpec, summary) -> bool`, `wd_add_qualifier(claim_id, property, snak: SnakSpec, summary)`, `wd_set_qualifier(claim_id, patch: QualifierPatch, summary)`, `wd_remove_qualifier(claim_id, qualifier_hash, summary)`, `wd_add_reference(claim_id, snaks_json, summary)`, `wd_set_reference(claim_id, patch: ReferencePatch, summary)`, `wd_remove_reference(claim_id, reference_hash, summary)`, `wd_set_claim_rank(claim_id, rank, summary)` — all return `bool`. Snak validation before any request: bad `snaktype` → `bad-snaktype`, blank `value_json` for `value` → `bad-value`; failure codes are `no-claim` / `remove-failed` / `set-value-failed` / `add-qualifier-failed` / `set-qualifier-failed` / `remove-qualifier-failed` / `add-reference-failed` / `set-reference-failed` / `remove-reference-failed` / `no-claim` (missing claim during rank fetch) / `set-rank-failed`; rank must be `preferred` / `normal` / `deprecated` else `bad-rank`. A write succeeds only on a truthy `success` field (bool true, positive number, or non-empty string other than `"0"`). `Claim` exposes `id`, `property`, `rank`, `snaktype`, `value`, `datatype`, `qualifiers_json`, `references_json`, `raw_json`.
- Wikidata lexemes (`wikidata_lexemes.blood`): `wd_lexeme(id) -> Option<Lexeme>`, `wd_form(id) -> Option<Form>`, `wd_sense(id) -> Option<Sense>`, `wd_lexeme_lemmas(id) -> Vec<Label>`, `wd_lexeme_forms(id) -> Vec<Form>`, `wd_lexeme_senses(id) -> Vec<Sense>`; `GET wbgetentities&ids=<id>` without `props`, `.None` for a missing entity, empty `Vec` when the lexeme is missing. Models: `Lexeme { id, language, lexical_category, lemmas, forms, senses }`, `Form { id, representations: Vec<Label>, grammatical_features: Vec<str> }`, `Sense { id, glosses: Vec<Label> }`. SPARQL SELECT queries ship in v1.0 (`sparql.blood`).
- v0.9 helpers are **pure** (`reliability.blood`, `sites.blood`): no `Wiki` service, no `needs`, no `fails`. `retry_delay_ms(attempt, base_ms, max_ms)` is `min(max_ms, base_ms * 2^(attempt - 1))` (attempt 0 = 1, saturating); `retry_plan(attempts, base_ms, max_ms)` returns the delays for attempts `1..=attempts`; `is_retryable_status` is true only for 408/429/500/502/503/504; `retry_after_seconds` accepts integer seconds only (HTTP-date/empty/invalid → `.None`); `maxlag_ok(lag, maxlag)` is `lag <= maxlag`. `WikiSite { name, api_base }` + `WikiSite.new()`, `wikipedia(lang)`, `wikidata()`, `commons()`, `metawiki()`, and `api_base_from_page_url(url)` (returns `/w/api.php` for a page URL, strips queries from existing API URLs, returns schemeless input trimmed). Use a site with `Wiki.LiveAt(site.api_base, user_agent, token)` or `Wiki.LiveConfig`. Pure reliability helpers also include `should_retry_api_code(code)` (`maxlag` / `ratelimited` only), `retry_delay_with_after(attempt, base_ms, max_ms, retry_after: Option<str>)` (`max(backoff, min(seconds*1000, max_ms))`) and `maxlag_params(params, maxlag_seconds)` (appends `maxlag` when `> 0` and absent). Retries/backoff/`maxlag`/throttling **are** wired into `Wiki.Live` and `Wiki.LiveConfig` (defaults: 2 retries, 500 ms base, 30000 ms cap, maxlag off, min interval off; `WIKI_LOG` ignored by `Wiki.Live`); config/logging helpers live in `config.blood` / `logging.blood`, the shared limiter in `throttle.blood` (`RateLimiter`, `new_rate_limiter`, `Wiki.Throttled`), OAuth grants in `grants.blood`, and `WikiError` now has 13 variants including `SpamblacklistError`, `CaptchaError`, `ReadOnly` and `RateLimited`. `Wiki.LiveAt`, `Upload.Live` and `Upload.LiveAt` remain one-shot (no retries/OAuth 1.0a/throttle/logging). OAuth 1.0a is auto-wired into `Wiki.Live` / `Wiki.LiveConfig` via the four `WIKI_OAUTH1_*` variables (partial config → `bad-oauth1-config`, fresh nonce+timestamp per attempt); `oauth1_signing_params` and `oauth1_signed_header` build the MediaWiki signature; `Wiki.AutoRelogin(method)` retries once on `notloggedin`/`assertuserfailed`/`assertbotfailed` after login (cookie jar required); see "Logging in" and "Reliability, config, logging and throttling".
- v1.0 helpers in `hashing.blood`, `dump.blood`, `timestamps.blood` and `proofread.blood` are **pure** (`needs` no service, `fails` nothing): `fnv1a64(text)`, `tokenize(text)`, `simhash64(text)`, `hamming_distance(a, b)`, `is_near_duplicate(a, b, max_distance)`, `xml_unescape(text)`, `parse_dump(xml)`, `dump_titles(xml)`, `rfc3339_valid(value)`, `rfc3339_normalize(value)`, `rfc3339_year(value)`, `rfc3339_date(value)`, `mediawiki_timestamp_valid(value)`, `index_title(index)`, `page_title(index, page)`, `is_proofread_page(title)`, `proofread_page_number(title)`, `proofread_index_of(title)` — call them without `provide` and without `?`. `simhash64` weights token bits ±1 (empty text → `0`, single token → `fnv1a64(token)`); `parse_dump` is a lightweight scanner (first `<id>` is `pageid`, basic entities only, not full XML); `rfc3339_year` and `rfc3339_date` are shape-only, not calendar validation; `mediawiki_timestamp_valid` requires a valid RFC 3339 ending in uppercase `Z`. `sparql_select(query)` declares `needs { Sparql } fails { WikiError }`, and `sparql_bindings(json)` declares `fails { WikiError }`. `Sparql.Live(endpoint)` needs `http.Client` (not `Wiki`) and sends GET `${endpoint}?query=<encoded>&format=json` with `Accept: application/sparql-results+json` and `DEFAULT_USER_AGENT`; provide `http.ClientFetch(http.ClientFetchConfig.default())`, `http.DnsLookup`, `std.sys.Host`, `tls.awslc.Live`, `tls.awslc.Sys` and `wikibot.blood.Sparql.Live(...)`. `Sparql.Fake` always fails `ApiError { code: "no-fixture" }`; tests define their own `Sparql` layer (as in `sparql_tests.blood`).
- `namespace` only organizes your own items; it is not an alias for a dependency. To build on the library, wrap calls in your own functions/package, provide your own `Wiki` layer for caching/logging/fakes, or wrap `Page` in your own struct — always write the `wikibot.blood.` prefix for library items.
