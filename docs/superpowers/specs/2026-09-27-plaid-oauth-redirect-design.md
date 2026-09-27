# Plaid OAuth redirect support for the link flow

Status: design, 2026-09-27. Branch `feat/plaid-oauth-redirect` off `upstream/dev` (tomfunk/fungible).

## 1. The problem

fungible links banks by serving a small page on localhost that runs Plaid Link in the user's browser. Many large US banks (Chase, American Express, Wells Fargo, Capital One) use OAuth: Link hands the user to the bank's own site and the bank hands them back. fungible's `/link/token/create` request never sends a `redirect_uri`, and its local server has no page to receive the bank's hand-back, so the only OAuth path that can work is Plaid's popup mode. When the popup mode is unavailable (popup blocked, a browser or webview that refuses popups, a bank that forces a full-page redirect), OAuth linking cannot complete. There is also no way to see *why* Link failed: the page shows only Plaid's generic `display_message`.

A user (fungible 1.8.2, `PLAID_ENV=production`) reports Chase (`ins_56`) and Amex (`ins_10`) failing with "Something went wrong / Internal error occurred" before credentials, while non-OAuth banks link fine.

### What Plaid's documentation says (read 2026-09-27, https://plaid.com/docs/link/oauth/)

- "Desktop web and mobile web integrations will always try to open the OAuth bank's website in a new pop-up window if possible ... regardless of whether a `redirect_uri` is provided." OAuth "will function properly on web even if you don't set up a redirect URI". A redirect URI is needed when popups are unavailable (webviews).
- Redirect URIs must be registered in the Dashboard allowlist ("Allowed redirect URIs"), must not contain query parameters, `#`, or wildcards in the token request.
- "Redirect URIs must use HTTPS. The only exception is on Sandbox, where ... redirect URIs pointing to localhost are allowed over HTTP." Plaid's own quickstart uses `https://localhost:3000/` with a self-signed certificate for production OAuth testing.
- On return, Link is re-initialized with the **same link token** and `receivedRedirectUri: window.location.href`; the received URI must carry no extra query parameters beyond the `oauth_state_id` Plaid adds. The return page may be a separate page from the one that first opened Link.
- Production OAuth access is gated by Dashboard registration (application display info, company info, MSA, security questionnaire). "Unless you are on a Trial plan, you must complete the Security Questionnaire before gaining access to Chase in Production." Status per institution: https://dashboard.plaid.com/settings/compliance/us-oauth-institutions. Error codes for this state: `INSTITUTION_REGISTRATION_REQUIRED`, `UNAUTHORIZED_INSTITUTION`.

**Consequence for the reported failure.** Because desktop popups work without a redirect URI, the reported "Internal error" is more likely an account-side registration gap than the missing `redirect_uri`. This change cannot fix a registration gap. It does two things: (a) supports the full-page redirect leg for users who need it, and (b) surfaces Plaid's `error_code` and `link_session_id` on the Link page so the real cause is visible and can be looked up in the Dashboard's Link logs. The reporter's next step is checking the OAuth institutions page (section 5).

### Success criteria

1. With `PLAID_REDIRECT_URI` unset, the `/link/token/create` request and the server's routes, ports and opened URL are as today (no `redirect_uri` key). The only page change is the richer `onExit` text (D9).
2. With `PLAID_REDIRECT_URI` set to a valid URI, the token request carries it, and the local link server (TUI script and GUI) serves an OAuth return page at the URI's path that re-opens Link with the same token and `receivedRedirectUri`, then completes through the existing `/callback`.
3. Configurations Plaid would reject or fungible cannot serve (http outside sandbox, query/fragment/wildcard, non-localhost host, missing or default port, non-canonical spelling, https without a readable and parseable certificate/key pair) fail before any Plaid call, with a message naming the variable and the fix.
4. When Link exits with an error, the page shows `error_code` and the `link_session_id`.
5. `npm test` and `npm run typecheck` pass.

## 2. Technical plan

```
~/.fungible/.env
  PLAID_REDIRECT_URI=https://localhost:4747/oauth-return   (optional)
  FUNGIBLE_LINK_TLS_CERT=/path/localhost.pem               (required when https)
  FUNGIBLE_LINK_TLS_KEY=/path/localhost-key.pem            (required when https)
        |
        v
core/plaid-oauth.ts  resolveOAuthRedirect(env) -> OAuthRedirectConfig | null   (validation, no I/O)
                     loadLinkTls(cfg) -> {cert,key} | null                      (reads + parses PEMs, before Plaid call)
                     linkRoute(method, url, cfg) -> 'page'|'oauth-return'|'callback'|null
                     createLinkServer(handler, tls) -> http.Server | https.Server
                     linkServerOrigin(cfg, port) -> "https://localhost:4747" | "http://localhost:<port>"
        |
        v
core/plaid-link-flow.ts  createFlowLinkToken({..., redirectUri}) -> core/plaid.ts createLinkToken(..., redirectUri)
                         linkPage(token)          GET /           (unchanged behaviour + richer onExit)
                         oauthReturnPage(token)   GET <redirect path>  Plaid.create({token, receivedRedirectUri}).open()
                         completeLink(body)       POST /callback  (unchanged)
        |
        +--> scripts/link.ts        (TUI; port = cfg.port ?? 4747; prints origin for the TUI to pin)
        +--> gui/main/plaid-link.ts (GUI; port = cfg.port ?? ephemeral 0; opens origin in system browser)
```

Flow with a redirect configured: user opens `https://localhost:4747/` -> Link opens. If Plaid can use a popup, nothing new happens (popup completes, `onSuccess` posts `/callback`). If not, the tab navigates to the bank, then back to `https://localhost:4747/oauth-return?oauth_state_id=...`. The same server, still holding the same link token in memory, serves the return page; it calls `Plaid.create({ token, receivedRedirectUri: window.location.href })` and `open()`; Link resumes; `onSuccess` posts `/callback` as before. The token is inlined by the server, so no `localStorage` handoff is needed.

## 3. Decisions and alternatives

Recorded instead of asked, since requirements were settled by the requester.

- **D1. Opt-in via `PLAID_REDIRECT_URI`, off by default.** Default behaviour stays byte-identical, and popup OAuth already works for most desktop users. Rejected: always sending `http://localhost:4747/...` (Plaid rejects http in production and every user would have to register it in their Dashboard or token creation fails).
- **D2. Host must be `localhost` with an explicit port.** The bank's hand-back must reach the process holding the link token. A remote HTTPS page forwarding to localhost was rejected: Plaid validates the received URI against the registered one and forbids extra parameters, the behaviour is undocumented, and it adds a hosted dependency. `127.0.0.1` rejected to keep one spelling: the TUI pins the URL with the regex `https?://localhost:\d+` (`tui/Accounts.tsx` `extractLinkUrl`), and the existing script already opens `localhost` while listening on `127.0.0.1`. Explicit port required so nobody lands on 443/80 (privileged) by omission.
- **D3. Local HTTPS via user-supplied PEM files** (`FUNGIBLE_LINK_TLS_CERT`, `FUNGIBLE_LINK_TLS_KEY`), e.g. from `mkcert localhost`. This is what Plaid's quickstart documents for production OAuth. Rejected: generating a self-signed cert inside fungible (browser warnings on every link, and trust-store changes are out of scope for an app); adding a dependency (none needed, `node:https` suffices). `FUNGIBLE_` prefix because the variables configure fungible's server, not Plaid.
- **D4. http allowed only when `PLAID_ENV` resolves to `sandbox`** (unset counts as sandbox, matching `getPlaidClient`). Plaid's rule; failing early beats Plaid's opaque token error.
- **D5. Return path must not be `/` or `/callback`**; those routes are taken. Rejected: reusing `/` and branching on `oauth_state_id` (more logic in the page for no user benefit).
- **D6. Reject `?`, `#`, `*` anywhere in the value.** Plaid forbids query parameters and hash routing, and wildcards are allowlist-only.
- **D7. The configured string is sent verbatim** (trimmed), not `URL.href`, because Plaid matches it against the Dashboard allowlist exactly.
- **D8. Send `redirect_uri` in update mode too.** Re-authenticating an OAuth Item goes through the same bank hand-back. Plaid's update mode forbids product parameters, not `redirect_uri`.
- **D9. Richer `onExit` message** (`error_code`, `error_message`, `link_session_id`) in both pages. Small, and it is the only way a user sees `INSTITUTION_REGISTRATION_REQUIRED` versus a real bug. Rejected: plumbing exit errors back to the terminal via a new endpoint (larger change, can follow later).
- **D10. No TUI/GUI settings UI** for the new variables. They are advanced, set once in `~/.fungible/.env`, and documented in the README. YAGNI.
- **D11. Validation errors abort the flow before the Plaid call.** In `scripts/link.ts` they reach stderr through the existing `main().catch`, which the TUI shows in the link panel; in the GUI they reject the `runPlaidLink` promise through the existing `.catch`.

## 4. Detailed implementation

TDD: each step writes the failing test first.

1. **`core/plaid-oauth.ts` (new).** No DB import, so it is testable without mocks.
   - `export type OAuthRedirectConfig = { uri: string; pathname: string; port: number; tls: { certPath: string; keyPath: string } | null }`.
   - `export function resolveOAuthRedirect(env: NodeJS.ProcessEnv = process.env): OAuthRedirectConfig | null`. Pure validation, no file I/O. Rules in order: unset or blank -> `null`; contains `?`, `#` or `*` -> throw; `new URL` fails -> throw; protocol not `http:`/`https:` -> throw; hostname not `localhost` -> throw; `url.port === ''` -> throw with "must include an explicit port other than 80/443, e.g. https://localhost:4747/oauth-return" (covers `:443`, which `URL` normalises away); port below 1024 (including 0) -> throw "between 1024 and 65535"; pathname `/` or `/callback` -> throw; trimmed value `!== url.origin + url.pathname` -> throw "must be written in canonical form: <canonical>" (catches `LOCALHOST`, percent-encoding and other spellings whose browser form would differ from what Plaid has registered); `http:` and `(env.PLAID_ENV ?? 'sandbox') !== 'sandbox'` -> throw; `https:` without both TLS vars -> throw. Every message names the variable and says what to change. Path matching is exact: `/oauth-return` and `/oauth-return/` are different URIs to Plaid too.
   - `export type LinkTls = { cert: Buffer; key: Buffer }` and `export function loadLinkTls(cfg: OAuthRedirectConfig | null): LinkTls | null`. Reads both files and calls `tls.createSecureContext({ cert, key })` to prove they parse and match; any failure throws `FUNGIBLE_LINK_TLS_CERT / FUNGIBLE_LINK_TLS_KEY could not be loaded: <reason>`. Hosts call it **before** `createFlowLinkToken`, which is what makes criterion 3 hold for bad files.
   - `export type LinkRoute = 'page' | 'oauth-return' | 'callback' | null` and `export function linkRoute(method: string | undefined, url: string | undefined, cfg: OAuthRedirectConfig | null): LinkRoute`. `GET /` -> `page`; `POST /callback` -> `callback`; `GET` whose pathname (parsed against `http://localhost`) equals `cfg.pathname` -> `oauth-return`; everything else `null`. Both hosts dispatch on this, so the route table is tested once and cannot drift between hosts.
   - `export function createLinkServer(handler: http.RequestListener, tls: LinkTls | null): http.Server` - `https.createServer({ cert, key }, handler)` when `tls`, else `http.createServer(handler)` (`https.Server` extends `http.Server`, so the return type holds).
   - `export function linkServerOrigin(cfg: OAuthRedirectConfig | null, port: number, host = 'localhost'): string` - `new URL(cfg.uri).origin` when configured, else `http://${host}:${port}`.
   - `export function linkListenErrorMessage(err: NodeJS.ErrnoException, port: number, cfg: OAuthRedirectConfig | null): string` - for `EADDRINUSE` with a redirect configured: "port <port> from PLAID_REDIRECT_URI is already in use (another fungible link still running?). Close it and try again."; otherwise `err.message`. Used by the GUI; the TUI script keeps its own message and appends the same hint when a redirect is configured.
   - Rationale: one place for Plaid's redirect rules and the route table, shared by both hosts, as `core/plaid-link-flow.ts` already does for pages.
2. **`core/plaid.ts`.** `createLinkToken(userId, daysRequested?, accessToken?, redirectUri?)`; spread `...(redirectUri ? { redirect_uri: redirectUri } : {})` at the top level of the request so it applies in both add and update mode. Extend the doc comment with the OAuth note.
3. **`core/plaid-link-flow.ts`.**
   - `createFlowLinkToken` accepts `redirectUri?: string` (added to its options; not to `LinkFlowOptions`, which `completeLink` also uses) and passes it as the 4th argument.
   - Extract the `Plaid.create({...})` config shared by both pages into a private `linkScript(linkToken, updateMode, receivedRedirect: boolean)` so the success/exit handling cannot drift. Both pages keep the same DOM ids (`connect-btn`, `status`); the return page renders a "Start over" button that navigates to `/`, because an `oauth_state_id` is single-use and a user whose resumed Link exits needs a way to begin again.
   - `onExit(err, metadata)`: status text is `err.display_message || err.error_message || 'Exited without connecting.'`, then ` (error_code)` when present, then ` Link session: <id>` when `metadata.link_session_id` exists. Non-error exits unchanged.
   - `export function oauthReturnPage(linkToken, opts: { updateMode?: boolean } = {})`: same card and styles, text "Finishing your bank connection...", script calls `Plaid.create({ token, receivedRedirectUri: window.location.href, ... }).open()` on load with no button click.
   - Update the header comment to mention the OAuth route.
4. **`scripts/link.ts`.** In `main()` before the token call: `const redirect = resolveOAuthRedirect(); const tls = loadLinkTls(redirect); const port = redirect?.port ?? PORT;`. Pass `redirectUri: redirect?.uri` to `createFlowLinkToken`. Replace the inline `if` chain with `switch (linkRoute(req.method, req.url, redirect))`: `page` -> `linkPage`, `oauth-return` -> `oauthReturnPage`, `callback` -> existing body, default 404. Build with `createLinkServer(handler, tls)`; listen on `port`; log and open `linkServerOrigin(redirect, port)` (the existing single "Opening <url> ..." line; no extra log line, so `extractLinkUrl` pins the served origin). EADDRINUSE message uses `port` and, when `redirect` is set, adds "(set by PLAID_REDIRECT_URI)".
5. **`gui/main/plaid-link.ts`.** Inside the async executor, before the token call: resolve config and `loadLinkTls` (a throw rejects via the existing `.catch`). Pass `redirectUri`; dispatch on `linkRoute`; `createLinkServer(handler, tls)`; `listen(redirect?.port ?? 0, '127.0.0.1')`; open `linkServerOrigin(redirect, port, '127.0.0.1')` (keeps today's `127.0.0.1` URL when unset). `server.on('error')` rejects with `new Error(linkListenErrorMessage(err, redirect?.port ?? 0, redirect))`.
6. **Tests.**
   - `tests/plaid-oauth.test.ts` (new): each validation rule including `:443`, uppercase host and trailing-slash canonical cases; sandbox default when `PLAID_ENV` unset; https config returns TLS paths; `loadLinkTls` returns null without TLS, throws the named error for a missing file and for unparseable PEM (written to a temp dir); `linkRoute` for `/`, `/callback`, the return path with `?oauth_state_id=`, a POST to the return path, other paths, and null config; `createLinkServer(h, null)` is an `http.Server` and not `https.Server`; `linkServerOrigin` both branches; `linkListenErrorMessage` both branches.
   - `tests/tui/screens.test.tsx`: `extractLinkUrl('Opening https://localhost:4747 …')` returns `https://localhost:4747`. A valid-certificate https server is verified manually (section 5), because generating an X.509 certificate needs `openssl`, which the test suite does not otherwise depend on.
   - `tests/plaid-link-token.test.ts`: `redirect_uri` sent when given (add mode and update mode), absent when not.
   - `tests/plaid-link-flow.test.ts`: existing `toHaveBeenCalledWith` assertions gain a 4th `undefined`; new test that `redirectUri` is forwarded; `oauthReturnPage` contains the token, `receivedRedirectUri: window.location.href`, posts `/callback`, calls `open()` without a click handler; `linkPage` has no `receivedRedirectUri`; both pages render `error_code` and `link_session_id` in `onExit`.
7. **`README.md`.** Short section "Banks that use OAuth (Chase, Amex, ...)": popup works without config; check the Dashboard OAuth institutions page first; optional redirect setup with `mkcert`, the three variables, and registering the exact URI in the Dashboard.

Out of scope: GUI Settings fields for the variables, plumbing exit errors to the terminal, any Dashboard automation.

### Code review triage (2026-09-27)

Fresh-context review after implementation. Fixed: return page could strand the user (now "Start over" to `/`); port 0 and privileged ports accepted (now 1024-65535); page tests asserted on source text (now run the page script in `node:vm` against a stubbed Plaid and DOM); temp dir cleanup; path check ordered before the canonical check; README notes that `mkcert -install` changes the trust store and that `~` is not expanded; GUI comment that contradicted the localhost choice. Kept: IPv4-only listener (see below); duplicated EADDRINUSE wording between hosts; the unit test does not cover the https branch of `createLinkServer` (verified manually, section 5).

### Goldfish triage (2026-09-27)

Two fresh reviewers (comprehension/readiness and critic). Accepted and folded above: TLS files parsed before the Plaid call; canonical-form check; explicit-default-port message; criterion 1 reworded for D9; shared `linkRoute` so host routing is tested; named EADDRINUSE message for the fixed port; https case of `extractLinkUrl`; no extra log line. Rejected:
- Listening on both `::1` and `127.0.0.1`: the existing TUI flow already opens `http://localhost:4747` against a `127.0.0.1` listener and works in practice (the reporter has linked 12 accounts that way); browsers fall back across address families. A local process squatting `[::1]:<port>` is a local-attacker scenario outside this change.
- `Host`/`Origin` header allowlist against DNS rebinding and a second-tab double link: both exist today on the TUI's fixed port 4747. They are worth a separate PR and are listed as follow-ups in the PR description. A forged `/callback` needs a public token minted for the same client_id, which limits the impact.
- A friendlier page when the OAuth return arrives after the GUI's 10-minute timeout: out of scope.

## 5. What cannot be verified here

- Live OAuth against Plaid (sandbox or production) needs `PLAID_SECRET`, which this work must not read. Real Chase/Amex linking can only be verified by the user after Dashboard registration.
- Manual check that is possible: run `createLinkServer` with a throwaway self-signed certificate in a scratch directory and fetch `/` and the return path over HTTPS with `curl -k`, and check that an unset `PLAID_REDIRECT_URI` leaves the token request without `redirect_uri` (unit test).
- The reporter's actual failure is most likely a Dashboard registration gap. This change does not fix that; the `error_code` shown by D9 is what lets them confirm it.
