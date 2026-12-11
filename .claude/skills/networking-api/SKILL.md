---
name: networking-api
description: Calling a backend and third-party websites with dio — one configured app client vs a plain external client, response envelopes, mock vs real data sources switched by a dart-define, mapping errors to failures, telling "server said no" from "server unreachable", connectivity_plus, parsing XML feeds, a dev-only HTTP inspector (alice + alice_dio), and testing with http_mock_adapter. Use for any HTTP request, new endpoint, API error, timeout, or network test.
---

# Networking (dio, alice, connectivity_plus, xml, http_mock_adapter)

## Look first

Find the network folder (usually `lib/core/network/`): the configured client, endpoint constants,
the response envelope, and the exception → failure mapper. Find the mock/real switch (often a
`bool.fromEnvironment` flag).

## Two clients — never `Dio()` inline

| Client | For | Carries |
|---|---|---|
| App client | your own backend | base URL, app/device headers, auth, logging in debug only |
| External client (`@Named` instance) | anyone else's server | timeouts only — no app headers or device identity |

## Data sources

- Each remote feature: a network implementation and a mock implementation; a build-time flag picks
  one, so the app runs without a backend.
- Parse responses through the shared envelope into nullable DTOs.
- Data sources throw; repositories catch and map to `Failure`.
- **"No" vs "couldn't ask":** an error *with* a response can be a real answer (404 = not
  available → return false); without a response it's a network failure → rethrow.

## Paginated lists

Every list request sends `page` and `per_page`, and the response's `pagination` block decides
whether more pages exist. The full data-to-UI rules (page DTO, `PagedList`, load-more state,
footer, retry, de-duplication) are in the `pagination` skill.

## Connectivity (connectivity_plus)

Use it to show an offline screen or banner app-wide. Don't pre-check before every request — let
the request fail and map the error.

## XML feeds (xml)

Parse with `package:xml`. Decode bytes with the feed's declared charset yourself; guessing garbles
non-Latin scripts. Parse dates leniently (feeds use several formats).

## Dev-only HTTP inspector (alice + alice_dio)

Create it and attach its Dio adapter only from the **development/staging entry points**, with
sensitive headers (`authorization`, `cookie`, API keys) and body keys (`password`, `token`)
redacted. Never import it from code production reaches, so release builds don't contain it. Full
rules, other inspectors and how to verify the production build: `http-inspector`.

## Tests (http_mock_adapter)

Wrap a plain `Dio` in `DioAdapter` and reply with canned JSON. Cover success, a server "no" (4xx),
and an unreachable server. No test touches the real network.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
