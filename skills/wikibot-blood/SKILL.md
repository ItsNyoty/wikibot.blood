---
name: wikibot-blood
description: Build, change, test or debug a MediaWiki bot with wikibot.blood, the pywikibot-alike client framework for the Blood language. Use when a task touches `wikibot.page_content`, `wikibot.edit_page`, `wikibot.create_page`, `wikibot.Wiki`, `wikibot.WikiError` or `wikibot.Wiki.Fake`.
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

Tests provide `Wiki.TestFake` (an in-memory fake that returns canned MediaWiki JSON), so no network and no account are needed. Production provides `Wiki.Live` (real HTTP to the wiki API).

## A new bot

`blood new mywiki`, then replace `package.blood` and run `blood pkg lock`:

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
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

Keep `toolchain`: another Blood may refuse this version of the library. Point the client at another wiki with the `WIKI_API_BASE` environment variable (defaults to English Wikipedia).

## Read, create and edit

```rust
namespace mywiki

/// Fetch the wikitext of "Blood (programming language)" and print it.
pub fn main() -> u8 {
    provide { Wiki.Live } {
        let content = page_content("Blood (programming language)") ?
        std.sys.Stdio.write_out(content.text.to_str()? as [u8]) ?
    }
    0
}
```

| You want to... | Write |
|---|---|
| Read a page's wikitext | `page_content("Title")` → `PageContent { pageid, title, revid, text }` |
| Edit an existing page | `edit_page("Title", "new text", "fix typo")` |
| Create a new page | `create_page("Title", "text", "new page")` (fails if the title exists) |
| Log in as a user | `login(.User { username, password })` |
| Log in as a bot | `login(.Bot { username: "User@botname", bot_password })` |
| Refresh the login token | `login_token()` |
| Inspect a site | `site_info()` → `SiteInfo` |

## Logging in

`login` runs the two-step MediaWiki flow: fetch a `logintoken` (`query&meta=tokens&type=login`), then POST `action=login` with form-encoded credentials. It returns a `LoginResult`:

```rust
let result = login(.User { username: "MyName", password: "my-password" }) ?
match result {
    .LoggedIn { username } => std.sys.Stdio.eprintln("logged in as $username")?,
    .Failed { reason, message } => std.sys.Stdio.eprintln("failed: $reason — $message")?,
    .NeedsInteraction { message, url } => std.sys.Stdio.eprintln("needs interaction: $message")?,
}
```

For a bot, use BotPasswords (`Special:BotPasswords`) — the username is `YourUsername@botpasswordname` and the password is the generated secret:

```rust
let result = login(.Bot { username: "MyName@mybot", bot_password: "the-generated-secret" }) ?
```

| `LoginResult` | Meaning |
|---|---|
| `LoggedIn { username }` | Authentication succeeded |
| `Failed { reason, message }` | Rejected (e.g. `wrongpassword`, `badtoken`, `throttled`) |
| `NeedsInteraction { message, url }` | Manual action required first (2FA, CAPTCHA) |

**Sessions:** successful login sets session cookies. A cookie store (e.g. `http.Client.Cookies`) must be wired into the HTTP client or later requests are anonymous. The login POST is sent through `Wiki.request_post` (form-urlencoded).

Every action declares `needs { Wiki }` and `fails { WikiError, std.json.Bad }`. Handle what matters:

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

## Models

| Model | Holds |
|---|---|
| `Page` | `pageid`, `ns`, `title` |
| `PageContent` | `pageid`, `title`, `revid`, `text` (the wikitext) |
| `Revision` | `revid`, `parentid`, `user`, `timestamp`, `comment` |
| `User` | `name`, `id`, `groups` |
| `SiteInfo` | `sitename`, `server`, `wikiid`, `generator` |
| `EditToken` | `token` |

All derive `@derive(std.Json, std.Eq)`, so you can decode API responses yourself with `std.json.decode`.

## Errors

| Variant | When |
|---|---|
| `PageNotFound { title }` | The page does not exist |
| `ApiError { code, info }` | MediaWiki returned an API error |
| `HttpError { status, body }` | The HTTP request failed |
| `InvalidToken` | The edit token is missing or invalid |

## Testing without a wiki

Provide `Wiki.TestFake` and register nothing — it answers canned responses for `query` (siteinfo, tokens, page content) and `edit`:

```rust
test "page_content reads wikitext" {
    provide { Wiki.TestFake } {
        let content = page_content("Main Page") ?
        assert content.title == "Main Page"
        assert content.text == "Hello world"
    }
}
```

`page_content` needs the native engine (Clang) to decode deeply nested MediaWiki JSON. In the VM engine, deeply nested `page_content` responses can fail with `std.json.Bad`; prefer `blood test` (native) when you have Clang, otherwise test the pure helpers (`api_url`, `first_page`, `first_revision`, model constructors).

## What the compiler means

| It says | Write |
|---|---|
| this call needs `http.Client` or `std.sys.Env` | `needs { Wiki }` on the function; provide `Wiki.Live` in `main` |
| `std.json.Bad` is not handled | `fails { WikiError, std.json.Bad }` on the function |
| `WikiError` variant is not handled | `match e { WikiError.PageNotFound { .. } => .., .. }` |
| no impl of `std.Eq` for a model | add `@derive(std.Eq)` to the model struct |

Names from pywikibot that don't exist here:

| Not | But |
|---|---|
| `site.pages["Title"]` | `page_content("Title")` |
| `page.text = ".."; page.save(summary)` | `edit_page("Title", "text", "summary")` |
| `pywikibot.Site().login()` | `login(.User { username, password })` or `login(.Bot { username, bot_password })` |
| `Page.save()` | `edit_page` (create: `create_page`) |

## Common mistakes

- `page_content` decodes deeply nested MediaWiki JSON; in the VM engine this can fail with `std.json.Bad`. Use the native engine (`blood test`) when you have Clang, or test `page_content` against `Wiki.TestFake`.
- Every wiki action `fails { WikiError, std.json.Bad }` — add both to the `fails` row or handle them.
- `Wiki.Live` hits `https://en.wikipedia.org/w/api.php` by default; set `WIKI_API_BASE` for another wiki.
- **Login is not the same as edit authentication:** `login` authenticates the session, but the session cookies only persist if a cookie store (`http.Client.Cookies`) is wired into the HTTP client. `edit_page` / `create_page` still fetch a fresh `csrftoken`.
- `login` never throws on a wrong password — it returns `.Failed { reason, message }`. Check the `LoginResult` variant; don't assume success.
