---
name: firebase-core-analytics-crashlytics
description: Firebase foundations — firebase_core with one Firebase project per flavor (generated options files, flutterfire configure, native config files kept out of git), firebase_analytics events without personal data, and firebase_crashlytics for crashes, non-fatal errors, logs and custom keys. Use when touching Firebase start-up, adding a flavor's Firebase project, logging analytics, or crash reporting.
---

# Firebase core, Analytics and Crashlytics

## Look first

Find where Firebase is initialized (app start-up), the per-flavor options files, and any crash
reporting wrapper service.

## Core (firebase_core)

- One Firebase project per flavor, so test data never mixes with production.
- Dart options per flavor (`firebase_options_<flavor>.dart`) are generated and can be committed.
  Native files (`google-services.json`, `GoogleService-Info.plist`) stay **out of git** and come
  from a secret store / CI secrets.
- Generate with the FlutterFire CLI, once per flavor:
  `flutterfire configure --project=<project-id> --out=lib/…/firebase_options_<flavor>.dart …`
- Initialize once, at start-up, before anything uses a Firebase instance.

## Analytics (firebase_analytics)

- Automatic events (installs, sessions, screen views) need no code.
- Custom events: `snake_case` names, few parameters, **no personal data**; log only after the
  action really succeeded. Keep a short list of event names in the code as constants.

## Crashlytics (firebase_crashlytics)

- At start-up: `FlutterError.onError` → `recordFlutterError`; `PlatformDispatcher.instance.onError`
  → `recordError(fatal: true)`; also wrap the zone if the app uses one.
- Use a small wrapper service (`log`, `recordError`, `setCustomKey`) instead of calling the SDK
  everywhere; never `print`.
- Useful custom keys: flavor, app version, memory use on low-memory warnings.
- If release builds are obfuscated, upload the symbol files for every release.

---

Author: Ritik Patle · Copyright © 2026 Ritik Patle · Free to use under the [MIT License](../../../LICENSE).
