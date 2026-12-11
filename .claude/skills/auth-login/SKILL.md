---
name: auth-login
description: Signing users in and keeping them signed in — OAuth 2 (authorization code + PKCE, or the backend's token endpoint for first-party login), access and refresh tokens in secure storage, refresh-token rotation, refreshing 2 seconds before expiry, and a single refresh at a time with every other request paused, cancelled-and-buffered, then replayed with the new token from a separate refresh client. Use when adding login, logout, sign-up, token handling, a 401/expired-token bug, or any request that needs auth.
---

# Login and tokens

## Look first

Find the app's HTTP client and its interceptors (`core/network/`), the secure-storage wrapper if
one exists, the auth endpoints in the API doc, and how the app decides it is signed in at start-up.

## Sign-in method

- Use **OAuth 2**. Social or third-party sign-in: **authorization code + PKCE** in the system
  browser (never an embedded WebView: users can't trust it and providers block it). First-party
  email/phone + password or OTP: the backend's token endpoint returning the same token pair.
- The server issues a short-lived **access token** (minutes) and a long-lived **refresh token**.
  Never invent tokens on the device, never keep passwords after the request.
- Only `https`. Don't log tokens, request bodies of auth calls, or `Authorization` headers — also
  not in dev HTTP inspectors (redact them).

## Storage

- Access token, refresh token and the access token's expiry time go in **secure storage**
  (Keychain / Android Keystore). The standard package is `flutter_secure_storage`; adding it needs
  the user's approval and a store release (native code). Never `SharedPreferences`, SQLite, files
  or logs.
- One wrapper class (`TokenStore`) owns reading and writing: `read()`, `save(TokenPair)`,
  `clear()`. Write the pair together so a crash can't leave a new access token with an old refresh
  token.
- Keep the expiry as an absolute time: `now + expires_in` when the response arrives (or the JWT
  `exp`). Hold the current pair in memory too, so every request doesn't hit the Keychain.
- iOS keeps Keychain items after uninstall: on the first launch after install (a flag in
  `SharedPreferences`), clear the token store. Exclude the secure-storage file from Android backup.

## Refreshing

- **Rotation:** after every refresh, check the response. If it has a **new refresh token**, save
  it **together with** the new access token (and new expiry). If it has none, keep the old refresh
  token and save only the new access token and expiry. Never keep a refresh token the server has
  replaced.
- **Before expiry:** before sending a request, if the access token expires within **2 seconds**
  (allow for clock skew too), refresh first, then send. This avoids most 401s and the loops they
  cause.
- **A separate client for the refresh call.** The refresh request goes through its own `Dio`/HTTP
  client with **no auth interceptor**: the main client's interceptor would attach the expired
  token, see the refresh fail, and try to refresh again, round and round. The refresh client only
  sends the refresh token to the token endpoint.
- **One refresh at a time.** Keep a single in-flight refresh (`Completer`/`Future` field); every
  caller that needs a fresh token awaits the same one.

## When a token has expired (401 / the API's "token expired" code)

1. **Stop:** mark the session "refreshing". Don't send any new request; put each one in a
   **buffer** (queue) instead.
2. **Cancel and buffer:** cancel every request already in flight that was sent with the expired
   token (keep a `CancelToken` per request, tagged with the token it used) and add them to the
   buffer too, in their original order.
3. **Refresh first:** run the single refresh on the refresh client; save the result (rotation rules
   above).
4. **Replay:** send the buffered requests again with the new access token, in order, and complete
   each caller's original future with its result.
5. **Refresh failed** (refresh token expired or revoked, or 400/401 from the token endpoint): clear
   the token store, fail every buffered request with one "signed out" failure, and send the user to
   login **once** (not once per request). A network error during refresh is not a sign-out: fail
   the buffered requests as offline and keep the tokens.

Guards against loops:

- Retry a request **at most once** after a refresh; a second 401 is a failure, not another refresh.
- Never treat a 401 from the token endpoint as "refresh needed".
- A request that comes back 401 but was sent with an **older** token than the current one is
  simply replayed with the current token, without a new refresh.

## Shape in the code

- `core/auth/`: `TokenStore` (secure storage), `TokenPair` (access, refresh, expiresAt),
  `AuthSession` (in-memory pair, single refresh, buffer), `AuthInterceptor` on the main client
  (adds `Authorization: Bearer …`, checks the 2-second rule, handles expiry as above), and the
  `refreshDio` client registered under its own name in DI.
- Login, sign-up, logout, profile: a normal `auth` feature (MVVM): ViewModels call use cases, the
  repository calls the API through the **main** client for login (no token yet) and the session for
  saving tokens.
- An app-wide `AuthCubit` exposes signed-in / signed-out for routing; the splash decides from the
  stored tokens, without a network call.
- Logout: call the revoke endpoint if there is one (ignore its failure), then `TokenStore.clear()`,
  clear user-specific caches, and reset to the login route so Back can't return.
- **Account deletion:** if users can create an account, the app must let them delete it from
  inside the app (App Store and Google Play rule): a reachable "Delete account" flow with a
  confirmation, a server call that deletes or anonymizes their data, then the logout steps.

## Tests

- `TokenStore` with a fake secure storage: save, rotate (new refresh token replaces the old; none
  keeps the old), clear.
- Interceptor with `http_mock_adapter`: near-expiry triggers one refresh before the request; three
  parallel requests hitting 401 cause **one** refresh and three replays; requests made during the
  refresh wait and then go with the new token; the refresh call never carries the old access
  token; a failed refresh signs out once and fails every queued request; a second 401 after replay
  does not refresh again.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
