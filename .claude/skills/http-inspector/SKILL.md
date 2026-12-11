---
name: http-inspector
description: Adding an in-app HTTP inspector or network logger (alice + alice_dio, chucker_flutter, requests_inspector, talker_dio_logger, pretty_dio_logger, Dio's LogInterceptor) so it exists only in development and staging builds and never ships in production — wired from the non-production entry points only, so the compiler removes it from release builds, with sensitive data redacted, native plugin side-effects checked, and a verification step on the production APK/IPA. Use when adding, changing or removing a network inspector or logging interceptor, or when checking that debug tooling can't reach production.
---

# HTTP inspector — development and staging only

## Look first

1. Find the entry points (`lib/main_<flavor>.dart`, `lib/main.dart`) and the shared start-up code
   they call (`bootstrap`, the app root).
2. Find the app's HTTP client and its interceptors (usually `core/network/`).
3. Check `pubspec.yaml` for an inspector or logger already in use; keep one inspector.

## Choose a tool

| Tool | What it gives | Use it for |
|---|---|---|
| **Flutter DevTools → Network tab** | Every request from a debug/profile run, on your computer | Daily debugging — no package, nothing to remove |
| **alice + alice_dio** (also adapters for `http`, Chopper) | On-device list of calls with headers, bodies, timing, cURL export, overlay bubble | QA and testers on staging builds |
| **chucker_flutter** | Chucker-style on-device inspector | Same role as Alice |
| **requests_inspector** | Shake to open; Dio, `http`, GraphQL | Same role as Alice |
| **talker + talker_dio_logger** | Logs, errors and HTTP in one on-device console | When the app also wants an in-app log viewer |
| **pretty_dio_logger** / Dio's own **`LogInterceptor`** | Formatted console output only | Debug runs; never enable in release |
| **Proxyman / Charles / mitmproxy** | Proxy on your computer, no app code | Inspecting any build you control, including third-party calls |

Pick **one** on-device inspector. Prefer DevTools or a proxy where they're enough: no code is the
safest code.

## The rule: production can't reach it

Production must not contain the inspector's code, its UI, or its interceptor — not disabled,
**absent**.

1. **One file holds all inspector code**, e.g. `core/network/dev_tools/http_inspector.dart`:
   create the inspector, attach its interceptor to the app's HTTP client, expose the navigator key
   it needs. Its doc comment says it may be imported only from non-production entry points.
2. **Only `main_development.dart` and `main_staging.dart` import that file.** They pass two hooks
   into the shared start-up code:
   - a navigator-key builder (the inspector needs `MaterialApp`'s key to open its screen), and
   - an `onReady` callback, run after dependency injection and before `runApp`, that attaches the
     interceptor to the app's HTTP client.
3. **`main_production.dart` passes neither**, and nothing it reaches (`bootstrap`, the app root,
   `core/`, any feature) imports the dev-tools file or the inspector package.
4. **`main.dart` falls back to production** (`void main() => production.main();`), so a build
   that forgets `-t` can never ship development wiring.
5. Because the production entry point never imports the inspector, Dart's tree shaking removes
   its Dart code from production release builds automatically.

Shape of the wiring (names are placeholders — with Alice, `createInspector` returns an `Alice`,
the key is `alice.getNavigatorKey()`, and attaching adds an `AliceDioAdapter` to the client's
interceptors):

```dart
// main_staging.dart (development is the same with Flavor.development)
void main() {
  Alice? alice;
  bootstrap(
    Flavor.staging,
    navigatorKeyBuilder: () {
      alice = createInspector();
      return alice!.getNavigatorKey();
    },
    onReady: () => attachInspector(alice!, getIt<AppHttpClient>().dio),
  );
}

// main_production.dart
void main() => bootstrap(Flavor.production);
```

### Why it stays in `dependencies`

The non-production entry points are compiled for real builds (staging APKs for QA), so the
package must be a normal dependency, not a `dev_dependency`. That's safe: tree shaking works on
what each entry point imports, not on what `pubspec.yaml` lists.

### Native code is not tree-shaken

Dart tree shaking removes Dart code only. If the inspector, or a plugin it depends on, has
Android/iOS code (notifications, file sharing, permissions), that native code and its manifest
permissions are compiled into **every** flavor, production included.

- Prefer inspectors whose dependency tree has no native plugins you don't already use; check with
  `flutter pub deps`.
- If one brings a plugin with a permission (e.g. notifications), check the merged
  `AndroidManifest.xml` and `Info.plist` of the production build, and remove or replace it if it
  adds anything you don't want shipped.
- Treat adding, removing or upgrading the inspector as a native change: it needs a store release,
  not just an over-the-air patch.

### Alternative: a compile-time switch

When separate entry points aren't possible, gate it with a constant:

```dart
const kHttpInspector = bool.fromEnvironment('HTTP_INSPECTOR');
if (kHttpInspector) attachInspector(...);   // removed when the constant is false
```

Pass `--dart-define=HTTP_INSPECTOR=true` only for development and staging builds. This still
compiles the import, so the entry-point approach is preferred; never use a runtime value
(remote config, a flavor field read at runtime) to decide — that leaves the code in the build.

## Data safety

- Redact sensitive headers (`authorization`, `cookie`, `set-cookie`, API keys) and body fields
  (`password`, `token`, `refresh_token`, `otp`, `secret`) in the inspector's configuration.
- Staging builds reach testers: treat everything the inspector shows as shareable. Use test
  accounts, never real user data, on staging.
- A console logger in the shared HTTP client (not the entry points) must check both the flavor
  **and** `kDebugMode`, so even a staging **release** build stays quiet in the console.
- Never log full request/response bodies of payment or auth endpoints.

## Verify the production build

Do this when the inspector is added or changed, and before each store release:

1. **Imports:** nothing reachable from `main_production.dart` imports the dev-tools file or the
   inspector package. A small test or CI script can walk the imports from the production entry
   point and fail on a match.
2. **Size report:**
   `flutter build apk --release --flavor production -t lib/main_production.dart --analyze-size`
   (or `appbundle`/`ipa`) and check the package list has no inspector package.
3. **Native side:** the production build's merged manifest and `Info.plist` contain no
   permissions or components that only the inspector needed.
4. **On a device:** the production build shows no overlay bubble, notification or shake action,
   and no network logs in the console.

## Checklist

- [ ] One dev-tools file; imported only by development/staging entry points.
- [ ] Production entry point passes no inspector hooks; `main.dart` defaults to production.
- [ ] Sensitive headers and body fields redacted.
- [ ] Console logging needs both a non-production flavor and `kDebugMode`.
- [ ] Native plugins and permissions brought by the inspector reviewed.
- [ ] Production size report checked; no inspector package.
- [ ] CI and release commands always pass the production `-t` entry point.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
