---
name: wikibot-blood
description: Build, change, test or debug a MediaWiki bot with wikibot.blood, the pywikibot-alike client framework for the Blood language. Use when a task touches `wikibot.page_content`, `wikibot.edit_page_with`, `wikibot.EditOptions`, `wikibot.page_info`, `wikibot.page_revisions`, `wikibot.diff_revisions`, `wikibot.search`, `wikibot.allpages`, `wikibot.recent_changes`, `wikibot.category_members`, `wikibot.Wiki`, `wikibot.WikiError`, `wikibot.Wiki.Fake`, `wikibot.UserInfo`, `wikibot.login_2fa`, `wikibot.new_cookie_jar`, `wikibot.token`, `wikibot.oauth1_header` or `wikibot.oauth2_header`.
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

Tests provide `Wiki.TestFake` / `wikibot.blood.Wiki.Fake` (an in-memory fake that returns canned MediaWiki JSON), so no network and no account are needed; the v0.3 list tests use their own fakes (`Wiki.QueryFake`, `Wiki.PropsFake`, `Wiki.FeedFake`, `Wiki.GraphFake`), and the v0.4 tests add `Wiki.TokensFake` (`tokens_tests.blood`), `Wiki.AuthUserFake` / `Wiki.AuthAnonFake` / `Wiki.AuthBlockedFake` / `Wiki.AuthLoginFake` (`auth_tests.blood`), plus the pure `oauth_tests.blood`. Production provides `Wiki.Live` (real HTTP to the wiki API). At v0.4, `blood test --engine vm` picks 107 tests: 105 pass, 2 fail from the pre-existing VM deep-JSON `page_content` limitation.

## A new bot

`blood new mywiki`, then replace `package.blood` and run `blood pkg lock`:

```rust
Package {
    name: "mywiki"
    entry: "mywiki.main"
    deps: [
        Dep {
            name: "wikibot.blood"
            source: .Git { url: "https://github.com/ItsNyoty/wikibot.blood", tag: "v0.4.0", path: "wikibot" }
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

Keep `toolchain`: another Blood may refuse this version of the library. Point the client at another wiki with the `WIKI_API_BASE` environment variable (defaults to English Wikipedia). `Wiki.Live` sends `User-Agent: wikibot.blood/0.4.0 (https://github.com/ItsNyoty/wikibot.blood)`; override it with `WIKI_USER_AGENT` (name, version and contact, as Wikimedia's User-Agent policy asks).

Blood has no imports, so in your own package every library item is prefixed with the package name: `wikibot.blood.page_content(...)`, `wikibot.blood.EditOptions.new()`, `wikibot.blood.Wiki.Live` / `wikibot.blood.Wiki.Fake`, `wikibot.blood.WikiError`. The examples below already use that form Prose sometimes uses the short name (`Wiki.Live`, `WikiError`) for readability; in code always write the `wikibot.blood.` prefix.

## Read, create and edit

```rust
namespace mywiki

/// Fetch the wikitext of "Blood (programming language)" and print it.
pub fn main() -> u8 {
    provide { wikibot.blood.Wiki.Live } {
        let content = wikibot.blood.page_content("Blood (programming language)") ?
        std.sys.Stdio.write_out(content.text.to_str()? as [u8]) ?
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
| Persist session cookies | `wikibot.blood.new_cookie_jar()` + `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live }`; release with `std.sync.Shared.release_mutex(move jar)` |
| Fetch any token kind | `wikibot.blood.token("csrf")` → `wikibot.blood.EditToken` (fails `InvalidToken` if missing/empty) |
| Fetch patrol / watch / delete / move / import tokens | `wikibot.blood.patrol_token()`, `wikibot.blood.watch_token()`, `wikibot.blood.delete_token()`, `wikibot.blood.move_token()`, `wikibot.blood.import_token()` |
| OAuth 2.0 bearer header / env token | `wikibot.blood.oauth2_header(token)` → `"Bearer <token>"`; or set `WIKI_ACCESS_TOKEN` for `Wiki.Live` |
| Build an OAuth 1.0a `Authorization` header | `wikibot.blood.oauth1_header(method, url, params, credentials, nonce, timestamp)` → `str` |
| Inspect a site | `wikibot.blood.site_info()` → `wikibot.blood.SiteInfo` |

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
std.sys.Stdio.write_out("${outcome.newrevid} ${outcome.result}" as [u8]) ?
```

`EditOutcome` holds `pageid`, `title`, `oldrevid`, `newrevid`, `result` (`"Success"` or `"NoChange"`). `title` is the title returned by the server when present. When MediaWiki reports `{"edit":{"result":"Success","nochange":true,...}}` (same text, no `newrevid`), the library maps it to `result == "NoChange"` and `newrevid == 0`. On a rejected CSRF token (`badtoken`), `edit_page_with` / `create_page_with` fetch a fresh token and retry once. An `editconflict` error becomes `WikiError.EditConflict` (pass `baserevid` to request conflict detection).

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

v0.3 adds list/query helpers. All return a `Vec` (empty on no match) and declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`:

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
- **`page_info_many(titles)`:** batches 50 titles per request joined with `|`; missing/invalid titles come back with `exists: false`.
- **Pure helpers:** `intersect_pages(a, b)` (in `a` order, deduped), `union_pages(a, b)` (deduped by title, first-seen order), `filter_pages(pages, keep)` where `keep: fn(Page) -> bool`. No `Wiki` needed.
- **Paging helpers** (`paging.blood`) for custom list queries: `continue_params(body) -> Option<Vec<(str, str)>>`, `next_params(base, body) -> Option<Vec<(str, str)>>`, `clone_params(params)`. Handles string and numeric continuation values (`sroffset`/`psoffset`) via `std.json.Value`.

## Logging in

`login` runs the two-step MediaWiki flow: fetch a `logintoken` (`query&meta=tokens&type=login`), then POST `action=login` with form-encoded credentials. It returns a `LoginResult`:

```rust
let result = wikibot.blood.login(.User { username: "MyName", password: "my-password" }) ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username")?,
    .Failed { reason, message } => std.sys.Stdio.eprintln("failed: $reason — $message")?,
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message")?,
}
```

For a bot, use BotPasswords (`Special:BotPasswords`) — the username is `YourUsername@botpasswordname` and the password is the generated secret:

```rust
let result = wikibot.blood.login(.Bot { username: "MyName@mybot", bot_password: "the-generated-secret" }) ?
```

| `wikibot.blood.LoginResult` | Meaning |
|---|---|
| `LoggedIn { username }` | Authentication succeeded |
| `Failed { reason, message }` | Rejected (e.g. `wrongpassword`, `badtoken`, `throttled`) |
| `NeedsInteraction { message, url }` | Manual action required first (2FA, CAPTCHA) |

**Sessions:** successful login sets session cookies. A cookie store (e.g. `http.Client.Cookies`) must be wired into the HTTP client or later requests are anonymous. The login POST is sent through `Wiki.request_post` (form-urlencoded). See "Session cookie jar" below for the v0.4 helper.

### Two-factor login (v0.4)

If the account has 2FA, `login` returns `.NeedsInteraction`; finish with `login_2fa`. It runs the same two-step flow (fetch `logintoken`, then POST `action=login`) and adds `OATHToken=<code>` to the POST, mapping `PASS` / `FAIL` / `UI` to `LoginResult` exactly like `login`:

```rust
let result = wikibot.blood.login_2fa(.User { username: "MyName", password: "my-password" }, "123456") ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username")?,
    .Failed { reason, message } => std.sys.Stdio.eprintln("failed: $reason — $message")?,
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message")?,
}
```

`login_2fa(method, code)` accepts the same `.User` / `.Bot` `LoginMethod` as `login`. Declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`.

### User info and blocked accounts (v0.4)

```rust
let me = wikibot.blood.user_info() ?          // meta=userinfo&uiprop=blockinfo|groups → UserInfo { id, name, anon, groups, blocked }
if wikibot.blood.is_logged_in() {             // id > 0 && !anon
    std.sys.Stdio.eprintln("logged in as ${me.name}")?,
}
let user = wikibot.blood.require_login() ?    // fails wikibot.blood.WikiError.NotLoggedIn if anon or id == 0
if user.blocked {                             // blockid > 0 or blockedby present
    std.sys.Stdio.eprintln("account is blocked")?,
}
```

- Anonymous callers have `id == 0`, `anon == true`, their IP as `name`, empty `groups`, `blocked == false`.
- `require_login()` returns the `UserInfo` or fails **`wikibot.blood.WikiError.NotLoggedIn`**.
- `blocked` is true when the `userinfo` response carries a non-zero `blockid` or a `blockedby` string.

### Session cookie jar (v0.4)

`wikibot.blood.new_cookie_jar()` creates a linear `std.sync.Shared<std.sync.Mutex<http.CookieJar>>` (`needs { std.sys.Random } fails { std.sys.IoError }`). Create it once, provide it alongside `wikibot.blood.Wiki.Live`, and release the mutex afterwards:

```rust
let jar = wikibot.blood.new_cookie_jar() ?
provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live } {
    let result = wikibot.blood.login(.Bot { username: "MyName@mybot", bot_password: "secret" }) ?
    // subsequent requests in this provide block reuse the session cookies
}
std.sync.Shared.release_mutex(move jar)
```

Because the jar is linear, you cannot create it in one function and ignore it: either pass it into `provide { http.Client.Cookies(jar), ... }` (which consumes it) and release after, or thread it through your own signatures.

### Token types (v0.4)

`wikibot.blood.token(kind)` calls `action=query&meta=tokens&type=<kind>` and looks up the `<kind>token` key in `query.tokens`. If `query.tokens` is absent, the key is missing, or the value is empty (MediaWiki's answer for an unknown type), it fails with **`wikibot.blood.WikiError.InvalidToken`**. Wrappers:

```rust
let csrf   = wikibot.blood.token("csrf") ?     // generic kind
let patrol = wikibot.blood.patrol_token() ?    // type=patrol
let watch  = wikibot.blood.watch_token() ?     // type=watch
let del    = wikibot.blood.delete_token() ?    // type=delete
let mv     = wikibot.blood.move_token() ?      // type=move
let imp    = wikibot.blood.import_token() ?    // type=import
// each returns wikibot.blood.EditToken { token }
```

All declare `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`. `edit_token()` / `login_token()` still exist for the `csrf` / `login` kinds.

### OAuth 2.0 bearer (v0.4)

`Wiki.Live` reads the `WIKI_ACCESS_TOKEN` environment variable. When it is set, every GET and POST request gets `Authorization: Bearer <token>` (via `with_bearer`), including `login` and `edit` POSTs. When unset, no `Authorization` header is added.

```sh
WIKI_ACCESS_TOKEN="your-oauth2-bearer-token" blood run
```

Pure helper: `wikibot.blood.oauth2_header("abc") == "Bearer abc"` (no `Wiki` needed; useful if you build requests yourself). OAuth 2.0 tokens are registered on Wikimedia with the [OAuth grants/scopes](ROADMAP.md).

### OAuth 1.0a header builder (v0.4)

`wikibot.blood.oauth1_header(method, url, params, credentials, nonce, timestamp) -> str` builds an RFC 5849 `Authorization: OAuth ...` header signed with HMAC-SHA1 (`std.crypto.hmac_sha1_into`, base64, percent-encoded). Pure: needs no `Wiki` and no network. **Not auto-wired into `Wiki.Live`** — call it yourself and attach the returned header to your HTTP request.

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
| `wikibot.blood.OAuth1Credentials` | `consumer_key`, `consumer_secret`, `access_token`, `access_token_secret` (struct literal, no `.new()`) |
| `wikibot.blood.EditOptions` | `summary`, `minor`, `bot`, `watch: Option<bool>`, `section`, `sectiontitle`, `baserevid`, `content_model` |
| `wikibot.blood.EditOutcome` | `pageid`, `title`, `oldrevid`, `newrevid`, `result` (`Success` or `NoChange`; `nochange: true` maps to `NoChange` with `newrevid == 0`) |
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

Models derive `@derive(std.Json, std.Eq)`, so you can decode API responses yourself with `std.json.decode`. Every model has an `.new()` placeholder constructor (`EditOptions.new()`, `PageInfo.new()`, `UserInfo.new()`, ...), except `OAuth1Credentials`, which is a plain `@derive(std.Eq)` struct built as a literal. `Page` is a plain data model only; the action functions take page titles as strings.

High-level actions are title-string functions. Lower-level decode targets such as `ApiPage`, `ApiCompare`, `CompareData` and `EditResult` are public too, as are `api_error_of`, `ApiErrorObject` and `ApiErrorEnvelope` if you need to inspect a raw response body yourself.

## Errors

| Variant | When |
|---|---|
| `PageNotFound { title }` | The page does not exist (`missing: true` on `wikibot.blood.page_content` / `wikibot.blood.page_revisions`) |
| `InvalidTitle { title }` | The title is invalid for this wiki (`invalid: true` on `wikibot.blood.page_content` / `wikibot.blood.page_revisions`) |
| `ApiError { code, info }` | MediaWiki returned an API error (`{"error":{"code","info"}}`) for a code without a dedicated variant; `wikibot.blood.decode_body` maps known codes to the variants below |
| `NotLoggedIn` | The action needs a logged-in account. Mapped from API codes `notloggedin`, `assertuserfailed`, `assertbotfailed`; also returned by `wikibot.blood.require_login()` when the caller is anonymous (`anon` or `id == 0`) |
| `UserBlocked { info }` | The account is blocked from editing. Mapped from the API code `blocked`; `info` is the API error `info` text |
| `EditConflict` | An edit was rejected with `editconflict` (page changed since `baserevid`) |
| `HttpError { status, body }` | The HTTP request failed |
| `InvalidToken` | A token is missing or invalid: `token(kind)` found no non-empty `<kind>token`, or an edit token was empty |

`wikibot.blood.api_error_to_wiki_error` maps a `ApiErrorObject` to a typed `WikiError`: `notloggedin` / `assertuserfailed` / `assertbotfailed` → `NotLoggedIn`, `blocked` → `UserBlocked { info }`, `editconflict` → `EditConflict`, everything else → `ApiError { code, info }`. `decode_body<T>` checks the response for a MediaWiki `error` object before decoding and uses that mapping, and `edit_impl` (behind all four edit helpers) uses the same mapping for the `{"edit":{"error":...}}` shape. So a failed API call surfaces as the mapped variant rather than a JSON decode failure. A `badtoken` rejection is retried once with a fresh token inside `edit_page_with` / `create_page_with`; if the retry still fails, the error is returned.

## Testing without a wiki

Provide `Wiki.TestFake` and register nothing — it answers canned responses for `query` (siteinfo, tokens, page content) and `edit`:

```rust
test "page_content reads wikitext" {
    provide { wikibot.blood.Wiki.TestFake } {
        let content = wikibot.blood.page_content("Main Page") ?
        assert content.title == "Main Page"
        assert content.text == "Hello world"
    }
}
```

`page_content` needs the native engine (Clang) to decode deeply nested MediaWiki JSON. In the VM engine, deeply nested `page_content` responses can fail with `std.json.Bad`; prefer `blood test` (native) when you have Clang, otherwise test the pure helpers (`api_url`, `first_page`, `first_revision`, model constructors).

## What the compiler means

| It says | Write |
|---|---|
| this call needs `http.Client` or `std.sys.Env` | `needs { wikibot.blood.Wiki }` on the function; provide `wikibot.blood.Wiki.Live` in `main` |
| `std.json.Bad` is not handled | `fails { WikiError, std.json.Bad }` on the function |
| `wikibot.blood.WikiError` variant is not handled | `match e { WikiError.PageNotFound { .. } => .., WikiError.EditConflict => .., WikiError.NotLoggedIn => .., WikiError.UserBlocked { info } => .., .. }` |
| no impl of `std.Eq` for a model | add `@derive(std.Eq)` to the model struct |
| field of `wikibot.blood.EditOptions` / `wikibot.blood.PageInfo` / `wikibot.blood.EditOutcome` not set | build with `wikibot.blood.EditOptions.new()` (or the struct's `.new()`), then assign fields |
| `this call needs std.sys.Random` / `std.sys.IoError` is not handled (from `new_cookie_jar`) | add `needs { std.sys.Random } fails { std.sys.IoError }` to your function; call `wikibot.blood.new_cookie_jar() ?` |
| cannot move / use `jar` after `provide` (linear value) | `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live } { .. }` consumes it; release the mutex with `std.sync.Shared.release_mutex(move jar)` after the block |
| `OAuth1Credentials` has no `.new()` | build `wikibot.blood.OAuth1Credentials { consumer_key: .., consumer_secret: .., access_token: .., access_token_secret: .. }` directly |
| calling `wikibot.blood.oauth1_header` inside a `provide { Wiki.Live }` block for no reason | it is pure (no `needs`, no `fails`); call it without providing `Wiki` |
| `std.sys.IoError` is not handled (from `new_cookie_jar`) | add `std.sys.IoError` to the function's `fails` row and use `?` after `wikibot.blood.new_cookie_jar()` |

Names from pywikibot that don't exist here:

| Not | But |
|---|---|
| `site.pages["Title"]` | `wikibot.blood.page_content("Title")` (or `wikibot.blood.page_info("Title")` for existence/metadata) |
| `page.text = ".."; page.save(summary)` | `wikibot.blood.edit_page("Title", "text", "summary")` |
| `page.save(summary, minor=True, bot=True, watch=...)` | `wikibot.blood.EditOptions.new()` + `wikibot.blood.edit_page_with("Title", "text", opts)` |
| `wikibot.blood.Page.save(createonly=True)` | `wikibot.blood.create_page` / `wikibot.blood.create_page_with` |
| `page.exists()` / `page.isRedirectPage()` | `wikibot.blood.page_info("Title").exists` / `.is_redirect` |
| `page.revisions()` / `page.history()` | `wikibot.blood.page_revisions("Title", limit)` (newest first) |
| comparing revisions | `wikibot.blood.diff_revisions(from_revid, to_revid)` |
| `pywikibot.Site().login()` | `wikibot.blood.login(.User { username, password })` or `wikibot.blood.login(.Bot { username, bot_password })` |
| `pywikibot.Site().userinfo` / `is_blocked()` | `wikibot.blood.user_info()` → `.blocked`, `.groups`, `.id`, `.name`, `.anon`; `wikibot.blood.require_login()` fails `NotLoggedIn` when anonymous |
| `pywikibot.Site().tokens[...]` | `wikibot.blood.token(kind)` (or `patrol_token()`, `watch_token()`, `delete_token()`, `move_token()`, `import_token()`, `edit_token()`, `login_token()`) |
| OAuth 2.0 login | set `WIKI_ACCESS_TOKEN` (sent by `Wiki.Live` as `Authorization: Bearer <token>`) |
| OAuth 1.0a signing | `wikibot.blood.oauth1_header(method, url, params, creds, nonce, timestamp)` (not auto-wired into `Wiki.Live`) |
| 2FA / OATH login | `wikibot.blood.login_2fa(method, code)` |
| `wikibot.blood.Page.save()` | `wikibot.blood.edit_page` (create: `wikibot.blood.create_page`; full control: `wikibot.blood.edit_page_with` / `wikibot.blood.create_page_with`) |

Note the API shape difference: pywikibot mutates a `Page` object (`page.text = ...; page.save()`), while wikibot.blood passes the title string directly (`edit_page_with(title, text, options)`). `Page` exists only as a data model.

## Common mistakes

- `page_content` decodes deeply nested MediaWiki JSON; in the VM engine this can fail with `std.json.Bad`. Use the native engine (`blood test`) when you have Clang, or test `page_content` against `Wiki.TestFake`.
- Every wiki action `fails { WikiError, std.json.Bad }` — add both to the `fails` row or handle them.
- `Wiki.Live` hits `https://en.wikipedia.org/w/api.php` by default; set `WIKI_API_BASE` for another wiki. Set `WIKI_USER_AGENT` to your bot's `name/version (contact)` for Wikimedia.
- **Login is not the same as edit authentication:** `login` authenticates the session, but the session cookies only persist if a cookie store (`http.Client.Cookies`) is wired into the HTTP client — use `wikibot.blood.new_cookie_jar()` and `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live }`, then `std.sync.Shared.release_mutex(move jar)`; otherwise later calls are treated as anonymous. `edit_page` / `create_page` still fetch a fresh `csrftoken`.
- `login` never throws on a wrong password — it returns `.Failed { reason, message }`. Check the `LoginResult` variant; don't assume success. If the account has 2FA, finish with `wikibot.blood.login_2fa(method, code)` (adds `OATHToken=<code>`).
- OAuth 2.0 bearer is environment-driven: set `WIKI_ACCESS_TOKEN` and `Wiki.Live` sends `Authorization: Bearer <token>` on GET and POST. `wikibot.blood.oauth2_header(token)` builds the same header value. OAuth 1.0a is only a pure header builder (`oauth1_header`) — `Wiki.Live` does not sign requests with it yet.
- `wikibot.blood.oauth1_header` takes the base URL **without** a query string and `params` **without** any `oauth_*` pairs; pass `nonce` and `timestamp` as strings (e.g. `"1700000000"`).
- API auth/block errors are typed now: `notloggedin` / `assertuserfailed` / `assertbotfailed` → `wikibot.blood.WikiError.NotLoggedIn`, `blocked` → `wikibot.blood.WikiError.UserBlocked { info }`, `editconflict` → `EditConflict`, other codes → `ApiError { code, info }`. Match `NotLoggedIn` and `UserBlocked` instead of catching `ApiError` for those.
- `wikibot.blood.token(kind)` fails with `InvalidToken` when the response lacks a non-empty `<kind>token` (e.g. an unknown type like `"authmanagerinfo"` — not implemented as a dedicated helper).
- `new_cookie_jar()` is linear and falls under `std.sys.Random` / `std.sys.IoError`; don't drop the jar, pass it to `http.Client.Cookies(jar)` and release with `std.sync.Shared.release_mutex(move jar)` after the `provide` block.
- `edit_page_with` / `create_page_with` take `EditOptions` by value; build with `EditOptions.new()` and assign fields before the call (`opts.minor = true`), don't try struct-literal construction with every field.
- To handle an edit conflict, match `WikiError.EditConflict`; for any other API rejection match `WikiError.ApiError { code, info }`. A `badtoken` is already retried once for you.
- `create_page_with` sends `createonly=1`: MediaWiki rejects the edit if the title exists (an API error, not a silent overwrite).
- Edits are form-encoded POSTs (`Wiki.request_post("edit", ...)`); `Wiki.request` is GET only. Use `request_post` in a custom fake layer for edits and login.
- `page_revisions` returns revisions newest first and clamps `limit` to `1..=500`; to diff the latest change pass the previous revision's `revid` as `from_revid` and the newest as `to_revid`.
- v0.3 list functions already follow `continue` for you: pass a `limit` and don't slice or loop. `limit == 0` makes no request; the loop stops after 200 rounds. `intersect_pages` / `union_pages` / `filter_pages` are pure (no `Wiki` needed). `page_info_many` takes a `Vec<str>` and batches 50 titles per request joined with `|`.
