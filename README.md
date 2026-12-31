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
| Create a new page | `create_page("Title", "text", "new page")` |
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
            source: .Git { url: "https://github.com/ItsNyoty/wikibot.blood", tag: "v0.1.0", path: "wikibot" }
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

## Reading a page

```rust
let content = page_content("Blood (programming language)") ?
// content.pageid, content.title, content.revid, content.text
std.sys.Stdio.write_out(content.text.to_str()? as [u8]) ?
```

If the page does not exist, `page_content` fails with `WikiError.PageNotFound`.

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

Editing needs a logged-in session (see above). The framework fetches a fresh `csrftoken` for you:

```rust
let updated = edit_page("My sandbox", "Hello from wikibot.blood!", "test edit") ?
// updated.revid is the new revision id
```

## Creating a page

`create_page` sends `createonly`, so MediaWiki refuses if the title already exists:

```rust
let created = create_page("My new page", "Welcome!", "new page") ?
```

## Errors

Every function that calls the API `fails { WikiError }`. Handle what matters:

```rust
match page_content("No such page xyzzy") {
    .Ok(c) => std.sys.Stdio.write_out(c.text.to_str()? as [u8])?,
    .Err(e) => match e {
        WikiError.PageNotFound { title } => std.sys.Stdio.eprintln("missing: $title")?,
        WikiError.ApiError { code, info } => std.sys.Stdio.eprintln("api $code: $info")?,
        e => std.sys.Stdio.eprintln("error: $e")?,
    },
}
```

## Testing without a wiki

Use `Wiki.Fake` and register canned responses so your tests never touch the network:

```rust
test "page_content decodes a real API response" {
    provide { Wiki.Fake } {
        Wiki.Fake.with_fixture("query", [
            ("titles", "Main Page"),
            ("prop", "revisions"),
            ("rvprop", "content|ids|timestamp|user|comment"),
            ("rvslots", "main"),
        ], ApiResponse {
            ok: true,
            body: r#"{"batchcomplete":"","query":{"pages":[{"pageid":1,"title":"Main Page","revisions":[{"revid":123,"user":"Example","timestamp":"2024-01-01T00:00:00Z","comment":"","slots":{"main":{"content":"Hello world"}}}]}}}"#,
        }) ?
        let content = page_content("Main Page") ?
        assert content.title == "Main Page"
        assert content.text == "Hello world"
    }
}
```

`Wiki.Fake.with_fixture(action, params, response)` registers a canned response keyed by the exact action and query params. If a request matches no fixture, it fails with `WikiError.ApiError { code: "no-fixture", .. }`.

## Models

| Model | What it holds |
|---|---|
| `Page` | `pageid`, `ns`, `title` |
| `PageContent` | `pageid`, `title`, `revid`, `text` (the wikitext) |
| `Revision` | `revid`, `parentid`, `user`, `timestamp`, `comment` |
| `User` | `name`, `id`, `groups` |
| `SiteInfo` | `sitename`, `server`, `wikiid`, `generator` |
| `EditToken` | `token` (the edit/csrf token) |

All derive `@derive(std.Json)`, so you can decode API responses yourself with `std.json.decode`.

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
