---
name: wikibot-blood
description: Build, change, test or debug a MediaWiki bot with wikibot.blood, the pywikibot-alike client framework for the Blood language. Use when a task touches `wikibot.blood.page_content`, `wikibot.blood.edit_page_with`, `wikibot.blood.EditOptions`, `wikibot.blood.page_info`, `wikibot.blood.page_revisions`, `wikibot.blood.diff_revisions`, `wikibot.blood.search`, `wikibot.blood.allpages`, `wikibot.blood.recent_changes`, `wikibot.blood.category_members`, `wikibot.blood.delete_page`, `wikibot.blood.move_page`, `wikibot.blood.protect_page`, `wikibot.blood.patrol_page`, `wikibot.blood.purge_page`, `wikibot.blood.user_details`, `wikibot.blood.block_user`, `wikibot.blood.watchlist`, `wikibot.blood.parse_links`, `wikibot.blood.parse_categories`, `wikibot.blood.parse_templates`, `wikibot.blood.parse_parameters`, `wikibot.blood.parse_sections`, `wikibot.blood.extract_section`, `wikibot.blood.replace_section`, `wikibot.blood.substitute`, `wikibot.blood.cosmetic_changes`, `wikibot.blood.line_diff`, `wikibot.blood.file_info`, `wikibot.blood.file_history`, `wikibot.blood.file_url`, `wikibot.blood.upload_from_url`, `wikibot.blood.file_usage`, `wikibot.blood.wd_labels`, `wikibot.blood.wd_descriptions`, `wikibot.blood.wd_aliases`, `wikibot.blood.wd_sitelinks`, `wikibot.blood.wd_set_label`, `wikibot.blood.wd_set_description`, `wikibot.blood.Label`, `wikibot.blood.Description`, `wikibot.blood.Alias`, `wikibot.blood.Sitelink`, `wikibot.blood.Wiki`, `wikibot.blood.WikiError`, `wikibot.blood.Wiki.Fake`, `wikibot.blood.UserInfo`, `wikibot.blood.UserDetails`, `wikibot.blood.ProtectSpec`, `wikibot.blood.Link`, `wikibot.blood.Template`, `wikibot.blood.Category`, `wikibot.blood.Section`, `wikibot.blood.Parameter`, `wikibot.blood.DiffLine`, `wikibot.blood.FileInfo`, `wikibot.blood.FileRevision`, `wikibot.blood.retry_delay_ms`, `wikibot.blood.retry_plan`, `wikibot.blood.is_retryable_status`, `wikibot.blood.retry_after_seconds`, `wikibot.blood.maxlag_ok`, `wikibot.blood.WikiSite`, `wikibot.blood.wikipedia`, `wikibot.blood.wikidata`, `wikibot.blood.commons`, `wikibot.blood.metawiki`, `wikibot.blood.api_base_from_page_url`, `wikibot.blood.fnv1a64`, `wikibot.blood.tokenize`, `wikibot.blood.simhash64`, `wikibot.blood.hamming_distance`, `wikibot.blood.is_near_duplicate`, `wikibot.blood.DumpPage`, `wikibot.blood.xml_unescape`, `wikibot.blood.parse_dump`, `wikibot.blood.dump_titles`, `wikibot.blood.rfc3339_valid`, `wikibot.blood.rfc3339_normalize`, `wikibot.blood.rfc3339_year`, `wikibot.blood.rfc3339_date`, `wikibot.blood.mediawiki_timestamp_valid`, `wikibot.blood.index_title`, `wikibot.blood.page_title`, `wikibot.blood.is_proofread_page`, `wikibot.blood.proofread_page_number`, `wikibot.blood.proofread_index_of`, `wikibot.blood.Sparql`, `wikibot.blood.Sparql.Live`, `wikibot.blood.Sparql.Fake`, `wikibot.blood.sparql_select`, `wikibot.blood.sparql_bindings`, `wikibot.blood.SparqlResponse`, `wikibot.blood.SparqlResults`, `wikibot.blood.login_2fa`, `wikibot.blood.new_cookie_jar`, `wikibot.blood.token`, `wikibot.blood.oauth1_header` or `wikibot.blood.oauth2_header`.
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

Tests provide `Wiki.TestFake` / `wikibot.blood.Wiki.Fake` (an in-memory fake that returns canned MediaWiki JSON), so no network and no account are needed; the v0.3 list tests use their own fakes (`Wiki.QueryFake`, `Wiki.QueryEmptyRandomFake`, `Wiki.PropsFake`, `Wiki.FeedFake`, `Wiki.GraphFake`), `rest_tests.blood` defines `Wiki.TestFake`, `core_tests.blood` has no `Wiki` layer (pure model/decoder tests), and `v02_tests.blood` uses `Wiki.V02Fake`; the v0.4 tests add `Wiki.TokensFake` / `Wiki.TokensAnonFake` (`tokens_tests.blood`), `Wiki.AuthUserFake` / `Wiki.AuthAnonFake` / `Wiki.AuthBlockedFake` / `Wiki.AuthNoUserinfoFake` / `Wiki.AuthEmptyQueryFake` / `Wiki.AuthLoginFake` (`auth_tests.blood`), the pure `oauth_tests.blood`, and `service_tests.blood` (the default `Wiki.Fake` fixtures). The v0.5 tests add `Wiki.PageActionFake` / `Wiki.PageActionMoveCheckFake` (`page_actions_tests.blood`), `Wiki.UsersFake` / `Wiki.UsersStaleTokenFake` (`users_tests.blood`) and `Wiki.WatchFake` (`watchlist_tests.blood`). The v0.6 tests are pure string tests with no `Wiki` layer: `wikitext_tests.blood` (52 tests) and `wikitext_ops_tests.blood` (44 tests). The v0.7 tests use `Wiki.FilesFake` (`files_tests.blood`, 12 tests). The v0.8 tests use `Wiki.WikidataFake` (`wikidata_tests.blood`, 12 tests). The v0.9 tests are pure (no `Wiki` layer): `reliability_tests.blood` (26 tests) and `sites_tests.blood` (15 tests). The v1.0 tests add pure offline suites with no `Wiki` layer or fake â€” `hashing_tests.blood` (22 tests), `dump_tests.blood` (17 tests), `timestamps_tests.blood` (13 tests) and `proofread_tests.blood` (9 tests) â€” plus `sparql_tests.blood` (6 tests), which provides `Wiki.SparqlTestFake` (a canned `Sparql` layer, no network). Production provides `Wiki.Live` (real HTTP to the wiki API, environment-configured) or `Wiki.LiveAt` (explicit config, no env reads). At v1.0, `blood test --engine vm` picks 391 tests: all 391 pass.

## A new bot

`blood new mywiki`, then replace `package.blood` and run `blood pkg lock`:

```rust
Package {
    name: "mywiki"
    entry: "mywiki.main"
    deps: [
        Dep {
            name: "wikibot.blood"
            source: .Git { url: "https://github.com/ItsNyoty/wikibot.blood", tag: "v1.0.0", path: "wikibot" }
            caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
        }
        Dep { name: "tls", source: .Blood, caps: [.Fs] }
        Dep { name: "tls.awslc", source: .Blood, allow_ffi: true, caps: [.Fs, .Random] }
    ]
    grants: [
        Grant { source: .Blood, via: ["wikibot.blood", "http", "schedule"], caps: [.Clock] }
        Grant { source: .Blood, via: ["wikibot.blood", "http"], caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio] }
        Grant { source: .Blood, via: ["wikibot.blood", "http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Keep `toolchain`: another Blood may refuse this version of the library. Point the client at another wiki with the `WIKI_API_BASE` environment variable (defaults to English Wikipedia). `Wiki.Live` sends `User-Agent: wikibot.blood/1.0.0 (https://github.com/ItsNyoty/wikibot.blood)`; override it with `WIKI_USER_AGENT` (name, version and contact, as Wikimedia's User-Agent policy asks). `Wiki.Live` treats exported-but-empty `WIKI_API_BASE`, `WIKI_USER_AGENT` and `WIKI_ACCESS_TOKEN` as unset, so `WIKI_ACCESS_TOKEN=` does not break requests. For explicit configuration without env reads, provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer: Option<str>)` â€” it needs only `http.Client` (no `std.sys.Env`) and sends `Authorization: Bearer <bearer>` when `bearer` is `.Some(token)`.

Blood has no imports, so in your own package every library item is prefixed with the package name: `wikibot.blood.page_content(...)`, `wikibot.blood.EditOptions.new()`, `wikibot.blood.Wiki.Live` / `wikibot.blood.Wiki.LiveAt` / `wikibot.blood.Wiki.Fake`, `wikibot.blood.WikiError`. The examples below already use that form. Prose sometimes uses the short name (`Wiki.Live`, `WikiError`) for readability; in code always write the `wikibot.blood.` prefix.

## Building on wikibot.blood

Blood has no `import` or `use` statements. "Importing" the framework means: declare the `Dep` on `wikibot.blood` in `package.blood` (plus the matching `grants`), provide a `Wiki` layer (`wikibot.blood.Wiki.Live` in production, `wikibot.blood.Wiki.Fake` in tests, or your own), and write the package namespace `wikibot.blood.` in front of every item. `namespace` only organizes your own items â€” it is **not** an alias for a dependency; `namespace wikibot.blood` in your own file does not expose the library's names.

**1. Thin wrapper functions in your own namespace** â€” short, task-shaped names that keep `needs { wikibot.blood.Wiki }` and forward the same errors:

```rust
namespace mybot.wiki

pub fn read(title: str) -> str needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad } {
    let c = wikibot.blood.page_content(title) ?
    c.text
}
```

Callers write `mybot.wiki.read("Main Page")` and still provide a `Wiki` layer.

**2. Your own package on top** â€” make `mybot.wiki` a package depending on `wikibot.blood` that exposes higher-level helpers. Consumers depend on your package and call `mybot.wiki.*`; if they also want raw access they add a direct `Dep` on `wikibot.blood` (dependencies are not re-exported).

**3. Substituting behavior** â€” implement your own layer `layer MyCachedWiki: wikibot.blood.Wiki { ... }` (caching, logging, rate limiting, or a canned fake) and `provide { MyCachedWiki }`; or use the shipped `wikibot.blood.Wiki.Live`, `wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer)` and `wikibot.blood.Wiki.Fake`:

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

**4. Higher-level models** â€” `Page` is a plain data model; wrap it in your own struct + methods that call library functions:

```rust
namespace mybot.wiki

pub struct Article {
    pub page: wikibot.blood.Page,
}

pub fn Article.text(a: Article) -> str needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad } {
    let c = wikibot.blood.page_content(a.page.title) ?
    c.text
}
```

## Read, create and edit

```rust
namespace mywiki

/// Fetch the wikitext of "Blood (programming language)" and print it.
pub fn main() -> u8 {
    provide { wikibot.blood.Wiki.Live, http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
        let content = wikibot.blood.page_content("Blood (programming language)") ?
        std.sys.Stdio.write_out(content.text.to_str()? as [u8]) ?
    }
    0
}
```

| You want to... | Write |
|---|---|
| Read a page's wikitext | `wikibot.blood.page_content("Title")` â†’ `wikibot.blood.PageContent { pageid, title, revid, text }` |
| Edit an existing page | `wikibot.blood.edit_page("Title", "new text", "fix typo")` |
| Edit with options (minor, bot, watch, section, sectiontitle, baserevid) | `wikibot.blood.edit_page_with("Title", "text", options)` â†’ `wikibot.blood.EditOutcome` |
| Create a new page | `wikibot.blood.create_page("Title", "text", "new page")` (fails if the title exists) |
| Create with options | `wikibot.blood.create_page_with("Title", "text", options)` â†’ `wikibot.blood.EditOutcome` |
| Check whether a page exists / is a redirect / its size | `wikibot.blood.page_info("Title")` â†’ `wikibot.blood.PageInfo` |
| List a page's recent revisions | `wikibot.blood.page_revisions("Title", 10)` â†’ `Vec<Revision>` (newest first) |
| Diff two revisions | `wikibot.blood.diff_revisions(from_revid, to_revid)` â†’ HTML diff `str` |
| Search the wiki | `wikibot.blood.search("query", 10)` â†’ `Vec<SearchResult>` |
| Suggest titles for a prefix | `wikibot.blood.prefixsearch("Blo", 10)` â†’ `Vec<SearchSuggestion>` |
| List pages by prefix | `wikibot.blood.allpages("Blood", 10)` â†’ `Vec<Page>` |
| Get one random page | `wikibot.blood.random_page()` â†’ `wikibot.blood.Page` (fails `PageNotFound` if none) |
| Look up info for many titles | `wikibot.blood.page_info_many(titles)` â†’ `Vec<PageInfo>` (batches of 50) |
| Read page props / langlinks / extlinks / coordinates | `wikibot.blood.page_props("Title")`, `wikibot.blood.langlinks("Title")`, `wikibot.blood.extlinks("Title")`, `wikibot.blood.coordinates("Title")` |
| Watch recent changes / new pages / logs | `wikibot.blood.recent_changes(10)`, `wikibot.blood.new_pages(10)`, `wikibot.blood.log_events(10)` |
| List a user's contributions | `wikibot.blood.user_contribs("Alice", 10)` â†’ `Vec<Contribution>` |
| List category members / template transclusions | `wikibot.blood.category_members("Category:Science", 10)`, `wikibot.blood.embedded_in("Template:Stub", 10)` |
| List backlinks / links here / file usage | `wikibot.blood.backlinks("Title", 10)`, `wikibot.blood.links_here("Title", 10)`, `wikibot.blood.image_usage("File:Example.png", 10)` |
| Combine two page lists | `wikibot.blood.intersect_pages(a, b)`, `wikibot.blood.union_pages(a, b)`, `wikibot.blood.filter_pages(pages, keep)` |
| Log in as a user | `wikibot.blood.login(.User { username, password })` |
| Log in as a bot | `wikibot.blood.login(.Bot { username: "User@botname", bot_password })` |
| Log in with a 2FA code | `wikibot.blood.login_2fa(method, "123456")` â†’ `wikibot.blood.LoginResult` |
| Refresh the login token | `wikibot.blood.login_token()` |
| Current user / login check / require login | `wikibot.blood.user_info()` â†’ `wikibot.blood.UserInfo`, `wikibot.blood.is_logged_in()` â†’ `bool`, `wikibot.blood.require_login()` â†’ `wikibot.blood.UserInfo` (fails `NotLoggedIn`) |
| Persist session cookies | `wikibot.blood.new_cookie_jar()` + `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.Client.Live, tls.awslc.Sys, tls.awslc.Live }`; release with `std.sync.Shared.release_mutex(move jar)` |
| Fetch any token kind | `wikibot.blood.token("csrf")` â†’ `wikibot.blood.EditToken` (valid kinds: `csrf`, `login`, `patrol`, `watch`, `rollback`; fails `InvalidToken` if missing/empty or `+\`) |
| Fetch patrol / watch / rollback tokens | `wikibot.blood.patrol_token()`, `wikibot.blood.watch_token()`, `wikibot.blood.rollback_token()` |
| Fetch delete / move / import tokens | `wikibot.blood.delete_token()`, `wikibot.blood.move_token()`, `wikibot.blood.import_token()` â€” these return the csrf token (MediaWiki has no delete/move/import token types) |
| OAuth 2.0 bearer header / env token | `wikibot.blood.oauth2_header(token)` â†’ `"Bearer <token>"`; set `WIKI_ACCESS_TOKEN` for `Wiki.Live`, or provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, .Some(token))` |
| Build an OAuth 1.0a `Authorization` header | `wikibot.blood.oauth1_header(method, url, params, credentials, nonce, timestamp)` â†’ `str` |
| Inspect a site | `wikibot.blood.site_info()` â†’ `wikibot.blood.SiteInfo` |
| Delete / undelete a page | `wikibot.blood.delete_page(title, reason)`, `wikibot.blood.undelete_page(title, reason)` â†’ `str` (title) |
| Move / rename a page | `wikibot.blood.move_page(title, new_title, reason, redirect)`, `wikibot.blood.rename(title, new_title, reason)` â†’ `str` |
| Protect / unprotect a page | `wikibot.blood.protect_page(title, reason, spec)`, `wikibot.blood.unprotect_page(title, reason)` â†’ `str` |
| Patrol a revision / purge a page | `wikibot.blood.patrol_page(revid)`, `wikibot.blood.purge_page(title)` â†’ `bool` |
| Look up another user's details / groups | `wikibot.blood.user_details(name)` â†’ `wikibot.blood.UserDetails`, `wikibot.blood.user_groups(name)` â†’ `Vec<str>` |
| Block / unblock a user | `wikibot.blood.block_user(user, reason, expiry, anon_only)`, `wikibot.blood.unblock_user(user, reason)` â†’ `bool` |
| Watch / unwatch a page | `wikibot.blood.watch_page(title)`, `wikibot.blood.unwatch_page(title)` â†’ `bool` |
| List watched pages | `wikibot.blood.watchlist(limit)` â†’ `Vec<Page>` |
| Parse links / categories / templates / parameters / sections | `wikibot.blood.parse_links(text)`, `wikibot.blood.parse_categories(text)`, `wikibot.blood.parse_templates(text)`, `wikibot.blood.parse_parameters(text)`, `wikibot.blood.parse_sections(text)` |
| Extract / replace a section | `wikibot.blood.extract_section(text, heading)` â†’ `Option<str>`, `wikibot.blood.replace_section(text, heading, new_body)` â†’ `str` |
| Substitute `{{{parameters}}}` | `wikibot.blood.substitute(text, params)` â†’ `str` |
| Cosmetic cleanup / line diff | `wikibot.blood.cosmetic_changes(text)` â†’ `str`, `wikibot.blood.line_diff(old_text, new_text)` â†’ `Vec<DiffLine>` |
| Get file metadata (url, size, mime, sha1) | `wikibot.blood.file_info("File:Example.jpg")` â†’ `wikibot.blood.FileInfo` |
| List a file's upload history | `wikibot.blood.file_history("File:Example.jpg", 10)` â†’ `Vec<wikibot.blood.FileRevision>` |
| Get a file's direct URL | `wikibot.blood.file_url("File:Example.jpg")` â†’ `str` |
| Upload a file from a URL | `wikibot.blood.upload_from_url("File:Example.jpg", source_url, "comment", false)` â†’ `str` (filename) |
| List pages using a file (Commons alias) | `wikibot.blood.file_usage("File:Example.jpg", 10)` â†’ `Vec<wikibot.blood.Page>` |
| Read Wikidata labels / descriptions / aliases / sitelinks | `wikibot.blood.wd_labels("Q42")` â†’ `Vec<wikibot.blood.Label>`, `wikibot.blood.wd_descriptions("Q42")` â†’ `Vec<wikibot.blood.Description>`, `wikibot.blood.wd_aliases("Q42")` â†’ `Vec<wikibot.blood.Alias>`, `wikibot.blood.wd_sitelinks("Q42")` â†’ `Vec<wikibot.blood.Sitelink>` |
| Set a Wikidata label / description | `wikibot.blood.wd_set_label("Q42", "en", "Douglas Adams")`, `wikibot.blood.wd_set_description("Q42", "en", "English writer and humorist")` â†’ `bool` |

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
std.sys.Stdio.write_out("${outcome.newrevid} ${outcome.result}".to_str()? as [u8]) ?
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

v0.3 adds list/query helpers. The list helpers return a `Vec` (empty on no match), while `random_page()` returns a single `Page`. All declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`:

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

- **`limit` + continuation:** every list function taking `limit` returns at most `limit` items and follows MediaWiki `continue` across requests automatically. Chunks: search 50, prefixsearch â‰¤20, most lists 500. Capped at **200 rounds**. `limit == 0` returns an empty `Vec` with **no request**.
- **`page_info_many(titles)`:** batches 50 titles per request joined with `|`; missing/invalid titles come back with `exists: false`. Results are in **API response order** (not guaranteed to match the input order), so match by `title` rather than indexing by input position. `size` is read from `length` only (`length ?? 0`); unlike `page_info`, there is no fallback to `size`.
- **Pure helpers:** `intersect_pages(a, b)` (in `a` order, deduped), `union_pages(a, b)` (deduped by title, first-seen order), `filter_pages(pages, keep)` where `keep: fn(Page) -> bool`. No `Wiki` needed.
- **Paging helpers** (`paging.blood`) for custom list queries: `continue_params(body) -> Option<Vec<(str, str)>>`, `next_params(base, body) -> Option<Vec<(str, str)>>`, `clone_params(params)`. Handles string and numeric continuation values (`sroffset`/`psoffset`) via `std.json.Value`.

## Page management & moderation (v0.5)

v0.5 adds page actions, user administration and watchlist management. Every function below declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`. Edit-like actions fetch a CSRF token (`edit_token()`) themselves; `patrol_page` uses the patrol token and `watch_page` / `unwatch_page` use the watch token.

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

- `delete_page(title, reason)` â€” POST `action=delete` with a CSRF token; returns the title reported by the API (falling back to `title`). Missing `delete` object â†’ `WikiError.ApiError { code: "no-delete-result", .. }`.
- `undelete_page(title, reason)` â€” POST `action=undelete` with a CSRF token; returns the title. Missing `undelete` object â†’ `ApiError { code: "no-undelete-result", .. }`.
- `move_page(title, new_title, reason, redirect)` â€” POST `action=move` (`from`, `to`, `reason`, CSRF token); sends `noredirect=1` when `redirect` is `false`. Returns the destination title. Missing `move` object â†’ `ApiError { code: "no-move-result", .. }`.
- `rename(title, new_title, reason)` â€” `move_page(title, new_title, reason, false)`, i.e. a move leaving no redirect.
- `protect_page(title, reason, spec)` â€” POST `action=protect` (`title`, `protections`, `expiry`, `reason`, CSRF token). `spec` is `wikibot.blood.ProtectSpec { protections, expiry }`, e.g. `ProtectSpec { protections: "edit=sysop|move=sysop", expiry: "infinite" }`. Missing `protect` object â†’ `ApiError { code: "no-protect-result", .. }`.
- `unprotect_page(title, reason)` â€” `protect_page` with empty protections and infinite expiry (`ProtectSpec { protections: "", expiry: "infinite" }`).
- `patrol_page(revid)` â€” POST `action=patrol` (`revid`, patrol token from `patrol_token()`); returns `true`. Missing `patrol` object â†’ `ApiError { code: "no-patrol-result", .. }`.
- `purge_page(title)` â€” GET `action=purge` (`titles=<title>`, no token); returns `true`. Missing `purge` list â†’ `ApiError { code: "no-purge-result", .. }`.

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

- `user_details(name)` â€” `list=users&usprop=groups|rights|editcount|blockinfo` â†’ `UserDetails { name, id, groups, rights, editcount, blocked }`; `blocked` is true when `blockid > 0` or `blockedby` is present. A missing/empty `query.users` (no `query`, no `users`, or empty list) fails `WikiError.ApiError { code: "no-user", info: "response has no user" }`.
- `user_groups(name)` â€” convenience wrapper returning `user_details(name).groups`.
- `block_user(user, reason, expiry, anon_only)` â€” POST `action=block` (`user`, `reason`, `expiry`, CSRF token); adds `anononly=1` only when `anon_only` is `true`. Returns `true`. Missing `block` object â†’ `ApiError { code: "no-block", .. }`.
- `unblock_user(user, reason)` â€” POST `action=unblock` (`user`, `reason`, CSRF token); returns `true`. Missing `unblock` object â†’ `ApiError { code: "no-unblock", .. }`.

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

- `watch_page(title)` â€” POST `action=watch` (`title`, watch token from `watch_token()`); returns `true`.
- `unwatch_page(title)` â€” POST `action=watch` (`title`, `unwatch=1`, watch token); returns `true`.
- `watchlist(limit)` â€” `list=watchlist` (`wlprop=ids|title|flags`, 500 per request), follows continuation via `next_params`, returns at most `limit` `Page` values, caps at 200 rounds, and returns an empty `Vec` with **no request** when `limit == 0`.

```rust
let watched = wikibot.blood.watch_page("Main Page") ?
let unwatched = wikibot.blood.unwatch_page("Main Page") ?
let pages = wikibot.blood.watchlist(50) ?
```

## Wikitext toolkit (v0.6)

v0.6 adds pure wikitext parsing and string helpers in `wikitext.blood` and `wikitext_ops.blood`. **No `Wiki` service, no network, no `needs`/`fails`** â€” just deterministic functions over strings. Call them on text from `wikibot.blood.page_content("Title").text` or on any string.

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
- `parse_templates`: top-level templates only. Positional params are numbered `"1"`, `"2"`, â€¦; named params keep `k=v`; pipes inside nested templates or `[[links]]` are preserved and nested templates stay verbatim in the parameter value.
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

- `extract_section(text, heading)` â€” first heading whose trimmed title equals the trimmed `heading`; returns the body up to the next heading of the same or higher level (or end of text), joined with `"\n"`, or `.None` when no heading matches. One trailing empty body line (for example a blank line before the next heading, or the final newline) is dropped.
- `replace_section(text, heading, new_body)` â€” replaces the existing section body with `new_body`, preserving the heading line's own formatting and everything before/after it. If the heading is absent, makes the text end with a newline and appends `\n== <heading> ==\n\n<new_body>\n`.
- `substitute(text, params)` â€” replaces `{{{name}}}` / `{{{name|default}}}` left to right. Keys and names are compared trimmed; first matching key wins; unknown with a non-empty default uses the default; unknown without a default is left as-is. Values are not rescanned; `{{...}}` templates are untouched.
- `cosmetic_changes(text)` â€” trims trailing spaces/tabs per line, normalizes heading spacing (`==Title==` â†’ `== Title ==`, level preserved), collapses 3+ newlines to 2, and ends with exactly one trailing newline (empty/whitespace-only input â†’ `""`).
- `line_diff(old_text, new_text)` â€” LCS-based (O(mÂ·n)) diff; a trailing newline on either input is ignored. Each `DiffLine` has `kind` (`"same"` | `"del"` | `"add"`) and `text` without its newline; on replacement the `"del"` comes before the `"add"`.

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

v0.7 adds file metadata, history, URL, upload-from-URL and usage helpers in `files.blood`. Every function declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`. Pass the file title (e.g. `"File:Example.jpg"`).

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

- `file_info(title)` â€” `prop=imageinfo&iiprop=url|size|mime|sha1`. A missing file returns `exists = false` with default fields (`""` / `0`); `title` falls back to the title you passed when the API omits it.
- `file_history(title, limit)` â€” `prop=imageinfo&iiprop=timestamp|user|comment|url|size` with `iilimit=50`; follows `iicontinue`, caps at 200 rounds, stops once `limit` revisions are collected, and returns an empty `Vec` with **no request** when `limit == 0`.
- `upload_from_url(filename, source_url, comment, ignore_warnings)` â€” POSTs `action=upload` with `filename`, `url`, `comment` and a fresh CSRF `token` (`edit_token()`); adds `ignorewarnings=1` **only** when `ignore_warnings` is `true`. Returns the filename on a `Success` result; any other result (e.g. `Warning`) fails `wikibot.blood.WikiError.ApiError { code: "upload-failed", info: <result> }`; a response with no `upload` object fails `ApiError { code: "no-upload-result", .. }`.
- `file_url(title)` â€” `file_info(title)?.url`; `""` for a missing file.
- `file_usage(file, limit)` â€” Commons-named alias delegating to `image_usage(file, limit)` (same `Vec<Page>`, `limit` and continuation rules).

**Not yet implemented (planned):** chunked upload, upload stash, image rotation, and full multipart upload/overwrite beyond `upload_from_url`'s `ignore_warnings` flag.

## Wikidata (v0.8)

v0.8 adds Wikidata entity term reads and label/description setters in `wikidata.blood`. Every function declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`. Call with `Wiki.LiveAt("https://www.wikidata.org/w/api.php", ua, token)` or set `WIKI_API_BASE` to Wikidata's API URL.

```rust
provide { wikibot.blood.Wiki.LiveAt("https://www.wikidata.org/w/api.php", "mybot/1.0 (me@example.org)", .None), http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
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

- **Reads** (`GET action=wbgetentities`): `props=labels`, `props=descriptions`, `props=aliases` (flattened across languages), `props=sitelinks` (`site` falls back to the map key). A missing entity returns an empty `Vec`.
- **Writes** (`POST action=wbeditentity` with a CSRF token): `wd_set_label` sends `data` JSON `{"labels":{"<lang>":{"language":"<lang>","value":"<value>"}}}`; `wd_set_description` sends the same with `"descriptions"`. Values are JSON-encoded. Empty `lang` fails `WikiError.ApiError { code: "bad-lang", .. }`; a response without an `entity` fails `WikiError.ApiError { code: "no-entity", .. }`. Both return `true` on success.

**Not yet implemented (planned):** claims add/remove/change, qualifiers, references, ranks, and Lexeme/Form/Sense. (SPARQL SELECT queries ship in v1.0 â€” see the next section.)

## Reliability & scale (v0.9)

v0.9 adds pure resilience helpers in `reliability.blood` and multi-site / family helpers in `sites.blood`. Both modules are plain deterministic functions: **no `Wiki` service, no `needs`, no `fails`, no `provide`**. Retries/backoff/maxlag are **not** wired into `Wiki.Live` yet â€” call them from your own loop or custom layer.

### Retry, backoff, `Retry-After` and maxlag (`reliability.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Delay before retry `attempt` | `wikibot.blood.retry_delay_ms(attempt, base_ms, max_ms)` | `u64` (milliseconds) |
| A whole retry plan | `wikibot.blood.retry_plan(attempts, base_ms, max_ms)` | `Vec<u64>` |
| Is an HTTP status retryable? | `wikibot.blood.is_retryable_status(status)` | `bool` |
| Parse a `Retry-After` header | `wikibot.blood.retry_after_seconds(value)` | `Option<u64>` (seconds) |
| Is replication lag within `maxlag`? | `wikibot.blood.maxlag_ok(lag_seconds, maxlag_seconds)` | `bool` |

- `retry_delay_ms(attempt: u64, base_ms: u64, max_ms: u64) -> u64` â€” `min(max_ms, base_ms * 2^(attempt - 1))`; 1-based (attempt 0 treated like 1); saturating (large attempts clamp to `max_ms`); zero base gives 0; `max_ms < base_ms` returns `max_ms`.
- `retry_plan(attempts: u64, base_ms: u64, max_ms: u64) -> Vec<u64>` â€” delays for attempts `1..=attempts` (e.g. `retry_plan(3, 1000, 60000)` = `[1000, 2000, 4000]`); `attempts == 0` â†’ empty `Vec`.
- `is_retryable_status(status: u16) -> bool` â€” true only for `408`, `429`, `500`, `502`, `503`, `504`.
- `retry_after_seconds(value: str) -> Option<u64>` â€” integer-seconds `Retry-After`; trims whitespace, accepts leading zeros; HTTP-date, empty, negative, non-numeric or out-of-range â†’ `.None`.
- `maxlag_ok(lag_seconds: i64, maxlag_seconds: i64) -> bool` â€” `lag_seconds <= maxlag_seconds`; negative lag is ok.

```rust
let plan = wikibot.blood.retry_plan(5, 1000, 60000)          // [1000, 2000, 4000, 8000, 16000]
let delay = wikibot.blood.retry_delay_ms(2, 1000, 60000)     // 2000
let capped = wikibot.blood.retry_delay_ms(100, 1000, 60000)  // 60000

if wikibot.blood.is_retryable_status(503) {
    match wikibot.blood.retry_after_seconds("5") {
        .Some(secs) => std.sys.Stdio.eprintln("retry after ${secs}s")?,
        .None => std.sys.Stdio.eprintln("no integer Retry-After; use backoff")?,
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
- `wikidata()`, `commons()`, `metawiki()` â†’ `www.wikidata.org`, `commons.wikimedia.org`, `meta.wikimedia.org` with `https://<host>/w/api.php`.
- `api_base_from_page_url(url)` keeps scheme+host and appends `/w/api.php` (`https://test.wikipedia.org/wiki/Main_Page` â†’ `https://test.wikipedia.org/w/api.php`); strips the query from existing `/w/api.php` URLs; `//host/...` is treated as `https://host/...`; a schemeless URL (no `://`) is returned trimmed of surrounding whitespace.

```rust
let site = wikibot.blood.wikipedia("en")
let wd = wikibot.blood.wikidata()     // https://www.wikidata.org/w/api.php
let c = wikibot.blood.commons()       // https://commons.wikimedia.org/w/api.php
let meta = wikibot.blood.metawiki()   // https://meta.wikimedia.org/w/api.php

let base = wikibot.blood.api_base_from_page_url("https://test.wikipedia.org/wiki/Main_Page")
// "https://test.wikipedia.org/w/api.php"

provide { wikibot.blood.Wiki.LiveAt(site.api_base, "mybot/1.0 (me@example.org)", .None), http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
    let content = wikibot.blood.page_content("Main Page") ?
}
```

**Not yet implemented (planned):** wiring retries/backoff/`maxlag` into `Wiki.Live`, throttling/rate limiting, user-config-style configuration + logging, and a richer error taxonomy (`SpamblacklistError`, `CaptchaError`, readonly, rate limit).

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

- `fnv1a64(text)` â€” FNV-1a 64 over UTF-8 bytes (offset basis `14695981039346656037`, prime `1099511628211`, wrapping). `fnv1a64("hello") == 11831194018420276491` (`0xa430d84680aabd0b`); `fnv1a64("") == 14695981039346656037`.
- `tokenize(text)` â€” splits on ASCII space/tab/newline/CR runs, collapses runs, preserves case; empty/whitespace-only â†’ empty `Vec`.
- `simhash64(text)` â€” `tokenize` then `fnv1a64` each token; per bit position add `+1` when the token bit is set and `-1` when clear; output bit `i` is 1 when counter `i > 0`. Empty/whitespace-only â†’ `0`; a single token â†’ `fnv1a64(token)`; duplicate tokens count separately (weight Â±1 each).
- `hamming_distance(a, b)` â€” population count of `a ^ b` (0..=64). `is_near_duplicate(a, b, max_distance)` â€” `hamming_distance(a, b) <= max_distance`.

```rust
let h = wikibot.blood.fnv1a64("hello")                  // 11831194018420276491
let tokens = wikibot.blood.tokenize("the quick  fox")   // ["the", "quick", "fox"]
let a = wikibot.blood.simhash64("the quick brown fox jumps over the lazy dog")
let b = wikibot.blood.simhash64("the quick brown fox jumps over the sleepy dog")
let distance = wikibot.blood.hamming_distance(a, b)
let duplicate = wikibot.blood.is_near_duplicate(a, b, 16)
```

### Dump reading (`dump.blood`, pure)

Lightweight MediaWiki XML dump page extractor â€” a small scanner, **not** a full XML parser.

| You want to... | Write | Returns |
|---|---|---|
| Pages from an XML dump | `wikibot.blood.parse_dump(xml)` | `Vec<wikibot.blood.DumpPage>` |
| Titles of all pages | `wikibot.blood.dump_titles(xml)` | `Vec<str>` |
| Decode basic XML entities | `wikibot.blood.xml_unescape(text)` | `str` |
| Empty `DumpPage` placeholder | `wikibot.blood.DumpPage.new()` | `wikibot.blood.DumpPage` |

- `wikibot.blood.DumpPage` is `{ pageid: u64, ns: u64, title: str, text: str }` (derives `std.Json`, `std.Eq`; `DumpPage.new()` gives zero/empty fields).
- `parse_dump(xml)` â€” scans `<page> ... </page>` blocks in dump order (opening tag attributes accepted); missing numeric fields default to `0`, missing title/text to `""`; the first `<id>` in a page block is `pageid`; self-closing `<text ... />` yields `""`. `dump_titles(xml)` returns the decoded titles in order.
- `xml_unescape(text)` â€” single-pass decode of `&lt;`, `&gt;`, `&quot;`, `&apos;`, `&#039;`, `&amp;` (`&amp;lt;` â†’ `&lt;`, not `<`); unknown entities and hex numeric references stay as-is.
- **Limitations:** not full XML â€” nested/commented `<page>` tags are not understood; content outside `<page>` blocks (including `<siteinfo>`) is ignored; tag names are matched case-sensitively and literally; markup inside `<text>` that looks like `</text>` ends the text early; an unclosed `<page>` is skipped and scanning stops there; basic entities only.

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

- `rfc3339_valid(value)` â€” delegates to `std.time.parse_rfc3339`; **no trimming** (surrounding whitespace makes it invalid).
- `rfc3339_normalize(value)` â€” parses and formats in UTC (`Z`), converting offsets and trimming fractional seconds (`2024-01-01T02:00:00+02:00` â†’ `.Some("2024-01-01T00:00:00Z")`, `.500Z` â†’ `.5Z`); malformed/out-of-range â†’ `.None`.
- `rfc3339_year(value)` â€” first four ASCII digits followed by `-`; `rfc3339_date(value)` â€” first ten bytes with `YYYY-MM-DD` shape. Both are **shape-only**, not calendar validation (`rfc3339_date("2024-99-99T00:00:00Z")` â†’ `.Some("2024-99-99")`); use `rfc3339_valid` to check reality.
- `mediawiki_timestamp_valid(value)` â€” `rfc3339_valid(value) && value.ends_with("Z")`; offsets, lowercase `z`, and trailing whitespace are rejected.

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

- `index_title("Example.djvu")` â†’ `"Index:Example.djvu"`; `page_title("Example.djvu", 5)` â†’ `"Page:Example.djvu/5"`.
- `is_proofread_page(title)` â€” exact `"Page:"` prefix and a `"/"` after it (`"Index:Example.djvu"` is false).
- `proofread_page_number(title)` â€” after `"Page:"`, the bytes after the **last** `"/"` must be a non-empty unsigned decimal `u64` (`"Page:Example.djvu/05"` â†’ `.Some(5)`; `"Page:Example.djvu/abc"` / `"-1"` â†’ `.None`).
- `proofread_index_of(title)` â€” text between `"Page:"` and the **last** `"/"`; `.None` for non-`Page:` titles, no slash, or empty index; the suffix need not be numeric (`"Page:Example.djvu/not-a-number"` â†’ `.Some("Example.djvu")`; `"Page:Foo/Bar/7"` â†’ `.Some("Foo/Bar")`).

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

- `sparql_select(query) -> Vec<Map<str, str>>` â€” `needs { Sparql } fails { WikiError, std.json.Bad }`; calls `Sparql.query(query)` and decodes with `sparql_bindings`.
- `sparql_bindings(json) -> Vec<Map<str, str>>` â€” `fails { std.json.Bad }` only. Maps each variable name to its binding's `value` string; a binding without a string `value` maps to `""`. Missing `results`/`bindings` â†’ empty `Vec`; malformed JSON â†’ `std.json.Bad`.
- `wikibot.blood.SparqlResponse` (`results: Option<SparqlResults>`) and `wikibot.blood.SparqlResults` (`bindings: Option<Vec<Map<str, std.json.Value>>>`) are the public decode structs (`@derive(std.Json)`).
- `layer Sparql.Live(move endpoint: str): Sparql needs { http.Client } fails { WikiError }` â€” `GET ${endpoint}?query=<percent-encoded>&format=json` with `Accept: application/sparql-results+json` and `User-Agent: DEFAULT_USER_AGENT` (`wikibot.blood/1.0.0 (https://github.com/ItsNyoty/wikibot.blood)`). Non-2xx/transport/read errors fail `WikiError.HttpError { status, body }`; bad headers fail `ApiError { code: "bad-header", .. }`.
- `layer Sparql.Fake` â€” fails `WikiError.ApiError { code: "no-fixture", info: "no SPARQL fixture for $query" }`. Tests define their own `layer ... : Sparql` returning canned JSON (see `sparql_tests.blood`, `Wiki.SparqlTestFake`).

`Sparql.Live` needs `http.Client`, so provide an HTTP client and a TLS backend. `http.Client.Host` bundles the host, DNS lookup, tasks and `http.Client.Live` layers; `tls.Unaudited` is the pure-Blood TLS backend (unaudited, not for production), or use `tls.awslc.Sys, tls.awslc.Live` from package `tls.awslc`:

```rust
provide { http.Client.Host, tls.Unaudited, wikibot.blood.Sparql.Live("https://query.wikidata.org/sparql") } {
    let rows = wikibot.blood.sparql_select("SELECT ?item WHERE { ?item wdt:P31 wd:Q5 } LIMIT 5") ?
    for row in rows {
        let item = row.lookup("item") ?? ""
        std.sys.Stdio.eprintln(item)?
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
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username")?,
    .Failed { reason, message } => std.sys.Stdio.eprintln("failed: $reason â€” $message")?,
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message")?,
}
```

For a bot, use BotPasswords (`Special:BotPasswords`) â€” the username is `YourUsername@botpasswordname` and the password is the generated secret:

```rust
let result = wikibot.blood.login(.Bot { username: "MyName@mybot", bot_password: "the-generated-secret" }) ?
```

| `wikibot.blood.LoginResult` | Meaning |
|---|---|
| `LoggedIn { username }` | Authentication succeeded (MediaWiki `Success`) |
| `Failed { reason, message }` | Rejected: MediaWiki `Failed` (e.g. `wrongpassword`, `badtoken`, `throttled`), or `Aborted` / `NeedToken` / `WrongToken` with the raw result as `reason`; legacy `FAIL` fixture values are still accepted |
| `NeedsInteraction { message, url }` | Manual action required first â€” MediaWiki `UI` (2FA, CAPTCHA) |

MediaWiki's `action=login` returns `Success` / `Failed` / `NeedToken` / `WrongToken` / `Aborted` (not `PASS` / `FAIL` / `UI`). `login` maps `Success` â†’ `LoggedIn`, `Failed` â†’ `Failed`, `Aborted` / `NeedToken` / `WrongToken` â†’ `Failed` (reason = that result), and `UI` â†’ `NeedsInteraction`; it still accepts legacy `PASS` / `FAIL` values for backward-compatible test fixtures.

**Sessions:** successful login sets session cookies. A cookie store (e.g. `http.Client.Cookies`) must be wired into the HTTP client or later requests are anonymous. The login POST is sent through `Wiki.request_post` (form-urlencoded). See "Session cookie jar" below for the v0.4 helper.

### Two-factor login (v0.4)

If the account has 2FA, `login` returns `.NeedsInteraction`; finish with `login_2fa`. It uses the AuthManager `action=clientlogin` flow: fetch a `logintoken`, then POST `action=clientlogin` with `username`, `password`, `logintoken` and `OATHToken=<code>`. It decodes `clientlogin.status`: `PASS` â†’ `LoggedIn`, `FAIL` â†’ `Failed { reason: "clientlogin-failed" }`, `UI` / `REDIRECT` â†’ `NeedsInteraction` (`url: None`), `RESTART` â†’ `Failed { reason: "restart" }`, any other value â†’ `Failed { reason: "unknown" }`. A response without a `clientlogin` object fails `WikiError.ApiError { code: "no-clientlogin-result", info: "response has no clientlogin object" }`:

```rust
let result = wikibot.blood.login_2fa(.User { username: "MyName", password: "my-password" }, "123456") ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username")?,
    .Failed { reason, message } => std.sys.Stdio.eprintln("failed: $reason â€” $message")?,
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message")?,
}
```

`login_2fa(method, code)` accepts the same `.User` / `.Bot` `LoginMethod` as `login`. Declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`.

### User info and blocked accounts (v0.4)

```rust
let me = wikibot.blood.user_info() ?          // meta=userinfo&uiprop=blockinfo|groups â†’ UserInfo { id, name, anon, groups, blocked }
if wikibot.blood.is_logged_in() ? {           // id > 0 && !anon
    std.sys.Stdio.eprintln("logged in as ${me.name}")?,
}
let user = wikibot.blood.require_login() ?    // fails wikibot.blood.WikiError.NotLoggedIn if anon or id == 0
if user.blocked {                             // blockid > 0 or blockedby present
    std.sys.Stdio.eprintln("account is blocked")?,
}
```

- Anonymous callers have `id == 0`, `anon == true`, their IP as `name`, and `blocked == false`; `groups` comes from the response (`info.groups ?? []`). MediaWiki and `Wiki.Fake` return `["*"]` for anonymous callers, so `groups` is empty only when the API omits the field.
- `require_login()` returns the `UserInfo` or fails **`wikibot.blood.WikiError.NotLoggedIn`**.
- `blocked` is true when the `userinfo` response carries a non-zero `blockid` or a `blockedby` string.
- A response with no `query` or no `userinfo` object fails with **`WikiError.ApiError { code: "no-userinfo", info: "response has no userinfo" }`**.

### Session cookie jar (v0.4)

`wikibot.blood.new_cookie_jar()` creates a linear `std.sync.Shared<std.sync.Mutex<http.CookieJar>>` (`needs { std.sys.Random } fails { std.sys.IoError }`). Create it once, provide it alongside `wikibot.blood.Wiki.Live`, and release the mutex afterwards:

```rust
let jar = wikibot.blood.new_cookie_jar() ?
provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
    let result = wikibot.blood.login(.Bot { username: "MyName@mybot", bot_password: "secret" }) ?
    // subsequent requests in this provide block reuse the session cookies
}
std.sync.Shared.release_mutex(move jar)
```

Because the jar is linear, you cannot create it in one function and ignore it: either pass it into `provide { http.Client.Cookies(jar), ... }` (which consumes it) and release after, or thread it through your own signatures.

### Token types (v0.4)

`wikibot.blood.token(kind)` calls `action=query&meta=tokens&type=<kind>` and looks up the `<kind>token` key in `query.tokens`. Valid token types include `csrf`, `login`, `patrol`, `watch` and `rollback`. If `query.tokens` is absent, the key is missing, the value is empty (MediaWiki's answer for an unknown type), or the value is MediaWiki's anonymous placeholder `+\`, it fails with **`wikibot.blood.WikiError.InvalidToken`**. Wrappers:

```rust
let csrf     = wikibot.blood.token("csrf") ?      // generic kind
let patrol   = wikibot.blood.patrol_token() ?     // type=patrol
let watch    = wikibot.blood.watch_token() ?      // type=watch
let rollback = wikibot.blood.rollback_token() ?   // type=rollback
let del      = wikibot.blood.delete_token() ?     // csrf token (no type=delete)
let mv       = wikibot.blood.move_token() ?       // csrf token (no type=move)
let imp      = wikibot.blood.import_token() ?     // csrf token (no type=import)
// each returns wikibot.blood.EditToken { token }
```

MediaWiki does not accept `delete`, `move` or `import` as token types â€” those actions use the csrf token â€” so `delete_token()`, `move_token()` and `import_token()` delegate to `edit_token()`. All declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`. `edit_token()` / `login_token()` still exist for the `csrf` / `login` kinds.

### OAuth 2.0 bearer (v0.4)

`Wiki.Live` reads the `WIKI_ACCESS_TOKEN` environment variable (exported-but-empty env vars count as unset, so `WIKI_ACCESS_TOKEN=` does not break requests). When it is set, every GET and POST request gets `Authorization: Bearer <token>` (via `with_bearer`), including `login` and `edit` POSTs. When unset, no `Authorization` header is added. For explicit config, `wikibot.blood.Wiki.LiveAt(api_base, user_agent, .Some(token))` sends the same header with no env reads (it needs only `http.Client`).

```sh
WIKI_ACCESS_TOKEN="your-oauth2-bearer-token" blood run
```

Pure helper: `wikibot.blood.oauth2_header("abc") == "Bearer abc"` (no `Wiki` needed; useful if you build requests yourself). OAuth 2.0 tokens are registered on Wikimedia with the [OAuth grants/scopes](../../ROADMAP.md).

### OAuth 1.0a header builder (v0.4)

`wikibot.blood.oauth1_header(method, url, params, credentials, nonce, timestamp) -> str` builds an RFC 5849 `Authorization: OAuth ...` header signed with HMAC-SHA1 (`std.crypto.hmac_sha1_into`, base64, percent-encoded). Pure: needs no `Wiki` and no network. **Not auto-wired into `Wiki.Live`** â€” call it yourself and attach the returned header to your HTTP request.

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
- `nonce` and `timestamp` are strings you supply, so fixed inputs give a deterministic header (see `oauth_tests.blood` fixed HMAC-SHA1 vectors).
- `wikibot.blood.OAuth1Credentials` is a plain struct (`consumer_key`, `consumer_secret`, `access_token`, `access_token_secret`) with no `.new()`; build it as a struct literal.

Every action declares `needs { wikibot.blood.Wiki }` and `fails { WikiError, std.json.Bad }`. Handle what matters:

```rust
match wikibot.blood.page_content("No such page xyzzy") {
    .Ok(c) => std.sys.Stdio.write_out(c.text.to_str()? as [u8])?,
    .Err(e) => match e {
        wikibot.blood.WikiError.PageNotFound { title } => std.sys.Stdio.eprintln("missing: $title")?,
        wikibot.blood.WikiError.ApiError { code, info } => std.sys.Stdio.eprintln("api $code: $info")?,
        e => std.sys.Stdio.eprintln("error: $e")?,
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
| `wikibot.blood.OAuth1Credentials` | `consumer_key`, `consumer_secret`, `access_token`, `access_token_secret` (struct literal, no `.new()`) |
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
| `wikibot.blood.Label` | `lang`, `value` (one Wikidata label from `wd_labels`; derives `std.Json`, `std.Eq`; has `Label.new()`) |
| `wikibot.blood.Description` | `lang`, `value` (one Wikidata description from `wd_descriptions`; derives `std.Json`, `std.Eq`; has `Description.new()`) |
| `wikibot.blood.Alias` | `lang`, `value` (one Wikidata alias from `wd_aliases`; derives `std.Json`, `std.Eq`; has `Alias.new()`) |
| `wikibot.blood.Sitelink` | `site`, `title` (one Wikidata sitelink from `wd_sitelinks`; derives `std.Json`, `std.Eq`; has `Sitelink.new()`) |
| `wikibot.blood.WikiSite` | `name`, `api_base` (from `sites.blood`: `wikipedia`, `wikidata`, `commons`, `metawiki`; derives `std.Json`, `std.Eq`; has `WikiSite.new()`) |
| `wikibot.blood.DumpPage` | `pageid: u64`, `ns: u64`, `title: str`, `text: str` (one page from `parse_dump`; derives `std.Json`, `std.Eq`; has `DumpPage.new()`) |
| `wikibot.blood.SparqlResponse` | `results: Option<SparqlResults>` (top-level SPARQL JSON results shape; derives `std.Json`; no `.new()`) |
| `wikibot.blood.SparqlResults` | `bindings: Option<Vec<Map<str, std.json.Value>>>` (SPARQL `results` block; derives `std.Json`; no `.new()`) |

Models derive `@derive(std.Json, std.Eq)`, so you can decode API responses yourself with `std.json.decode`. Exceptions: `EditOptions`, `ProtectSpec` and `OAuth1Credentials` derive only `std.Eq` (they are plain structs built as literals or with `EditOptions.new()`); `SparqlResponse` and `SparqlResults` derive only `std.Json`. Every model has an `.new()` placeholder constructor except `SearchResult`, `SearchSuggestion`, `PageProp`, `LangLink`, `ExtLink`, `Coordinate`, `RecentChange`, `NewPage`, `LogEvent`, `Contribution`, `DiffLine`, `SparqlResponse` and `SparqlResults`. Models with `.new()`: `UserInfo`, `FileInfo`, `FileRevision`, `Page`, `PageContent`, `Revision`, `User`, `SiteInfo`, `EditToken`, `EditOptions`, `PageInfo`, `EditOutcome`, `WikiSite`, `DumpPage`, `UserDetails`, `Label`, `Description`, `Alias`, `Sitelink`, `Link`, `Category`, `TemplateParam`, `Template`, `Parameter`, `Section`. The v0.6 wikitext models (`Link`, `Category`, `TemplateParam`, `Template`, `Parameter`, `Section`, `DiffLine`) are pure data structs. The v0.7 file models (`wikibot.blood.FileInfo`, `wikibot.blood.FileRevision`) are data structs with `.new()`, `std.Json` and `std.Eq`. The v0.8 Wikidata models (`wikibot.blood.Label`, `wikibot.blood.Description`, `wikibot.blood.Alias`, `wikibot.blood.Sitelink`) are data structs with `.new()`, `std.Json` and `std.Eq`. The v0.9 `wikibot.blood.WikiSite` model (`sites.blood`) is a data struct with `WikiSite.new()`, `std.Json` and `std.Eq`. The v1.0 `wikibot.blood.DumpPage` model (`dump.blood`) is a data struct with `DumpPage.new()`, `std.Json` and `std.Eq`; `wikibot.blood.SparqlResponse` and `wikibot.blood.SparqlResults` (`sparql.blood`) derive `std.Json` only. `Page` is a plain data model only; the action functions take page titles as strings.

High-level actions are title-string functions. Lower-level decode targets such as `ApiPage`, `ApiCompare`, `CompareData` and `EditResult` are public too, as are `api_error_of`, `ApiErrorObject` and `ApiErrorEnvelope` if you need to inspect a raw response body yourself.

## Errors

| Variant | When |
|---|---|
| `PageNotFound { title }` | The page does not exist (`missing: true` on `wikibot.blood.page_content` / `wikibot.blood.page_revisions`) |
| `InvalidTitle { title }` | The title is invalid for this wiki (`invalid: true` on `wikibot.blood.page_content` / `wikibot.blood.page_revisions`) |
| `ApiError { code, info }` | MediaWiki returned an API error (`{"error":{"code","info"}}`) for a code without a dedicated variant; `wikibot.blood.decode_body` maps known codes to the variants below |
| `NotLoggedIn` | The action needs a logged-in account. Mapped from API codes `notloggedin`, `assertuserfailed`, `assertbotfailed`; also returned by `wikibot.blood.require_login()` when the caller is anonymous (`anon` or `id == 0`) |
| `UserBlocked { info }` | The account is blocked from editing. Mapped from the API codes `blocked` and `autoblocked`; `info` is the API error `info` text |
| `EditConflict` | An edit was rejected with `editconflict` (page changed since `baserevid`) |
| `HttpError { status, body }` | The HTTP request failed |
| `JsonError { message }` | Declared/reserved in the enum but currently not produced; JSON failures surface as `std.json.Bad` |
| `InvalidToken` | A token is missing or invalid: `token(kind)` found no `<kind>token`, an empty token, or MediaWiki's anonymous placeholder `+\`; or an edit token was empty |

`wikibot.blood.api_error_to_wiki_error` maps a `ApiErrorObject` to a typed `WikiError`: `notloggedin` / `assertuserfailed` / `assertbotfailed` â†’ `NotLoggedIn`, `blocked` / `autoblocked` â†’ `UserBlocked { info }`, `editconflict` â†’ `EditConflict`, everything else â†’ `ApiError { code, info }`. `user_info()` fails `ApiError { code: "no-userinfo", info: "response has no userinfo" }` when the response has no `query` or no `userinfo`. `decode_body<T>` checks the response for a MediaWiki `error` object before decoding and uses that mapping. `edit_impl` (behind all four edit helpers) also calls `api_error_of` and maps the result with `api_error_to_wiki_error`, but `api_error_of` inspects only top-level `{"error":{"code","info"}}` or `{"errors":[...]}` bodies â€” not a nested `{"edit":{"error":...}}` object. So a top-level API error surfaces as the mapped variant rather than a JSON decode failure. A `badtoken` rejection is retried once with a fresh token inside `edit_page_with` / `create_page_with`; if the retry still fails, the error is returned.

## Testing without a wiki

Provide `Wiki.Fake` (or `Wiki.TestFake`) and register nothing â€” it answers canned responses for `query` (siteinfo, tokens, page content) and `edit`:

```rust
test "page_content reads wikitext" {
    provide { wikibot.blood.Wiki.Fake } {
        let content = wikibot.blood.page_content("Main Page") ?
        assert content.title == "Main Page"
        assert content.text == "Hello world"
    }
}
```

`Wiki.Fake` fixtures: `meta=userinfo` returns the anonymous default (`id: 0`, `name: "127.0.0.1"`, `anon: true`, `groups: ["*"]`); tokens are `login` â†’ `test-login-token`, `csrf` â†’ `test-csrf-token`, `patrol` â†’ `test-patrol-token`, `watch` â†’ `test-watch-token`, `rollback` â†’ `test-rollback-token`; unknown token types return an empty token map (so `token(kind)` fails with `InvalidToken`); `request_post("login", ...)` answers PASS / FAIL / UI based on `lgname` for the existing login fixtures; `edit` returns a success outcome. For custom fixtures (errors, `badtoken`, edit conflicts, missing `userinfo`, `clientlogin` statuses, moderation actions) define your own layer as shown in `rest_tests.blood` (`Wiki.TestFake`), `v02_tests.blood` (`Wiki.V02Fake`), `tokens_tests.blood` (`Wiki.TokensFake`, `Wiki.TokensAnonFake`), `auth_tests.blood` (`Wiki.AuthUserFake`, `Wiki.AuthAnonFake`, `Wiki.AuthBlockedFake`, `Wiki.AuthNoUserinfoFake`, `Wiki.AuthEmptyQueryFake`, `Wiki.AuthLoginFake`), `page_actions_tests.blood` (`Wiki.PageActionFake`, `Wiki.PageActionMoveCheckFake`), `users_tests.blood` (`Wiki.UsersFake`, `Wiki.UsersStaleTokenFake`) and `watchlist_tests.blood` (`Wiki.WatchFake`). `service_tests.blood` has no custom layer â€” it exercises the default `Wiki.Fake`; `core_tests.blood` has no `Wiki` layer at all (pure model/decoder tests). The v0.6 wikitext tests (`wikitext_tests.blood` 52 tests, `wikitext_ops_tests.blood` 44 tests) are pure â€” no `Wiki.Fake` / `provide` needed at all. The v0.7 file tests (`files_tests.blood`, 12 tests) use `Wiki.FilesFake`, which serves canned `imageinfo`, `imageusage` and `upload` responses (including `iicontinue` continuation, missing files, `Warning` upload results and error mapping). The v0.8 Wikidata tests (`wikidata_tests.blood`, 12 tests) use `Wiki.WikidataFake`, which answers `wbgetentities` by entity id and props, checks the CSRF token and exact `data` payload on `wbeditentity` POSTs, and covers missing entities, `bad-lang` / `no-entity` errors and API error mapping. The v0.9 reliability and sites tests (`reliability_tests.blood` 26 tests, `sites_tests.blood` 15 tests) are pure â€” no `Wiki.Fake` / `provide` needed. The v1.0 tests add pure offline suites â€” `hashing_tests.blood` (22 tests), `dump_tests.blood` (17 tests), `timestamps_tests.blood` (13 tests) and `proofread_tests.blood` (9 tests) with no `Wiki` layer or fake â€” plus `sparql_tests.blood` (6 tests), which defines `Wiki.SparqlTestFake` (a canned `Sparql` layer returning bindings, empty results, missing-value rows and a `bad-query` error; no network). All 391 tests pass under `blood test --engine vm`; `page_content` also works there now (the earlier two VM failures were a malformed fake fixture and were fixed).

## What the compiler means

| It says | Write |
|---|---|
| this call needs `http.Client` or `std.sys.Env` | `needs { wikibot.blood.Wiki }` on the function; provide `wikibot.blood.Wiki.Live` in `main` (or `Wiki.LiveAt(api_base, user_agent, bearer)`, which needs only `http.Client` and no `std.sys.Env`) |
| `std.json.Bad` is not handled | `fails { WikiError, std.json.Bad }` on the function |
| `wikibot.blood.WikiError` variant is not handled | `match e { WikiError.PageNotFound { .. } => .., WikiError.EditConflict => .., WikiError.NotLoggedIn => .., WikiError.UserBlocked { info } => .., .. }` |
| no impl of `std.Eq` for a model | add `@derive(std.Eq)` to the model struct |
| field of `wikibot.blood.PageInfo` / `wikibot.blood.EditOutcome` not set | build with `wikibot.blood.PageInfo.new()` / `wikibot.blood.EditOutcome.new()`, then assign fields, or supply every field (every `EditOptions` field has a default, so `EditOptions.new()` or a partial literal is fine) |
| `this call needs std.sys.Random` / `std.sys.IoError` is not handled (from `new_cookie_jar`) | add `needs { std.sys.Random } fails { std.sys.IoError }` to your function; call `wikibot.blood.new_cookie_jar() ?` |
| cannot move / use `jar` after `provide` (linear value) | `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.Client.Live, tls.awslc.Sys, tls.awslc.Live } { .. }` consumes it; release the mutex with `std.sync.Shared.release_mutex(move jar)` after the block |
| `OAuth1Credentials` has no `.new()` | build `wikibot.blood.OAuth1Credentials { consumer_key: .., consumer_secret: .., access_token: .., access_token_secret: .. }` directly |
| calling `wikibot.blood.oauth1_header` inside a `provide { Wiki.Live }` block for no reason | it is pure (no `needs`, no `fails`); call it without providing `Wiki` |
| `std.sys.IoError` is not handled (from `new_cookie_jar`) | add `std.sys.IoError` to the function's `fails` row and use `?` after `wikibot.blood.new_cookie_jar()` |
| `this call needs wikibot.blood.Wiki` on `parse_links` / `parse_templates` / `parse_sections` / `extract_section` / `replace_section` / `substitute` / `cosmetic_changes` / `line_diff` | those v0.6 helpers are pure (no `needs`, no `fails`); call them directly without `provide { Wiki.Live }` and without `?` |
| `extract_section` result used as `str` | it returns `Option<str>`: `let body = wikibot.blood.extract_section(text, heading) ?? ""` or `match` on `.Some(b)` / `.None` |
| `Section.new()` / `Link.new()` etc. not found | the six scanner models (`Link`, `Category`, `TemplateParam`, `Template`, `Parameter`, `Section`) have `.new()`; `DiffLine`, `SparqlResponse` and `SparqlResults` have none â€” build `wikibot.blood.DiffLine { kind: "same", text: "..." }` as a literal if you need one |
| `this call needs wikibot.blood.Sparql` on `sparql_select` | provide a `Sparql` layer: `wikibot.blood.Sparql.Live("https://query.wikidata.org/sparql")` with `http.Client.Host` + a TLS backend (`tls.Unaudited`, or `tls.awslc.Sys, tls.awslc.Live`) in production, or your own `layer ... : Sparql` / `wikibot.blood.Sparql.Fake` in tests |
| `sparql_bindings` / `sparql_select` fails `std.json.Bad` | add `std.json.Bad` to the `fails` row (or handle invalid SPARQL JSON) |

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
| `pywikibot.Site().userinfo` / `is_blocked()` | `wikibot.blood.user_info()` â†’ `.blocked`, `.groups`, `.id`, `.name`, `.anon`; `wikibot.blood.require_login()` fails `NotLoggedIn` when anonymous |
| `pywikibot.Site().tokens[...]` | `wikibot.blood.token(kind)` (or `patrol_token()`, `watch_token()`, `rollback_token()`, `delete_token()` / `move_token()` / `import_token()` which return the csrf token, `edit_token()`, `login_token()`) |
| OAuth 2.0 login | set `WIKI_ACCESS_TOKEN` (sent by `Wiki.Live` as `Authorization: Bearer <token>`) or provide `Wiki.LiveAt(api_base, user_agent, .Some(token))` |
| OAuth 1.0a signing | `wikibot.blood.oauth1_header(method, url, params, creds, nonce, timestamp)` (not auto-wired into `Wiki.Live`) |
| 2FA / OATH login | `wikibot.blood.login_2fa(method, code)` |
| `wikibot.blood.Page.save()` | `wikibot.blood.edit_page` (create: `wikibot.blood.create_page`; full control: `wikibot.blood.edit_page_with` / `wikibot.blood.create_page_with`) |

Note the API shape difference: pywikibot mutates a `Page` object (`page.text = ...; page.save()`), while wikibot.blood passes the title string directly (`edit_page_with(title, text, options)`). `Page` exists only as a data model.

## Common mistakes

- Every wiki action `fails { WikiError, std.json.Bad }` â€” add both to the `fails` row or handle them.
- `Wiki.Live` hits `https://en.wikipedia.org/w/api.php` by default; set `WIKI_API_BASE` for another wiki. Set `WIKI_USER_AGENT` to your bot's `name/version (contact)` for Wikimedia. Empty exported env vars are treated as unset. For explicit config (and no env reads), provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer)`: it needs only `http.Client` and sends `Authorization: Bearer <bearer>` when `bearer` is `.Some(token)`.
- **Login is not the same as edit authentication:** `login` authenticates the session, but the session cookies only persist if a cookie store (`http.Client.Cookies`) is wired into the HTTP client â€” use `wikibot.blood.new_cookie_jar()` and `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.Client.Live, tls.awslc.Sys, tls.awslc.Live }`, then `std.sync.Shared.release_mutex(move jar)`; otherwise later calls are treated as anonymous. `edit_page` / `create_page` still fetch a fresh `csrftoken`.
- `login` never throws on a wrong password â€” it returns `.Failed { reason, message }`. Check the `LoginResult` variant; don't assume success. MediaWiki `action=login` results are `Success` / `Failed` / `NeedToken` / `WrongToken` / `Aborted` (mapped to `LoggedIn` / `Failed` / `Failed` / `Failed` / `Failed`), with `UI` â†’ `NeedsInteraction`; legacy `PASS` / `FAIL` fixtures are still accepted. If the account has 2FA, finish with `wikibot.blood.login_2fa(method, code)`, which POSTs `action=clientlogin` with `username`, `password`, `logintoken` and `OATHToken=<code>` and decodes `clientlogin.status` (`PASS` â†’ `LoggedIn`, `FAIL` â†’ `Failed`, `UI` / `REDIRECT` â†’ `NeedsInteraction`, `RESTART` â†’ `Failed`).
- OAuth 2.0 bearer is environment-driven in `Wiki.Live`: set `WIKI_ACCESS_TOKEN` and it sends `Authorization: Bearer <token>` on GET and POST (an empty value counts as unset). For explicit config without env reads, provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, .Some(token))`, which needs only `http.Client`. `wikibot.blood.oauth2_header(token)` builds the same header value. OAuth 1.0a is only a pure header builder (`oauth1_header`) â€” neither live layer signs requests with it yet.
- `wikibot.blood.oauth1_header` takes the base URL **without** a query string and `params` **without** any `oauth_*` pairs; pass `nonce` and `timestamp` as strings (e.g. `"1700000000"`).
- API auth/block errors are typed now: `notloggedin` / `assertuserfailed` / `assertbotfailed` â†’ `wikibot.blood.WikiError.NotLoggedIn`, `blocked` / `autoblocked` â†’ `wikibot.blood.WikiError.UserBlocked { info }`, `editconflict` â†’ `EditConflict`, other codes â†’ `ApiError { code, info }`. Match `NotLoggedIn` and `UserBlocked` instead of catching `ApiError` for those. `user_info()` with no `query`/`userinfo` object fails `ApiError { code: "no-userinfo", info: "response has no userinfo" }`.
- `wikibot.blood.token(kind)` fails with `InvalidToken` when the response lacks a `<kind>token`, the token is empty (e.g. an unknown type like `"authmanagerinfo"` â€” not implemented as a dedicated helper), or the value is MediaWiki's anonymous placeholder `+\`. Valid token kinds are `csrf`, `login`, `patrol`, `watch`, `rollback`; `delete_token()` / `move_token()` / `import_token()` return the csrf token because MediaWiki has no delete/move/import token types.
- `new_cookie_jar()` is linear and falls under `std.sys.Random` / `std.sys.IoError`; don't drop the jar, pass it to `http.Client.Cookies(jar)` and release with `std.sync.Shared.release_mutex(move jar)` after the `provide` block.
- `edit_page_with` / `create_page_with` take `EditOptions` by value; build with `EditOptions.new()` and assign fields before the call (`opts.minor = true`), don't try struct-literal construction with every field.
- To handle an edit conflict, match `WikiError.EditConflict`; for any other API rejection match `WikiError.ApiError { code, info }`. A `badtoken` is already retried once for you.
- `create_page_with` sends `createonly=1`: MediaWiki rejects the edit if the title exists (an API error, not a silent overwrite).
- Edits are form-encoded POSTs (`Wiki.request_post("edit", ...)`); `Wiki.request` is GET only. Use `request_post` in a custom fake layer for edits and login.
- `page_revisions` returns revisions newest first and clamps `limit` to `1..=500`; to diff the latest change pass the previous revision's `revid` as `from_revid` and the newest as `to_revid`.
- v0.3 list functions already follow `continue` for you: pass a `limit` and don't slice or loop. `limit == 0` makes no request; the loop stops after 200 rounds. `intersect_pages` / `union_pages` / `filter_pages` are pure (no `Wiki` needed). `page_info_many` takes a `Vec<str>` and batches 50 titles per request joined with `|`.
- v0.5 moderation helpers are ordinary `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }` functions: `delete_page`, `undelete_page`, `move_page(title, new_title, reason, redirect)`, `rename`, `protect_page(title, reason, ProtectSpec { protections, expiry })`, `unprotect_page`, `patrol_page(revid)`, `purge_page(title)`, `user_details(name)`, `user_groups(name)`, `block_user(user, reason, expiry, anon_only)`, `unblock_user(user, reason)`, `watch_page(title)`, `unwatch_page(title)`, `watchlist(limit)`. `ProtectSpec` is built as a struct literal (no `.new()`); `UserDetails` has `UserDetails.new()`. `move_page` sends `noredirect=1` only when `redirect` is `false`; `block_user` sends `anononly=1` only when `anon_only` is `true`; `user_details` fails `ApiError { code: "no-user" }` when the response has no user. `watchlist(limit)` follows continuation and makes no request for `limit == 0`.
- v0.6 wikitext helpers are **pure** (`wikitext.blood`, `wikitext_ops.blood`): no `Wiki` service, no `needs`, no `fails`, no `provide`. `parse_templates` returns only top-level templates (nested ones stay verbatim in parameter values; positional params are named `"1"`, `"2"`, â€¦); `parse_links` skips `Category:` / `File:` / `Image:`; `parse_sections` emits a level-0 intro section only when non-empty. `extract_section` returns `Option<str>` (`.None` when missing) and `replace_section` appends a new `== heading ==` section when absent. `substitute` leaves unknown parameters without a default untouched and the first matching key wins. `cosmetic_changes` trims trailing whitespace, normalizes `==Title==` â†’ `== Title ==`, collapses 3+ newlines to 2 and ends with exactly one newline. `line_diff` returns `Vec<DiffLine>` with `kind` `"same"` / `"del"` / `"add"` (deletion before addition) and ignores a trailing newline. These are simple scanners â€” no comment / `<nowiki>` / `<pre>` / `<ref>` handling.
- v0.7 file helpers (`files.blood`) are ordinary `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }` functions: `file_info(title)`, `file_history(title, limit)`, `file_url(title)`, `upload_from_url(filename, source_url, comment, ignore_warnings)`, `file_usage(file, limit)`. `file_info` returns `exists = false` with default fields for a missing file and does not fail; `file_url` returns `""` for a missing file; `file_history` follows `iicontinue`, caps at 200 rounds and makes no request for `limit == 0` (`iilimit=50` per request). `upload_from_url` sends `ignorewarnings=1` only when `ignore_warnings` is `true`, returns the filename on `Success`, and fails `ApiError { code: "upload-failed", info: <result> }` for any other result (e.g. `Warning`) or `ApiError { code: "no-upload-result", .. }` when the response has no `upload` object. `file_usage` is the Commons alias for `image_usage`. Chunked upload, stash and rotate are not implemented yet.
- v0.8 Wikidata helpers (`wikidata.blood`) are ordinary `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }` functions: `wd_labels(id)`, `wd_descriptions(id)`, `wd_aliases(id)`, `wd_sitelinks(id)`, `wd_set_label(id, lang, value)`, `wd_set_description(id, lang, value)`. Point the layer at Wikidata with `Wiki.LiveAt("https://www.wikidata.org/w/api.php", ua, token)` or `WIKI_API_BASE`. Reads use `action=wbgetentities` and a missing entity returns an empty `Vec`; aliases are flattened across languages; `wd_sitelinks` falls back to the map key for `site`. Writes use `action=wbeditentity` with a CSRF token and JSON-encoded `data`; empty `lang` fails `ApiError { code: "bad-lang" }` and a response without `entity` fails `ApiError { code: "no-entity" }`. Claims, qualifiers, references, ranks and Lexeme/Form/Sense are not implemented yet; SPARQL SELECT queries ship in v1.0 (`sparql.blood`).
- v0.9 helpers are **pure** (`reliability.blood`, `sites.blood`): no `Wiki` service, no `needs`, no `fails`. `retry_delay_ms(attempt, base_ms, max_ms)` is `min(max_ms, base_ms * 2^(attempt - 1))` (attempt 0 = 1, saturating); `retry_plan(attempts, base_ms, max_ms)` returns the delays for attempts `1..=attempts`; `is_retryable_status` is true only for 408/429/500/502/503/504; `retry_after_seconds` accepts integer seconds only (HTTP-date/empty/invalid â†’ `.None`); `maxlag_ok(lag, maxlag)` is `lag <= maxlag`. `WikiSite { name, api_base }` + `WikiSite.new()`, `wikipedia(lang)`, `wikidata()`, `commons()`, `metawiki()`, and `api_base_from_page_url(url)` (returns `/w/api.php` for a page URL, strips queries from existing API URLs, returns schemeless input trimmed). Use a site with `Wiki.LiveAt(site.api_base, user_agent, token)`. Retries/backoff/maxlag are **not** wired into `Wiki.Live` yet; throttling, config/logging and the richer error taxonomy are still planned.
- v1.0 helpers in `hashing.blood`, `dump.blood`, `timestamps.blood` and `proofread.blood` are **pure** (`needs` no service, `fails` nothing): `fnv1a64(text)`, `tokenize(text)`, `simhash64(text)`, `hamming_distance(a, b)`, `is_near_duplicate(a, b, max_distance)`, `xml_unescape(text)`, `parse_dump(xml)`, `dump_titles(xml)`, `rfc3339_valid(value)`, `rfc3339_normalize(value)`, `rfc3339_year(value)`, `rfc3339_date(value)`, `mediawiki_timestamp_valid(value)`, `index_title(index)`, `page_title(index, page)`, `is_proofread_page(title)`, `proofread_page_number(title)`, `proofread_index_of(title)` â€” call them without `provide` and without `?`. `simhash64` weights token bits Â±1 (empty text â†’ `0`, single token â†’ `fnv1a64(token)`); `parse_dump` is a lightweight scanner (first `<id>` is `pageid`, basic entities only, not full XML); `rfc3339_year` and `rfc3339_date` are shape-only, not calendar validation; `mediawiki_timestamp_valid` requires a valid RFC 3339 ending in uppercase `Z`. `sparql_select(query)` declares `needs { Sparql } fails { WikiError, std.json.Bad }`, and `sparql_bindings(json)` declares `fails { std.json.Bad }` only. `Sparql.Live(endpoint)` needs `http.Client` (not `Wiki`) and sends GET `${endpoint}?query=<encoded>&format=json` with `Accept: application/sparql-results+json` and `DEFAULT_USER_AGENT`; provide `http.Client.Host`, a TLS backend (`tls.Unaudited` is unaudited; `tls.awslc.Sys, tls.awslc.Live` is the AWS-LC option) and `wikibot.blood.Sparql.Live(...)`. `Sparql.Fake` always fails `ApiError { code: "no-fixture" }`; tests define their own `Sparql` layer (as in `sparql_tests.blood`).
- `namespace` only organizes your own items; it is not an alias for a dependency. To build on the library, wrap calls in your own functions/package, provide your own `Wiki` layer for caching/logging/fakes, or wrap `Page` in your own struct â€” always write the `wikibot.blood.` prefix for library items.
