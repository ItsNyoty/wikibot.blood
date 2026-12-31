<p align="center">
  <img src="logo.png" alt="wikibot.blood" width="600">
</p>

A MediaWiki client framework for [Blood](https://github.com/anomalyco/blood), inspired by [pywikibot](https://www.mediawiki.org/wiki/Pywikibot).

Read, create and edit pages on any MediaWiki site â€” Wikipedia, Wiktionary, Wikimedia Commons, or your own wiki â€” with a fake layer so you can test without a real wiki or an account.

Blood is early pre-alpha (no backward compatibility before 1.0). Use `wikibot.blood` for learning, experiments and personal bots.

## Why wikibot.blood?

Pywikibot is powerful but has a steep learning curve: you juggle `Site`, `Page`, `PageGenerator`, `WikidataBot`, `Site.login`, tokens, edit conflicts, and rate limits all at once.

`wikibot.blood` keeps it small:

| You want to... | Write |
|---|---|
| Read a page's wikitext | `wikibot.blood.page_content("Main Page")` |
| Edit an existing page | `wikibot.blood.edit_page("Title", "new text", "fix typo")` |
| Edit with options (minor, watch, section, sectiontitle, baserevid) | `wikibot.blood.edit_page_with("Title", "new text", options)` |
| Create a new page | `wikibot.blood.create_page("Title", "text", "new page")` |
| Create a new page with options | `wikibot.blood.create_page_with("Title", "text", options)` |
| Check whether a page exists / is a redirect / its size | `wikibot.blood.page_info("Title")` |
| List a page's revision history | `wikibot.blood.page_revisions("Title", 10)` |
| See an HTML diff between two revisions | `wikibot.blood.diff_revisions(from_revid, to_revid)` |
| Search the wiki | `wikibot.blood.search("blood language", 10)` |
| List pages starting with a prefix | `wikibot.blood.allpages("Blood", 10)` |
| List a category's members | `wikibot.blood.category_members("Category:Science", 20)` |
| Watch recent changes | `wikibot.blood.recent_changes(10)` |
| Look up many titles at once | `wikibot.blood.page_info_many(titles)` |
| Log in as a user | `wikibot.blood.login(.User { username, password })` |
| Log in as a bot | `wikibot.blood.login(.Bot { username: "User@botname", bot_password })` |
| Log in with a 2FA code | `wikibot.blood.login_2fa(.User { username, password }, "123456")` |
| Check who is logged in / whether blocked | `wikibot.blood.user_info()`, `wikibot.blood.is_logged_in()`, `wikibot.blood.require_login()` |
| Keep login cookies across requests | `wikibot.blood.new_cookie_jar()` + `provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.Client.Live, tls.awslc.Sys, tls.awslc.Live }` |
| Use an OAuth 2.0 bearer token | set `WIKI_ACCESS_TOKEN` (or `wikibot.blood.oauth2_header(token)`) |
| Build an OAuth 1.0a `Authorization` header | `wikibot.blood.oauth1_header(method, url, params, credentials, nonce, timestamp)` |
| Fetch tokens | `wikibot.blood.token(kind)` or `wikibot.blood.patrol_token()`, `watch_token()`, `rollback_token()`, `delete_token()`, `move_token()`, `import_token()` (the last three return the csrf token) |
| Inspect a site | `wikibot.blood.site_info()` |
| Delete / undelete / move / protect a page | `wikibot.blood.delete_page`, `undelete_page`, `move_page`, `rename`, `protect_page`, `unprotect_page` |
| Patrol a revision / purge a page | `wikibot.blood.patrol_page(revid)`, `wikibot.blood.purge_page(title)` |
| Look up, block or unblock a user | `wikibot.blood.user_details(name)`, `wikibot.blood.block_user(...)`, `wikibot.blood.unblock_user(...)` |
| Manage your watchlist | `wikibot.blood.watch_page(title)`, `wikibot.blood.unwatch_page(title)`, `wikibot.blood.watchlist(limit)` |
| Parse links, categories, templates, parameters, sections | `wikibot.blood.parse_links(text)`, `parse_categories(text)`, `parse_templates(text)`, `parse_parameters(text)`, `parse_sections(text)` |
| Extract or replace a section | `wikibot.blood.extract_section(text, heading)`, `wikibot.blood.replace_section(text, heading, new_body)` |
| Substitute template parameters | `wikibot.blood.substitute(text, params)` |
| Apply cosmetic changes or diff lines | `wikibot.blood.cosmetic_changes(text)`, `wikibot.blood.line_diff(old_text, new_text)` |
| Get file metadata (url, size, dimensions, mime, sha1) | `wikibot.blood.file_info("File:Example.jpg")` |
| List a file's upload history | `wikibot.blood.file_history("File:Example.jpg", 10)` |
| Get a file's direct URL | `wikibot.blood.file_url("File:Example.jpg")` |
| Upload a file from a URL | `wikibot.blood.upload_from_url("File:Example.jpg", source_url, "comment", false)` |
| List pages using a file | `wikibot.blood.file_usage("File:Example.jpg", 10)` |
| Read Wikidata labels / descriptions / aliases / sitelinks | `wikibot.blood.wd_labels("Q42")`, `wd_descriptions("Q42")`, `wd_aliases("Q42")`, `wd_sitelinks("Q42")` |
| Set a Wikidata label / description | `wikibot.blood.wd_set_label("Q42", "en", "Douglas Adams")`, `wikibot.blood.wd_set_description("Q42", "en", "English writer and humorist")` |
| Compute retry delays / check retryable HTTP status | `wikibot.blood.retry_delay_ms(attempt, base_ms, max_ms)`, `wikibot.blood.retry_plan(attempts, base_ms, max_ms)`, `wikibot.blood.is_retryable_status(429)` |
| Parse `Retry-After` / check replication lag | `wikibot.blood.retry_after_seconds("5")`, `wikibot.blood.maxlag_ok(lag, 5)` |
| Target a wiki family (Wikipedia, Wikidata, Commons, Meta) | `wikibot.blood.wikipedia("en")`, `wikibot.blood.wikidata()`, `wikibot.blood.commons()`, `wikibot.blood.metawiki()` + `wikibot.blood.Wiki.LiveAt(site.api_base, ua, token)` |
| Derive an API endpoint from a page URL | `wikibot.blood.api_base_from_page_url("https://test.wikipedia.org/wiki/Main_Page")` |
| Hash text / detect near-duplicates | `wikibot.blood.fnv1a64(text)`, `wikibot.blood.simhash64(text)`, `wikibot.blood.hamming_distance(a, b)`, `wikibot.blood.is_near_duplicate(a, b, max_distance)` |
| Read pages from an XML dump | `wikibot.blood.parse_dump(xml)`, `wikibot.blood.dump_titles(xml)` |
| Validate or normalize timestamps | `wikibot.blood.rfc3339_valid(value)`, `wikibot.blood.rfc3339_normalize(value)`, `wikibot.blood.mediawiki_timestamp_valid(value)` |
| Build or parse Wikisource ProofreadPage titles | `wikibot.blood.index_title(index)`, `wikibot.blood.page_title(index, page)`, `wikibot.blood.proofread_page_number(title)` |
| Run a SPARQL SELECT query | `provide { wikibot.blood.Sparql.Live("https://query.wikidata.org/sparql") }` + `wikibot.blood.sparql_select(query)` |
| Test without a wiki | `provide { wikibot.blood.Wiki.Fake }` + a canned response |

Every action declares `needs { wikibot.blood.Wiki }`, so your production code provides `Wiki.Live` (real HTTP) and your tests provide `Wiki.Fake` (canned responses). No token juggling just to read a page.

## Your first script

Blood has no imports: a dependency's public items are written with the package name in front. Every library call below is `wikibot.blood.<item>` â€” `wikibot.blood.page_content(...)`, `wikibot.blood.EditOptions.new()`, `wikibot.blood.Wiki.Fake`, `wikibot.blood.WikiError`. Your own files start with `namespace mywiki`. Prose sometimes uses the short name (`Wiki.Live`, `WikiError`) for readability; in code always write the `wikibot.blood.` prefix.

```rust
namespace mywiki

/// Fetch the wikitext of "Blood (programming language)" and print its first line.
pub fn main() -> u8 {
    provide { wikibot.blood.Wiki.Live, http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
        let content = wikibot.blood.page_content("Blood (programming language)") ?
        std.sys.Stdio.write_out(content.text.to_str()? as [u8]) ?
    }
    0
}
```

Replace `package.blood` in a fresh `blood new` project with:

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

Then:

```sh
blood pkg lock
blood check
blood run
```

`Wiki.Live` hits `https://en.wikipedia.org/w/api.php` by default. Point it at another wiki with the `WIKI_API_BASE` environment variable:

```sh
WIKI_API_BASE="https://commons.wikimedia.org/w/api.php" blood run
```

`Wiki.Live` sends `User-Agent: wikibot.blood/1.0.0 (https://github.com/ItsNyoty/wikibot.blood)`. Wikimedia's User-Agent policy asks for a name, a version and a contact, so before editing on a real wiki set `WIKI_USER_AGENT` to identify your own bot:

```sh
WIKI_USER_AGENT="mybot/1.0 (https://example.org/mybot; me@example.org)" blood run
```

`Wiki.Live` treats exported-but-empty `WIKI_API_BASE`, `WIKI_USER_AGENT` and `WIKI_ACCESS_TOKEN` as unset, so `WIKI_ACCESS_TOKEN=` falls back to the default (no bearer) instead of breaking requests.

For explicit configuration, provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer)` instead. It takes the API base URL, the User-Agent, and an `Option<str>` OAuth 2.0 bearer token, and needs only `http.Client` (no `std.sys.Env`). When `bearer` is `.Some(token)` every GET and POST carries `Authorization: Bearer <token>`; `.None` sends no `Authorization` header. This is useful when config is passed explicitly or when a layer should not read environment variables inside a `provide` block:

```rust
provide { wikibot.blood.Wiki.LiveAt("https://commons.wikimedia.org/w/api.php", "mybot/1.0 (me@example.org)", .None), http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
    let content = wikibot.blood.page_content("Main Page") ?
}
```

## Building on wikibot.blood

Blood has no `import` or `use` statements. "Importing" the framework means three things:

1. declare the `Dep` on `wikibot.blood` in your `package.blood` (plus the matching `grants` â€” see the example above);
2. provide a `Wiki` layer (`wikibot.blood.Wiki.Live` in production, `wikibot.blood.Wiki.Fake` in tests, or your own);
3. write the package namespace `wikibot.blood.` in front of every item you use.

`namespace` only organizes your own items â€” it is **not** an alias for a dependency. Writing `namespace wikibot.blood` in your own file does not give you the library's names; you still write `wikibot.blood.page_content(...)`.

### 1. Thin wrapper functions in your own namespace

Give your bot short, task-shaped names. Your wrapper keeps `needs { wikibot.blood.Wiki }` and forwards the same errors:

```rust
namespace mybot.wiki

pub fn read(title: str) -> str needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad } {
    let c = wikibot.blood.page_content(title) ?
    c.text
}
```

Callers now write `mybot.wiki.read("Main Page")` and still provide a `Wiki` layer.

### 2. Your own package on top

You can publish `mybot.wiki` as its own package that depends on `wikibot.blood` and exposes higher-level helpers (for example `read`, `append_section`, `archive_old_talk`). Consumers depend on your package and call `mybot.wiki.*`; if they also want raw access to the library they add a direct `Dep` on `wikibot.blood` as well. Dependencies are not re-exported: a consumer that only depends on `mybot.wiki` writes `mybot.wiki.*`, not `wikibot.blood.*`.

### 3. Substituting behavior with your own layer

Every action needs the `Wiki` service, so you can swap the whole transport by implementing your own layer and providing it instead of `Wiki.Live`:

```rust
layer MyCachedWiki: wikibot.blood.Wiki {
    fn request(action: str, params: Vec<(str, str)>) -> wikibot.blood.ApiResponse fails { wikibot.blood.WikiError } {
        // serve from a cache, log the call, or return a canned fake response
    }
    fn request_post(action: str, params: Vec<(str, str)>) -> wikibot.blood.ApiResponse fails { wikibot.blood.WikiError } {
        // POST side (edits, login, moderation actions)
    }
}

provide { MyCachedWiki } {
    let content = mybot.wiki.read("Main Page") ?
}
```

A layer can add caching, logging, rate limiting, or canned responses for tests. The library also ships three ready-made layers: `wikibot.blood.Wiki.Live` (real HTTP, env-configured), `wikibot.blood.Wiki.LiveAt(api_base, user_agent, bearer)` (explicit config, no env reads), and `wikibot.blood.Wiki.Fake` (canned responses for tests).

### 4. Higher-level models

`Page` (and the other models) are plain data structs with no action methods â€” just fields, `.new()` placeholder constructors on most models, and the `Page.label(p)` display helper (`"<title> (ns:<ns>)"`). Wrap them in your own struct with methods that call library functions:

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

## Reading a page

```rust
let content = wikibot.blood.page_content("Blood (programming language)") ?
// content.pageid, content.title, content.revid, content.text
std.sys.Stdio.write_out(content.text.to_str()? as [u8]) ?
```

If the page does not exist, `page_content` fails with `WikiError.PageNotFound`; an invalid title fails with `WikiError.InvalidTitle { title }`. `Wiki.request` builds its query string with `api_url`, which percent-encodes query keys and values (via `std.url.encode_component`), so titles containing `&`, `#`, `+`, spaces or non-ASCII text work.

## Logging in

Editing and creating pages needs an authenticated session. `login` runs the two-step MediaWiki login flow for you: it fetches a `logintoken`, then POSTs your credentials.

### As a user

```rust
let result = wikibot.blood.login(.User { username: "MyName", password: "my-password" }) ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username")?,
    .Failed { reason, message } => std.sys.Stdio.eprintln("login failed: $reason â€” $message")?,
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message")?,
}
```

### As a bot (BotPasswords)

BotPasswords are the recommended way to run a bot. Create one at `Special:BotPasswords`; the username is `YourUsername@botpasswordname` and the password is the generated secret:

```rust
let result = wikibot.blood.login(.Bot { username: "MyName@mybot", bot_password: "the-generated-secret" }) ?
```

Both forms use the same `action=login` endpoint; only the credentials differ.

`login` returns a `LoginResult`:

| Variant | Meaning |
|---|---|
| `LoggedIn { username }` | Authentication succeeded (MediaWiki `Success`) |
| `Failed { reason, message }` | Authentication failed: MediaWiki `Failed` (e.g. `wrongpassword`, `badtoken`, `throttled`), or `Aborted` / `NeedToken` / `WrongToken` with the raw result as `reason`; legacy `FAIL` fixtures are also accepted |
| `NeedsInteraction { message, url }` | MediaWiki `UI` â€” the wiki needs manual action first (2FA, CAPTCHA) |

MediaWiki's `action=login` answers `Success`, `Failed`, `NeedToken`, `WrongToken` or `Aborted`. `login` maps `Success` â†’ `LoggedIn`, `Failed` â†’ `Failed`, and `Aborted` / `NeedToken` / `WrongToken` â†’ `Failed` (with `reason` set to that result); `UI` â†’ `NeedsInteraction`. It also still accepts the legacy `PASS` / `FAIL` fixture values for backward compatibility. Any other result becomes `Failed { reason: "unknown", .. }`.

> **Sessions and cookies:** successful login returns session cookies that subsequent requests must send. Make sure a cookie store (e.g. `http.Client.Cookies`) is wired into the HTTP client you provide; otherwise later calls are treated as anonymous. See [Session cookie jar](#session-cookie-jar).

### Two-factor login

If the account has two-factor authentication enabled, `login` returns `.NeedsInteraction` after the password step. Finish the login with `login_2fa`, which uses the AuthManager `action=clientlogin` flow: it obtains a `logintoken`, then POSTs `action=clientlogin` with `username`, `password`, `logintoken` and `OATHToken=<code>`:

```rust
let result = wikibot.blood.login_2fa(.User { username: "MyName", password: "my-password" }, "123456") ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username")?,
    .Failed { reason, message } => std.sys.Stdio.eprintln("login failed: $reason â€” $message")?,
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message")?,
}
```

`login_2fa(method, code)` takes the same `.User` / `.Bot` `LoginMethod` as `login` and decodes the AuthManager `clientlogin.status`:

| `clientlogin.status` | `LoginResult` |
|---|---|
| `PASS` | `LoggedIn { username }` |
| `FAIL` | `Failed { reason: "clientlogin-failed", message }` |
| `UI`, `REDIRECT` | `NeedsInteraction { message, url: None }` |
| `RESTART` | `Failed { reason: "restart", message }` |
| anything else | `Failed { reason: "unknown", message }` |

A response without a `clientlogin` object fails with `WikiError.ApiError { code: "no-clientlogin-result", info: "response has no clientlogin object" }`.

### User info and blocked accounts

`user_info()` asks for `meta=userinfo&uiprop=blockinfo|groups` and returns a `UserInfo`:

```rust
let me = wikibot.blood.user_info() ?
// me.id, me.name, me.anon, me.groups, me.blocked
if wikibot.blood.is_logged_in() {
    std.sys.Stdio.eprintln("logged in as ${me.name}")?,
}
let user = wikibot.blood.require_login() ?   // fails wikibot.blood.WikiError.NotLoggedIn if anon or id == 0
if user.blocked {
    std.sys.Stdio.eprintln("account is blocked")?,
}
```

- `wikibot.blood.is_logged_in()` is true when `id > 0` and `!anon`.
- `wikibot.blood.require_login()` returns the `UserInfo`, or fails with `wikibot.blood.WikiError.NotLoggedIn` for an anonymous caller (`anon` or `id == 0`).
- `UserInfo.blocked` is true when the `userinfo` response has a non-zero `blockid` or a `blockedby` value.
- Anonymous callers get `id == 0`, `anon == true` and their IP as `name`.
- If the response has no `query` or no `userinfo` object, `user_info()` fails with `WikiError.ApiError { code: "no-userinfo", info: "response has no userinfo" }`.

### Session cookie jar

`wikibot.blood.new_cookie_jar()` creates a shared, mutex-protected `http.CookieJar` for `http.Client.Cookies`, so cookies set by `login` persist across later requests. It is linear: create it once, provide it alongside `wikibot.blood.Wiki.Live`, and release it afterwards:

```rust
let jar = wikibot.blood.new_cookie_jar() ?
provide { http.Client.Cookies(jar), wikibot.blood.Wiki.Live, http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
    let result = wikibot.blood.login(.Bot { username: "MyName@mybot", bot_password: "secret" }) ?
    // later calls in the same session send the login cookies
}
std.sync.Shared.release_mutex(move jar)
```

`new_cookie_jar()` declares `needs { std.sys.Random } fails { std.sys.IoError }`. After the `provide` block ends, release the mutex with `std.sync.Shared.release_mutex(move jar)`.

### Token types

MediaWiki exposes a handful of token kinds through `action=query&meta=tokens&type=<kind>`: valid types include `csrf`, `login`, `patrol`, `watch` and `rollback`. `wikibot.blood.token(kind)` fetches any kind generically and looks up the `<kind>token` key in the response; convenience wrappers cover the common ones:

```rust
let csrf = wikibot.blood.token("csrf") ?        // generic: type=csrf -> csrftoken
let patrol = wikibot.blood.patrol_token() ?     // type=patrol
let watch = wikibot.blood.watch_token() ?       // type=watch
let rollback = wikibot.blood.rollback_token() ? // type=rollback
let del = wikibot.blood.delete_token() ?        // csrf token (MediaWiki has no type=delete)
let mv = wikibot.blood.move_token() ?           // csrf token (MediaWiki has no type=move)
let imp = wikibot.blood.import_token() ?        // csrf token (MediaWiki has no type=import)
// each returns wikibot.blood.EditToken { token }
```

MediaWiki does **not** accept `delete`, `move` or `import` as token types â€” `action=delete`, `action=move` and `action=import` use the `csrf` token â€” so `delete_token()`, `move_token()` and `import_token()` delegate to `edit_token()` (the csrf token). `edit_token()` and `login_token()` remain the csrf/login wrappers.

If the response has no token for `kind`, the token is empty (how MediaWiki answers an unknown type), or the value is MediaWiki's anonymous placeholder `+\`, `token` (and therefore every wrapper) fails with `wikibot.blood.WikiError.InvalidToken`.

### OAuth 2.0 bearer

`Wiki.Live` reads the `WIKI_ACCESS_TOKEN` environment variable (an exported-but-empty value counts as unset). When set, it adds `Authorization: Bearer <token>` to every GET and POST request (including `login` and `edit` POSTs). For explicit configuration without environment reads, provide `wikibot.blood.Wiki.LiveAt(api_base, user_agent, .Some(token))` instead:

```sh
WIKI_ACCESS_TOKEN="your-oauth2-bearer-token" blood run
```

For building the header yourself, the pure helper `wikibot.blood.oauth2_header(token)` returns `"Bearer <token>"`.

### OAuth 1.0a header builder

`wikibot.blood.oauth1_header` builds an RFC 5849 `Authorization: OAuth ...` header using HMAC-SHA1. It is a pure function (no `Wiki`, no network) and is **not** auto-wired into `Wiki.Live`; pass the returned header to your own HTTP client request if you use OAuth 1.0a.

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
    "https://en.wikipedia.org/w/api.php",
    params,
    creds,
    "abc123",        // nonce
    "1700000000",    // timestamp (Unix seconds)
)
// header = OAuth oauth_consumer_key="consumer-key", oauth_nonce="abc123",
//          oauth_signature_method="HMAC-SHA1", oauth_timestamp="1700000000",
//          oauth_token="access-token", oauth_version="1.0", oauth_signature="..."
```

- `url` is the base URL **without** a query string (the signature base URL percent-encodes the whole URL).
- `params` are the request query/form parameters, **excluding** any `oauth_*` parameters; the builder adds the six standard OAuth parameters itself and sorts everything per RFC 5849.
- `nonce` and `timestamp` are strings you supply, which keeps the function deterministic for tests.
- `OAuth1Credentials` is a plain struct with `consumer_key`, `consumer_secret`, `access_token`, `access_token_secret`.

## Editing a page

Editing needs a logged-in session (see above). The framework fetches a fresh `csrftoken` for you. Edits are sent as form-encoded POSTs via `Wiki.request_post("edit", ...)`, because MediaWiki rejects `action=edit` over GET (`Wiki.request` is GET only; `login` also uses `request_post`). This applies to `edit_page`, `edit_page_with`, `create_page` and `create_page_with`:

```rust
let updated = wikibot.blood.edit_page("My sandbox", "Hello from wikibot.blood!", "test edit") ?
// updated.revid is the new revision id
```

`edit_page(title, text, summary)` is a simple wrapper around `edit_page_with`. It still returns a `PageContent`, so existing code keeps working.

### Editing with options

For minor edits, bot flags, watchlisting, section edits, or conflict detection, use `edit_page_with` with an `EditOptions` struct. Start from `EditOptions.new()` and set only the fields you need:

```rust
let opts = wikibot.blood.EditOptions.new()
opts.summary = "fix typo"
opts.minor = true
opts.watch = .Some(true)            // Some(true) = watch, Some(false) = unwatch, None = no change
// opts.section = .Some("new")
// opts.sectiontitle = .Some("New section")  // title for a new section (with section = Some("new"))
opts.baserevid = .Some(content.revid)  // fail with EditConflict if the page changed since you read it

let outcome = wikibot.blood.edit_page_with("My sandbox", "Hello from wikibot.blood!", opts) ?
// outcome.pageid, outcome.title, outcome.oldrevid, outcome.newrevid
// outcome.result is "Success" or "NoChange"
```

`EditOptions` fields (the defaults do nothing extra):

| Field | Default | Meaning |
|---|---|---|
| `summary` | `""` | Edit summary shown in page history |
| `minor` | `false` | Mark the edit as minor (`minor`) |
| `bot` | `false` | Mark the edit as a bot edit (`bot`) |
| `watch` | `None` | `Some(true)` adds to watchlist, `Some(false)` removes it |
| `section` | `None` | Section number to edit; `text` is then that section's content |
| `sectiontitle` | `None` | Title for a new section (use with `section = Some("new")`) |
| `baserevid` | `None` | Base revision id for conflict detection (`baserevid`) |
| `content_model` | `None` | Content model, e.g. `wikitext` or `json` |

`edit_page_with` retries **once** automatically if MediaWiki rejects the token (`badtoken`): it fetches a fresh token and submits again. If the page changed underneath you (`editconflict`), the call fails with `WikiError.EditConflict`.

When you submit the same text that is already on the page (for example with a non-minor edit), MediaWiki may answer `{"edit":{"result":"Success","nochange":true,...}}` with no `newrevid`. The library maps `nochange: true` to `EditOutcome.result == "NoChange"`. `newrevid` falls back to `oldrevid` (`edit.newrevid ?? edit.oldrevid ?? 0`), so it is `0` only when both `newrevid` and `oldrevid` are absent. `EditOutcome.title` uses the title returned by the server when present, falling back to the title you passed in.

## Creating a page

`create_page` sends `createonly=1`, so MediaWiki refuses if the title already exists:

```rust
let created = wikibot.blood.create_page("My new page", "Welcome!", "new page") ?
```

`create_page(title, text, summary)` is the simple wrapper, matching `edit_page`. For options, use `create_page_with` â€” it takes the same `EditOptions`, sends `createonly=1`, retries once on `badtoken`, and returns an `EditOutcome`:

```rust
let opts = wikibot.blood.EditOptions.new()
opts.summary = "new page"
opts.watch = .Some(true)

let created = wikibot.blood.create_page_with("My new page", "Welcome!", opts) ?
```

## Page info

`page_info(title)` asks MediaWiki for basic facts about a page (`prop=info`). When the response contains a page entry, it does **not** fail for a missing or invalid page â€” it returns `exists: false` instead (`exists` is true only when `pageid > 0` and the page is neither missing nor invalid). It still fails with `WikiError.PageNotFound` if the response has no `pages` list (or the list is empty).

```rust
let info = wikibot.blood.page_info("Blood (programming language)") ?
if info.exists {
    std.sys.Stdio.write_out("size: ${info.size} bytes, last rev ${info.lastrevid}\n".to_str()? as [u8]) ?
} else {
    std.sys.Stdio.eprintln("page does not exist")?
}
```

`PageInfo` fields: `pageid`, `ns`, `title`, `exists`, `is_redirect`, `size` (bytes â€” prefers MediaWiki's `length` field, falling back to `size`), `lastrevid`, `contentmodel`.

## Revision history

`page_revisions(title, limit)` returns up to `limit` revisions, **newest first**. `limit` is clamped to `1..=500` (MediaWiki's per-request cap for anonymous callers):

```rust
let revisions = wikibot.blood.page_revisions("Blood (programming language)", 5) ?
let i: u64 = 0
loop (i: u64 = i) {
    if i >= revisions.len() { break }
    match revisions.get_cloned(i) {
        .Some(r) => std.sys.Stdio.eprintln("${r.revid} by ${r.user}: ${r.comment}")?,
        .None => (),
    }
    continue(i + 1)
}
```

Each `Revision` has `revid`, `parentid`, `user`, `timestamp`, and `comment`. Like `page_content`, `page_revisions` fails with `WikiError.PageNotFound` for a missing page and `WikiError.InvalidTitle { title }` for an invalid title.

## Diffs

`diff_revisions(from_revid, to_revid)` calls `action=compare` and returns the diff as an HTML fragment:

```rust
let html = wikibot.blood.diff_revisions(12345, 12346) ?
std.sys.Stdio.write_out(html.to_str()? as [u8]) ?
```

## Queries and listings

v0.3 adds helpers that find and enumerate content. Every list function returns a `Vec` (empty when nothing matches) and all of them take `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`, so they work with `Wiki.Live` and any fake layer.

| You want to... | Write | Returns |
|---|---|---|
| Full-text search | `wikibot.blood.search("blood language", 10)` | `Vec<SearchResult>` |
| Title suggestions for a prefix | `wikibot.blood.prefixsearch("Blo", 10)` | `Vec<SearchSuggestion>` |
| List main-namespace pages by prefix | `wikibot.blood.allpages("Blood", 10)` | `Vec<Page>` |
| Get one random page | `wikibot.blood.random_page()` | `wikibot.blood.Page` |
| Look up info for many titles | `wikibot.blood.page_info_many(titles)` | `Vec<PageInfo>` |
| Page properties | `wikibot.blood.page_props("Title")` | `Vec<PageProp>` |
| Interlanguage links | `wikibot.blood.langlinks("Title")` | `Vec<LangLink>` |
| External links | `wikibot.blood.extlinks("Title")` | `Vec<ExtLink>` |
| Coordinates | `wikibot.blood.coordinates("Title")` | `Vec<Coordinate>` |
| Recent changes | `wikibot.blood.recent_changes(10)` | `Vec<RecentChange>` |
| Newly created pages | `wikibot.blood.new_pages(10)` | `Vec<NewPage>` |
| Log events | `wikibot.blood.log_events(10)` | `Vec<LogEvent>` |
| A user's contributions | `wikibot.blood.user_contribs("Alice", 10)` | `Vec<Contribution>` |
| Members of a category | `wikibot.blood.category_members("Category:Science", 10)` | `Vec<Page>` |
| Pages transcluding a template | `wikibot.blood.embedded_in("Template:Stub", 10)` | `Vec<Page>` |
| Pages linking to a page | `wikibot.blood.backlinks("Title", 10)` | `Vec<Page>` |
| Pages linking here (`prop=linkshere`) | `wikibot.blood.links_here("Title", 10)` | `Vec<Page>` |
| Pages using a file | `wikibot.blood.image_usage("File:Example.png", 10)` | `Vec<Page>` |

Small examples:

```rust
// Full-text search â€” each hit has title, ns, pageid, size, wordcount, timestamp, snippet.
let hits = wikibot.blood.search("blood language", 5) ?
match hits.get_cloned(0) {
    .Some(hit) => std.sys.Stdio.eprintln("${hit.title}: ${hit.snippet}")?,
    .None => std.sys.Stdio.eprintln("no results")?,
}

// List main-namespace pages whose titles start with "Blood".
let pages = wikibot.blood.allpages("Blood", 10) ?
// each Page has pageid, ns, title

// List members of a category.
let members = wikibot.blood.category_members("Category:Science", 20) ?

// Watch recent changes â€” newest first.
let changes = wikibot.blood.recent_changes(10) ?
// changes[0] has rcid, revid, old_revid, ns, title, pageid, user, timestamp, comment, size
```

### Limits and automatic continuation

List functions that take a `limit`:

- return **at most `limit` items** â€” you never need to slice the result yourself;
- **follow MediaWiki's `continue` automatically** across requests, so you do not write pagination loops;
- request in sensible chunks (`search` uses 50 per request, `prefixsearch` at most 20, most other lists 500);
- **cap at 200 requests** as a safety net, so a broken continuation can never loop forever;
- return an empty `Vec` for `limit == 0` **without making a request at all**.

`random_page()` returns a single `Page` and fails with `WikiError.PageNotFound` when the wiki has no page to offer.

### Batching page info

`page_info_many(titles)` asks for basic info about many titles at once. It splits the list into batches of 50 titles, joins each batch with `|`, and returns one `PageInfo` per returned page **in API response order**, which is not guaranteed to match the order of `titles` (MediaWiki may reorder pages); match entries by `title` rather than indexing by input position. Missing or invalid titles come back with `exists: false`, just like `page_info`. `size` is read from MediaWiki's `length` field only (`length ?? 0`) â€” unlike `page_info`, there is no fallback to `size`:

```rust
let titles: Vec<str> = ["Blood (programming language)", "No such page xyzzy"]
let infos = wikibot.blood.page_info_many(titles) ?
// results are in API response order (not guaranteed to match the input order):
// for each info: info.title, info.exists, info.size
```

### Combining page lists

Three pure helpers (no `Wiki` needed) combine `Vec<Page>` results, for example a category and a search result:

- `intersect_pages(a, b)` â€” pages from `a` whose title also appears in `b`, in `a` order, deduped.
- `union_pages(a, b)` â€” concatenation of `a` and `b`, deduped by title, first-seen order kept.
- `filter_pages(pages, keep)` â€” pages where `keep(page)` is true, order preserved (no dedupe).

### Paging helpers

If you build your own list query, `paging.blood` exposes the same continuation logic the list functions use: `continue_params(body)` returns the `continue` pairs from a response body (`Option<Vec<(str, str)>>`), `next_params(base, body)` returns `base` plus those pairs or `None` when done, and `clone_params(params)` makes a fresh copy of a parameter list. String and numeric continuation values (such as `sroffset` / `psoffset`) are both normalized to strings.

## Page management & moderation (v0.5)

v0.5 adds page actions, user administration and watchlist management. Every function below declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`, so it works with `Wiki.Live`, `Wiki.LiveAt`, `Wiki.Fake` and your own layers. Edit-like actions fetch a CSRF token (`edit_token()`) themselves; `patrol_page` uses the patrol token and `watch_page` / `unwatch_page` use the watch token.

### Page actions (`page_actions.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Delete a page | `wikibot.blood.delete_page(title, reason)` | `str` (title reported by the API, falling back to `title`) |
| Undelete a page | `wikibot.blood.undelete_page(title, reason)` | `str` (title reported by the API, falling back to `title`) |
| Move a page | `wikibot.blood.move_page(title, new_title, reason, redirect)` | `str` (destination title reported by the API, falling back to `new_title`) |
| Rename a page (move, no redirect) | `wikibot.blood.rename(title, new_title, reason)` | `str` |
| Protect a page | `wikibot.blood.protect_page(title, reason, spec)` | `str` |
| Unprotect a page | `wikibot.blood.unprotect_page(title, reason)` | `str` |
| Patrol a revision | `wikibot.blood.patrol_page(revid)` | `bool` |
| Purge a page's cache | `wikibot.blood.purge_page(title)` | `bool` |

- `delete_page(title, reason)` POSTs `action=delete` with a CSRF token. A response without a `delete` object fails `WikiError.ApiError { code: "no-delete-result", .. }`.
- `undelete_page(title, reason)` POSTs `action=undelete` with a CSRF token. A response without an `undelete` object fails `WikiError.ApiError { code: "no-undelete-result", .. }`.
- `move_page(title, new_title, reason, redirect)` POSTs `action=move` with `from`, `to`, `reason` and a CSRF token. It sends `noredirect=1` only when `redirect` is `false` (so `redirect: true` leaves a redirect behind). A response without a `move` object fails `WikiError.ApiError { code: "no-move-result", .. }`.
- `rename(title, new_title, reason)` is `move_page(title, new_title, reason, false)` â€” a move that leaves no redirect.
- `protect_page(title, reason, spec)` POSTs `action=protect` with `protections`, `expiry`, `reason` and a CSRF token. `spec` is a `ProtectSpec { protections, expiry }`, e.g. `ProtectSpec { protections: "edit=sysop|move=sysop", expiry: "infinite" }`. A response without a `protect` object fails `WikiError.ApiError { code: "no-protect-result", .. }`.
- `unprotect_page(title, reason)` calls `protect_page` with empty protections and infinite expiry (`ProtectSpec { protections: "", expiry: "infinite" }`).
- `patrol_page(revid)` POSTs `action=patrol` with `revid` and a patrol token (`patrol_token()`). Returns `true`; a response without a `patrol` object fails `WikiError.ApiError { code: "no-patrol-result", .. }`.
- `purge_page(title)` is a GET (`action=purge`, `titles=<title>`, no token). Returns `true`; a response without a `purge` list fails `WikiError.ApiError { code: "no-purge-result", .. }`.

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

- `user_details(name)` queries `list=users&usprop=groups|rights|editcount|blockinfo` and returns `UserDetails { name, id, groups, rights, editcount, blocked }`. `blocked` is true when `blockid > 0` or `blockedby` is present. A missing/empty `query.users` (including a response with no `query` or no `users`) fails `WikiError.ApiError { code: "no-user", info: "response has no user" }`.
- `user_groups(name)` is a convenience wrapper over `user_details` returning `details.groups`.
- `block_user(user, reason, expiry, anon_only)` POSTs `action=block` with `user`, `reason`, `expiry` and a CSRF token; it adds `anononly=1` only when `anon_only` is `true`. Returns `true`; a response without a `block` object fails `WikiError.ApiError { code: "no-block", .. }`.
- `unblock_user(user, reason)` POSTs `action=unblock` with `user`, `reason` and a CSRF token. Returns `true`; a response without an `unblock` object fails `WikiError.ApiError { code: "no-unblock", .. }`.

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

- `watch_page(title)` POSTs `action=watch` with `title` and a watch token (`watch_token()`). Returns `true`.
- `unwatch_page(title)` POSTs `action=watch` with `title`, `unwatch=1` and a watch token. Returns `true`.
- `watchlist(limit)` queries `list=watchlist` (`wlprop=ids|title|flags`, 500 per request), follows continuation via `next_params`, returns at most `limit` `Page` values, caps at 200 rounds, and returns an empty `Vec` with **no request** when `limit == 0`.

```rust
let watched = wikibot.blood.watch_page("Main Page") ?
let unwatched = wikibot.blood.unwatch_page("Main Page") ?
let pages = wikibot.blood.watchlist(50) ?
```

## Wikitext toolkit (v0.6)

v0.6 adds pure wikitext parsing and string helpers in `wikitext.blood` and `wikitext_ops.blood`. They are plain deterministic functions over strings: **no `Wiki` service, no network, no `needs`/`fails`**. Use them on text you already fetched with `page_content`, or on any wikitext string in tests.

### Parsing (`wikitext.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Parse wiki links | `wikibot.blood.parse_links(text)` | `Vec<Link>` (`target`, `label`); skips `Category:` / `File:` / `Image:` targets |
| Parse category links | `wikibot.blood.parse_categories(text)` | `Vec<Category>` (`name`, `sortkey`) |
| Parse parameter references | `wikibot.blood.parse_parameters(text)` | `Vec<Parameter>` (`name`, `default`) |
| Parse template invocations | `wikibot.blood.parse_templates(text)` | `Vec<Template>` (`name`, `params: Vec<TemplateParam>`) |
| Parse sections | `wikibot.blood.parse_sections(text)` | `Vec<Section>` (`level`, `heading`, `text`) |

- `parse_links(text)` returns `Link { target, label }` for every well-formed `[[Target]]` / `[[Target|Label]]`; the label defaults to the target when omitted. `Category:`, `File:` and `Image:` prefixes are matched case-insensitively and skipped.
- `parse_categories(text)` returns `Category { name, sortkey }` for `[[Category:Name]]` / `[[Category:Name|SortKey]]`; `sortkey` is `""` when there is no pipe.
- `parse_parameters(text)` returns `Parameter { name, default }` for `{{{name}}}` / `{{{name|default}}}`; `default` is `""` when there is no pipe. Double-brace templates are not mistaken for parameter braces.
- `parse_templates(text)` returns top-level templates only. Parameters are split on top-level `|` (pipes inside nested templates or `[[links]]` are preserved): positional parameters are numbered `"1"`, `"2"`, â€¦ and named parameters keep their `k=v` name and value. Nested templates stay verbatim inside the enclosing parameter value.
- `parse_sections(text)` splits on MediaWiki-style headings (2 to 6 `=` on each side, matching counts, non-empty trimmed text). Each `Section` holds `level`, `heading` and the body lines joined with `"\n"` (heading lines are not part of `text`). The introduction before the first heading becomes a level-0 section with an empty heading, included only when non-empty.

```rust
let text = "Intro\n== History ==\nBorn in [[Paris|the capital]].\n{{Infobox|name=Blood|1|nested={{X|y}}}}\n[[Category:Cities|Paris]]\n[[File:Example.png]]\n{{{author|anon}}}"

let links = wikibot.blood.parse_links(text)        // [{ target: "Paris", label: "the capital" }]
let cats = wikibot.blood.parse_categories(text)    // [{ name: "Cities", sortkey: "Paris" }]
let templates = wikibot.blood.parse_templates(text)
// [{ name: "Infobox", params: [{ name: "name", value: "Blood" }, { name: "1", value: "1" }, { name: "nested", value: "{{X|y}}" }] }]
let params = wikibot.blood.parse_parameters(text)  // [{ name: "author", default: "anon" }]
let sections = wikibot.blood.parse_sections(text)  // intro (level 0) + "History" (level 2)
```

**Limitations:** this is a simple scanner, not a full MediaWiki parser. Comments (`<!-- ... -->`), `<nowiki>`, `<pre>` and `<ref>` are not understood (markup inside them is scanned like any other text); links inside templates are still reported by `parse_links` / `parse_categories`; unbalanced single braces in prose can confuse brace nesting; unclosed `[[`, `{{{` and `{{` constructs are ignored.

### Section operations, substitution, cosmetics and diff (`wikitext_ops.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Extract a section body | `wikibot.blood.extract_section(text, heading)` | `Option<str>` |
| Replace (or append) a section | `wikibot.blood.replace_section(text, heading, new_body)` | `str` |
| Substitute template parameters | `wikibot.blood.substitute(text, params)` | `str` |
| Apply cosmetic normalization | `wikibot.blood.cosmetic_changes(text)` | `str` |
| Compute a line-level diff | `wikibot.blood.line_diff(old_text, new_text)` | `Vec<DiffLine>` (`kind`, `text`) |

- `extract_section(text, heading)` returns the body of the first heading whose trimmed title equals the trimmed `heading`: the lines after the heading up to the next heading of the same or higher level (smaller or equal `=` count) or end of text, joined with `"\n"` (one trailing empty body line is dropped). Returns `.None` when no heading matches.
- `replace_section(text, heading, new_body)` replaces the existing section's body with `new_body`, preserving the heading line (its formatting is kept) and everything before and after it. When the heading does not exist, the text is made to end with a newline and `\n== <heading> ==\n\n<new_body>\n` is appended.
- `substitute(text, params)` replaces every `{{{name}}}` / `{{{name|default}}}` placeholder in one left-to-right pass. Keys are compared trimmed; the first matching key wins; a missing parameter with a non-empty default gets the default; unknown parameters without a default are left as-is. Inserted values are not rescanned, and `{{...}}` templates are untouched.
- `cosmetic_changes(text)` trims trailing spaces/tabs from every line, rewrites heading lines to `== Title ==` spacing (level preserved, e.g. `==Title==` â†’ `== Title ==`), collapses runs of 3+ newlines to 2 (one blank line), and ends with exactly one trailing newline (empty or whitespace-only input becomes `""`).
- `line_diff(old_text, new_text)` computes an LCS-based (O(mÂ·n)) line diff, ignoring a trailing newline on either input. Each `DiffLine` has `kind` (`"same"`, `"del"` or `"add"`) and `text` (the line without its newline); on a replacement the deletion is emitted before the addition.

```rust
let page = "== History ==\nOld body\n\n== See also ==\n* [[A]]\n"
let body = wikibot.blood.extract_section(page, "History") ?? ""   // "Old body"
let updated = wikibot.blood.replace_section(page, "History", "New body\n")
let added = wikibot.blood.replace_section(page, "Notes", "A note\n")
// append when absent: "\n== Notes ==\n\nA note\n\n" is appended after the existing text
// (a newline is added first if the text lacks one, then "\n== <heading> ==\n\n<new_body>\n"),
// so the new section starts after a blank line

let filled = wikibot.blood.substitute("Hello {{{name|world}}}!", [("name", "Blood")])  // "Hello Blood!"
let kept = wikibot.blood.substitute("{{{unknown}}}", [("name", "Blood")])               // "{{{unknown}}}"

let clean = wikibot.blood.cosmetic_changes("==Title==  \n\n\n\ntext  \n\n")
// "== Title ==\n\ntext\n"

let diff = wikibot.blood.line_diff("a\nb\n", "a\nc\n")
// [same "a", del "b", add "c"]
```

## Files & Commons (v0.7)

v0.7 adds file metadata, file history, file URLs, an upload-from-URL helper and file-usage listing in `files.blood`. Every function declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`, so it works with `Wiki.Live`, `Wiki.LiveAt`, `Wiki.Fake` and your own layers. Pass the Commons file title (e.g. `"File:Example.jpg"`) to every helper.

| You want to... | Write | Returns |
|---|---|---|
| File metadata (url, size, dimensions, mime, sha1) | `wikibot.blood.file_info("File:Example.jpg")` | `wikibot.blood.FileInfo` |
| File upload history (newest first) | `wikibot.blood.file_history("File:Example.jpg", 10)` | `Vec<wikibot.blood.FileRevision>` |
| Direct URL of a file | `wikibot.blood.file_url("File:Example.jpg")` | `str` |
| Upload from a URL | `wikibot.blood.upload_from_url("File:Example.jpg", "https://example.org/example.jpg", "Upload test", false)` | `str` (filename) |
| Pages using a file | `wikibot.blood.file_usage("File:Example.jpg", 10)` | `Vec<wikibot.blood.Page>` |

- `file_info(title)` sends `prop=imageinfo&iiprop=url|size|mime|sha1`. A missing file returns a `FileInfo` with `exists = false` and default fields (empty strings, zero sizes); `title` falls back to the title you passed when the API omits it.
- `file_history(title, limit)` sends `prop=imageinfo&iiprop=timestamp|user|comment|url|size` with `iilimit=50`, follows `iicontinue` for up to 200 rounds, stops once `limit` revisions are collected, and returns an empty `Vec` with **no request** when `limit == 0`.
- `upload_from_url(filename, source_url, comment, ignore_warnings)` POSTs `action=upload` with `filename`, `url`, `comment` and a fresh CSRF `token` (`edit_token()`). It adds `ignorewarnings=1` **only** when `ignore_warnings` is `true`. A `Success` result returns the uploaded filename; any other result (such as `Warning`) fails with `wikibot.blood.WikiError.ApiError { code: "upload-failed", info: <result> }`, and a response with no `upload` object fails with `ApiError { code: "no-upload-result", .. }`.
- `file_url(title)` is `file_info(title)?.url` â€” the direct file URL, or `""` for a missing file.
- `file_usage(file, limit)` is the Commons-named alias for `image_usage(file, limit)` and returns the same `Vec<Page>` with the same `limit`/continuation rules.

```rust
let info = wikibot.blood.file_info("File:Example.jpg") ?
if info.exists {
    std.sys.Stdio.eprintln("${info.title}: ${info.width}x${info.height} ${info.mime}, ${info.size} bytes")?,
}
let revs = wikibot.blood.file_history("File:Example.jpg", 5) ?
let url = wikibot.blood.file_url("File:Example.jpg") ?
let uploaded = wikibot.blood.upload_from_url("File:Example.jpg", "https://example.org/example.jpg", "Upload test", false) ?
let users = wikibot.blood.file_usage("File:Example.jpg", 10) ?
```

**Not yet implemented (planned):** chunked upload, upload stash, image rotation, and full multipart upload/overwrite beyond `upload_from_url`'s `ignore_warnings` flag. See [ROADMAP.md](ROADMAP.md).

## Wikidata (v0.8)

v0.8 adds Wikidata entity term reads and label/description setters in `wikidata.blood`. Every function declares `needs { wikibot.blood.Wiki } fails { wikibot.blood.WikiError, std.json.Bad }`, so it works with `Wiki.Live`, `Wiki.LiveAt`, `Wiki.Fake` and your own layers. Point the layer at Wikidata with `Wiki.LiveAt("https://www.wikidata.org/w/api.php", ua, token)` or by setting `WIKI_API_BASE` to Wikidata's API URL.

| You want to... | Write | Returns |
|---|---|---|
| Entity labels (all languages) | `wikibot.blood.wd_labels("Q42")` | `Vec<wikibot.blood.Label>` (`lang`, `value`) |
| Entity descriptions (all languages) | `wikibot.blood.wd_descriptions("Q42")` | `Vec<wikibot.blood.Description>` (`lang`, `value`) |
| Entity aliases (flattened across languages) | `wikibot.blood.wd_aliases("Q42")` | `Vec<wikibot.blood.Alias>` (`lang`, `value`) |
| Entity sitelinks | `wikibot.blood.wd_sitelinks("Q42")` | `Vec<wikibot.blood.Sitelink>` (`site`, `title`) |
| Set a label | `wikibot.blood.wd_set_label("Q42", "en", "Douglas Adams")` | `bool` |
| Set a description | `wikibot.blood.wd_set_description("Q42", "en", "English writer and humorist")` | `bool` |

- **Reads** (`GET action=wbgetentities`): `wd_labels` sends `props=labels`, `wd_descriptions` sends `props=descriptions`, `wd_aliases` sends `props=aliases` (flattened across languages, one `Alias` per term), `wd_sitelinks` sends `props=sitelinks` (`site` falls back to the map key when the entry omits it). A missing entity (or one with no values for that prop) returns an empty `Vec`.
- **Writes** (`POST action=wbeditentity` with a CSRF token from `edit_token()`): `wd_set_label` sends `data` JSON `{"labels":{"<lang>":{"language":"<lang>","value":"<value>"}}}` and `wd_set_description` sends the same with `"descriptions"`. The value is JSON-encoded, so quotes and backslashes are escaped. An empty `lang` fails with `WikiError.ApiError { code: "bad-lang", .. }`; a response without an `entity` object fails with `WikiError.ApiError { code: "no-entity", .. }`. Both return `true` on success.

```rust
provide { wikibot.blood.Wiki.LiveAt("https://www.wikidata.org/w/api.php", "mybot/1.0 (me@example.org)", .None), http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
    let labels = wikibot.blood.wd_labels("Q42") ?
    let descriptions = wikibot.blood.wd_descriptions("Q42") ?
    let aliases = wikibot.blood.wd_aliases("Q42") ?
    let sitelinks = wikibot.blood.wd_sitelinks("Q42") ?
    let ok = wikibot.blood.wd_set_label("Q42", "en", "Douglas Adams") ?
    let ok2 = wikibot.blood.wd_set_description("Q42", "en", "English writer and humorist") ?
}
```

Or keep `Wiki.Live` and point it at Wikidata through the environment:

```sh
WIKI_API_BASE="https://www.wikidata.org/w/api.php" blood run
```

**Not yet implemented (planned):** claims add/remove/change, qualifiers, references, ranks, and Lexeme/Form/Sense models. (SPARQL SELECT queries ship in v1.0 â€” see [SPARQL](#sparql-sparqlblood) below.) See [ROADMAP.md](ROADMAP.md).

## Reliability & scale (v0.9)

v0.9 adds pure resilience helpers in `reliability.blood` and multi-site / family helpers in `sites.blood`. Both modules are deterministic **pure functions**: no `Wiki` service, no network, no `needs`/`fails`. They are building blocks you call from your own request loop or layer; retries/backoff/maxlag are **not** yet wired into `Wiki.Live` (see [ROADMAP.md](ROADMAP.md)).

### Retry, backoff, `Retry-After` and maxlag (`reliability.blood`)

| You want to... | Write | Returns |
|---|---|---|
| Delay before retry `attempt` | `wikibot.blood.retry_delay_ms(attempt, base_ms, max_ms)` | `u64` (milliseconds) |
| Delays for a whole retry plan | `wikibot.blood.retry_plan(attempts, base_ms, max_ms)` | `Vec<u64>` |
| Is an HTTP status worth retrying? | `wikibot.blood.is_retryable_status(status)` | `bool` |
| Parse a `Retry-After` header | `wikibot.blood.retry_after_seconds(value)` | `Option<u64>` (seconds) |
| Is replication lag within `maxlag`? | `wikibot.blood.maxlag_ok(lag_seconds, maxlag_seconds)` | `bool` |

- `retry_delay_ms(attempt, base_ms, max_ms)` returns `min(max_ms, base_ms * 2^(attempt - 1))`. `attempt` is 1-based; `attempt` 0 is treated like 1. Arithmetic is saturating: large attempt numbers clamp to `max_ms` instead of overflowing. A zero `base_ms` yields `0`, and when `max_ms < base_ms` the cap wins (`max_ms`).
- `retry_plan(attempts, base_ms, max_ms)` returns the delays for attempts `1..=attempts` (for example `retry_plan(3, 1000, 60000)` is `[1000, 2000, 4000]`). `attempts == 0` yields an empty `Vec`.
- `is_retryable_status(status)` is `true` for `408`, `429`, `500`, `502`, `503`, `504`, and `false` for every other code.
- `retry_after_seconds(value)` parses an integer-seconds `Retry-After` header (surrounding whitespace and leading zeros allowed; `"0"` is `.Some(0)`). HTTP-date values, empty input, negatives, non-numeric or out-of-range values return `.None`.
- `maxlag_ok(lag_seconds, maxlag_seconds)` is `lag_seconds <= maxlag_seconds` (MediaWiki only errors when lag exceeds maxlag); a negative lag is always ok.

```rust
// Exponential backoff plan: 1s, 2s, 4s, 8s, ... capped at 60s.
let plan = wikibot.blood.retry_plan(5, 1000, 60000)     // [1000, 2000, 4000, 8000, 16000]
let first = wikibot.blood.retry_delay_ms(1, 1000, 60000) // 1000
let capped = wikibot.blood.retry_delay_ms(100, 1000, 60000) // 60000

// Decide whether to retry an HTTP response and how long to wait.
if wikibot.blood.is_retryable_status(429) {
    match wikibot.blood.retry_after_seconds("5") {
        .Some(secs) => std.sys.Stdio.eprintln("retry after ${secs}s")?,
        .None => std.sys.Stdio.eprintln("no integer Retry-After; use backoff")?,
    }
}

// Before a write, check replication lag against a 5s budget.
let ok = wikibot.blood.maxlag_ok(lag_seconds, 5)
```

### Sites and families (`sites.blood`)

| You want to... | Write | Returns |
|---|---|---|
| A Wikipedia site | `wikibot.blood.wikipedia("en")` | `wikibot.blood.WikiSite` (`name`, `api_base`) |
| Wikidata | `wikibot.blood.wikidata()` | `wikibot.blood.WikiSite` |
| Wikimedia Commons | `wikibot.blood.commons()` | `wikibot.blood.WikiSite` |
| Meta-Wiki | `wikibot.blood.metawiki()` | `wikibot.blood.WikiSite` |
| API endpoint from a page URL | `wikibot.blood.api_base_from_page_url(url)` | `str` |
| Empty `WikiSite` placeholder | `wikibot.blood.WikiSite.new()` | `wikibot.blood.WikiSite` |

- `WikiSite` is `{ name: str, api_base: str }` (derives `std.Json` and `std.Eq`; `wikibot.blood.WikiSite.new()` returns an empty placeholder with `""` fields).
- `wikipedia(lang)` trims the language code and returns `name = "<lang>.wikipedia.org"`, `api_base = "https://<lang>.wikipedia.org/w/api.php"` (e.g. `wikipedia("  fr ")` â†’ `fr.wikipedia.org`).
- `wikidata()` â†’ `www.wikidata.org`, `commons()` â†’ `commons.wikimedia.org`, `metawiki()` â†’ `meta.wikimedia.org`, each with `api_base = "https://<host>/w/api.php"`.
- `api_base_from_page_url(url)` keeps the scheme and host and appends `/w/api.php`, so `https://test.wikipedia.org/wiki/Main_Page` â†’ `https://test.wikipedia.org/w/api.php`; already-API URLs have their query string stripped (`https://en.wikipedia.org/w/api.php?action=query` â†’ `https://en.wikipedia.org/w/api.php`); `/w/index.php?...` and host-only URLs collapse the same way; a scheme-relative `//host/...` URL is treated as `https:`; a schemeless input (no `://`) is returned unchanged (trimmed).

Use a site object with `Wiki.LiveAt` to target a specific family without reading `WIKI_API_BASE`:

```rust
let site = wikibot.blood.wikipedia("en")
provide { wikibot.blood.Wiki.LiveAt(site.api_base, "mybot/1.0 (me@example.org)", .None), http.Client.Live, tls.awslc.Sys, tls.awslc.Live } {
    let content = wikibot.blood.page_content("Main Page") ?
}

// Or derive the endpoint from a wiki URL.
let base = wikibot.blood.api_base_from_page_url("https://test.wikipedia.org/wiki/Main_Page")
// "https://test.wikipedia.org/w/api.php"

// Wikidata / Commons / Meta are one call each.
let wd = wikibot.blood.wikidata()     // https://www.wikidata.org/w/api.php
let c = wikibot.blood.commons()       // https://commons.wikimedia.org/w/api.php
let meta = wikibot.blood.metawiki()   // https://meta.wikimedia.org/w/api.php
```

**Not yet implemented (planned):** wiring retries/backoff/`maxlag` into `Wiki.Live`, throttling/rate limiting, user-config-style configuration and logging, and a richer error taxonomy (`SpamblacklistError`, `CaptchaError`, readonly, rate limit). See [ROADMAP.md](ROADMAP.md).

## v1.0 polish

v1.0 adds offline, deterministic helpers in `hashing.blood`, `dump.blood`, `timestamps.blood` and `proofread.blood` plus a SPARQL effect service in `sparql.blood`. The four helper modules are **pure**: no `Wiki` service, no network, no `needs`/`fails`. SPARQL is the one v1.0 module with an effect service (`Sparql`); it does not use `Wiki`.

### Hashing & simhash (`hashing.blood`, pure)

| You want to... | Write | Returns |
|---|---|---|
| 64-bit FNV-1a hash of text | `wikibot.blood.fnv1a64(text)` | `u64` |
| Split text into whitespace tokens | `wikibot.blood.tokenize(text)` | `Vec<str>` |
| 64-bit SimHash of text | `wikibot.blood.simhash64(text)` | `u64` |
| Number of differing bits | `wikibot.blood.hamming_distance(a, b)` | `u64` |
| Within a near-duplicate threshold? | `wikibot.blood.is_near_duplicate(a, b, max_distance)` | `bool` |

- `fnv1a64(text)` hashes the UTF-8 bytes with standard 64-bit FNV-1a (offset basis `14695981039346656037`, prime `1099511628211`, wrapping multiply). Known vectors: `fnv1a64("hello") == 11831194018420276491` (`0xa430d84680aabd0b`) and `fnv1a64("") == 14695981039346656037`.
- `tokenize(text)` splits on any run of ASCII whitespace (space, tab, newline, CR) into non-empty tokens. Case is preserved; empty or whitespace-only input yields an empty `Vec`.
- `simhash64(text)` tokenizes with `tokenize`, hashes each token with `fnv1a64`, and per bit position weights each token `+1` when the bit is set and `-1` when clear; bit `i` is set when its counter is strictly positive. Empty/whitespace-only text gives `0`; a single token gives `fnv1a64(token)`; duplicate tokens count as separate tokens (each weight 1).
- `hamming_distance(a, b)` is the population count of `a ^ b` (0..=64). `is_near_duplicate(a, b, max_distance)` is `hamming_distance(a, b) <= max_distance`.

```rust
let h = wikibot.blood.fnv1a64("hello")                  // 11831194018420276491
let tokens = wikibot.blood.tokenize("the quick  fox")   // ["the", "quick", "fox"]
let a = wikibot.blood.simhash64("the quick brown fox jumps over the lazy dog")
let b = wikibot.blood.simhash64("the quick brown fox jumps over the sleepy dog")
let distance = wikibot.blood.hamming_distance(a, b)     // small (under 16 for near-identical text)
let duplicate = wikibot.blood.is_near_duplicate(a, b, 16)
```

### Dump reading (`dump.blood`, pure)

A lightweight MediaWiki XML dump page extractor. It is a small scanner, **not** a full XML parser.

| You want to... | Write | Returns |
|---|---|---|
| Extract pages from an XML dump | `wikibot.blood.parse_dump(xml)` | `Vec<wikibot.blood.DumpPage>` |
| Titles of every page in a dump | `wikibot.blood.dump_titles(xml)` | `Vec<str>` |
| Decode basic XML entities | `wikibot.blood.xml_unescape(text)` | `str` |
| Empty `DumpPage` placeholder | `wikibot.blood.DumpPage.new()` | `wikibot.blood.DumpPage` |

- `wikibot.blood.DumpPage` is `{ pageid: u64, ns: u64, title: str, text: str }` (derives `std.Json`, `std.Eq`; `wikibot.blood.DumpPage.new()` returns zero/empty fields).
- `parse_dump(xml)` extracts every `<page> ... </page>` block in dump order. Missing numeric fields default to `0`; missing title or text defaults to `""`. `<page ...>` opening tags with attributes are matched; self-closing `<text ... />` yields an empty string. The first `<id>` in a page block is used as `pageid` (standard exports put the page id before `<revision>`). `dump_titles(xml)` returns just the decoded titles, in order.
- `xml_unescape(text)` decodes the basic entities `&lt;`, `&gt;`, `&quot;`, `&apos;`, `&#039;` and `&amp;` in a single pass (so `&amp;lt;` becomes `&lt;`, not `<`). Unknown entities and hex numeric references are left as-is.

**Limitations:** lightweight scanner, not full XML â€” `<page>` is matched literally (nested or commented `<page>` tags are not understood); content outside page blocks is ignored (including `<siteinfo>`); tag names are case-sensitive; markup inside `<text>` that looks like `</text>` ends the text early; an unclosed `<page>` block is skipped and scanning stops there; only basic entities are decoded.

```rust
let xml = "<page><title>A &amp; B</title><ns>0</ns><id>42</id><text>Hello &lt;world&gt;</text></page>"
let pages = wikibot.blood.parse_dump(xml)          // [DumpPage { pageid: 42, ns: 0, title: "A & B", text: "Hello <world>" }]
let titles = wikibot.blood.dump_titles(xml)        // ["A & B"]
let decoded = wikibot.blood.xml_unescape("&quot;hi&quot;")  // "\"hi\""
```

### Timestamps (`timestamps.blood`, pure)

| You want to... | Write | Returns |
|---|---|---|
| Is this an RFC 3339 instant? | `wikibot.blood.rfc3339_valid(value)` | `bool` |
| Normalize to UTC RFC 3339 | `wikibot.blood.rfc3339_normalize(value)` | `Option<str>` |
| Leading four-digit year | `wikibot.blood.rfc3339_year(value)` | `Option<u64>` |
| `YYYY-MM-DD` prefix | `wikibot.blood.rfc3339_date(value)` | `Option<str>` |
| Is this a MediaWiki UTC timestamp? | `wikibot.blood.mediawiki_timestamp_valid(value)` | `bool` |

- `rfc3339_valid(value)` parses through `std.time.parse_rfc3339`; surrounding whitespace is **not** trimmed and makes the value invalid.
- `rfc3339_normalize(value)` parses and formats the instant in UTC (`Z`), converting offsets and trimming fractional seconds (`2024-01-01T02:00:00+02:00` â†’ `.Some("2024-01-01T00:00:00Z")`; `2024-01-01T00:00:00.500Z` â†’ `.Some("2024-01-01T00:00:00.5Z")`). Malformed or out-of-range input gives `.None`.
- `rfc3339_year(value)` reads the first four ASCII digits followed by `-`; `rfc3339_date(value)` returns the first ten bytes when they have the `YYYY-MM-DD` shape. Both are **shape-only** helpers â€” they do not check the month, day, time, timezone or calendar validity (use `rfc3339_valid` for that; `rfc3339_date("2024-99-99T00:00:00Z")` is `.Some("2024-99-99")`).
- `mediawiki_timestamp_valid(value)` is true when `rfc3339_valid(value)` is true and the value ends with uppercase `Z`; offsets (`+02:00`), lowercase `z` and trailing whitespace are rejected.

```rust
let ok = wikibot.blood.rfc3339_valid("2024-06-15T12:30:45+02:00")             // true
let utc = wikibot.blood.rfc3339_normalize("2024-06-15T12:30:45+02:00")         // .Some("2024-06-15T10:30:45Z")
let year = wikibot.blood.rfc3339_year("2024-06-15T12:30:45Z")                  // .Some(2024)
let date = wikibot.blood.rfc3339_date("2024-06-15T12:30:45Z")                  // .Some("2024-06-15")
let mw = wikibot.blood.mediawiki_timestamp_valid("2024-06-15T12:30:45Z")       // true
let bad = wikibot.blood.mediawiki_timestamp_valid("2024-06-15T12:30:45+02:00") // false
```

### ProofreadPage (`proofread.blood`, pure, Wikisource)

Title-string helpers for the Wikisource ProofreadPage extension; they build and inspect titles only and need no wiki or service.

| You want to... | Write | Returns |
|---|---|---|
| Index page title | `wikibot.blood.index_title(index)` | `str` (`"Index:<index>"`) |
| Page title for a page number | `wikibot.blood.page_title(index, page)` | `str` (`"Page:<index>/<page>"`) |
| Does this look like a ProofreadPage page? | `wikibot.blood.is_proofread_page(title)` | `bool` |
| Page number from a page title | `wikibot.blood.proofread_page_number(title)` | `Option<u64>` |
| Index (book) name from a page title | `wikibot.blood.proofread_index_of(title)` | `Option<str>` |

- `index_title("Example.djvu")` â†’ `"Index:Example.djvu"`; `page_title("Example.djvu", 5)` â†’ `"Page:Example.djvu/5"`.
- `is_proofread_page(title)` is true only for an exact `"Page:"` prefix with a `"/"` somewhere after it (`"Index:Example.djvu"` is false).
- `proofread_page_number(title)` requires the `"Page:"` prefix and parses the bytes after the **last** `"/"` as a non-empty unsigned decimal `u64` (`"Page:Example.djvu/05"` â†’ `.Some(5)`; `"Page:Example.djvu/abc"` or `"-1"` â†’ `.None`).
- `proofread_index_of(title)` returns the text between `"Page:"` and the **last** `"/"`; it is `.None` for non-`Page:` titles, titles without a slash, or an empty index. The suffix after the slash need not be numeric (`"Page:Example.djvu/not-a-number"` â†’ `.Some("Example.djvu")`; `"Page:Foo/Bar/7"` â†’ `.Some("Foo/Bar")`).

```rust
let title = wikibot.blood.page_title("Example.djvu", 5)      // "Page:Example.djvu/5"
let index = wikibot.blood.index_title("Example.djvu")        // "Index:Example.djvu"
let is_page = wikibot.blood.is_proofread_page(title)         // true
let number = wikibot.blood.proofread_page_number(title)      // .Some(5)
let book = wikibot.blood.proofread_index_of(title)           // .Some("Example.djvu")
```

### SPARQL (`sparql.blood`)

`sparql.blood` defines a `Sparql` effect service (separate from `Wiki`), a live HTTP layer, an empty fake layer, and helpers for running SELECT queries and decoding SPARQL JSON results.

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

- `sparql_select(query) -> Vec<Map<str, str>>` declares `needs { Sparql } fails { WikiError, std.json.Bad }`: it calls `Sparql.query(query)` and decodes the body with `sparql_bindings`.
- `sparql_bindings(json) -> Vec<Map<str, str>>` declares `fails { std.json.Bad }` only. Each row maps variable names to that binding's `value` string; a binding without a string `value` maps to `""`. A response with no `results` or no `bindings` yields an empty `Vec`; malformed JSON fails `std.json.Bad`.
- `wikibot.blood.SparqlResponse` (`results: Option<SparqlResults>`) and `wikibot.blood.SparqlResults` (`bindings: Option<Vec<Map<str, std.json.Value>>>`) are the public decode structs (`@derive(std.Json)`).
- `layer Sparql.Live(move endpoint: str): Sparql needs { http.Client } fails { WikiError }` sends `GET ${endpoint}?query=<percent-encoded>&format=json` with `Accept: application/sparql-results+json` and `User-Agent: DEFAULT_USER_AGENT` (`wikibot.blood/1.0.0 (https://github.com/ItsNyoty/wikibot.blood)`). Non-2xx responses fail `WikiError.HttpError { status, body }`; request/transport errors fail `HttpError`; invalid headers fail `ApiError { code: "bad-header", .. }`.
- `layer Sparql.Fake` fails `WikiError.ApiError { code: "no-fixture", info: "no SPARQL fixture for $query" }`; in tests define your own `layer ... : Sparql` returning canned JSON (see `wikibot/sparql_tests.blood`).

`Sparql.Live` needs `http.Client`, so provide an HTTP client plus a TLS backend. `http.Client.Host` bundles the host, DNS lookup, tasks and `http.Client.Live` layers; `tls.Unaudited` is the pure-Blood TLS backend (unaudited, not for production), or use `tls.awslc.Sys, tls.awslc.Live` from package `tls.awslc`:

```rust
provide { http.Client.Host, tls.Unaudited, wikibot.blood.Sparql.Live("https://query.wikidata.org/sparql") } {
    let rows = wikibot.blood.sparql_select("SELECT ?item WHERE { ?item wdt:P31 wd:Q5 } LIMIT 5") ?
    for row in rows {
        let item = row.lookup("item") ?? ""
        std.sys.Stdio.eprintln(item)?
    }
}
```

`Sparql.Live` is GET-only and `sparql_select` returns SELECT/SELECT-like bindings; it does not use `Wiki`'s `WIKI_API_BASE` environment variables. For tests without a network, provide your own `Sparql` layer (or `wikibot.blood.Sparql.Fake`, which always fails `no-fixture`).

**Not yet implemented (planned):** POST queries / updates, SPARQL result `head` metadata helpers, and automatic retries for endpoint rate limits. See [ROADMAP.md](ROADMAP.md).

## API shapes: title-string helpers

The canonical API is a set of plain functions that take a **title string**: `page_content("Title")`, `page_info("Title")`, `page_revisions("Title", 10)`, `edit_page("Title", ...)`, and so on. There is no first-class `Page` object with action methods; the `Page` struct is just a data model you can pass around or decode (it has `Page.new()` and the `Page.label(p)` display helper, returning `"<title> (ns:<ns>)"`). This keeps every call explicit and easy to test with `Wiki.Fake`.

## Errors

Every function that calls the API `fails { WikiError, std.json.Bad }`. Handle what matters:

```rust
match wikibot.blood.page_content("No such page xyzzy") {
    .Ok(c) => std.sys.Stdio.write_out(c.text.to_str()? as [u8])?,
    .Err(e) => match e {
        wikibot.blood.WikiError.PageNotFound { title } => std.sys.Stdio.eprintln("missing: $title")?,
        wikibot.blood.WikiError.ApiError { code, info } => std.sys.Stdio.eprintln("api $code: $info")?,
        wikibot.blood.WikiError.EditConflict => std.sys.Stdio.eprintln("the page changed; re-read it and try again")?,
        wikibot.blood.WikiError.NotLoggedIn => std.sys.Stdio.eprintln("log in first")?,
        wikibot.blood.WikiError.UserBlocked { info } => std.sys.Stdio.eprintln("blocked: $info")?,
        e => std.sys.Stdio.eprintln("error: $e")?,
    },
}
```

How API errors are handled:

- **MediaWiki `{"error":{"code","info"}}` responses** are mapped by `wikibot.blood.api_error_to_wiki_error` (used by `wikibot.blood.decode_body` and every action) before decoding:
  - `notloggedin`, `assertuserfailed`, `assertbotfailed` â†’ `WikiError.NotLoggedIn`;
  - `blocked`, `autoblocked` â†’ `WikiError.UserBlocked { info }`;
  - `editconflict` â†’ `WikiError.EditConflict`;
  - any other code â†’ `WikiError.ApiError { code, info }`.
- **Edit conflicts** (`editconflict`, e.g. when `baserevid` is stale) become `WikiError.EditConflict`. `edit_impl` (behind `edit_page`, `edit_page_with`, `create_page`, `create_page_with`) uses the same `api_error_to_wiki_error` mapping, so an auth or block failure on edit surfaces as `NotLoggedIn` / `UserBlocked`.
- **`badtoken`** (a stale or rejected CSRF token) is retried **once** automatically with a fresh token before failing.
- **Missing or invalid pages**: `page_content` and `page_revisions` fail with `WikiError.PageNotFound` for a page with `missing: true` and `WikiError.InvalidTitle { title }` for `invalid: true`; `page_info` instead returns `exists: false` for either when a page entry is present (it still fails `WikiError.PageNotFound` if the response has no `pages` list or the list is empty).

If you need to inspect an error body yourself, `api_error_of(body)` returns `Option<ApiErrorObject>` (with `code` and `info`).

## Testing without a wiki

Provide `Wiki.Fake`; it dispatches canned responses by action, so no network and no account are needed:

```rust
test "page_content reads wikitext" {
    provide { wikibot.blood.Wiki.Fake } {
        let content = wikibot.blood.page_content("Main Page") ?
        assert content.title == "Main Page"
        assert content.text == "Hello world"
    }
}
```

`Wiki.Fake` handles: `query` siteinfo, `query` `meta=userinfo` (anonymous default: `id: 0`, `name: "127.0.0.1"`, `anon: true`, `groups: ["*"]`), `query` tokens (`login` â†’ `test-login-token`, `csrf` â†’ `test-csrf-token`, `patrol` â†’ `test-patrol-token`, `watch` â†’ `test-watch-token`, `rollback` â†’ `test-rollback-token`; unknown token types return an empty token map so `token(kind)` fails with `InvalidToken`), `query` page content, `request_post("login", ...)` (PASS / FAIL / UI based on `lgname` for the existing login fixtures), and `request_post("edit", ...)`.

For finer control (errors, `badtoken`, edit conflicts, specific option checks), define your own layer implementing `Wiki`:

```rust
namespace mywiki

layer Wiki.MyFake: wikibot.blood.Wiki {
    fn request(action: str, params: Vec<(str, str)>) -> wikibot.blood.ApiResponse fails { wikibot.blood.WikiError } {
        // return ApiResponse { ok: true, body: "..." } for the actions you need
    }
    fn request_post(action: str, params: Vec<(str, str)>) -> wikibot.blood.ApiResponse fails { wikibot.blood.WikiError } {
        // edits and login arrive here
    }
}
```

Then `provide { mywiki.Wiki.MyFake }` (your own namespace, not `wikibot.blood.`). See `wikibot/v02_tests.blood` for a full example covering API errors, `badtoken` retry, edit conflicts, and option checks. The v0.3 list tests use their own fakes â€” `Wiki.QueryFake`, `Wiki.QueryEmptyRandomFake`, `Wiki.PropsFake`, `Wiki.FeedFake` and `Wiki.GraphFake` in `wikibot/query_tests.blood`, `props_tests.blood`, `feed_tests.blood` and `graph_tests.blood`. The v0.4 tests add `Wiki.TokensFake` / `Wiki.TokensAnonFake` (`tokens_tests.blood`), `Wiki.AuthUserFake` / `Wiki.AuthAnonFake` / `Wiki.AuthBlockedFake` / `Wiki.AuthNoUserinfoFake` / `Wiki.AuthEmptyQueryFake` / `Wiki.AuthLoginFake` (`auth_tests.blood`), the pure OAuth tests in `oauth_tests.blood`, and `service_tests.blood` covering the default `Wiki.Fake` fixtures (`user_info`, `token("patrol"|"watch"|"rollback")`, unknown token types, `login_token`, `edit_token`). The v0.5 tests add `Wiki.PageActionFake` / `Wiki.PageActionMoveCheckFake` (`page_actions_tests.blood`), `Wiki.UsersFake` / `Wiki.UsersStaleTokenFake` (`users_tests.blood`) and `Wiki.WatchFake` (`watchlist_tests.blood`). The v0.6 tests are pure string tests: `wikitext_tests.blood` (52 tests for parsing links, categories, parameters, templates and sections) and `wikitext_ops_tests.blood` (44 tests for section extract/replace, substitution, cosmetic changes and line diff). The v0.7 tests add `Wiki.FilesFake` in `wikibot/files_tests.blood` (12 tests covering `file_info`, `file_url`, `file_history` continuation/limits, `upload_from_url`, `file_usage` and error mapping). The v0.8 tests add `Wiki.WikidataFake` in `wikibot/wikidata_tests.blood` (12 tests covering `wd_labels`, `wd_descriptions`, `wd_aliases`, `wd_sitelinks`, missing entities, `wd_set_label` / `wd_set_description` data + token, JSON value encoding, `bad-lang` / `no-entity` errors and API error mapping). The v0.9 tests are pure (no `Wiki` layer): `wikibot/reliability_tests.blood` (26 tests for `retry_delay_ms`, `retry_plan`, `is_retryable_status`, `retry_after_seconds` and `maxlag_ok`) and `wikibot/sites_tests.blood` (15 tests for `WikiSite`, `wikipedia`, `wikidata`, `commons`, `metawiki` and `api_base_from_page_url`). The v1.0 tests add pure offline suites â€” `wikibot/hashing_tests.blood` (22 tests), `wikibot/dump_tests.blood` (17 tests), `wikibot/timestamps_tests.blood` (13 tests) and `wikibot/proofread_tests.blood` (9 tests) with no `Wiki` layer or fake â€” plus `wikibot/sparql_tests.blood` (6 tests), which provides `Wiki.SparqlTestFake` (a canned `Sparql` layer, no network) to exercise `sparql_select`, `sparql_bindings` and error mapping.

At v1.0 the suite picks 391 tests under `blood test --engine vm`: all 391 pass. (The earlier two VM `page_content` failures were a malformed fake fixture and were fixed.)

## Models

| Model | What it holds |
|---|---|
| `wikibot.blood.Page` | `pageid`, `ns`, `title` (data model only â€” `.new()` constructor and `Page.label(p)` display helper; no action methods) |
| `wikibot.blood.PageContent` | `pageid`, `title`, `revid`, `text` (the wikitext) |
| `wikibot.blood.PageInfo` | `pageid`, `ns`, `title`, `exists`, `is_redirect`, `size`, `lastrevid`, `contentmodel` |
| `wikibot.blood.Revision` | `revid`, `parentid`, `user`, `timestamp`, `comment` |
| `wikibot.blood.EditOptions` | `summary`, `minor`, `bot`, `watch`, `section`, `sectiontitle`, `baserevid`, `content_model` |
| `wikibot.blood.EditOutcome` | `pageid`, `title`, `oldrevid`, `newrevid`, `result` (`"Success"` or `"NoChange"`; MediaWiki `nochange: true` maps to `"NoChange"`, and `newrevid` falls back to `oldrevid`, or `0` only when both are absent) |
| `wikibot.blood.User` | `name`, `id`, `groups` |
| `wikibot.blood.SiteInfo` | `sitename`, `server`, `wikiid`, `generator` |
| `wikibot.blood.EditToken` | `token` (any token returned by `token(kind)` / `edit_token()` / `login_token()`, etc.) |
| `wikibot.blood.UserInfo` | `id`, `name`, `anon`, `groups`, `blocked` (from `meta=userinfo`; `blocked` is true when `blockid > 0` or `blockedby` is present) |
| `wikibot.blood.UserDetails` | `name`, `id`, `groups`, `rights`, `editcount`, `blocked` (from `list=users`; has `UserDetails.new()`) |
| `wikibot.blood.ProtectSpec` | `protections`, `expiry` (struct literal, e.g. `ProtectSpec { protections: "edit=sysop\|move=sysop", expiry: "infinite" }`) |
| `wikibot.blood.OAuth1Credentials` | `consumer_key`, `consumer_secret`, `access_token`, `access_token_secret` (plain struct, no `.new()`) |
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
| `wikibot.blood.DiffLine` | `kind` (`"same"`, `"del"`, or `"add"`), `text` (from `line_diff`; derives `std.Json`, `std.Eq`) |
| `wikibot.blood.FileInfo` | `title`, `exists`, `url`, `size`, `width`, `height`, `mime`, `sha1` (from `file_info`; derives `std.Json`, `std.Eq`; has `FileInfo.new()`) |
| `wikibot.blood.FileRevision` | `timestamp`, `user`, `comment`, `url`, `size` (one entry from `file_history`; derives `std.Json`, `std.Eq`; has `FileRevision.new()`) |
| `wikibot.blood.Label` | `lang`, `value` (one Wikidata label from `wd_labels`; derives `std.Json`, `std.Eq`; has `Label.new()`) |
| `wikibot.blood.Description` | `lang`, `value` (one Wikidata description from `wd_descriptions`; derives `std.Json`, `std.Eq`; has `Description.new()`) |
| `wikibot.blood.Alias` | `lang`, `value` (one Wikidata alias from `wd_aliases`; derives `std.Json`, `std.Eq`; has `Alias.new()`) |
| `wikibot.blood.Sitelink` | `site`, `title` (one Wikidata sitelink from `wd_sitelinks`; derives `std.Json`, `std.Eq`; has `Sitelink.new()`) |
| `wikibot.blood.WikiSite` | `name`, `api_base` (a site/family from `sites.blood`; derives `std.Json`, `std.Eq`; has `WikiSite.new()`) |
| `wikibot.blood.DumpPage` | `pageid`, `ns`, `title`, `text` (one page from `parse_dump`; derives `std.Json`, `std.Eq`; has `DumpPage.new()`) |
| `wikibot.blood.SparqlResponse` | `results: Option<SparqlResults>` (top-level SPARQL JSON results shape; derives `std.Json`; no `.new()`) |
| `wikibot.blood.SparqlResults` | `bindings: Option<Vec<Map<str, std.json.Value>>>` (SPARQL `results` block; derives `std.Json`; no `.new()`) |

The v0.3 list models derive `std.Json` and `std.Eq`; `PageInfo` and `EditOutcome` derive `std.Json`, and every original model has a `.new()` constructor for building an empty value. `UserInfo` (v0.4) also derives `std.Json` and `std.Eq` and has `wikibot.blood.UserInfo.new()`; `OAuth1Credentials` derives `std.Eq` and is built as a struct literal. The v0.6 wikitext models (`Link`, `Category`, `TemplateParam`, `Template`, `Parameter`, `Section`, `DiffLine`) are pure data structs that all derive `std.Json` and `std.Eq`; the six scanner models in `wikitext.blood` each have a `.new()` constructor (e.g. `wikibot.blood.Section.new()`), while `DiffLine` has no `.new()`. The v0.7 file models (`wikibot.blood.FileInfo`, `wikibot.blood.FileRevision`) derive `std.Json` and `std.Eq` and each has a `.new()` placeholder constructor (`wikibot.blood.FileInfo.new()`, `wikibot.blood.FileRevision.new()`). The v0.8 Wikidata models (`wikibot.blood.Label`, `wikibot.blood.Description`, `wikibot.blood.Alias`, `wikibot.blood.Sitelink`) derive `std.Json` and `std.Eq` and each has a `.new()` placeholder constructor (`Label.new()`, `Description.new()`, `Alias.new()`, `Sitelink.new()`). The v0.9 `wikibot.blood.WikiSite` model (`sites.blood`) derives `std.Json` and `std.Eq` and has `WikiSite.new()`. The v1.0 `wikibot.blood.DumpPage` model (`dump.blood`) derives `std.Json` and `std.Eq` and has `DumpPage.new()`; the SPARQL decode structs `wikibot.blood.SparqlResponse` and `wikibot.blood.SparqlResults` (`sparql.blood`) derive `std.Json` only and have no `.new()`. So you can decode API responses yourself with `std.json.decode`. Model helpers are limited to the `.new()` placeholder constructors and the `Page.label(p)` display helper (`"<title> (ns:<ns>)"`) â€” there are no page-object action methods.

## Errors

| Variant | When |
|---|---|
| `InvalidTitle { title }` | The title is not valid for this wiki |
| `ApiError { code, info }` | MediaWiki returned an API error |
| `HttpError { status, body }` | The HTTP request itself failed |
| `JsonError { message }` | Declared in `WikiError` but never produced by the library; invalid JSON from the API surfaces as `std.json.Bad` from `decode_body` |
| `NotLoggedIn` | The action needs a logged-in account; also mapped from `notloggedin`, `assertuserfailed`, `assertbotfailed`, and returned by `wikibot.blood.require_login()` for an anonymous caller |
| `UserBlocked { info }` | The account is blocked from editing (MediaWiki `blocked` or `autoblocked` error code; `info` is the error info text) |
| `EditConflict` | The page changed between read and edit |
| `PageNotFound { title }` | The page does not exist |
| `InvalidToken` | A token is missing or invalid (edit token, or `wikibot.blood.token(kind)` found no `<kind>token`, an empty token, or the anonymous placeholder `+\`) |

## Documentation

- [Wiki](https://github.com/ItsNyoty/wikibot.blood/wiki) â€” Getting Started, API Reference, Testing, Roadmap
- [ROADMAP.md](ROADMAP.md) â€” public roadmap and current status
- [`skills/wikibot-blood/SKILL.md`](skills/wikibot-blood/SKILL.md) â€” coding-agent skill

## Contributing

`wikibot.blood` is a small, beginner-friendly framework. Add an API action in `rest.blood`, a model in `model.blood`, or an error in `lib.blood`, then add a test. Update the wiki and roadmap as you go.

Run:

```sh
blood check
blood test
blood lint
```

## License

MIT. Independent of the Wikimedia Foundation and the Blood project.
