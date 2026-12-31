# wikibot.blood — Roadmap

A pywikibot-alike MediaWiki client framework for [Blood](https://github.com/anomalyco/blood).
Repo: https://github.com/ItsNyoty/wikibot.blood · Wiki: https://github.com/ItsNyoty/wikibot.blood/wiki

**Guiding principles**
- Beginner-first: one obvious way to do a thing, friendly docs + skill.
- Testable without a wiki: every feature has a `Wiki.Fake` path and tests.
- Small, composable helpers over the `Wiki` service (GET + form POST).
- Track Blood pre-alpha (0.0.28) — no back-compat guarantees before 1.0.

**Status legend:** ✅ done · 🟡 partial · ⬜ todo

---

## v0.1.0 — Current (shipped)

- ✅ `Wiki` service (`Wiki.Live` HTTP, `Wiki.Fake` canned) + `request` (GET) and `request_post` (POST form)
- ✅ `site_info`, `page_content`, `edit_page`, `create_page`
- ✅ `edit_token`, `login_token`, `login` (user + BotPasswords)
- ✅ `LoginMethod`, `LoginResult`, `WikiError`
- ✅ Models: `Page`, `PageContent`, `Revision`, `User`, `SiteInfo`, `EditToken`
- ✅ README, `skills/wikibot-blood/SKILL.md`, tests (22/24 VM)
- 🟡 Session cookies not persisted (cookie jar missing)
- 🟡 API-level errors not mapped to `WikiError.ApiError`

---

## v0.2 — Solid core (next)

Goal: make read/edit reliable and useful on real wikis.

- ⬜ **API error parsing** — decode `{"error":{"code","info"}}` → `WikiError.ApiError { code, info }`
- ⬜ **Edit options** — minor edit, bot flag, watch/unwatch, section, `basetimestamp`/`baserevid` (conflict detection), content model
- ⬜ **Revision history** — `page_revisions(title, limit)`, latest revid, diff helper
- ⬜ **Page info** — `page_info(title)` (exists, missing, redirect target, namespace, size, pageid)
- ⬜ **Retry on `badtoken` / edit conflict** (re-fetch token once)
- ⬜ **`nochange` / `missing` / `invalid` parsing**
- ⬜ Decide and document the API shape: title-string helpers vs a first-class `Page` object

**Acceptance:** editing with options works; conflict surfaces as `WikiError.EditConflict`; history listing works against `Wiki.Fake`.

---

## v0.3 — Queries & listings

Goal: let users find and enumerate content.

- ⬜ `search(query)`, `prefixsearch(prefix)`
- ⬜ `allpages(prefix)`, `random_page()`
- ⬜ `recent_changes()`, `new_pages()`, `log_events()`, `user_contribs(user)`
- ⬜ `category_members(category)`, `embedded_in(template)`, `links_here(page)`, `image_usage(file)`, `backlinks(page)`
- ⬜ **Batching + continuation** (`continue` support; up to 50 titles/request)
- ⬜ Generator combinations (intersect / union / filter)
- ⬜ `page_props`, `langlinks`, `extlinks`, `coordinates`

**Acceptance:** all list helpers paginate via `continue`; tests cover multi-response continuation.

---

## v0.4 — Auth & session

Goal: real authenticated bots.

- ⬜ **Cookie jar session** — wire `http.Client.Cookies` (or equivalent) so login persists
- ⬜ **OAuth 1.0a / OAuth 2.0**
- ⬜ More tokens: patrol, watch, delete, move, import, authmanagerinfo
- ⬜ Re-login / retry on auth failure; blocked-user detection
- ⬜ 2FA completion flow (use `LoginResult.NeedsInteraction`)
- ⬜ Cross-wiki / CentralAuth notes

**Acceptance:** login + edit against a real wiki via a bot password works end-to-end.

---

## v0.5 — Page management & moderation

- ⬜ `delete_page`, `undelete_page`
- ⬜ `move_page` (with redirect option), `rename`
- ⬜ `protect_page`, `unprotect_page`
- ⬜ `patrol_page`, `purge_page`
- ⬜ User info: groups, rights, contributions, block/unblock
- ⬜ Watchlist management (watch/unwatch, list)

---

## v0.6 — Wikitext toolkit

- ⬜ Parse wikitext into `Link`, `Template`, `Category`, `Section`, `Parameter`
- ⬜ Section extraction/replacement
- ⬜ Template substitution
- ⬜ Cosmetic changes, diff helpers

---

## v0.7 — Files & Commons

- ⬜ `FilePage`, `file_info` (size, mime, sha1, url, metadata)
- ⬜ Upload, chunked upload, stash, rotate, overwrite
- ⬜ File usage listing

---

## v0.8 — Wikidata / Lexemes

- ⬜ `Item`, `Property`, `Lexeme`, `Form`, `Sense`
- ⬜ Claims: add/remove/change, qualifiers, references, ranks
- ⬜ Labels / descriptions / aliases, sitelinks
- ⬜ SPARQL queries

---

## v0.9 — Reliability & scale

- ⬜ `maxlag`, retry/backoff, throttling/rate limiting
- ⬜ Multi-site / family objects (replace the single `WIKI_API_BASE` assumption)
- ⬜ Logging, configuration (user-config-style)
- ⬜ Error taxonomy: `UserBlocked`, `SpamblacklistError`, `CaptchaError`, readonly

---

## v1.0 — Parity & polish

- ⬜ Timestamps, hashing/simhash, dump reading (`XmlDumpPageGenerator`)
- ⬜ ProofreadPage (Wikisource)
- ⬜ Comprehensive docs, examples, updated skill
- ⬜ Full test coverage across VM and native engines

---

## Cross-cutting (every milestone)

- **Docs**: update `README.md`, the wiki, and `skills/wikibot-blood/SKILL.md` with each new action.
- **Tests**: add `Wiki.Fake` canned responses + pure-function tests; keep `blood check` / `blood lint` green (0 findings).
- **Errors**: every new failing path maps to a `WikiError` variant; avoid leaking raw `std.json.Bad` where avoidable.
- **Verification gate**: `blood check`, `blood lint`, `blood test --engine vm` (native when Clang is available).

## Constraints / notes

- Blood is pre-alpha (0.0.28): expect syntax churn; pin `toolchain` in `package.blood`.
- Windows native tests need Clang + MSVC; VM is the fallback (deep-JSON `page_content` currently fails in VM — tracked as a Blood issue).
- Focus on the library; do not copy pywikibot's `scripts/` bot layer — offer examples instead.
