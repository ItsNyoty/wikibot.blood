<p align="center">
  <img src="logo.png" alt="wikibot.blood" width="600">
</p>

# wikibot.blood

A MediaWiki client framework for [Blood](https://github.com/anomalyco/blood), inspired by [pywikibot](https://www.mediawiki.org/wiki/Pywikibot).

Read, create and edit pages on any MediaWiki site — Wikipedia, Wiktionary, Wikimedia Commons, or your own wiki — with a fake layer so you can test without a real wiki or an account.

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
| Inspect a site | `wikibot.blood.site_info()` |
| Test without a wiki | `provide { wikibot.blood.Wiki.Fake }` + a canned response |

Every action declares `needs { wikibot.blood.Wiki }`, so your production code provides `Wiki.Live` (real HTTP) and your tests provide `Wiki.Fake` (canned responses). No token juggling just to read a page.

## Your first script

Blood has no imports: a dependency's public items are written with the package name in front. Every library call below is `wikibot.blood.<item>` — `wikibot.blood.page_content(...)`, `wikibot.blood.EditOptions.new()`, `wikibot.blood.Wiki.Fake`, `wikibot.blood.WikiError`. Your own files start with `namespace mywiki` Prose sometimes uses the short name (`Wiki.Live`, `WikiError`) for readability; in code always write the `wikibot.blood.` prefix.

```rust
namespace mywiki

/// Fetch the wikitext of "Blood (programming language)" and print its first line.
pub fn main() -> u8 {
    provide { wikibot.blood.Wiki.Live } {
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
            source: .Git { url: "https://github.com/ItsNyoty/wikibot.blood", tag: "v0.3.0", path: "wikibot" }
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

`Wiki.Live` sends `User-Agent: wikibot.blood/0.3.0 (https://github.com/ItsNyoty/wikibot.blood)`. Wikimedia's User-Agent policy asks for a name, a version and a contact, so before editing on a real wiki set `WIKI_USER_AGENT` to identify your own bot:

```sh
WIKI_USER_AGENT="mybot/1.0 (https://example.org/mybot; me@example.org)" blood run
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
    .Failed { reason, message } => std.sys.Stdio.eprintln("login failed: $reason — $message")?,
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
| `LoggedIn { username }` | Authentication succeeded |
| `Failed { reason, message }` | Authentication failed (e.g. `wrongpassword`, `badtoken`, `throttled`) |
| `NeedsInteraction { message, url }` | The wiki needs manual action first (2FA, CAPTCHA) |

> **Sessions and cookies:** successful login returns session cookies that subsequent requests must send. Make sure a cookie store (e.g. `http.Client.Cookies`) is wired into the HTTP client you provide; otherwise later calls are treated as anonymous.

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

When you submit the same text that is already on the page (for example with a non-minor edit), MediaWiki may answer `{"edit":{"result":"Success","nochange":true,...}}` with no `newrevid`. The library maps `nochange: true` to `EditOutcome.result == "NoChange"` and `newrevid == 0`. `EditOutcome.title` uses the title returned by the server when present, falling back to the title you passed in.

## Creating a page

`create_page` sends `createonly=1`, so MediaWiki refuses if the title already exists:

```rust
let created = wikibot.blood.create_page("My new page", "Welcome!", "new page") ?
```

`create_page(title, text, summary)` is the simple wrapper, matching `edit_page`. For options, use `create_page_with` — it takes the same `EditOptions`, sends `createonly=1`, retries once on `badtoken`, and returns an `EditOutcome`:

```rust
let opts = wikibot.blood.EditOptions.new()
opts.summary = "new page"
opts.watch = .Some(true)

let created = wikibot.blood.create_page_with("My new page", "Welcome!", opts) ?
```

## Page info

`page_info(title)` asks MediaWiki for basic facts about a page (`prop=info`). It does **not** fail for a missing or invalid page — check `exists` instead (`exists` is true only when `pageid > 0` and the page is neither missing nor invalid):

```rust
let info = wikibot.blood.page_info("Blood (programming language)") ?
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
// Full-text search — each hit has title, ns, pageid, size, wordcount, timestamp, snippet.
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

// Watch recent changes — newest first.
let changes = wikibot.blood.recent_changes(10) ?
// changes[0] has rcid, revid, old_revid, ns, title, pageid, user, timestamp, comment, size
```

### Limits and automatic continuation

List functions that take a `limit`:

- return **at most `limit` items** — you never need to slice the result yourself;
- **follow MediaWiki's `continue` automatically** across requests, so you do not write pagination loops;
- request in sensible chunks (`search` uses 50 per request, `prefixsearch` at most 20, most other lists 500);
- **cap at 200 requests** as a safety net, so a broken continuation can never loop forever;
- return an empty `Vec` for `limit == 0` **without making a request at all**.

`random_page()` returns a single `Page` and fails with `WikiError.PageNotFound` when the wiki has no page to offer.

### Batching page info

`page_info_many(titles)` asks for basic info about many titles at once. It splits the list into batches of 50 titles, joins each batch with `|`, and returns one `PageInfo` per title — missing or invalid titles come back with `exists: false`, just like `page_info`:

```rust
let titles: Vec<str> = ["Blood (programming language)", "No such page xyzzy"]
let infos = wikibot.blood.page_info_many(titles) ?
// infos[0].exists == true, infos[1].exists == false
```

### Combining page lists

Three pure helpers (no `Wiki` needed) combine `Vec<Page>` results, for example a category and a search result:

- `intersect_pages(a, b)` — pages from `a` whose title also appears in `b`, in `a` order, deduped.
- `union_pages(a, b)` — concatenation of `a` and `b`, deduped by title, first-seen order kept.
- `filter_pages(pages, keep)` — pages where `keep(page)` is true, order preserved.

### Paging helpers

If you build your own list query, `paging.blood` exposes the same continuation logic the list functions use: `continue_params(body)` returns the `continue` pairs from a response body (`Option<Vec<(str, str)>>`), `next_params(base, body)` returns `base` plus those pairs or `None` when done, and `clone_params(params)` makes a fresh copy of a parameter list. String and numeric continuation values (such as `sroffset` / `psoffset`) are both normalized to strings.

## API shapes: title-string helpers

The canonical API is a set of plain functions that take a **title string**: `page_content("Title")`, `page_info("Title")`, `page_revisions("Title", 10)`, `edit_page("Title", ...)`, and so on. There is no first-class `Page` object with methods; the `Page` struct is just a data model you can pass around or decode. This keeps every call explicit and easy to test with `Wiki.Fake`.

## Errors

Every function that calls the API `fails { WikiError }`. Handle what matters:

```rust
match wikibot.blood.page_content("No such page xyzzy") {
    .Ok(c) => std.sys.Stdio.write_out(c.text.to_str()? as [u8])?,
    .Err(e) => match e {
        wikibot.blood.WikiError.PageNotFound { title } => std.sys.Stdio.eprintln("missing: $title")?,
        wikibot.blood.WikiError.ApiError { code, info } => std.sys.Stdio.eprintln("api $code: $info")?,
        wikibot.blood.WikiError.EditConflict => std.sys.Stdio.eprintln("the page changed; re-read it and try again")?,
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
    provide { wikibot.blood.Wiki.Fake } {
        let content = wikibot.blood.page_content("Main Page") ?
        assert content.title == "Main Page"
        assert content.text == "Hello world"
    }
}
```

`Wiki.Fake` handles: `query` siteinfo, `query` tokens (`login` and `csrf`), `query` page content, `request_post("login", ...)` (PASS / FAIL / UI based on `lgname`), and `request_post("edit", ...)`.

For finer control (errors, `badtoken`, edit conflicts, specific option checks), define your own layer implementing `Wiki`:

```rust
layer Wiki.MyFake: wikibot.blood.Wiki {
    fn request(action: str, params: Vec<(str, str)>) -> wikibot.blood.ApiResponse fails { wikibot.blood.WikiError } {
        // return ApiResponse { ok: true, body: "..." } for the actions you need
    }
    fn request_post(action: str, params: Vec<(str, str)>) -> wikibot.blood.ApiResponse fails { wikibot.blood.WikiError } {
        // edits and login arrive here
    }
}
```

Then `provide { wikibot.blood.Wiki.MyFake }`. See `wikibot/v02_tests.blood` for a full example covering API errors, `badtoken` retry, edit conflicts, and option checks. The v0.3 list tests use their own fakes — `Wiki.QueryFake`, `Wiki.PropsFake`, `Wiki.FeedFake` and `Wiki.GraphFake` in `wikibot/query_tests.blood`, `props_tests.blood`, `feed_tests.blood` and `graph_tests.blood`.

At v0.3 the suite picks 81 tests under `blood test --engine vm`: 79 pass, and the 2 failures are the pre-existing VM deep-JSON `page_content` limitation (use the native engine or a fake for those).

## Models

| Model | What it holds |
|---|---|
| `wikibot.blood.Page` | `pageid`, `ns`, `title` (data model only — no page-object methods) |
| `wikibot.blood.PageContent` | `pageid`, `title`, `revid`, `text` (the wikitext) |
| `wikibot.blood.PageInfo` | `pageid`, `ns`, `title`, `exists`, `is_redirect`, `size`, `lastrevid`, `contentmodel` |
| `wikibot.blood.Revision` | `revid`, `parentid`, `user`, `timestamp`, `comment` |
| `wikibot.blood.EditOptions` | `summary`, `minor`, `bot`, `watch`, `section`, `sectiontitle`, `baserevid`, `content_model` |
| `wikibot.blood.EditOutcome` | `pageid`, `title`, `oldrevid`, `newrevid`, `result` (`"Success"` or `"NoChange"`; MediaWiki `nochange: true` maps to `"NoChange"` with `newrevid == 0`) |
| `wikibot.blood.User` | `name`, `id`, `groups` |
| `wikibot.blood.SiteInfo` | `sitename`, `server`, `wikiid`, `generator` |
| `wikibot.blood.EditToken` | `token` (the edit/csrf token) |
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

The v0.3 list models derive `std.Json` and `std.Eq`; `PageInfo` and `EditOutcome` derive `std.Json`, and every original model has a `.new()` constructor for building an empty value. So you can decode API responses yourself with `std.json.decode`.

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
