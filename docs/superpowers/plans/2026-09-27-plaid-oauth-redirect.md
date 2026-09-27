# Plaid OAuth Redirect Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Optional `PLAID_REDIRECT_URI` support (token request + local OAuth return page, optional local HTTPS) and error codes on Link exit, for both link hosts.

**Architecture:** A new side-effect-light module `core/plaid-oauth.ts` owns validation, TLS loading, the route table and server creation. `core/plaid.ts` forwards `redirect_uri`; `core/plaid-link-flow.ts` gains the return page and a shared Link script. `scripts/link.ts` (TUI) and `gui/main/plaid-link.ts` (GUI) call those helpers.

**Tech Stack:** TypeScript (ESM, `.js` import suffixes), Node 22+, `node:http`/`node:https`/`node:tls`, Vitest, `plaid` SDK.

**Spec:** `docs/superpowers/specs/2026-09-27-plaid-oauth-redirect-design.md`

## Global Constraints

- PR targets `tomfunk/fungible` branch `dev`; branch `feat/plaid-oauth-redirect`.
- `npm test` and `npm run typecheck` must pass (Node >= 22).
- No new dependencies.
- `PLAID_REDIRECT_URI` unset: no `redirect_uri` key in the token request; routes, ports and opened URLs unchanged.
- Env var names exactly: `PLAID_REDIRECT_URI`, `FUNGIBLE_LINK_TLS_CERT`, `FUNGIBLE_LINK_TLS_KEY`.
- No em-dashes in new comments, messages or docs (house preference of the contributor); do not rewrite existing text.
- Never read `~/.fungible/.env`; never call live Plaid.
- Commits end with `Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>`.

## Review Focus

1. Spelling variants of the URI (`LOCALHOST`, `:443`, trailing `?`): a clear refusal naming the canonical form. Tests in Task 1.
2. Cert set but unreadable or key mismatched: a refusal before any Plaid call. Unreadable and unparseable files are unit-tested in Task 1; a mismatched pair is checked in Task 6's manual step (Node cannot mint an X.509 certificate without openssl); ordering in Tasks 4 and 5.
3. Return URL carrying `?oauth_state_id=...`: must route to the return page. Test in Task 1 (`linkRoute`).
4. Unset variable: request identical to today. Test in Task 2.
5. Fixed port already taken: message names the variable. Test in Task 1 (`linkListenErrorMessage`).

---

### Task 1: `core/plaid-oauth.ts`

**Files:** Create `core/plaid-oauth.ts`, `tests/plaid-oauth.test.ts`.

**Interfaces (produces):**
```ts
export type OAuthRedirectConfig = { uri: string; pathname: string; port: number; tls: { certPath: string; keyPath: string } | null };
export type LinkTls = { cert: Buffer; key: Buffer };
export type LinkRoute = 'page' | 'oauth-return' | 'callback' | null;
export function resolveOAuthRedirect(env?: NodeJS.ProcessEnv): OAuthRedirectConfig | null;
export function loadLinkTls(cfg: OAuthRedirectConfig | null): LinkTls | null;
export function linkRoute(method: string | undefined, url: string | undefined, cfg: OAuthRedirectConfig | null): LinkRoute;
export function createLinkServer(handler: http.RequestListener, tls: LinkTls | null): http.Server;
export function linkServerOrigin(cfg: OAuthRedirectConfig | null, port: number, host?: string): string;
export function linkListenErrorMessage(err: NodeJS.ErrnoException, port: number, cfg: OAuthRedirectConfig | null): string;
```

- [ ] **Step 1: Write the failing tests** (`tests/plaid-oauth.test.ts`):

```ts
import { describe, it, expect } from 'vitest';
import http from 'node:http';
import https from 'node:https';
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import {
  resolveOAuthRedirect, loadLinkTls, linkRoute, createLinkServer, linkServerOrigin, linkListenErrorMessage,
} from '../core/plaid-oauth.js';

const TLS = { FUNGIBLE_LINK_TLS_CERT: '/tmp/c.pem', FUNGIBLE_LINK_TLS_KEY: '/tmp/k.pem' };
const resolve = (env: Record<string, string>) => resolveOAuthRedirect(env as NodeJS.ProcessEnv);

describe('resolveOAuthRedirect', () => {
  it('is off when unset or blank', () => {
    expect(resolve({})).toBeNull();
    expect(resolve({ PLAID_REDIRECT_URI: '  ' })).toBeNull();
  });
  it('accepts http localhost in sandbox, which is the default environment', () => {
    expect(resolve({ PLAID_REDIRECT_URI: 'http://localhost:4747/oauth-return' })).toEqual({
      uri: 'http://localhost:4747/oauth-return', pathname: '/oauth-return', port: 4747, tls: null,
    });
  });
  it('accepts https localhost in production with a certificate and key', () => {
    expect(resolve({ PLAID_ENV: 'production', PLAID_REDIRECT_URI: 'https://localhost:4747/oauth-return', ...TLS })).toEqual({
      uri: 'https://localhost:4747/oauth-return', pathname: '/oauth-return', port: 4747,
      tls: { certPath: '/tmp/c.pem', keyPath: '/tmp/k.pem' },
    });
  });
  it('trims surrounding whitespace', () => {
    expect(resolve({ PLAID_REDIRECT_URI: ' http://localhost:4747/r ' })?.uri).toBe('http://localhost:4747/r');
  });
  it.each([
    ['http://localhost:4747/r?x=1', /"\?", "#" or "\*"/],
    ['http://localhost:4747/r#x', /"\?", "#" or "\*"/],
    ['https://*.localhost:4747/r', /"\?", "#" or "\*"/],
    ['not a url', /not a valid URL/],
    ['ftp://localhost:4747/r', /http or https/],
    ['http://127.0.0.1:4747/r', /localhost/],
    ['http://example.com:4747/r', /localhost/],
    ['http://localhost/r', /explicit port/],
    ['https://localhost:443/r', /explicit port/],
    ['http://LOCALHOST:4747/r', /http:\/\/localhost:4747\/r/],
    ['http://localhost:4747', /http:\/\/localhost:4747\//],
    ['http://localhost:4747/', /own path/],
    ['http://localhost:4747/callback', /own path/],
  ])('rejects %s', (uri, msg) => {
    expect(() => resolve({ PLAID_REDIRECT_URI: uri, ...TLS })).toThrow(msg);
  });
  it('names the variable in every refusal', () => {
    expect(() => resolve({ PLAID_REDIRECT_URI: 'http://localhost/r' })).toThrow(/^PLAID_REDIRECT_URI /);
  });
  it('refuses http outside sandbox, because Plaid only allows it there', () => {
    expect(() => resolve({ PLAID_ENV: 'production', PLAID_REDIRECT_URI: 'http://localhost:4747/r' })).toThrow(/https/);
  });
  it('requires both TLS variables for https', () => {
    expect(() => resolve({ PLAID_REDIRECT_URI: 'https://localhost:4747/r', FUNGIBLE_LINK_TLS_CERT: '/tmp/c.pem' }))
      .toThrow(/FUNGIBLE_LINK_TLS_CERT and FUNGIBLE_LINK_TLS_KEY/);
  });
});

describe('loadLinkTls', () => {
  it('returns null when no TLS is configured', () => {
    expect(loadLinkTls(null)).toBeNull();
    expect(loadLinkTls(resolve({ PLAID_REDIRECT_URI: 'http://localhost:4747/r' }))).toBeNull();
  });
  it('fails with a named error when a file is missing', () => {
    const cfg = resolve({ PLAID_REDIRECT_URI: 'https://localhost:4747/r',
      FUNGIBLE_LINK_TLS_CERT: '/nonexistent/c.pem', FUNGIBLE_LINK_TLS_KEY: '/nonexistent/k.pem' });
    expect(() => loadLinkTls(cfg)).toThrow(/FUNGIBLE_LINK_TLS_CERT \/ FUNGIBLE_LINK_TLS_KEY could not be loaded/);
  });
  it('fails with a named error when the files are not a usable certificate and key', () => {
    const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'fungible-tls-'));
    fs.writeFileSync(path.join(dir, 'c.pem'), 'not a certificate');
    fs.writeFileSync(path.join(dir, 'k.pem'), 'not a key');
    const cfg = resolve({ PLAID_REDIRECT_URI: 'https://localhost:4747/r',
      FUNGIBLE_LINK_TLS_CERT: path.join(dir, 'c.pem'), FUNGIBLE_LINK_TLS_KEY: path.join(dir, 'k.pem') });
    expect(() => loadLinkTls(cfg)).toThrow(/could not be loaded/);
  });
});

describe('linkRoute', () => {
  const cfg = resolve({ PLAID_REDIRECT_URI: 'http://localhost:4747/oauth-return' });
  it('routes the Link page and the callback as before', () => {
    expect(linkRoute('GET', '/', null)).toBe('page');
    expect(linkRoute('POST', '/callback', null)).toBe('callback');
    expect(linkRoute('GET', '/callback', null)).toBeNull();
  });
  it('routes the bank hand-back, which carries oauth_state_id', () => {
    expect(linkRoute('GET', '/oauth-return?oauth_state_id=abc', cfg)).toBe('oauth-return');
    expect(linkRoute('GET', '/oauth-return', cfg)).toBe('oauth-return');
  });
  it('ignores the return path when no redirect is configured, and other methods or paths', () => {
    expect(linkRoute('GET', '/oauth-return', null)).toBeNull();
    expect(linkRoute('POST', '/oauth-return', cfg)).toBeNull();
    expect(linkRoute('GET', '/oauth-return/', cfg)).toBeNull();
    expect(linkRoute('GET', '/favicon.ico', cfg)).toBeNull();
    expect(linkRoute('GET', undefined, cfg)).toBeNull();
  });
});

describe('createLinkServer', () => {
  it('serves plain http when there is no TLS', () => {
    const server = createLinkServer(() => {}, null);
    expect(server).toBeInstanceOf(http.Server);
    expect(server).not.toBeInstanceOf(https.Server);
  });
});

describe('linkServerOrigin', () => {
  it('uses the redirect origin when configured', () => {
    const cfg = resolve({ PLAID_ENV: 'production', PLAID_REDIRECT_URI: 'https://localhost:4747/r', ...TLS });
    expect(linkServerOrigin(cfg, 4747)).toBe('https://localhost:4747');
  });
  it('falls back to plain http on the given host and port', () => {
    expect(linkServerOrigin(null, 4747)).toBe('http://localhost:4747');
    expect(linkServerOrigin(null, 51234, '127.0.0.1')).toBe('http://127.0.0.1:51234');
  });
});

describe('linkListenErrorMessage', () => {
  const inUse = Object.assign(new Error('listen EADDRINUSE'), { code: 'EADDRINUSE' });
  it('names PLAID_REDIRECT_URI when its fixed port is taken', () => {
    const cfg = resolve({ PLAID_REDIRECT_URI: 'http://localhost:4747/r' });
    expect(linkListenErrorMessage(inUse, 4747, cfg)).toMatch(/port 4747 from PLAID_REDIRECT_URI is already in use/);
  });
  it('passes other errors through', () => {
    expect(linkListenErrorMessage(inUse, 0, null)).toBe('listen EADDRINUSE');
  });
});
```

- [ ] **Step 2:** `npx vitest run tests/plaid-oauth.test.ts` fails: module not found.
- [ ] **Step 3: Implement `core/plaid-oauth.ts`:**

```ts
import http from 'node:http';
import https from 'node:https';
import { readFileSync } from 'node:fs';
import { createSecureContext } from 'node:tls';

/**
 * Optional OAuth redirect for the Plaid Link flow (PLAID_REDIRECT_URI).
 *
 * On desktop, Plaid opens an OAuth bank (Chase, Amex, ...) in a popup and needs no
 * redirect URI. When a popup is not possible the whole tab goes to the bank and
 * the bank sends it back to `redirect_uri`, where Link must be re-opened with the
 * same link token and `receivedRedirectUri`. That return has to reach the local
 * link server that holds the token, so the URI must be localhost on a fixed port.
 * Plaid only accepts http://localhost in sandbox; elsewhere it must be https, which
 * the link server can serve with a user-supplied certificate (e.g. from mkcert).
 * See https://plaid.com/docs/link/oauth/
 */
export type OAuthRedirectConfig = {
  /** Sent to Plaid verbatim; must match the Dashboard allowlist exactly. */
  uri: string;
  pathname: string;
  port: number;
  tls: { certPath: string; keyPath: string } | null;
};

export type LinkTls = { cert: Buffer; key: Buffer };
export type LinkRoute = 'page' | 'oauth-return' | 'callback' | null;

const EXAMPLE = 'https://localhost:4747/oauth-return';

function refuse(why: string): never {
  throw new Error(`PLAID_REDIRECT_URI ${why}`);
}

/** Reads and validates PLAID_REDIRECT_URI. Returns null when it is not set. */
export function resolveOAuthRedirect(env: NodeJS.ProcessEnv = process.env): OAuthRedirectConfig | null {
  const raw = env.PLAID_REDIRECT_URI?.trim();
  if (!raw) return null;

  if (/[?#*]/.test(raw)) {
    refuse(`must not contain "?", "#" or "*": Plaid rejects query strings, fragments and wildcards here. Example: ${EXAMPLE}`);
  }
  let url: URL;
  try {
    url = new URL(raw);
  } catch {
    return refuse(`is not a valid URL. Example: ${EXAMPLE}`);
  }
  if (url.protocol !== 'http:' && url.protocol !== 'https:') refuse(`must use http or https. Example: ${EXAMPLE}`);
  if (url.hostname !== 'localhost') {
    refuse(`must point at localhost, because the bank sends you back to fungible's link server on this machine. Example: ${EXAMPLE}`);
  }
  if (url.port === '') refuse(`must include an explicit port other than 80 or 443. Example: ${EXAMPLE}`);
  const canonical = url.origin + url.pathname;
  if (raw !== canonical) {
    refuse(`must be written exactly as the browser will see it, so it matches what you register with Plaid: ${canonical}`);
  }
  if (url.pathname === '/' || url.pathname === '/callback') {
    refuse(`needs its own path (not "/" or "/callback"). Example: ${EXAMPLE}`);
  }

  const plaidEnv = env.PLAID_ENV ?? 'sandbox';
  if (url.protocol === 'http:' && plaidEnv !== 'sandbox') {
    refuse(`must use https when PLAID_ENV=${plaidEnv}: Plaid accepts http://localhost only in sandbox. Use ${EXAMPLE} with FUNGIBLE_LINK_TLS_CERT and FUNGIBLE_LINK_TLS_KEY.`);
  }

  let tls: OAuthRedirectConfig['tls'] = null;
  if (url.protocol === 'https:') {
    const certPath = env.FUNGIBLE_LINK_TLS_CERT?.trim();
    const keyPath = env.FUNGIBLE_LINK_TLS_KEY?.trim();
    if (!certPath || !keyPath) {
      refuse('uses https, so FUNGIBLE_LINK_TLS_CERT and FUNGIBLE_LINK_TLS_KEY must name a certificate and key for localhost (for example from "mkcert localhost").');
    }
    tls = { certPath, keyPath };
  }

  return { uri: raw, pathname: url.pathname, port: Number(url.port), tls };
}

/**
 * Loads the link server's certificate and key and proves they form a usable pair.
 * Hosts call this before creating a link token, so a bad file fails before Plaid
 * is contacted rather than after the user has started linking.
 */
export function loadLinkTls(cfg: OAuthRedirectConfig | null): LinkTls | null {
  if (!cfg?.tls) return null;
  try {
    const cert = readFileSync(cfg.tls.certPath);
    const key = readFileSync(cfg.tls.keyPath);
    createSecureContext({ cert, key });
    return { cert, key };
  } catch (e) {
    throw new Error(`FUNGIBLE_LINK_TLS_CERT / FUNGIBLE_LINK_TLS_KEY could not be loaded: ${e instanceof Error ? e.message : String(e)}`);
  }
}

/** The link server's route table, shared by scripts/link.ts and the GUI. */
export function linkRoute(method: string | undefined, url: string | undefined, cfg: OAuthRedirectConfig | null): LinkRoute {
  if (!url) return null;
  if (method === 'GET' && url === '/') return 'page';
  if (method === 'POST' && url === '/callback') return 'callback';
  if (method === 'GET' && cfg) {
    // The bank appends ?oauth_state_id=..., so match on the path alone.
    let pathname: string;
    try {
      pathname = new URL(url, 'http://localhost').pathname;
    } catch {
      return null;
    }
    if (pathname === cfg.pathname) return 'oauth-return';
  }
  return null;
}

/** An https server when TLS is configured, otherwise plain http as before. */
export function createLinkServer(handler: http.RequestListener, tls: LinkTls | null): http.Server {
  return tls ? https.createServer({ cert: tls.cert, key: tls.key }, handler) : http.createServer(handler);
}

/** The URL to open in the browser: the redirect's origin, so the certificate and the bank's return both match. */
export function linkServerOrigin(cfg: OAuthRedirectConfig | null, port: number, host = 'localhost'): string {
  return cfg ? new URL(cfg.uri).origin : `http://${host}:${port}`;
}

/** A listen error worded for the user. A redirect pins the port, so a busy port needs explaining. */
export function linkListenErrorMessage(err: NodeJS.ErrnoException, port: number, cfg: OAuthRedirectConfig | null): string {
  if (cfg && err.code === 'EADDRINUSE') {
    return `port ${port} from PLAID_REDIRECT_URI is already in use (another fungible link still running?). Close it and try again.`;
  }
  return err.message;
}
```

- [ ] **Step 4:** `npx vitest run tests/plaid-oauth.test.ts` passes.
- [ ] **Step 5:** Commit `feat(plaid): validate PLAID_REDIRECT_URI and build the OAuth-capable link server`.

### Task 2: `redirect_uri` in the token request

**Files:** Modify `core/plaid.ts` (`createLinkToken`), `core/plaid-link-flow.ts` (`createFlowLinkToken`); tests `tests/plaid-link-token.test.ts`, `tests/plaid-link-flow.test.ts`.

**Interfaces:** `createLinkToken(userId: string, daysRequested?: number, accessToken?: string, redirectUri?: string): Promise<string>`; `createFlowLinkToken(opts: LinkFlowOptions & { redirectUri?: string } = {}): Promise<string>`.

- [ ] **Step 1: Failing tests.** Append to the `createLinkToken` describe in `tests/plaid-link-token.test.ts`:

```ts
  it('sends no redirect_uri unless one is configured', async () => {
    await createLinkToken('local-user', 365);
    expect(lastRequest().redirect_uri).toBeUndefined();
  });

  it('sends the redirect URI when adding a bank', async () => {
    await createLinkToken('local-user', 365, undefined, 'https://localhost:4747/oauth-return');
    expect(lastRequest().redirect_uri).toBe('https://localhost:4747/oauth-return');
  });

  // Re-authenticating an OAuth Item goes back through the bank, so update mode
  // needs the redirect too (https://plaid.com/docs/link/update-mode/).
  it('sends the redirect URI in update mode', async () => {
    await createLinkToken('local-user', undefined, 'access-abc', 'https://localhost:4747/oauth-return');
    expect(lastRequest().redirect_uri).toBe('https://localhost:4747/oauth-return');
    expect(lastRequest().products).toBeUndefined();
  });
```

In `tests/plaid-link-flow.test.ts`, change the two existing expectations to four arguments (`'local-user', 365, undefined, undefined` and `'local-user', undefined, 'access-existing', undefined`) and add:

```ts
  it('forwards the redirect URI', async () => {
    await createFlowLinkToken({ daysRequested: 365, redirectUri: 'https://localhost:4747/oauth-return' });
    expect(createLinkToken).toHaveBeenCalledWith('local-user', 365, undefined, 'https://localhost:4747/oauth-return');
  });
```

- [ ] **Step 2:** `npx vitest run tests/plaid-link-token.test.ts tests/plaid-link-flow.test.ts` fails on the new cases and on the two edited four-argument expectations (5 failures); `tsc` reports TS2353/TS2554 until Step 3.
- [ ] **Step 3: Implement.** In `core/plaid.ts` add the 4th parameter and, right after `language: 'en',`, `...(redirectUri ? { redirect_uri: redirectUri } : {}),`; add a doc paragraph pointing to `core/plaid-oauth.ts`. In `createFlowLinkToken` take `opts: LinkFlowOptions & { redirectUri?: string } = {}`, destructure `redirectUri`, and `return createLinkToken('local-user', daysRequested, accessToken, redirectUri);`.
- [ ] **Step 4:** the two files pass.
- [ ] **Step 5:** Commit `feat(plaid): send redirect_uri when PLAID_REDIRECT_URI is set`.

### Task 3: return page and exit error details

**Files:** Modify `core/plaid-link-flow.ts`; test `tests/plaid-link-flow.test.ts`.

**Interfaces:** `oauthReturnPage(linkToken: string, opts?: { updateMode?: boolean }): string`; `linkPage` signature unchanged.

- [ ] **Step 1: Failing tests** (import `linkPage, oauthReturnPage` too):

```ts
describe('link pages', () => {
  it('the Link page waits for a click and does not claim an OAuth return', () => {
    const html = linkPage('link-tok');
    expect(html).toContain("token: 'link-tok'");
    expect(html).toContain("btn.addEventListener('click', openLink)");
    expect(html).not.toContain('receivedRedirectUri');
  });

  // Plaid requires the same link token plus the full URL the bank returned to.
  it('the OAuth return page resumes Link at once with the same token', () => {
    const html = oauthReturnPage('link-tok');
    expect(html).toContain("token: 'link-tok'");
    expect(html).toContain('receivedRedirectUri: window.location.href');
    expect(html).toContain("fetch('/callback'");
    expect(html).toMatch(/\n\s*openLink\(\);/);
    expect(html).not.toContain("addEventListener('click'");
  });

  it('the OAuth return page keeps update-mode wording', () => {
    expect(oauthReturnPage('link-tok', { updateMode: true })).toContain('Link updated');
  });

  // The error code is what separates a registration gap (INSTITUTION_REGISTRATION_REQUIRED)
  // from a bug, and the session id is what Plaid's Dashboard logs are searched by.
  it.each([['link page', linkPage('t')], ['return page', oauthReturnPage('t')]])(
    'the %s shows the error code and Link session on exit', (_name, html) => {
      expect(html).toContain('err.error_code');
      expect(html).toContain('metadata.link_session_id');
    });
});
```

- [ ] **Step 2:** fails (`oauthReturnPage` not exported).
- [ ] **Step 3: Implement.** Replace the body of `linkPage` with a shared shell + script:

```ts
function linkScript(linkToken: string, updateMode: boolean, resume: boolean): string {
  return `<script src="https://cdn.plaid.com/link/v2/stable/link-initialize.js"></script>
  <script>
    const btn = document.getElementById('connect-btn');
    const status = document.getElementById('status');

    function openLink() {
      const handler = Plaid.create({
        token: '${linkToken}',${resume ? `
        // Back from the bank: same token, plus the URL carrying oauth_state_id.
        receivedRedirectUri: window.location.href,` : ''}
        onSuccess: async (publicToken, metadata) => { /* move today's linkPage onSuccess body here verbatim */ },
        onExit: (err, metadata) => {
          if (err) {
            let msg = err.display_message || err.error_message || 'Exited without connecting.';
            if (err.error_code) msg += ' (' + err.error_code + ')';
            if (metadata && metadata.link_session_id) msg += ' Link session: ' + metadata.link_session_id;
            status.className = 'status error';
            status.textContent = msg;
          }
        },
      });
      handler.open();
    }

    ${resume ? 'openLink();' : "btn.addEventListener('click', openLink);"}
  </script>`;
}
```

`linkShell(title: string, message: string, button: string, script: string): string` holds the existing `<head>`/styles/card markup. `linkPage` calls it with the existing title, message and button label. `oauthReturnPage` uses title `Fungible: Finishing connection`, message `Finishing your bank connection...`, and a `<button id="connect-btn" disabled>Resuming...</button>`, so the shared handlers that touch `btn` still work.
- [ ] **Step 4:** `npx vitest run tests/plaid-link-flow.test.ts` passes.
- [ ] **Step 5:** Commit `feat(plaid): OAuth return page and error codes on Link exit`.

### Task 4: wire `scripts/link.ts`

**Files:** Modify `scripts/link.ts`; test `tests/tui/screens.test.tsx` (the `extractLinkUrl` describe).

- [ ] **Step 1: Failing test**, which proves the regex already handles https and pins it:

```ts
    it('pins an https origin when an OAuth redirect is configured', () => {
      expect(extractLinkUrl('Opening https://localhost:4747 …')).toBe('https://localhost:4747');
    });
```
(It passes immediately; the regex already allows `https?`. Keep it as a regression guard.)
- [ ] **Step 2: Implement:**

```ts
import {
  createLinkServer, linkListenErrorMessage, linkRoute, linkServerOrigin, loadLinkTls, resolveOAuthRedirect,
} from '../core/plaid-oauth.js';
...
  // Validate the optional OAuth redirect and its certificate before Plaid is contacted.
  const redirect = resolveOAuthRedirect();
  const tls = loadLinkTls(redirect);
  const port = redirect?.port ?? PORT;

  log(...);
  const linkToken = await createFlowLinkToken({ updateItemId, daysRequested, redirectUri: redirect?.uri });

  const server = createLinkServer(async (req, res) => {
    switch (linkRoute(req.method, req.url, redirect)) {
      case 'page': ...existing GET / body...; return;
      case 'oauth-return':
        res.writeHead(200, { 'Content-Type': 'text/html' });
        res.end(oauthReturnPage(linkToken, { updateMode: !!updateItemId }));
        return;
      case 'callback': ...existing POST /callback body...; return;
      default: res.writeHead(404); res.end();
    }
  }, tls);
```
EADDRINUSE branch: `Link failed: port ${port} is already in use${redirect ? ' (set by PLAID_REDIRECT_URI)' : ''} — another link is still running. Close it, then try again.` (keep the existing sentence, whose em-dash is inherited; only `port` and the parenthetical change). `server.listen(port, '127.0.0.1', ...)`, `const url = linkServerOrigin(redirect, port);`.
- [ ] **Step 3:** `npm test` and `npm run typecheck` pass.
- [ ] **Step 4:** Commit `feat(link): serve the OAuth return page from the TUI link script`.

### Task 5: wire `gui/main/plaid-link.ts`

**Files:** Modify `gui/main/plaid-link.ts`.

- [ ] **Step 1: Implement.** Inside the async executor, before `createFlowLinkToken`: `const redirect = resolveOAuthRedirect(); const tls = loadLinkTls(redirect);`. Pass `redirectUri: redirect?.uri`. Replace `http.createServer((req, res) => {...})` with `createLinkServer((req, res) => { switch (linkRoute(req.method, req.url, redirect)) { ... } }, tls)` using the same three cases as Task 4 (`page`, `oauth-return` serving `oauthReturnPage(linkToken, { updateMode: !!updateItemId })`, `callback` with the existing body), default 404. `server.listen(redirect?.port ?? 0, '127.0.0.1', ...)`, then open `linkServerOrigin(redirect, port, '127.0.0.1')`. In `server.on('error', (err: NodeJS.ErrnoException) => { finish(); reject(new Error(linkListenErrorMessage(err, redirect?.port ?? 0, redirect))); })`. Drop the now-unused `http` import if nothing else uses it.
- [ ] **Step 2:** `npm test` and `npm run typecheck` pass (`tests/gui-bridge-parity.test.ts` included).
- [ ] **Step 3:** Commit `feat(gui): serve the OAuth return page from the GUI link flow`.

### Task 6: README and manual HTTPS check

**Files:** Modify `README.md` (new subsection after `### Storage`).

- [ ] **Step 1:** Add "### Banks that use OAuth (Chase, Amex, ...)": popups need no setup; if Link fails before credentials, read the error code now shown on the page and check `https://dashboard.plaid.com/settings/compliance/us-oauth-institutions` (Chase needs the security questionnaire); optional full-page redirect: `mkcert -install && mkcert localhost`, the three variables in `~/.fungible/.env`, register the exact URI under Dashboard > Developers > API > Allowed redirect URIs; http://localhost works only in sandbox.
- [ ] **Step 2: Manual check** in the scratchpad: `openssl req -x509 -newkey rsa:2048 -nodes -subj /CN=localhost -keyout k.pem -out c.pem -days 1`; a tsx script that resolves `https://localhost:47471/oauth-return` with those files, `loadLinkTls`, `createLinkServer` routed by `linkRoute` to `linkPage('tok')` and `oauthReturnPage('tok')`; `curl -sk https://localhost:47471/`, `curl -sk 'https://localhost:47471/oauth-return?oauth_state_id=x'`, `curl -sk -o /dev/null -w '%{http_code}' https://localhost:47471/nope` = 404. Also a mismatched key (second keypair) must make `loadLinkTls` throw.
- [ ] **Step 3:** Commit `docs: OAuth banks and PLAID_REDIRECT_URI`.

## As built (2026-09-27)

- Tasks 4 and 5 kept the hosts' existing `if` chain, dispatching on `linkRoute(...)`, instead of a `switch` (smaller diff, same behaviour).
- A regression test that `linkPage` keeps its titles, wording and button labels in both modes was added (plan-readiness review finding) and landed with the Task 5 commit.
- Task 6 manual check passed: mismatched key refused (`key values mismatch`), `/` and `/oauth-return?oauth_state_id=abc` served over HTTPS, unknown path 404, certificate verified for `localhost`.
