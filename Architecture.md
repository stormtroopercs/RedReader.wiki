# RedReader — Architecture

> Overview of the current codebase architecture as of the
> `java-to-kotlin-conversion` branch (498 `.kt` / 0 `.java` in main sources).
> Companion to the [Roadmap](./Home.md).

---

## 1. Big picture — a hybrid app, mid-migration

The defining characteristic: **two UI paradigms coexist**, and the app is
*launched* through the new one but still largely served by the old.

- **Launcher:** `activities/MainActivityCompose` (the only activity with
  `MAIN`/`LAUNCHER` in `AndroidManifest.xml`) — a `ComposeBaseActivity` that
  hosts the new Compose UI.
- **Legacy UI (View system):** 26 activities, 20 fragments, 16 adapters,
  3 viewholders, 74 custom views (`PostListingActivity`,
  `CommentListingActivity`, `InboxListingActivity`, `OAuthLoginActivity`,
  `SettingsActivity`, …) — all still declared in the manifest and wired.
- **New UI (Jetpack Compose):** `navigation/` (15 files) + `compose/`
  (30 files) — screens, state, and routing that sit alongside the legacy
  stack; some flows still deep-link or fall back into legacy
  Activities/Fragments.

That hybrid state *is* the migration: the data layer is essentially
converted and stable, the new Compose UI is already wired to the real API,
and the remaining work is cleaning up the converted legacy sources to a
green `compileDebugKotlin`.

## 2. Layering

```
┌──────────────────────────────────────────────────────────────┐
│ UI — two parallel stacks                                       │
│  • Legacy (View system):  activities/ fragments/ adapters/    │
│    viewholders/ views/  (XML layouts + RecyclerView)          │
│  • New (Compose):         navigation/ + compose/              │
│    hosted via compose/activity/ComposeBaseActivity            │
│    routing via Navigation 3 (NavDisplay + entryProvider)      │
├──────────────────────────────────────────────────────────────┤
│ ViewModels — navigation/*ViewModel.kt  (5 @HiltViewModel)     │
│  PostListViewModel, InboxViewModel, SettingsViewModel,        │
│  UserProfileViewModel, SubredditSearchViewModel               │
│  fetch pattern: CacheRequest + CacheRequestCallbacks + RedditAPI
├──────────────────────────────────────────────────────────────┤
│ DI — Hilt  (RedReader.kt: Application @HiltAndroidApp)        │
│  di/ApplicationModule  (SharedPreferences, WorkManager)       │
│  di/DatabaseModule     (RedReaderDatabase + DAOs)             │
│  di/NetworkModule      (OkHttpClient, HTTP backend)           │
├──────────────────────────────────────────────────────────────┤
│ Domain / Data                                                  │
│  repository/   PostRepository, CommentRepository,             │
│                SubredditRepository, UserSessionRepository     │
│  reddit/ (125) models, things, prepared, url, api,            │
│                requesters; RedditAPI = the central client     │
│  cache/ (17)   CacheRequest, CacheDataSource, pruning         │
│  database/ (9) Room: RedReaderDatabase + dao/ + entities/     │
│  jsonwrap/ (8) RedditThing JSON deserialization               │
│  io/ (13)      RawObjectDB / WritableHashSet object store     │
│  http/ (7)     backend + transport                            │
└──────────────────────────────────────────────────────────────┘
Vendor (separate root): jp/tomorrowkey/android/gifplayer
```

Package size (`.kt`): `reddit/` 125 · `common/` 84 · `views/` 74 ·
`activities/` 26 · `compose/` 30 · `fragments/` 20 · `cache/` 17 ·
`adapters/` 16 · `navigation/` 15 · `io/` 13 · `database/` 9 ·
`http/` 7 · `settings/` 5 · `account/` 4 · `repository/` 4 ·
`listingcontrollers/` 2 — under
`src/main/java/org/quantumbadger/redreader/`.

## 3. Key mechanisms

- **Networking:** everything funnels through `reddit/RedditAPI` →
  `http/` (OkHttp 5.3.0), wrapped in the `cache/CacheRequest` +
  `CacheRequestCallbacks` pattern. Both the legacy fragments and the new
  ViewModels use the same fetch pattern — which is also why the
  `RequestResponseHandler` / `CacheDataSource` / `CacheRequestJSONParser.Listener`
  interface family was the migration's biggest remaining root cause — it is
  now fixed (faithful de-null, see Roadmap "Phase 5 — faithful de-null
  root-cause unit").
- **DI:** Hilt 2.60.1 throughout — `@HiltAndroidApp` application,
  `@HiltViewModel` view models, `@Inject` constructors, three
  `@InstallIn(SingletonComponent)` modules in `di/`.
  Note: `reddit/api/RedditOAuth` deliberately stays a Kotlin `object`
  (not a Hilt `@Inject` class) — its ~74 call sites are static-style
  `RedditOAuth.method(...)` / object-member imports and it has zero DI
  sites; the original Java was a `public static` utility class. An earlier
  "modernize to Hilt" commit was reverted (`5c47a32e`).
- **Persistence:** three mechanisms — Room 2.8.0 (`database/`), the
  `io/` `RawObjectDB`/`WritableHashSet` object store, and the HTTP `cache/`;
  plus `SharedPreferences` via `common/PrefsUtility`.
- **Navigation:** the new UI uses **Navigation 3** (`androidx.navigation3`:
  `NavDisplay`, `entryProvider`,
  `rememberViewModelStoreNavEntryDecorator`) in `navigation/AppNavigation.kt`;
  the legacy UI uses classic Activity/Fragment/Intent navigation.
- **Compose hosting:** `compose/activity/ComposeBaseActivity` wraps a
  `ComposeView` and exposes `setContentCompose { }` — the bridge between
  Activity lifecycle and Compose (`MainActivityCompose` inherits it;
  `ComposeDialogFragment` is the dialog-side equivalent).
  `compose/ui/` holds the screens and RR-prefixed widgets; `compose/ctx/`,
  `compose/net/`, `compose/prefs/`, `compose/theme/` hold the shared
  context, image loading, prefs access, and theming.

## 4. Build shape

- Single Gradle module `RedReader` — Kotlin DSL, version catalog
  `gradle/libs.versions.toml`, no subprojects (`settings.gradle.kts` has no
  `include()`; the `libs/` dirs are orphaned).
- AGP 9.3.1 · Kotlin 2.4.10 · Compose (BOM) · material3 · compileSdk/
  targetSdk 36 · Gradle 9.6.1.
- Bytecode target Java **17** (`java = "17"` → `sourceCompatibility`/
  `targetCompatibility`); no `jvmToolchain` pin. Local dev uses JDK 17,
  CI (`build.yml`) runs JDK 21 — both emit identical 17-bytecode, so the
  split is not a correctness issue.

## 5. The migration in one sentence

The Java→Kotlin conversion is complete — all 519 main-source files and all
16 test sources are Kotlin, `compileDebugKotlin` is green (0 errors, down
from the 2,575 baseline), `assembleDebug` builds the APK, and
`testDebugUnitTest` passes (88 tests) — and the app now launches on-device
(2026-08-21: `MainActivityCompose` renders on the emulator after fixing two
runtime startup crashes that compile/unit tests couldn't see). The next
phase is the Compose UI migration: replacing the converted legacy Activities
with the new Navigation-3 screens.

---

*Updated: 2026-08-21 (branch `java-to-kotlin-conversion`, 0 errors, tests green, on-device launch verified).*
