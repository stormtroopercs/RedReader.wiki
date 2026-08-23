# RedReader — Architecture

> Overview of the current codebase architecture as of the
> `java-to-kotlin-conversion` branch (442 `.kt` / 0 `.java` in main sources).
> Companion to the [Roadmap](./Home.md).

---

## 1. Big picture — a hybrid app, mid-migration

The defining characteristic: **two UI paradigms coexist**, and the app is
*launched* through the new one but still largely served by the old.

- **Launcher:** `activities/MainActivityCompose` (the only activity with
  `MAIN`/`LAUNCHER` in `AndroidManifest.xml`) — a `ComposeBaseActivity` that
  hosts the new Compose UI.
- **Legacy UI (View system):** the listing Activities (`PostListingActivity`,
  `CommentListingActivity`, `MoreCommentsListingActivity`) and their
  fragments/controllers/views/adapters were retired in the sixteenth cutover
  increment — the in-app Compose `PostList`/`CommentList`/`UserProfile` screens
  are the only listing paths. What remains: image viewing (`ImageViewActivity`),
  post/comment submission (`PostSubmitActivity`, `CommentEditActivity`), OAuth
  (`OAuthLoginActivity`), settings (`SettingsActivity`), and the other non-listing
  Activities — all still declared in the manifest and wired.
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
│ ViewModels — navigation/*ViewModel.kt  (6 @HiltViewModel)        │
│  PostListViewModel, InboxViewModel, SettingsViewModel,         │
│  UserProfileViewModel, SubredditSearchViewModel,               │
│  CommentListViewModel  (@HiltViewModel; postId via fetch call)  │
│  fetch pattern: CacheRequest + CacheRequestCallbacks + RedditAPI
├──────────────────────────────────────────────────────────────┤
│ DI — Hilt  (RedReader.kt: Application @HiltAndroidApp)        │
│  di/ApplicationModule  (SharedPreferences, WorkManager)       │
│  di/DatabaseModule     (RedReaderDatabase + DAOs)             │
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

Package size (`.kt`): `reddit/` 119 · `common/` 84 · `views/` 57 ·
`compose/` 30 · `image/` 17 · `cache/` 17 · `navigation/` 15 ·
`fragments/` 15 · `activities/` 14 · `io/` 13 · `database/` 9 ·
`adapters/` 9 · `receivers/` 8 · `jsonwrap/` 8 · `http/` 7 ·
`settings/` 5 · `repository/` 4 · `account/` 4 · `viewholders/` 1 ·
`di/` 2 — under `src/main/java/org/quantumbadger/redreader/` (the
`listingcontrollers/` package was deleted with the listing stack).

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
  `@HiltViewModel` view models, `@AndroidEntryPoint` on the launcher
  (`MainActivityCompose`, since the Compose screens call `hiltViewModel()`),
  `@Inject` constructors, two `@InstallIn(SingletonComponent)` modules in
  `di/` (ApplicationModule, DatabaseModule). The legacy (View-system)
  activities are *not* entry points — they reach singletons through the
  `getInstance()` accessors, which lazily resolve from the Hilt root
  component (see Roadmap, Runtime launch). `compose/ui/HiltTestHostActivity`
  is a test-only `@AndroidEntryPoint` declared in the *app* (main) source set
  so the Compose screen tests that call `hiltViewModel()` get a Hilt
  component-holder host — an `@AndroidEntryPoint` in the androidTest source
  set would not join the app APK's `SingletonComponent`.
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
  targetSdk 37 (minSdk 23) · Gradle 9.6.1.
- Bytecode target Java **17** (`java = "17"` → `sourceCompatibility`/
  `targetCompatibility`); no `jvmToolchain` pin. Local dev uses JDK 17,
  CI (`build.yml`) runs JDK 21 — both emit identical 17-bytecode, so the
  split is not a correctness issue. NDK 27.3.13750724 is declared in the
  catalog but installed by CI only.
- **Local toolchain & KVM emulator:** no system Java/SDK — build + run against
  `/opt/data/redreader-project/` (JDK 17 `jdk-17.0.17+10`, `android-sdk` at
  `ANDROID_SDK_ROOT`, AVD `emulator_redreader` = x86_64/API 34 booted via
  `sg kvm ... emulator -avd emulator_redreader -port 5554`). Full paths, env,
  launch command, the `kvm`-group pitfall, and on-device test targets are in
  the **Toolchain & emulator setup** section of the [Roadmap](./Home.md).

## 5. The migration in one sentence

The Java→Kotlin conversion is complete — all 468 Kotlin files (442 main /
19 test / 7 androidTest) and all 16 test sources are Kotlin, `compileDebugKotlin` is green (0 errors, down
from the 2,575 baseline), `assembleDebug` builds the APK, and
`testDebugUnitTest` passes (88 tests) — and the Compose UI is interactive
end-to-end on-device (2026-08-21: `MainActivityCompose` launches, navigates
into the child routes, opens the OAuth WebView, and exposes the client-ID
override in Settings — after fixing two runtime startup crashes, the
Navigation 3 frozen back stack, and the missing Hilt launcher wiring). The
Compose-migration cutover is underway (2026-08-22, nineteen increments): the
Compose `SettingsScreen` About items are real — Changelog navigates to the
in-app Compose Changelog route, License opens `license.html` via
`HtmlViewActivity.showAsset`, GitHub fires an `ACTION_VIEW`; the
Compose **inbox** fetches the real Reddit inbox (`/message/inbox.json`
via the `CacheRequest`/`decodeRedditThingFromStream` pattern, with local
mark-as-read state) and is reachable from the main screen's "Messages"
row; and **six legacy Activities are retired** — `InboxListingActivity`
(its notification + legacy main-menu entry points re-routed to the Compose
inbox through a cold-start deep link on `MainActivityCompose`, its
exclusive dependencies deleted), `ChangelogActivity` (the thin Compose
wrapper whose only caller, the legacy settings changelog link, now
deep-links into the in-app Compose Changelog route, opened under the
Settings top level so back returns to settings), and `SubredditSearchActivity`
(the thin Compose wrapper whose only caller, the legacy main-menu search
item, now deep-links into the in-app Compose subreddit search route, which
also replaced the wrapper's TODO-stub subreddit handler with real
`PostList(subreddit)` navigation), and `AlbumListingActivity` (the thin
Compose wrapper whose only caller, `LinkHandler`'s imgur/reddit-gallery
album links, now deep-links into the in-app Compose `Album` route with the
album URL in a second extra), and `CommentReplyActivity` (the thin Compose
wrapper whose two callers, the legacy post/comment "reply" actions, now
deep-link into the in-app Compose `CommentReply` route with the parent
id-and-type in a second extra), and `RedditTermsActivity` (the thin Compose
wrapper whose two callers, the "accept terms" error resolution and the
Compose context's terms entry point, now deep-link into the in-app Compose
`RedditTerms` route; its dead first-launch gate in the legacy `MainActivity`
was removed). All six were the thin Compose wrappers — the remaining
Activities are legacy view-based content screens, shared utilities, or
external/OAuth entry points. `MainActivityCompose` now handles
cold-start deep-link extras (`EXTRA_DEEP_LINK`: `inbox` / `changelog` /
`search` / `album` / `comment_reply` / `terms`). The settings flow as a whole
still lands on the legacy `SettingsFragment` (~240 preferences vs the Compose
screen's ~18), and the remaining Activities are still reachable via the
Compose flow's `LocalLauncher` escape hatch, deep links, or legacy callers.
The **core content path is now Compose** (2026-08-22, ninth increment):
`LinkHandler`'s subreddit post-listing and post comment-listing links open
the in-app `PostList(subreddit)` / `CommentList(postId)` routes (the
live-data `Real*` screens, via `"post_listing"` / `"comment_listing"`
cold-start deep-link extras) instead of the legacy
`PostListingActivity`/`CommentListingActivity`, which are retained for the
multireddit/user/search and user/unknown listing types the Compose routes
don't cover yet. The in-app `PostList` was **generalized** (tenth increment)
to render any post listing — subreddits plus frontpage / popular / all and
`u/<user>/submitted` — by mapping the listing path to the matching Reddit
listing URL (which also fixed the Main screen's frontpage item, previously
404'ing on `r/frontpage`) and deriving the screen title from the path;
`LinkHandler`'s `u/<user>/submitted` links are re-routed to that route. The
in-app `CommentList` was likewise **generalized** (eleventh increment) to
render a user's comment listing — a bare post id maps to
`/comments/<post-id>/`, a `u/<user>/comments` path to `/u/<user>/comments/` —
with the title derived the same way; the in-app user-profile "Comments" card
now navigates to the `CommentList` route (it previously routed a comment
listing through the post-list route, a dead end) and `LinkHandler`'s
`u/<user>/comments` links are re-routed to it. The in-app `UserProfile`
screen was fixed (twelfth increment) — the Post/Comment karma cards now show
the real `link_karma`/`comment_karma` (they were faked as `total/2`), the
"Employee" badge is gated on `is_employee` (it was gated on `is_gold`), and
the header loads the real avatar via `NetWrapper.fetchImage` (it was a
placeholder icon) — and a `user_profile` cold-start deep link makes the
in-app profile reachable for on-device verification. The **user profile is
now fully in-app** (thirteenth increment): the in-app `UserProfile` screen
carries the legacy dialog's full action set — real block/unblock via
`RedditAPI.blockUser`/`unblockUser` (the unblock is the two-step legacy
flow: fetch the current user's fullname, then `/api/unfriend` with it as the
`container`), account age, suspended/friend/you badges, a signed-in-only
send-message, and a more-info dialog — and `LinkHandler`'s user-profile
links open the in-app `UserProfile` route, so the legacy `UserProfileDialog`
fragment (and an unused Compose stub) were retired, completing the
user-profile leg of the migration. The **in-app post-listing route was
broadened** (fourteenth increment): `PostListViewModel` maps multireddits
(`m/<name>` → `/me/m/<name>/`, `u/<user>/m/<name>` → that user's multireddit)
and keeps `u/`/`m/` paths as the screen title, and `LinkHandler` +
`RedditPostActions.GOTO_SUBREDDIT` re-routed the remaining pure-path listings
(frontpage/all/popular by URL type, all five user listing types, multireddits)
to the in-app `PostList` route — only search/unknown post listings still open
the legacy `PostListingActivity`. The **in-app post-listing route is now
complete** (fifteenth increment): `PostList` carries a `searchQuery` and
`PostListViewModel` builds a `SearchPostListURL` (global, subreddit-restricted
with `restrict_sr`, or multireddit) for search listings, with the screen title
`Search: <q>` / `<location>: <q>`; `LinkHandler`'s search post-listing links
re-route to that route through the `post_listing` deep link (a new
`EXTRA_POST_LISTING_SEARCH_QUERY` extra), so only the not-yet-modeled
`UNKNOWN_POST_LISTING_URL` still opens the legacy `PostListingActivity`. The **legacy listing stack was retired** (sixteenth increment): with the in-app routes covering every modeled listing type and `LinkHandler` no longer routing any deep link to the legacy listing Activities (the `UNKNOWN_*_LISTING_URL` arms unreachable), the `PostListingActivity` / `CommentListingActivity` / `MoreCommentsListingActivity` Activities, the manifest-dead legacy `MainActivity`, `RefreshableActivity`, the two listing fragments, the two listing controllers, and their views/adapters/request/action classes (24 source files + a layout + 3 manifest entries) were deleted; the live `PostSelectionListener` was relocated to a top-level interface, `RedditPreparedPost` dropped its orphaned change-listener binding, and the five `postListing_*` back-navigation instrumented tests targeting the deleted `PostListingActivity` were removed — the in-app Compose `PostList`/`CommentList`/`UserProfile` screens are now the only listing paths. The **orphaned listing-stack components were pruned** (seventeenth increment): the 16th's mass deletion left nine files with zero remaining references — the session-listing dialog chain (`SessionListDialog` / `SessionListAdapter` / `SessionChangeListener`), `CommentPropertiesDialog`, `PostListingHeader`, `SwipableItemView`, `CommentSubThreadView`, `LoadingView`, and `GroupedRecyclerViewItemLoadingSpinner` — verified unreferenced across all source sets + the manifest + res, and deleted. The **six second-generation orphan classes** were pruned (eighteenth increment): the 17th's deletion exposed `GroupedRecyclerViewItemView`, `SubredditItemViewHolder`, `VH3TextIcon`, `RRDHMAnimation`, `SwipeHistory`, and `LiveDHM` — reached by a delete-and-rescan-to-fixed-point sweep, each verified unreferenced across the full corpus. The **orphaned resources were pruned** (nineteenth increment): a res-XML reference sweep (all source sets + manifest + other res XML, including `values/` style references) deleted 36 layouts/drawables/colors/anim whose only consumers were the deleted legacy listing views, plus the `SubredditToolbar` ↔ `subreddit_header_toolbar` mutually-closed dead pair (deleted via a build-driven closure loop — the layout defines the `@+id` view IDs the class reads) and the third-generation orphan `IndentView`. The **in-app Compose image viewer** landed (twentieth increment): `ImageScreen` (child route `Image(url)` on `Main`) now serves direct still-image URLs — `fetchImage`-backed with two-finger pinch-zoom, pan, and double-tap zoom — while the legacy `ImageViewActivity` keeps video / album handling; in the twenty-first increment the viewer gained direct `.gif` file support (`fetchGif` → `Movie` via `GIFView.prepareMovie`, rendered through the legacy `GIFView` in an `AndroidView` with the same zoom gestures), leaving only API-resolved GIF hosts on the legacy activity; in the twenty-second increment directly-fetchable albums (no video, all images direct still/GIF file URLs) opened in the viewer's new `HorizontalPager` (resolved via `fetchAlbum`, 'N / M' indicator), with the legacy `ImageViewActivity` keeping non-direct images; in the twenty-third increment direct video file URLs and direct-video albums play in the viewer (legacy `ExoPlayerWrapperView` via `AndroidView`, fed the same cache-backed media3 source), leaving the legacy activity for API-resolved hosts and page-URL images; in the twenty-fourth increment post submission moved in-app (the Compose `PostSubmit` route + `PostSubmitViewModel` issue the `api/submit` request through the cache pipeline, with an in-screen subreddit-history picker — flair and Imgur upload deferred to the legacy `PostSubmitActivity` for now). In the twenty-fifth increment flair (same `api/flairselector` request, dropdown in the form) and Imgur upload (same multipart `api.imgur.com/3/image` request, chip below the link URL) were ported into the Compose `PostSubmit`, the `ACTION_SEND` share intent moved to `MainActivityCompose`, and the legacy `PostSubmitActivity` + its two fragments + `ImgurUploadActivity` + `res/layout/post_submit.xml` were deleted — post submission is fully in-app.

---

*Updated: 2026-08-22 (branch `java-to-kotlin-conversion`, 0 errors, tests green, Compose UI interactive end-to-end on-device; Compose cutover underway — Settings About items, real inbox fetch/reachability, six legacy thin-Compose-wrapper Activities retired, the core content path (post-listing / comment-listing links) re-routed to the in-app Compose `PostList`/`CommentList` routes, the user profile completed in-app (real block/unblock + parity) with the legacy `UserProfileDialog` retired, the in-app `PostList` route broadened to multireddits + all user post listings, and search listings modeled in-app (search/`PostList` route now complete), and the legacy listing stack retired + its orphaned components and resources pruned (the in-app `PostList`/`CommentList`/`UserProfile` screens are the only listing paths)).*
