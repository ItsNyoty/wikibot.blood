# OAuth grants (scopes) in wikibot.blood

**Reference.** This page explains the 37 OAuth grants a MediaWiki OAuth consumer can request, what each one lets a token do, which `wikibot.blood` helpers fit it, and what the token still cannot do without on-wiki user rights. The same catalogue is available as pure Blood data in `wikibot/grants.blood` (the `OAuthGrant` model and `OAuthGrant.new()` / `oauth_grants` / `oauth_grant_categories` / `oauth_grants_in` / `oauth_grant` / `oauth_grant_by_id` / `oauth_grant_risk` / `oauth_grant_count` API). `OAUTH_GRANTS.md` is linked from `README.md` (its OAuth grants and OAuth sections) and the grants API is documented here and exposed by `wikibot/grants.blood`.

Related files: `README.md` (OAuth 1.0a/2.0 signing, grants API, environment variables), `ROADMAP.md` ("OAuth grants (scopes)"), `wikibot/oauth.blood` (header builders), `wikibot/grants.blood` (grant catalogue), `wikibot/service.blood` and `wikibot/upload.blood` (live layers), `wikibot/grants_tests.blood` (tests).

## The short version

- An OAuth token carries **grants** (scopes). Each grant lets the tool do one kind of thing, such as reading pages, editing existing pages, uploading files, or blocking users.
- **Grants only limit what the token is allowed to attempt.** They never add rights. A token with the "Delete pages, revisions, and log entries" grant still cannot delete a page unless the account behind the token has the on-wiki delete right (for example sysop or a bot account with that right). A grant for checkuser data does not make the account a checkuser.
- Request only the grants the bot needs (**least privilege**). Every extra write, security, or vandalism-rated grant increases the damage a leaked or misused token can do.
- Some grants are only usable by certain accounts or are only available to trusted users on the wiki (for example checkuser, suppression, global account management, or interface CSS/JS). If the underlying account lacks the right, the API call fails even when the grant is present.
- Both **OAuth 1.0a** and **OAuth 2.0** consumers choose from the same set of applicable grants when the tool is registered.

## OAuth 1.0a vs OAuth 2.0

### OAuth 2.0 (Bearer token)

With OAuth 2.0, the user authorizes the tool and the tool receives an access token that already carries the selected grants. The library sends it as a bearer token:

- `Wiki.Live` reads these environment variables (an exported-but-empty value is treated as unset):
  - `WIKI_API_BASE` - API endpoint; defaults to `DEFAULT_API_BASE` (`https://en.wikipedia.org/w/api.php`).
  - `WIKI_USER_AGENT` - User-Agent; defaults to `DEFAULT_USER_AGENT`.
  - `WIKI_ACCESS_TOKEN` - the OAuth 2.0 access token. When no complete OAuth 1.0a credential set is configured, every GET and POST from `Wiki.Live` gets `Authorization: Bearer <token>`. If all four `WIKI_OAUTH1_*` variables are set, OAuth 1.0a signing takes precedence and the bearer token is not sent (see the next section).
- `Wiki.LiveAt(api_base, user_agent, bearer: Option<str>)` is Bearer-only and one-shot: it does not read the environment, does not sign OAuth 1.0a, and does not retry. Pass `.Some(token)` as `bearer` (or `.None`, or `.Some("")`, for no authorization header). It needs only `http.Client`, which is handy when configuration is explicit or when the layer should not touch `std.sys.Env`.
- `Wiki.LiveConfig(config)` signs with `config.oauth1` when it is `.Some(...)`, otherwise sends `config.access_token` as `Authorization: Bearer` when non-empty, otherwise makes anonymous requests. It fails with `bad-oauth1-config` when `config.oauth1_incomplete` is true. It needs `http.Client`, `std.sys.Clock`, `std.sys.Random` and `std.sys.Stdio` (for optional logging) and never reads `std.sys.Env`.
- `oauth2_header(token)` is a pure helper that returns `"Bearer <token>"` if you are building an HTTP request yourself.

```sh
# Example shell setup (values are placeholders):
WIKI_API_BASE="https://test.wikipedia.org/w/api.php"
WIKI_ACCESS_TOKEN="your-oauth2-access-token"
WIKI_USER_AGENT="my-bot/1.0 (you@example.org)"
```

When the token was granted only "Basic rights" and "Edit existing pages", calls such as `edit_page` work on pages the account may edit, while `delete_page`, `upload_file`, or `block_user` are refused by the wiki because the token lacks the matching grant (or the account lacks the right).

### OAuth 1.0a (signed requests)

OAuth 1.0a uses four credentials: consumer key, consumer secret, access token, and access token secret. The same grants apply to the consumer's access token.

**Automatic signing in `Wiki.Live`:** when all four of these environment variables are non-empty, `Wiki.Live` signs every GET and POST request with `Authorization: OAuth ...` (RFC 5849, HMAC-SHA1):

- `WIKI_OAUTH1_CONSUMER_KEY`
- `WIKI_OAUTH1_CONSUMER_SECRET`
- `WIKI_OAUTH1_ACCESS_TOKEN`
- `WIKI_OAUTH1_ACCESS_TOKEN_SECRET`

Rules:

- **All four or none.** If only some of the four are set (non-empty), requests fail with `WikiError.ApiError { code: "bad-oauth1-config", info: "set all four WIKI_OAUTH1_* variables or none" }`; the layer refuses to fall back silently to a bearer token or anonymous requests. Exported-but-empty values count as unset.
- **OAuth 1.0a takes precedence over `WIKI_ACCESS_TOKEN`.** When a complete OAuth 1.0a set is configured, `Wiki.Live` uses it for every GET and POST and does not send the bearer token. When none of the four are set, `Wiki.Live` sends `WIKI_ACCESS_TOKEN` as `Authorization: Bearer <token>` if non-empty, and otherwise sends no `Authorization` header.
- **Fresh nonce and timestamp per attempt.** Every attempt generates a random 128-bit nonce (32 lowercase hex characters) and the current Unix time in seconds, and retries rebuild the request and re-sign it with a new nonce/timestamp. A failed request is never replayed with the same signature.
- **Signed parameter set.** The signature covers `action`, `format=json`, `formatversion=2` and every effective request parameter (including `maxlag` when enabled), matching what is sent on the wire. GET signs the query parameters; POST signs the fixed API triple plus the form fields.
- **Canonical API base URL.** The builder signs `api_base` exactly as supplied. Use lowercase scheme and host and omit default ports (`https://en.wikipedia.org/w/api.php`); RFC 5849 canonicalizes those before signing, so a non-canonical endpoint could fail signature verification.
- **Layers.** `Wiki.LiveConfig(config)` signs from `config.oauth1` when it is `.Some(...)` and fails `bad-oauth1-config` when `config.oauth1_incomplete` is true. `Wiki.LiveAt(api_base, user_agent, bearer)` and the multipart upload layers `Upload.Live` / `Upload.LiveAt` are **Bearer-only** and are not OAuth 1.0a-signed; `Upload.Live` reads `WIKI_API_BASE`, `WIKI_USER_AGENT` and `WIKI_ACCESS_TOKEN` and does not read `WIKI_OAUTH1_*` or apply retries. Use `Wiki.Live` or `Wiki.LiveConfig` for OAuth 1.0a API calls.

Example shell setup (placeholders):

```sh
WIKI_API_BASE="https://test.wikipedia.org/w/api.php"
WIKI_USER_AGENT="my-bot/1.0 (you@example.org)"
WIKI_OAUTH1_CONSUMER_KEY="your-consumer-key"
WIKI_OAUTH1_CONSUMER_SECRET="your-consumer-secret"
WIKI_OAUTH1_ACCESS_TOKEN="your-access-token"
WIKI_OAUTH1_ACCESS_TOKEN_SECRET="your-access-token-secret"
```

**Pure helpers for custom clients and tests:** the signing functions remain public if you build your own HTTP requests or a custom `Wiki` layer:

- `OAuth1Credentials { consumer_key, consumer_secret, access_token, access_token_secret }` holds the credentials (derives `std.Json` and `std.Eq`).
- `oauth1_header(method, url, params, credentials, nonce, timestamp)` returns an RFC 5849 `Authorization: OAuth ...` header using HMAC-SHA1.
  - `method` is the HTTP method (for example `"GET"` or `"POST"`; it is uppercased before signing).
  - `url` is the base API URL **without** a query string.
  - `params` are the request query/form parameters **excluding** any `oauth_*` parameters; the builder adds the six OAuth parameters and sorts everything itself.
  - `nonce` and `timestamp` are supplied by you (use a fresh random nonce and the current Unix time in seconds per request).
- `oauth1_signing_params(action, params)` returns the complete MediaWiki signed parameter set: `action`, `format=json`, `formatversion=2`, then every entry of `params` (repeated keys kept as given).
- `oauth1_signed_header(method, api_base, action, params, credentials, nonce, timestamp)` is a convenience over `oauth1_header` that signs `oauth1_signing_params(action, params)` over `api_base`. `params` exclude the fixed `action`/`format`/`formatversion` triple, which the helper adds.

OAuth 1.0a signing does not change what the token may do: the grant selection at registration and the account's on-wiki rights still decide whether a request succeeds.

### Bot passwords as an alternative

For a simple single-wiki bot that edits pages with its own account, a **bot password** is often easier than registering an OAuth consumer. Log in with `wikibot.blood.login(.Bot { username, bot_password })` (or `wikibot.blood.login_2fa` when two-factor authentication is enabled), keep the session with a cookie jar (`new_cookie_jar()`), and let the bot password's own restrictions limit what the account may do. Choose OAuth when you need grant-scoped tokens, when a tool acts on behalf of other users, or when the wiki/tool policy requires OAuth. You can combine either approach with normal on-wiki limits.

## How to choose grants

1. **Start from the task, not from the list.** Decide which actions the bot performs (read pages, edit existing pages, upload files, patrol edits, delete pages, ...).
2. **Add only the grants for those actions.** Read-only helpers usually work with "Basic rights" (plus a specific read grant such as "View your watchlist" for a user's watchlist).
3. **Add read grants for data you need.** For example, a watchlist cleaner needs "View your watchlist" (to list) and "Edit your watchlist" (to add/remove), plus "Basic rights".
4. **Treat risk ratings as warnings.** Grants marked `vandalism`, `security`, or `internal` have real abuse potential:
   - `vandalism` - changes visible content, protections, blocks, deletions, or histories; mistakes are public and may be hard to undo.
   - `security` - can affect account or site security, send messages as the user, expose private data, or run scripts.
   - `internal` - administrative or account-security data for tool/account management; sensitive even though it is not content editing.
5. **Check the account's rights separately.** Grants do not grant on-wiki user rights. A sysop-only action needs an account with the relevant right, and global/advanced grants may be limited to stewards, checkusers, oversighters, interface administrators, or other trusted accounts.
6. **Prefer fewer grants per token.** If a bot only edits, do not request delete, block, checkuser, or sitewide CSS/JS grants "just in case". Use separate consumers/tokens for separate jobs when practical.
7. **Never log tokens, consumer secrets, or private data** obtained with read/checkuser grants.

## Common tasks mapped to grants

| Task | Grants to request (in addition to Basic rights where read access is needed) | Helpers |
| --- | --- | --- |
| Read pages, search, list recent changes or logs | Basic rights | `page_content`, `page_info`, `page_revisions`, `search`, `allpages`, `recent_changes`, `log_events`, `user_contribs` |
| Edit an existing page | Edit existing pages | `edit_page`, `edit_page_with` |
| Create a page or move/rename a page | Create, edit, and move pages (add Edit existing pages if it also edits existing pages; the combined grant covers both) | `create_page`, `create_page_with`, `move_page`, `rename` |
| View my watchlist | View your watchlist | `watchlist` |
| Add/remove pages on my watchlist | Edit your watchlist | `watch_page`, `unwatch_page` |
| Upload a new file | Upload new files | `upload_from_url`, `upload_file`, `upload_file_chunked`, `stash_upload`, `upload_chunk`, `commit_stashed_upload` |
| Replace/overwrite an existing file, or move/rename a file | Upload, replace, and move files | `overwrite_file`, `upload_file`, `upload_file_chunked`, `rotate_file`, `move_page`, `rename` |
| Patrol a revision | Patrol changes to pages (and the on-wiki patrol right) | `patrol_page`, `patrol_token` |
| Roll back a user's edits | Rollback changes to pages (and the on-wiki rollback right) | `rollback_token` + `Wiki.request_post("rollback", ...)` |
| Block or unblock a user | Block and unblock users (and the on-wiki block right, usually sysop) | `block_user`, `unblock_user` |
| Delete or undelete a page | Delete pages, revisions, and log entries (and the on-wiki delete right) | `delete_page`, `undelete_page` |
| Protect or unprotect a page | Protect and unprotect pages (and the on-wiki protect right) | `protect_page`, `unprotect_page` |
| Import revisions | Import revisions (and the on-wiki import right) | `import_token` + `Wiki.request_post("import", ...)` |
| Read a user's notifications or private account info | Read my notifications / Access private information | none dedicated - use `Wiki.request` with your token |
| Manage own user CSS/JS/JSON or preferences | Edit your user CSS/JSON/JavaScript; Edit your user preferences and JSON configuration | `edit_page` / `edit_page_with` for user pages; preferences need `Wiki.request_post` |
| Steward/checkuser/oversight or global actions | Global & advanced and relevant Patrol & moderation grants (only for accounts with those rights) | none dedicated - use `Wiki.request`/`Wiki.request_post` or your own wrapper |

A single OAuth token can carry several grants. For example, a patrolling bot that also fixes typos would request "Basic rights", "Edit existing pages", and "Patrol changes to pages".

## Library catalogue: `wikibot/grants.blood`

`wikibot.blood` ships the same grant list as pure data (no `Wiki` service and no effects), so bot authors can check names, categories, risks, and helper hints at runtime. The module is in `wikibot/grants.blood`.

```blood
@derive(std.Json, std.Eq)
pub struct OAuthGrant {
    pub id: str,            // stable lowercase slug derived from the name, e.g. "basic-rights"
    pub category: str,      // one of the six categories below
    pub name: str,          // exact display name
    pub risk: str,          // "" | "vandalism" | "security" | "internal"
    pub description: str,   // conservative explanation of what the grant permits
    pub functions: Vec<str>, // relevant wikibot.blood helpers, possibly empty
}
```

| Function | Returns | Purpose |
| --- | --- | --- |
| `OAuthGrant.new()` | `OAuthGrant` | Empty placeholder (`""` fields, empty `functions`). |
| `oauth_grants()` | `Vec<OAuthGrant>` | All 37 grants in ROADMAP order/categories. |
| `oauth_grant_categories()` | `Vec<str>` | Six categories in order: `Read & basic`, `Editing`, `Files`, `Patrol & moderation`, `Account & misc`, `Global & advanced`. |
| `oauth_grants_in(category)` | `Vec<OAuthGrant>` | Grants in that exact category (empty if unknown). |
| `oauth_grant(name)` | `Option<OAuthGrant>` | Lookup by exact display name. |
| `oauth_grant_by_id(id)` | `Option<OAuthGrant>` | Lookup by lowercase slug id. |
| `oauth_grant_risk(name)` | `Option<str>` | `Some("")` for a known grant with no risk rating, `Some("vandalism" | "security" | "internal")` for a flagged grant, `None` if the name is unknown. |
| `oauth_grant_count()` | `u64` | Always 37. |

Counts: **37 grants** total - Read & basic 5, Editing 8, Files 2, Patrol & moderation 10, Account & misc 6, Global & advanced 6. Risk ratings: 9 `vandalism`, 10 `security`, 2 `internal`, 16 with no risk rating.

The `id` values are obvious lowercase slugs derived from the display names (for example `"basic-rights"`, `"edit-existing-pages"`, `"delete-pages-revisions-and-log-entries"`). They are stable within this library but are **not** official MediaWiki internal grant IDs.

```blood
// Example: inspect a grant before deciding on a token
match wikibot.blood.oauth_grant("Edit existing pages") {
    .Some(g) => {
        // g.category == "Editing", g.risk == ""
        let helpers = g.functions // ["edit_page", "edit_page_with"]
    },
    .None => { /* unknown name */ },
}
```

## The 37 grants

The Risk column shows the risk rating from the roadmap; `none` means no risk rating. These ratings follow the roadmap grant list and may lag MediaWiki's current runtime risk groups (for example, some wikis rate account creation lower); always check the registration form for the authoritative current rating. The "wikibot.blood helpers" column lists functions that exist in this library and fit the grant; where it says none, the action has no dedicated helper and must be sent through `Wiki.request` or `Wiki.request_post` with your OAuth token (or through your own HTTP client, signed with `oauth1_header` / `oauth1_signed_header` if you use OAuth 1.0a; `Wiki.Live` and `Wiki.LiveConfig` sign OAuth 1.0a requests automatically). Having a helper listed does not mean the grant is sufficient by itself: the account's on-wiki rights must also allow the action.

<!-- GRANTS_TABLE_START -->
| Category | Grant | Risk | What it allows | wikibot.blood helpers |
| --- | --- | --- | --- | --- |
| Read & basic | Basic rights | none | Baseline grant for authenticated read requests and identifying the authorized user. It does not allow editing; write helpers need an additional editing, files, or moderation grant, and the account's on-wiki rights and blocks still apply. | `user_info`, `site_info`, `page_content`, `page_info`, `page_revisions`, `search`, `allpages`, `recent_changes`, `log_events`, `user_contribs`, `file_info`, `file_history` |
| Read & basic | High-volume (bot) access | none | Requests high-volume (bot) API access so automated jobs can make many requests or edits; availability and exact rate limits depend on the wiki and account, and bot accounts may be required. It enables no action by itself and has no dedicated helper, so use your normal helpers with the token. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Read & basic | View your watchlist | none | Read the current user's watchlist (list=watchlist). Adding or removing watched pages needs the separate Edit your watchlist grant. | `watchlist` |
| Read & basic | Read my notifications | none | Read the current user's notifications. The library has no dedicated notifications helper, so use Wiki.request with your OAuth token; this grant does not change account settings. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Read & basic | Access private information | none | Access private information about your own account, such as an email address or other non-public user data exposed through userinfo. There is no dedicated helper beyond basic user_info, so use Wiki.request with your OAuth token and treat the data as sensitive. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Editing | Edit existing pages | none | Edit pages that already exist; creating new pages or moving pages needs Create, edit, and move pages. Edits remain subject to the account's user rights, page protection, and blocks on the wiki. | `edit_page`, `edit_page_with` |
| Editing | Edit protected pages | **vandalism** | Edit pages that are protected against editing where MediaWiki's protection settings allow the account to do so. Risk rating: vandalism - misuse can alter high-visibility pages, and the grant does not replace the required on-wiki user rights. | `edit_page`, `edit_page_with` |
| Editing | Create, edit, and move pages | none | Create new pages, edit existing pages, and move or rename pages. Moves still respect the account's user rights and move protection, and some wikis restrict page creation. | `create_page`, `create_page_with`, `edit_page`, `edit_page_with`, `move_page`, `rename` |
| Editing | Edit your user CSS/JSON/JavaScript | **security** | Edit your own user CSS, JSON, and JavaScript pages such as your common.js. Risk rating: security - custom JavaScript runs in your browser and can act on your behalf, so only edit pages you trust. | `edit_page`, `edit_page_with` |
| Editing | Edit your user preferences and JSON configuration | **security** | Change your own account preferences and user JSON configuration. Risk rating: security - altered preferences or configuration can affect your account; there is no dedicated preferences helper, so use Wiki.request_post with your OAuth token (edit_page may be used for user JSON pages). | `edit_page` |
| Editing | Edit the MediaWiki namespace and sitewide/user JSON | **vandalism** | Edit pages in the MediaWiki namespace and sitewide or user JSON configuration pages. Risk rating: vandalism - these pages can change the interface or configuration for many users, and the grant alone does not confer the on-wiki rights usually required (such as sysop or interface administrator). | `edit_page`, `edit_page_with` |
| Editing | Edit sitewide and user CSS/JS | **security** | Edit sitewide CSS/JS and CSS/JS pages belonging to other users. Risk rating: security - script changes can affect other users and are typically restricted to accounts with interface-administration rights on the wiki; holding the grant alone is not enough. | `edit_page`, `edit_page_with` |
| Editing | Edit your watchlist | none | Add pages to or remove pages from your own watchlist using watch and unwatch actions with a watch token. Listing watched pages is covered by the separate View your watchlist grant. | `watch_page`, `unwatch_page` |
| Files | Upload new files | none | Upload new files to the wiki, from a URL or local bytes (including chunked and stashed uploads). Replacing or overwriting existing files and moving files needs Upload, replace, and move files, and uploads still follow the wiki's file-extension, license, and upload rules. | `upload_from_url`, `upload_file`, `upload_file_chunked`, `stash_upload`, `upload_chunk`, `commit_stashed_upload` |
| Files | Upload, replace, and move files | none | Overwrite or replace existing files, rotate files where the wiki enables that action, and move or rename file pages. Replacing files is destructive and still governed by the wiki's upload and file-move rights. | `overwrite_file`, `upload_file`, `upload_file_chunked`, `rotate_file`, `move_page`, `rename` |
| Patrol & moderation | Patrol changes to pages | none | Mark revisions as patrolled using a patrol token. The grant alone does not give the on-wiki patrol right, and patrolling is only meaningful on wikis that use patrolled edits. | `patrol_page`, `patrol_token` |
| Patrol & moderation | Rollback changes to pages | none | Roll back the most recent edits by a user on a page. There is no dedicated rollback action helper: fetch a rollback token with rollback_token and POST action=rollback through Wiki.request_post; the on-wiki rollback right is still required. | `rollback_token` |
| Patrol & moderation | Block and unblock users | **vandalism** | Block users, including anonymous-only blocks, and remove blocks. Risk rating: vandalism - blocks restrict other people's ability to edit; the grant does not replace the on-wiki block right (usually sysop), and blocks are logged and reviewable. | `block_user`, `unblock_user` |
| Patrol & moderation | View deleted files and pages | **vandalism** | View deleted page revisions, deleted file descriptions, and revision-deleted content through the API. Risk rating: vandalism - it exposes content removed from public view; there is no dedicated helper, so use Wiki.request with your OAuth token, and on-wiki rights such as deletedhistory or deletedtext are still needed. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Patrol & moderation | View restricted log entries | **security** | View log entries normally hidden from public view, such as suppression-related log entries. Risk rating: security - restricted logs may contain sensitive or personal information; there is no dedicated helper, so use Wiki.request with your OAuth token, and the on-wiki suppressionlog right is still required. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Patrol & moderation | Delete pages, revisions, and log entries | **vandalism** | Delete or undelete pages and delete selected revisions or log entries. Risk rating: vandalism - deleted content and history can be lost or exposed; delete_page and undelete_page cover whole pages, while revision and log deletion have no dedicated helper and need Wiki.request_post (action=revisiondelete) plus the appropriate on-wiki rights. | `delete_page`, `undelete_page`, `delete_token` |
| Patrol & moderation | Hide users and suppress revisions | **security** | Hide usernames, for example in block logs, and suppress revisions or log entries so only users with suppression rights can see them. Risk rating: security - this is a high-impact oversight action; there is no dedicated helper, so use Wiki.request_post with your OAuth token, and on-wiki suppression rights are still required. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Patrol & moderation | Protect and unprotect pages | **vandalism** | Change page protection settings and remove protections. Risk rating: vandalism - incorrect protections can leave pages open to edits or lock out legitimate editors; the on-wiki protect right is still required. | `protect_page`, `unprotect_page` |
| Patrol & moderation | Merge page histories | **vandalism** | Merge the revision history of one page into another. Risk rating: vandalism - history merges are difficult to reverse and can lose or misattribute page history; there is no dedicated helper, so use Wiki.request_post (action=mergehistory) with your OAuth token, and the on-wiki mergehistory right is still required. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Patrol & moderation | Import revisions | **security** | Import revisions from another wiki or from an uploaded XML file. Risk rating: security - imported revisions can introduce untrusted content and history; import_token exists but there is no import action helper, so POST action=import through Wiki.request_post, and the on-wiki import or importupload right is still required. | `import_token` |
| Account & misc | Send email to other users | **security** | Send email to other wiki users through the wiki's email feature. Risk rating: security - messages come from your account and can be abused for spam or phishing; there is no dedicated helper, so use Wiki.request_post (action=emailuser) with your OAuth token, and the wiki must have email enabled. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Account & misc | Create accounts | **security** | Create new user accounts through the wiki's account-creation flow. Risk rating: security - the grant can be used to create accounts and may be restricted to trusted accounts; there is no dedicated helper (login_2fa only logs in the current account), so use Wiki.request_post with your OAuth token and the on-wiki createaccount right. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Account & misc | Manage your login sessions | none | View and revoke your own login sessions. There is no dedicated helper, so use Wiki.request or Wiki.request_post with your OAuth token where the wiki exposes session management; it does not affect other users' sessions. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Account & misc | Create short URLs | none | Create short URLs for wiki pages or links using the wiki's URL-shortening service. There is no dedicated helper, so use Wiki.request or Wiki.request_post with your OAuth token; the shortener extension must be available on the wiki. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Account & misc | Manage your OAuth clients | **internal** | Manage OAuth consumers or clients that you own, such as viewing or changing their settings. Risk rating: internal - this is an administrative grant for OAuth tool owners; there is no dedicated helper, so use Wiki.request or Wiki.request_post with your OAuth token. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Account & misc | Access two-factor authentication (OATH) information for self and others | **internal** | Access two-factor authentication (OATH) information for your own account and, for accounts with the needed rights, for other users. Risk rating: internal - this is sensitive account-security data; login_2fa only submits an OATH code during login and does not expose OATH information, so use Wiki.request or Wiki.request_post with your OAuth token. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Global & advanced | Globally block or unblock a user | **vandalism** | Globally block or unblock a user across wikis, for example through CentralAuth global blocking. Risk rating: vandalism - a global block affects every wiki; there is no dedicated helper, so use Wiki.request_post with your OAuth token, and global on-wiki rights such as steward or global sysop are still required. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Global & advanced | Manage global account status | **security** | Change the global status of an account, such as locking or hiding a global account through CentralAuth. Risk rating: security - these actions affect the account across all wikis and are restricted to highly trusted users; there is no dedicated helper, so use Wiki.request_post with your OAuth token. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Global & advanced | Forcibly create a local account for a global account | **vandalism** | Forcibly create a local account on this wiki for an existing global account through CentralAuth. Risk rating: vandalism - it can create accounts or attach local accounts unexpectedly; there is no dedicated helper, so use Wiki.request_post with your OAuth token, and on-wiki rights are still required. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Global & advanced | Access protected variables in Abuse Filters | none | Access protected variables in AbuseFilter expressions, for example when viewing or testing filters that use them. There is no dedicated helper, so use Wiki.request or Wiki.request_post with your OAuth token; on-wiki AbuseFilter rights are still required and protected variables may contain private data. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Global & advanced | Access checkuser data | **security** | Access CheckUser data such as IP addresses and user-agent information for accounts under investigation. Risk rating: security - this is highly sensitive personal data with strict access policies; there is no dedicated helper, so use Wiki.request or Wiki.request_post with your OAuth token, and the on-wiki checkuser right is still required. | none - use `Wiki.request` / `Wiki.request_post` with your token |
| Global & advanced | Access checkuser data for temporary accounts | none | Access CheckUser data for temporary accounts, such as IP information associated with temporary accounts. There is no dedicated helper, so use Wiki.request or Wiki.request_post with your OAuth token; the on-wiki checkuser or temporary-account access rights are still required and the data is sensitive. | none - use `Wiki.request` / `Wiki.request_post` with your token |
<!-- GRANTS_TABLE_END -->

## Per-category notes

### Read & basic (5 grants)

- **Basic rights** is the baseline for authenticated reads and identifying the caller (`user_info`, `site_info`, page/history reads, search, feeds, file metadata). It does not include editing.
- **High-volume (bot) access** requests bot/high-volume API treatment. What it actually changes (rate limits, bot accounts, recent-changes visibility) depends on the wiki; it has no helper of its own, so keep using normal helpers under the token. Check whether the wiki requires a bot account or bot flag.
- **View your watchlist** only reads the list (`watchlist`). Changing the list uses the separate **Edit your watchlist** grant.
- **Read my notifications** and **Access private information** cover per-user data (notifications; private account data such as email). There are no dedicated helpers; use `Wiki.request` with your token. Only request them if the bot truly needs that data, and never log it.

### Editing (8 grants)

- **Edit existing pages** covers editing pages that already exist (`edit_page`, `edit_page_with`). Creating pages or moving pages needs **Create, edit, and move pages**, which also covers ordinary edits.
- **Edit protected pages** (`vandalism`) is for pages protected against editing where the account is permitted to edit them. Protection, blocks, and on-wiki rights still apply; misuse affects high-visibility pages.
- **Edit your user CSS/JSON/JavaScript** (`security`) edits your own user CSS/JSON/JS. Custom JavaScript runs with your browser session's power; treat it as code execution on your account.
- **Edit your user preferences and JSON configuration** (`security`) changes account preferences and user JSON configuration. There is no dedicated preferences helper; use `Wiki.request_post` (and `edit_page` for user JSON pages where appropriate).
- **Edit the MediaWiki namespace and sitewide/user JSON** (`vandalism`) and **Edit sitewide and user CSS/JS** (`security`) can change interface pages for many users. Wikis normally restrict these to sysops/interface administrators; the grant alone is not enough.
- **Edit your watchlist** adds/removes watched pages (`watch_page`, `unwatch_page`). List with **View your watchlist** instead.

### Files (2 grants)

- **Upload new files** covers new uploads from a URL or local bytes, including stashed/chunked uploads (`upload_from_url`, `upload_file`, `upload_file_chunked`, `stash_upload`, `upload_chunk`, `commit_stashed_upload`). File-extension, license, and upload configuration rules on the wiki still decide whether an upload is accepted, and uploads may need the on-wiki upload right or autoconfirmed status.
- **Upload, replace, and move files** covers overwriting existing files (`overwrite_file`, `upload_file` with warnings ignored), rotating where enabled (`rotate_file`; core's `imagerotate` is disabled on Wikimedia wikis), and moving file pages (`move_page`, `rename`). Replacing a file is destructive and is still subject to file-replace/move rights and warnings.

### Patrol & moderation (10 grants)

These grants are for maintenance bots and usually require corresponding on-wiki rights; an ordinary bot account will be refused by the wiki if it lacks them.

- **Patrol changes to pages** lets `patrol_page` mark revisions using `patrol_token`; it requires the on-wiki patrol right and a wiki that uses patrolled edits.
- **Rollback changes to pages** covers rollback of a user's recent edits. There is no rollback action helper: use `rollback_token` and POST `action=rollback` with `Wiki.request_post`; the rollback right is required.
- **Block and unblock users** (`vandalism`) maps to `block_user` and `unblock_user`, with the on-wiki block right.
- **View deleted files and pages** (`vandalism`) exposes deleted or revision-deleted content. No dedicated helper; use `Wiki.request` with your token, and rights such as `deletedhistory`/`deletedtext` are still needed.
- **View restricted log entries** (`security`) exposes hidden/suppression log entries. No dedicated helper; requires the on-wiki `suppressionlog` right.
- **Delete pages, revisions, and log entries** (`vandalism`) maps to `delete_page`, `undelete_page`, and `delete_token` for whole pages. Selecting revisions or log entries (revision deletion) has no dedicated helper and needs `Wiki.request_post("revisiondelete", ...)` with the appropriate on-wiki rights.
- **Hide users and suppress revisions** (`security`) is an oversight-level action for hiding usernames and suppressing revisions/log entries. No dedicated helper; requires on-wiki suppression rights.
- **Protect and unprotect pages** (`vandalism`) maps to `protect_page` and `unprotect_page`; the on-wiki protect right is required.
- **Merge page histories** (`vandalism`) merges revision histories. No dedicated helper; use `Wiki.request_post("mergehistory", ...)` and the `mergehistory` right.
- **Import revisions** (`security`) imports revisions from another wiki or an XML upload. `import_token` exists (MediaWiki uses the CSRF token for imports), but there is no import action helper; POST `action=import` with `Wiki.request_post` and the `import`/`importupload` right, and treat imported content as untrusted.

### Account & misc (6 grants)

- **Send email to other users** (`security`) sends wiki email as your account; it can be abused for spam or phishing and requires wiki email to be enabled. No dedicated helper; POST `action=emailuser` with `Wiki.request_post`.
- **Create accounts** (`security`) uses the wiki's account-creation flow; it may be restricted to trusted accounts. `login_2fa` only logs in the current account, so there is no dedicated helper; use `Wiki.request_post` with the `createaccount` right.
- **Manage your login sessions** views/revokes your own sessions only. No dedicated helper; use `Wiki.request`/`Wiki.request_post` where the wiki exposes it.
- **Create short URLs** uses the wiki's URL-shortening extension, which must be available. No dedicated helper.
- **Manage your OAuth clients** (`internal`) is an administrative grant for OAuth tool owners to manage their own consumers. No dedicated helper.
- **Access two-factor authentication (OATH) information for self and others** (`internal`) is sensitive account-security data. `login_2fa` only submits an OATH code on login and does not expose OATH information; use `Wiki.request`/`Wiki.request_post` with your token.

### Global & advanced (6 grants)

These grants relate to cross-wiki or highly privileged extensions (CentralAuth, AbuseFilter, CheckUser). They are not for ordinary bots; the library has no dedicated helpers for them, and holding the grant is not enough without the corresponding global or local rights.

- **Globally block or unblock a user** (`vandalism`) affects every wiki; normally restricted to stewards/global sysops or similar trusted accounts.
- **Manage global account status** (`security`) changes global account state (for example locking/hiding via CentralAuth) across all wikis.
- **Forcibly create a local account for a global account** (`vandalism`) creates/attaches a local account for an existing global account and can surprise users if misused.
- **Access protected variables in Abuse Filters** exposes protected AbuseFilter variables when viewing or testing filters; on-wiki AbuseFilter rights are still needed and the values may be private.
- **Access checkuser data** (`security`) exposes highly sensitive CheckUser data (for example IP addresses and user agents). Requires the on-wiki checkuser right and strict handling policies.
- **Access checkuser data for temporary accounts** covers CheckUser data associated with temporary accounts. It has no risk rating in the roadmap but is still sensitive personal data and requires the relevant on-wiki rights.

## Checking your token's grants

You can verify the library's catalogue from pure code (the tests in `wikibot/grants_tests.blood` do this):

```blood
assert wikibot.blood.oauth_grant_count() == 37
let editing = wikibot.blood.oauth_grants_in("Editing")
assert editing.len() == 8
assert wikibot.blood.oauth_grant_risk("Edit protected pages") == .Some("vandalism")
assert wikibot.blood.oauth_grant_risk("Basic rights") == .Some("")
assert wikibot.blood.oauth_grant_by_id("basic-rights").is_some()
```

To see the grants your token actually has on a wiki, inspect the token/consumer details with the wiki's OAuth tooling or ask the wiki API for the current user; the grant list in this file explains what those grants mean, not what a particular token was issued with.
