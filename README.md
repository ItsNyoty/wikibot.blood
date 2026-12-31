# wikibot.blood

A MediaWiki client framework for [Blood](https://github.com/anomalyco/blood), inspired by [pywikibot](https://www.mediawiki.org/wiki/Pywikibot).

Read, create and edit pages on any MediaWiki site — Wikipedia, Wiktionary, Wikimedia Commons, or your own wiki — with a fake layer so you can test without a real wiki or an account.

Blood is early pre-alpha (no backward compatibility before 1.0). Use `wikibot.blood` for learning, experiments and personal bots.

## Why wikibot.blood?

Pywikibot is powerful but has a steep learning curve: you juggle `Site`, `Page`, `PageGenerator`, `WikidataBot`, `Site.login`, tokens, edit conflicts, and rate limits all at once.

`wikibot.blood` keeps it small:

| You want to... | Write |
|---|---|
| Read a page's wikitext | `page_content("Main Page")` |
| Edit an existing page | `edit_page("Title", "new text", "fix typo")` |
| Edit with options (minor, watch, section, sectiontitle, baserevid) | `edit_page_with("Title", "new text", options)` |
| Create a new page | `create_page("Title", "text", "new page")` |
| Create a new page with options | `create_page_with("Title", "text", options)` |
| Check whether a page exists / is a redirect / its size | `page_info("Title")` |
| List a page's revision history | `page_revisions("Title", 10)` |
| See an HTML diff between two revisions | `diff_revisions(from_revid, to_revid)` |
| Log in as a user | `login(.User { username, password })` |
| Log in as a bot | `login(.Bot { username: "User@botname", bot_password })` |
| Inspect a site | `site_info()` |
| Test without a wiki | `provide { Wiki.Fake }` + a canned response |

Every action declares `needs { Wiki }`, so your production code provides `Wiki.Live` (real HTTP) and your tests provide `Wiki.Fake` (canned responses). No token juggling just to read a page.

## Your first script

```rust
namespace mywiki

/// Fetch the wikitext of "Blood (programming language)" and print its first line.
pub fn main() -> u8 {
    provide { Wiki.Live } {
        let content = page_content("Blood (programming language)") ?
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
            source: .Git { url: "https://github.com/ItsNyoty/wikibot.blood", tag: "v0.2.0", path: "wikibot" }
            caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio]
        }
        Dep { name: "tls", source: .Blood, caps: [.Fs] }
        Dep { name: "tls.awslc", source: .Blood, allow_ffi: true, caps: [.Fs, .Random] }
    ]
    grants: [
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

`Wiki.Live` sends `User-Agent: wikibot.blood/0.2.0 (https://github.com/ItsNyoty/wikibot.blood)`. Wikimedia's User-Agent policy asks for a name, a version and a contact, so before editing on a real wiki set `WIKI_USER_AGENT` to identify your own bot:

```sh
WIKI_USER_AGENT="mybot/1.0 (https://example.org/mybot; me@example.org)" blood run
```

## Reading a page

```rust
let content = page_content("Blood (programming language)") ?
// content.pageid, content.title, content.revid, content.text
std.sys.Stdio.write_out(content.text.to_str()? as [u8]) ?
```

If the page does not exist, `page_content` fails with `WikiError.PageNotFound`; an invalid title fails with `WikiError.InvalidTitle { title }`. `Wiki.request` builds its query string with `api_url`, which percent-encodes query keys and values (via `std.url.encode_component`), so titles containing `&`, `#`, `+`, spaces or non-ASCII text work.

## Logging in

Editing and creating pages needs an authenticated session. `login` runs the two-step MediaWiki login flow for you: it fetches a `logintoken`, then POSTs your credentials.

### As a user

```rust
let result = login(.User { username: "MyName", password: "my-password" }) ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username")?,
    .Failed { reason, message } => std.sys.Stdio.eprintln("login failed: $reason — $message")?,
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message")?,
}
```

### As a bot (BotPasswords)

BotPasswords are the recommended way to run a bot. Create one at `Special:BotPasswords`; the username is `YourUsername@botpasswordname` and the password is the generated secret:

```rust
let result = login(.Bot { username: "MyName@mybot", bot_password: "the-generated-secret" }) ?
```

Both forms use the same `action=login` endpoint; only the credentials differ.

`login` returns a `LoginResult`:

| Variant | Meaning |
|---|---|
| `LoggedIn { username }` | Authentication succeeded |
| `Failed { reason, message }` | Authentication failed (e.g. `wrongpassword`, `badtoken`, `throttled`) |
| `NeedsInteraction { message, url }` | The wiki needs manual action first (2FA, CAPTCHA) |

> **Sessions and cookies:** successful login returns session cookies that subsequent requests must send. Make sure a cookie store (e.g. `http.Client.Cookies`) is wired into the HTTP client you provide; otherwise later calls are treated as anonymous.

## Editing a page

Editing needs a logged-in session (see above). The framework fetches a fresh `csrftoken` for you. Edits are sent as form-encoded POSTs via `Wiki.request_post("edit", ...)`, because MediaWiki rejects `action=edit` over GET (`Wiki.request` is GET only; `login` also uses `request_post`). This applies to `edit_page`, `edit_page_with`, `create_page` and `create_page_with`:

```rust
let updated = edit_page("My sandbox", "Hello from wikibot.blood!", "test edit") ?
// updated.revid is the new revision id
```

`edit_page(title, text, summary)` is a simple wrapper around `edit_page_with`. It still returns a `PageContent`, so existing code keeps working.

### Editing with options

For minor edits, bot flags, watchlisting, section edits, or conflict detection, use `edit_page_with` with an `EditOptions` struct. Start from `EditOptions.new()` and set only the fields you need:

```rust
let opts = EditOptions.new()
opts.summary = "fix typo"
opts.minor = true
opts.watch = .Some(true)            // Some(true) = watch, Some(false) = unwatch, None = no change
// opts.section = .Some("new")
// opts.sectiontitle = .Some("New section")  // title for a new section (with section = Some("new"))
opts.baserevid = .Some(content.revid)  // fail with EditConflict if the page changed since you read it

let outcome = edit_page_with("My sandbox", "Hello from wikibot.blood!", opts) ?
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

When you submit the same text that is already on the page (for example with a non-minor edit), MediaWiki may answer `{"edit":{"result":"Success","nochange":true,...}}` with no `newrevid`. The library maps `nochange: true` to `EditOutcome.result == "NoChange"` and `newrevid == 0`. `EditOutcome.title` uses the title returned by the server when present, falling back to the title you passed in.

## Creating a page

`create_page` sends `createonly=1`, so MediaWiki refuses if the title already exists:

```rust
let created = create_page("My new page", "Welcome!", "new page") ?
```

`create_page(title, text, summary)` is the simple wrapper, matching `edit_page`. For options, use `create_page_with` — it takes the same `EditOptions`, sends `createonly=1`, retries once on `badtoken`, and returns an `EditOutcome`:

```rust
let opts = EditOptions.new()
opts.summary = "new page"
opts.watch = .Some(true)

let created = create_page_with("My new page", "Welcome!", opts) ?
```

## Page info

`page_info(title)` asks MediaWiki for basic facts about a page (`prop=info`). It does **not** fail for a missing or invalid page — check `exists` instead (`exists` is true only when `pageid > 0` and the page is neither missing nor invalid):

```rust
let info = page_info("Blood (programming language)") ?
if info.exists {
    std.sys.Stdio.write_out("size: ${info.size} bytes, last rev ${info.lastrevid}\n".to_str()? as [u8]) ?
} else {
    std.sys.Stdio.eprintln("page does not exist")?
}
```

`PageInfo` fields: `pageid`, `ns`, `title`, `exists`, `is_redirect`, `size` (bytes — prefers MediaWiki's `length` field, falling back to `size`), `lastrevid`, `contentmodel`.

## Revision history

`page_revisions(title, limit)` returns up to `limit` revisions, **newest first**. `limit` is clamped to `1..=500` (MediaWiki's per-request cap for anonymous callers):

```rust
let revisions = page_revisions("Blood (programming language)", 5) ?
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
let html = diff_revisions(12345, 12346) ?
std.sys.Stdio.write_out(html.to_str()? as [u8]) ?
```

## API shapes: title-string helpers

The canonical API is a set of plain functions that take a **title string**: `page_content("Title")`, `page_info("Title")`, `page_revisions("Title", 10)`, `edit_page("Title", ...)`, and so on. There is no first-class `Page` object with methods; the `Page` struct is just a data model you can pass around or decode. This keeps every call explicit and easy to test with `Wiki.Fake`.

## Errors

Every function that calls the API `fails { WikiError }`. Handle what matters:

```rust
match page_content("No such page xyzzy") {
    .Ok(c) => std.sys.Stdio.write_out(c.text.to_str()? as [u8])?,
    .Err(e) => match e {
        WikiError.PageNotFound { title } => std.sys.Stdio.eprintln("missing: $title")?,
        WikiError.ApiError { code, info } => std.sys.Stdio.eprintln("api $code: $info")?,
        WikiError.EditConflict => std.sys.Stdio.eprintln("the page changed; re-read it and try again")?,
        e => std.sys.Stdio.eprintln("error: $e")?,
    },
}
```

How API errors are handled:

- **MediaWiki `{"error":{"code","info"}}` responses** are decoded and returned as `WikiError.ApiError { code, info }`. Every action goes through this decoding (`decode_body`), so you rarely see raw JSON errors.
- **Edit conflicts** (`editconflict`, e.g. when `baserevid` is stale) become `WikiError.EditConflict`.
- **`badtoken`** (a stale or rejected CSRF token) is retried **once** automatically with a fresh token before failing.
- **Missing or invalid pages**: `page_content` and `page_revisions` fail with `WikiError.PageNotFound` for a page with `missing: true` and `WikiError.InvalidTitle { title }` for `invalid: true`; `page_info` instead returns `exists: false` for either.

If you need to inspect an error body yourself, `api_error_of(body)` returns `Option<ApiErrorObject>` (with `code` and `info`).

## Testing without a wiki

Provide `Wiki.Fake`; it dispatches canned responses by action, so no network and no account are needed:

```rust
test "page_content reads wikitext" {
    provide { Wiki.Fake } {
        let content = page_content("Main Page") ?
        assert content.title == "Main Page"
        assert content.text == "Hello world"
    }
}
```

`Wiki.Fake` handles: `query` siteinfo, `query` tokens (`login` and `csrf`), `query` page content, `request_post("login", ...)` (PASS / FAIL / UI based on `lgname`), and `request_post("edit", ...)`.

For finer control (errors, `badtoken`, edit conflicts, specific option checks), define your own layer implementing `Wiki`:

```rust
layer Wiki.MyFake: Wiki {
    fn request(action: str, params: Vec<(str, str)>) -> ApiResponse fails { WikiError } {
        // return ApiResponse { ok: true, body: "..." } for the actions you need
    }
    fn request_post(action: str, params: Vec<(str, str)>) -> ApiResponse fails { WikiError } {
        // edits and login arrive here
    }
}
```

Then `provide { Wiki.MyFake }`. See `wikibot/v02_tests.blood` for a full example covering API errors, `badtoken` retry, edit conflicts, and option checks.

## Models

| Model | What it holds |
|---|---|
| `Page` | `pageid`, `ns`, `title` (data model only — no page-object methods) |
| `PageContent` | `pageid`, `title`, `revid`, `text` (the wikitext) |
| `PageInfo` | `pageid`, `ns`, `title`, `exists`, `is_redirect`, `size`, `lastrevid`, `contentmodel` |
| `Revision` | `revid`, `parentid`, `user`, `timestamp`, `comment` |
| `EditOptions` | `summary`, `minor`, `bot`, `watch`, `section`, `sectiontitle`, `baserevid`, `content_model` |
| `EditOutcome` | `pageid`, `title`, `oldrevid`, `newrevid`, `result` (`"Success"` or `"NoChange"`; MediaWiki `nochange: true` maps to `"NoChange"` with `newrevid == 0`) |
| `User` | `name`, `id`, `groups` |
| `SiteInfo` | `sitename`, `server`, `wikiid`, `generator` |
| `EditToken` | `token` (the edit/csrf token) |

`PageInfo` and `EditOutcome` derive `std.Json`, and every model has a `.new()` constructor for building an empty value. So you can decode API responses yourself with `std.json.decode`.

## Errors

| Variant | When |
|---|---|
| `InvalidTitle { title }` | The title is not valid for this wiki |
| `ApiError { code, info }` | MediaWiki returned an API error |
| `HttpError { status, body }` | The HTTP request itself failed |
| `JsonError { message }` | The response was not valid JSON |
| `NotLoggedIn` | The action needs a logged-in account |
| `EditConflict` | The page changed between read and edit |
| `PageNotFound { title }` | The page does not exist |
| `InvalidToken` | The edit token is missing or invalid |

## Documentation

- [Wiki](https://github.com/ItsNyoty/wikibot.blood/wiki) — Getting Started, API Reference, Testing, Roadmap
- [ROADMAP.md](ROADMAP.md) — public roadmap and current status
- [`skills/wikibot-blood/SKILL.md`](skills/wikibot-blood/SKILL.md) — coding-agent skill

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
