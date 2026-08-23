# RedReader Java → Kotlin Migration Roadmap

**Status:** ✅ Migration complete — and the Compose UI is now interactive end-to-end, with the Compose instrumented-test suite green on-device. All 519 main-source Java files and all 16 Java test sources converted to Kotlin (0 Java left in the whole repo). `compileDebugKotlin` is green (0 errors, down from the 2,575 baseline), `assembleDebug` builds a working APK, `testDebugUnitTest` passes (88 tests, 0 failures), and on-device runs (2026-08-21) verified `MainActivityCompose` launches, renders the main screen, handles system back, navigates into the child routes (post list → live Reddit API request), opens the real Reddit OAuth login in the WebView, and exposes the runtime client-ID override in Compose Settings — after fixing the two runtime startup crashes, the Navigation 3 frozen back stack, and the missing Hilt wiring on the launcher activity. The 12 Compose screen instrumented tests now pass on the emulator (see "Instrumented tests green (2026-08-21)"), and the htmlView WebView-history back bug they surfaced is fixed. The first Compose-migration cutover landed the same day: the Compose Settings **About** items (Changelog / License / GitHub) are now real — Changelog navigates to the in-app Compose Changelog route, License opens `license.html` in `HtmlViewActivity`, GitHub opens the project's GitHub page (see "Compose Settings — About items wired (2026-08-21)"). A second increment followed: the Compose **inbox** now fetches the real Reddit inbox (`/message/inbox.json` via `CacheRequest`, with local mark-as-read state) and is reachable from the main screen's "Messages" row (see "Compose inbox — real Reddit fetch + reachability (2026-08-21)"). A third increment retired the **first legacy Activity**: the new-message notification and the legacy main-menu inbox items now open the Compose inbox via a cold-start deep link on `MainActivityCompose`, so the legacy `InboxListingActivity` (and its two exclusive dependencies) were removed from the codebase and the manifest (see "Legacy inbox activity retired (2026-08-21) — third cutover increment"). A fourth increment retired the **second legacy Activity** — the thin `ChangelogActivity` Compose wrapper — by re-routing the legacy settings' changelog link to the in-app Compose Changelog route through the same deep-link mechanism (see "Legacy ChangelogActivity retired (2026-08-21) — fourth cutover increment"). A fifth increment retired the **third legacy Activity** — the thin `SubredditSearchActivity` wrapper — by re-routing the legacy main-menu search item to the in-app Compose subreddit search route, which also replaced a TODO-stub "selected subreddit" handler with the real `PostList` navigation (see "Legacy SubredditSearchActivity retired (2026-08-21) — fifth cutover increment"). A sixth increment (2026-08-22) retired the **fourth legacy Activity** — the thin `AlbumListingActivity` Compose wrapper — by re-routing `LinkHandler`'s imgur/reddit-gallery album links to the in-app Compose `Album` route through the same deep-link mechanism (see "Legacy AlbumListingActivity retired (2026-08-22) — sixth cutover increment"). A seventh increment (2026-08-22) retired the **fifth legacy Activity** — the thin `CommentReplyActivity` Compose wrapper — by re-routing the legacy post/comment "reply" actions to the in-app Compose `CommentReply` route through the same deep-link mechanism (see "Legacy CommentReplyActivity retired (2026-08-22) — seventh cutover increment"). An eighth increment (2026-08-22) retired the **sixth legacy Activity** — the thin `RedditTermsActivity` Compose wrapper — by re-routing the "accept terms" error-resolution path and the Compose context's terms entry point to the in-app Compose `RedditTerms` route through the same deep-link mechanism (see "Legacy RedditTermsActivity retired (2026-08-22) — eighth cutover increment"). A ninth increment (2026-08-22) moved the **core content path** onto the Compose flow: subreddit post-listing and post comment-listing links now open the in-app Compose `PostList` / `CommentList` routes (which render the live-data `Real*` screens) instead of the legacy listing Activities, via two more deep-link routes (see "Post/comment-listing links re-routed to Compose (2026-08-22) — ninth cutover increment"). A tenth increment (2026-08-22) **generalized the in-app `PostList` route** to render any post listing — subreddits plus frontpage / popular / all and `u/<user>/submitted` (it previously fetched only `r/<subreddit>`, so the Main screen's "frontpage" item hit a 404 on `r/frontpage`) — and re-routed `LinkHandler`'s user-submitted post-listing links to that route (see "In-app PostList generalized + user-submitted links re-routed (2026-08-22) — tenth cutover increment"). An eleventh increment (2026-08-22) **generalized the in-app `CommentList` route** to render a user's comment listing (`u/<user>/comments`) in addition to a post's comments, which also fixed the in-app user-profile "Comments" card (it previously routed a comment listing through the post-list route) and re-routed `LinkHandler`'s user-comment links to that route (see "In-app CommentList generalized + user-comment links re-routed (2026-08-22) — eleventh cutover increment"). A twelfth increment (2026-08-22) **fixed the in-app `UserProfile` screen** — the Post/Comment karma cards now show the real `link_karma`/`comment_karma` (they were faked as `total/2`), the "Employee" badge is gated on `is_employee` (it was gated on `is_gold`), and the header now renders the user's real avatar via `fetchImage` (it was a placeholder icon) — and added a `user_profile` cold-start deep link so the in-app profile is reachable (see "In-app UserProfile screen fixed + user_profile deep link (2026-08-22) — twelfth cutover increment"). A thirteenth increment (2026-08-22) **completed the user profile** — the in-app `UserProfile` screen now carries the same actions the legacy `UserProfileDialog` offered (real block/unblock via `RedditAPI.blockUser`/`unblockUser`, account age, suspended/friend/you badges, send-message, and a more-info dialog), and `LinkHandler`'s user-profile links now open that route — so the legacy `UserProfileDialog` fragment (and its layout + a dead Compose stub) were retired, completing the user-profile leg of the migration (see "In-app user profile completed + legacy UserProfileDialog retired (2026-08-22) — thirteenth cutover increment"). A fourteenth increment (2026-08-22) **generalized the in-app post-listing route** — `PostListViewModel` now maps multireddits (`m/<name>` → `/me/m/<name>/`, `u/<user>/m/<name>` → that user's multireddit) and the title now keeps `u/`/`m/` paths, and `LinkHandler` re-routed the remaining pure-path post listings to the in-app `PostList` route (frontpage/all/popular by URL type, all five user listing types, and multireddits), so only the not-yet-modeled search/unknown listings still open the legacy `PostListingActivity` (see "In-app PostList generalized to multireddits + user listings (2026-08-22) — fourteenth cutover increment"). A fifteenth increment (2026-08-22) **completed the in-app post-listing route** — `PostList` now models **search** post listings (the last modeled listing type still on the legacy `PostListingActivity`): it carries a `searchQuery`, and `PostListViewModel` builds a `SearchPostListURL` (global, subreddit-restricted, or multireddit) with the screen title `Search: <q>` / `<location>: <q>`, and `LinkHandler`'s search post-listing links re-route to that route via the `post_listing` deep link (a new `EXTRA_POST_LISTING_SEARCH_QUERY` extra) — so only the not-yet-modeled `UNKNOWN_POST_LISTING_URL` still opens the legacy `PostListingActivity` (see "In-app PostList search listings modeled + re-routed (2026-08-22) — fifteenth cutover increment"). A sixteenth increment (2026-08-22) **retired the legacy listing stack** — with the in-app `PostList`/`CommentList`/`UserProfile` routes covering every modeled listing type (ninth–fifteenth increments) and `LinkHandler` no longer routing any deep link to the legacy listing Activities (the `UNKNOWN_*_LISTING_URL` arms were unreachable — `RedditURLParser.parse()` never returns them), the whole cluster was deleted: 24 source files (the `PostListingActivity`/`CommentListingActivity`/`MoreCommentsListingActivity` Activities, the manifest-dead legacy `MainActivity`, `RefreshableActivity`, the two listing fragments, the two listing controllers, and their views/adapters/request/action classes) plus a layout and three manifest entries; the live `PostSelectionListener` was relocated to a top-level interface, `RedditPreparedPost` dropped its (now orphaned) change-listener binding, the dead `pref_menus_comment_context_items` pref accessor was removed, and the five `postListing_*` back-navigation instrumented tests targeting the deleted `PostListingActivity` were dropped — the in-app Compose listing screens are now the only listing paths (see "Legacy listing stack retired (2026-08-22) — sixteenth cutover increment"). A seventeenth increment (2026-08-22) **pruned the orphaned listing-stack components** — the 16th's mass deletion left nine files with zero remaining references (the session-listing dialog + its adapter + `SessionChangeListener`, `CommentPropertiesDialog`, `PostListingHeader`, `SwipableItemView`, `CommentSubThreadView`, `LoadingView`, and `GroupedRecyclerViewItemLoadingSpinner`); a full-corpus sweep (all source sets + manifest + res) confirmed each unreferenced and they were deleted (see "Orphaned listing-stack components pruned (2026-08-22) — seventeenth cutover increment"). An eighteenth increment (2026-08-22) **pruned the six second-generation orphan classes** — `GroupedRecyclerViewItemView`, `SubredditItemViewHolder`, `VH3TextIcon`, `RRDHMAnimation`, `SwipeHistory`, and `LiveDHM`, whose only references were to the nine already-deleted classes (a delete-and-rescan-to-fixed-point sweep). A nineteenth increment (2026-08-22) **pruned the orphaned resources** — 36 layouts/drawables/colors/anim whose only consumers were the deleted legacy views, plus the `SubredditToolbar` ↔ `subreddit_header_toolbar` mutually-closed dead pair and the third-generation orphan `IndentView` they exposed. A twentieth increment (2026-08-22) **added the in-app Compose image viewer** (`ImageScreen`, a child route `Image(url)` on `Main`) for direct still-image URLs, re-routed from the legacy `ImageViewActivity`, which keeps video / album handling; direct .gif file URLs joined the Compose viewer in the twenty-first increment (rendered via the legacy GIFView/Movie path), leaving only API-resolved GIF hosts on the legacy activity; directly-fetchable albums (horizontal swipe pager) joined the Compose viewer in the twenty-second increment. Direct video file URLs and albums containing direct video files joined it in the twenty-third increment (played in the legacy ExoPlayerWrapperView). Post submission moved in-app in the twenty-fourth increment (Compose PostSubmit + PostSubmitViewModel; flair / Imgur upload deferred). The legacy post-submit stack was retired in the twenty-fifth increment (flair + Imgur upload ported; PostSubmitActivity / fragments / ImgurUploadActivity deleted).

## Build status

| Metric | Value (2026-08-21) |
|--------|-------------------|
| Current build errors | **0** |
| Baseline (2026-08-16) | 2,575 |
| Reduction | **−2,575 (100%)** |
| Source files (main) | 442 .kt, 0 .java (100% Kotlin) |
| Source files (test) | 19 .kt, 0 .java (`src/test`); 7 .kt, 0 .java (`src/androidTest`) |
| `assembleDebug` | ✅ BUILD SUCCESSFUL (39 MB debug APK) |
| `testDebugUnitTest` | ✅ 88 tests, 0 failures (19 suites) |
| `connectedDebugAndroidTest` (API 34) | ✅ 17/20 pass (the 5 legacy `postListing_*` back-navigation tests were retired with the listing stack); 3 `StartupBenchmark` tests fail on `pm grant` (pre-existing env issue, see below) |
| Emulator launch (API 34, `emulator_redreader`) | ✅ launches, renders, back + navigation into child routes, OAuth WebView, client-ID override (2026-08-21) |
| SDK levels | compileSdk 37 / targetSdk 37 / minSdk 23 |

No remaining errors — the top-20 table is retired. The final 160-error long tail (2026-08-20) was closed by the `postsubmit`/`streams` cluster fix, the `activities` cluster fix, the `adapters`/`RedditUser` fix, the `common` cluster + scaffolding prune, and the `reddit/` + `prepared/` + `url/` + long-tail fix (see build-repair units below).

## Phases

1. ✅ **Phase 1 — Baseline.** Captured 2,575 `compileDebugKotlin` errors as per-file JSON oracle.
2. ✅ **Phase 2 — Mechanical pass.** Fixed `val`↔`var`, `open` modifiers, property/function conversion mismatches.
3. ✅ **Phase 3 — API renames.** `newInstance`→`getNewInstance`, `putParcelable`→`getPutParcelable`, `newInstance`→`getNewInstance`, etc.
4. ✅ **Phase 4 — Family fixes (4a–4d).** Fixed systematic nullability families, including the Hilt-injected subscription managers.
5. ✅ **Phase 5 — Per-file cleanup.** Long-tail nullability/type errors, closed 2026-08-20 (160 → 0).
6. ✅ **Phase 6 — Green build.** 0 errors, `assembleDebug` builds the APK (2026-08-20).
7. ✅ **Phase 7 — Test sources.** All 16 Java test files (12 unit + 4 instrumented) converted to Kotlin (2026-08-20).
8. ✅ **Phase 8 — Verify.** `testDebugUnitTest` green: 88 tests, 0 failures (2026-08-20).

## Phase 4d — completed (closed 2026-08-17)

- `io/RequestResponseHandler` + `io/CacheDataSource` locked to the **faithful mixed model**: non-null generics except `timestampBound` + `timeCached` (nullable, per original Java). A/B-verified: naive full de-null rejected (+33 errors); faithful accepted (+3).
- `io/WritableObject.timestamp` de-nulled at the interface (root fix, 12 mismatches eliminated).
- `reddit/api/RedditAPIMultiredditListRequester` nested `Key` fully-qualified in its own supertype list (Kotlin rule).
- Both subscription managers: companion-level static `db` reconstructed (Hilt migration had dropped the lazy init) and listener/handler type args conformed.
- Committed as `a8594f35` (Phase 4d family) and `05d88d3` (two requesters).

## Phase 5 — faithful de-null root-cause unit (committed `67948b81`, 2026-08-17)

Root cause of the largest remaining per-file clusters (MainMenuFragment, SubredditToolbar, MainActivity, the 2 subscription managers): **the converter over-nulled entire base-type families** that the original Java declares non-null. Fixed at the interface level per the original Java:

- **`common/collections`** — `Stream`, `MapStream`, `MapStreamRethrowExceptions`, `CollectionStream` (map/collect/`mapRethrowExceptions` bounds), `WeakReferenceListManager`, `WeakReferenceListHashMapManager` (listener/operator signatures).
- **`common/Constants`** — `Reddit.DEFAULT_SUBREDDITS` de-nulled to `ArrayList<SubredditCanonicalId>` (the `null`-guard branch in init was converter over-nulling; the source array is all non-null literals).
- **`io/`** — `RawObjectDB` (all generics + method signatures), `WritableObject`, `UpdatedVersionListener` + `UpdatedVersionListenerNotifier`, `WritableHashSet`, `ThreadedRawObjectDB`, `WeakCache`, `PermanentCache`.
- **`reddit/`** — `RedditSubredditHistory`, `things/RedditSubreddit`, `things/SubredditCanonicalId` (Comparable/WritableObject bounds).
- **Consumers conformed** — `RedditSubredditSubscriptionManager`, `RedditMultiredditSubscriptionManager` (notifier + type args + companion `db` singleton), `RedditSubredditHistory` (`DEFAULT_SUBREDDITS` root fix).

### Two converter bugs found and fixed along the way

1. **`java.lang.annotation.Retention`/`Target` import shadowing** — the converter imported the Java annotation classes into a few files, shadowing Kotlin's auto-imported `kotlin.annotation.*` and producing "AnnotationRetention but RetentionPolicy expected" errors. Fixed in `WritableObject.kt`; remaining affected files: `MainMenuFragment`, `BezelSwipeOverlay`, `RedditURLParser` (+1).
2. **`RawObjectDB` self-syntax** — `super(...)` call left in an init block instead of the primary constructor (moved to `SQLiteOpenHelper(...)` delegation), and unqualified `Boolean.TYPE` (×3) now written `java.lang.Boolean.TYPE`.

## Build-repair units (this session, 2026-08-17) — 1,003 → 838

Six coherent, build-verified units closed the largest systemic error families:

1. **`41238721` — drop over-strict `protected` on handler/json overrides (23).** The converter emitted `protected override` for handler + json-wrap overrides whose base methods are public. Original Java had protected *base* methods (same-package access let `RedditAPI`'s same-package callers compile); Kotlin has no package visibility, so the converter left the base public but kept the overrides `protected` → "Cannot weaken access". Dropped `protected` from the overrides (`APIResponseHandler.onCallbackException/onFailure` in 6 files; `JsonValue.prettyPrint/getAtPathInternal` in 7 json files), keeping the base public and the same-package callers intact.
2. **`9590238e` — align `SubredditSubscriptionStateChangeListener` impls (14).** The de-null unit made the interface's manager param non-null (faithful to original Java), but the four class implementers (MainActivity, PostListingActivity, MainMenuFragment, SubredditToolbar) still carried the old over-nulled `?` param. De-nulled the override params (purely local; no external callers).
3. **`a6586ac1` — SettingsFragment leaf (46).** The single largest file cluster: `RedReader.packageInfo` visibility (was `private`, read cross-file), 3× nullable `context` → `requireActivity()`, 6 `findPreference` nullable-assign sites, `pref_cache_location`/`getCacheDirs` nullability, `EnumMap` null-enum/null-value de-null, missing `import android.content.DialogInterface`, and 2 `PrefsBackup.BackupDestination/BackupSource` SAM callbacks (Kotlin interfaces need `object :`, not the functional-literal syntax).
4. **`dbaf1c47` — de-null `GroupedRecyclerViewAdapter.Item` + `HeaderRecyclerAdapter` generics (38).** The converter over-nulled the `Item<VH : RecyclerView.ViewHolder?>` bound + `onCreateViewHolder`/`onBindViewHolder`/`viewType` params (original Java: `Item<VH extends RecyclerView.ViewHolder>`, non-null), which made all 8 concrete subclasses' `onBindViewHolder`/`onCreateViewHolder` "override nothing"; and made `Item.mCurrentlyHidden`/`mUniqueId`/`onBindViewHolderInner` `private` (Java same-file private access; Kotlin needs `internal`). De-nulled the base + storage + the 8 subclass type-args, and the same `VH` bound in `HeaderRecyclerAdapter` + its 2 subclasses.
5. **`5c47a32e` — restore `RedditOAuth` as an `object`, undoing the Hilt class conversion (21).** Commit `de80c548` ("convert RedditOAuth from companion object singleton to Hilt-injected class") was net-negative: it broke ~74 static-style `RedditOAuth.method(...)` call sites and 13 object-member imports (`import ...RedditOAuth.completeLogin` / `.needsRelogin` / `.fetchAccessTokenSynchronous` — valid only against an `object`, not a class), while providing no DI value (zero injection sites: no `@Inject` field, no `@Module`/`@Binds`, no constructor param). The original Java was a `public static` utility class (every method took an explicit `final Context` param), so the faithful Kotlin form is an `object`. Also the injected `context` field was dead weight — every method reading `context` declares its own `context: Context` param. Restored the object shape on the already-patched file (kept license header, lint suppressions, `RequestFailureType` import, de-nulled `onSuccess` body) and fixed the 7 in-file errors: `anyNeedRelogin`'s broken `getAnon()` placeholder (returned `RedditAccount`, used as `Boolean`) → faithful `accounts.any(this::needsRelogin)`; `loginAsynchronous`'s `getAnon()` placeholder → `RedditAccountManager.getInstance(context)`; `user.refreshToken.token` → `user.refreshToken!!.token` (PostField needs non-null String); 3× `FetchAccessTokenResult(...)` built with the sibling enum `FetchRefreshTokenResultStatus` → `FetchAccessTokenResultStatus`; plus the dropped `import ...account.RedditAccountManager`.
6. **`907eb77e` — drop 7 Java-style instance-member imports (7).** The converter carried over Java static imports of *instance* members (`RedditAccount.isAnonymous` ×2, `RedditAccount.equals` ×2, `RedditComment.subreddit`, `RedditPost.subreddit`, `RedditParsedPost.subreddit`) that Kotlin rejects ("functions and properties can only be imported from packages or objects"). The usage sites are plain member access (`user.isAnonymous`, `subreddit!!.title`) that resolves through the declared type, so the imports were dead and removed.

**Net: `overrides nothing` 58→38, `not abstract` 35→21, `cannot access` 26→13, `weaken access` 23→0, `Cannot import` (object-member) 13→0.** The adapter/Item family and the `RedditOAuth` singleton root causes are fully resolved; the remaining counts are the heterogeneous per-file long tail (RedditAPI, MainActivity, PostListingFragment, MainMenuListingManager, the URL classes, the image/view families).

## Build-repair units (2026-08-18) — 838 → 786

Two systemic fixes closed the largest remaining cross-file families, plus a script-consolidation cleanup:

1. **`79923a46` — de-null Json wrapper base classes to faithful `@NonNull` form.** The converter over-nulled the `jsonwrap/` base-class members (and their getters) that the original Java declares non-null, which cascaded "null passed to non-null param" errors into every `RedditThing`-derived subclass and reader. De-nulled the base-class fields + accessors to the faithful `@NonNull` form (per the original Java), which cleared the downstream call sites that had been forced to null-guard.
2. **`f130d8f8` — drop stray `import java.lang.annotation.Retention` (systemic) + `@IntDef` array-literal.** Two converter leftovers hit across files: (a) the Java annotation import shadowing Kotlin's auto-imported `kotlin.annotation.*` (the "AnnotationRetention but RetentionPolicy expected" family) was present beyond the single `WritableObject.kt` file fixed in the de-null unit — the remaining affected files were cleaned up here; and (b) `@IntDef` annotations emitted with a Java-style array-literal (`@IntDef({...})`), which Kotlin rejects — rewritten to the valid `@IntDef({ A, B, C })` form.
3. **`762c8892` — consolidate all build-fix scripts into `scripts/`.** The scattered scratch scripts (compile check, per-file error parsers, cluster analysis, the per-unit `fix_*.py` transforms, and the investigation one-offs) were gathered under the repo's `scripts/` folder so the tooling is versioned with the project.
4. **`cd722e32` — prune one-off conversion scripts; keep reusable tooling.** Of the 115 scripts consolidated, 107 were single-cycle investigation/fix leftovers (stale `read_*` line-range dumps, one-off greps pinned to baseline commit `1d35f61e`, `fix_*.py` transforms whose target state is already committed, the `plan/map/apply_overrides` de-null pipeline, `argmismatch.json`, committed `__pycache__`). Removed them; kept the 8 with repeatable function (`build_check`, `verify_unit`, `summarize_compile`, `parse_errors`, `analyze_clusters`, `scope_analysis`, `blast_radius`, `blast_radius2`); gitignored `__pycache__/` + `*.pyc`.

**Net (2026-08-18):** `java.lang.annotation.Retention` shadowing 0 across files, `@IntDef` array-literal form 0, Json wrapper base-null cascade resolved; build 838 → 786 across 167 files. The remaining counts are the heterogeneous per-file long tail (MainActivity, PostListingFragment, MainMenuListingManager, the URL classes, the image/view families).

## Build-repair units (2026-08-18, second batch) — 786 → 658

Five more faithful-de-null root-cause units closed the largest remaining cross-file families. Each de-nulled a converter over-nulled base type/param to its original-Java (881356f0) form, which cleared the downstream "overrides nothing" / "None of the following candidates" / type-argument-bounds errors that the over-nulling had seeded across many consumers.

1. **`022a5ac6` — de-null `RedditAccountManager` default-account accessors (786 → 730).** `defaultAccount` property, the `defaultAccountCache`-backed getter, and the `getDefaultAccount()` legacy accessor all read `RedditAccount?`, but the original Java declares `public synchronized RedditAccount getDefaultAccount()` and `setDefaultAccount(final RedditAccount)` non-null. The over-nulling forced null-handling at up to 58 call sites (activities, fragments, adapters, api, oauth) — the single largest cross-file error family. De-nulled the property (cache `!!` after the reload guard), setter param, and accessor.
2. **`3113dc83` — controller `setSession`/`setSort` → property assignment (730 → 716).** The original Java controllers' `setSession`/`getSession` bean pairs became Kotlin `var session` properties, and `setSort`/`getSort` became a `var sort` property on `PostListingController`. 12 call sites (MainActivity, PostListingActivity, CommentListingActivity) still used the Java-style `.setSession(...)` form, and 2 used `.setSort(order)` against the post controller. Rewrote the 12 to `session = x` and the 2 to `sort = order`. `CommentListingController`'s two overloaded `setSort()` functions are valid Kotlin and left untouched.
3. **`29a0b241` — de-null `SessionChangeListener.type` + `VH1Text.text` (716 → 701).** The `SessionChangeListener` callback `type` param was over-nulled to `SessionChangeType?` (original Java: non-null `final SessionChangeType type`), and the implementers disagreed (MainActivity/CommentListingActivity non-null, PostListingActivity nullable) → "overrides nothing". De-nulled the interface + all three implementers; de-nulled `SessionListAdapter.type` (original Java `final`) and asserted `SessionListDialog`'s `type!!` at the single adapter-construction site. Separately, `VH1Text.text` was over-nulled to `MaterialTextView?` (original Java `public final MaterialTextView text` non-null); de-nulled, clearing the three nullable-receiver errors in `SessionListAdapter`'s bind methods.
4. **`e2506438` — de-null `CacheRequestCallbacks.onDataStreamComplete.timestamp` (701 → 698).** The base `timestamp` param was over-nulled to `TimestampUTC?` and 11 of 15 override sites adopted nullable while 4 kept non-null (Kotlin override params must match the base exactly in both variance directions) → those 4 "overrides nothing". Original Java: unannotated `final TimestampUTC timestamp` (non-null by this codebase's convention), and both dispatch callers pass non-null (`CacheEntry.timestamp` is `public final TimestampUTC`; `CacheDownload` passes `TimestampUTC.now()`). De-nulled base + `CacheRequest.notifyDataStreamComplete` dispatcher + all 11 nullable overrides.
5. **`b7bbe73f` — de-null `HtmlRawElement`/`BodyElement` collection family (698 → 658).** The parsed-HTML tree's collection types across the whole `reddit/prepared/html` package were over-nulled: the `readFrom` children list, every subclass constructor's `children` param, and every `generate()`'s `destination` list read `ArrayList<HtmlRawElement?>` (some nullable-outer `ArrayList<HtmlRawElement?>?`) and `ArrayList<BodyElement?>`, while the original Java declares all `@NonNull ArrayList<HtmlRawElement>` / `@NonNull ArrayList<BodyElement>`. The invariant Kotlin ArrayList then rejected both directions (the nullable local failed the 8 non-null ctor calls; the non-null local failed the 17 nullable ctor params). De-nulled the `children` list, 30 subclass/intermediate `ArrayList<HtmlRawElement?>` params/fields, and the 21-file `ArrayList<BodyElement?>` destination family back to `@NonNull` form.

**Net (second batch):** build 786 → 658 across 141 files (−128, cumulative −1,917 / 74% from the 2,575 baseline). The default-account, controller-setter, `SessionChangeListener`, `onDataStreamComplete`, and `HtmlRawElement`-collection root causes are fully resolved; the remaining counts are the heterogeneous per-file long tail (CommentListingFragment, MainMenuListingManager, PostListingFragment, PostSubmitContentFragment, FeatureFlagHandler, the `reddit/url` classes, the image/video view families).

## Build-repair units (2026-08-18, third batch) — 658 → 636

Two more faithful-de-null root-cause units closed the `reddit/prepared` cache/data-flow and the render family:

1. **`eaa38711` — de-null `RedditSubredditManager` data flow + JSON/stream callback timestamp family (658 → 644).** The converter over-nulled the subreddit cache surface: `WeakCache<SubredditCanonicalId?, RedditSubreddit?, RRError?>`, `ThreadedRawObjectDB`, `RawObjectDB`, `UpdatedVersionListener`, `MutableCollection<RedditSubreddit?>` (original Java: all non-null `WeakCache<SubredditCanonicalId, RedditSubreddit, RRError>`), which violated the `V : WritableObject<K>` bound (the 11 `RedditSubredditManager.kt` errors). That de-null exposed the rest of the subreddit data flow as over-nulled too: `subscriptionAction`'s `subredditId` param + anonymous handler type-args, `RedditSubreddit.name` (a `@WritableField` the original declares non-null), the list-requester's `toWrite`/`timestamp`, and the `CacheRequestJSONParser.Listener.onJsonParsed` / `onDataStreamAvailable` / `notifyDataStreamAvailable` base `timestamp` param (original Java: all `final TimestampUTC timestamp` non-null; 0 of the ~15 override bodies null-check it). De-nulled the manager's cache/DB wrappers + the data-flow call sites (RedditAPI, PostListingFragment) + the callback timestamp family (19 files) to faithful form; kept the `getSubreddit`/`getSubreddits` listener param nullable (the original Java callers pass `null` there) and added `?: ""` to the `name` parcel read (matching the field default).
2. **`77a444a2` — de-null `RedditRenderableCommentListItem` render family (644 → 636).** The converter over-nulled the render family: the base interface's `getHeader`/`getAccessibilityHeader`/`getBody` had nullable `theme`/`changeDataManager` params and a nullable `View` return (original Java: non-null `final` params, non-null `View getBody`), `BaseBodyElement`'s `generateView` had a nullable `context` (original: non-null `final`), and the `HtmlRawElement`/`HtmlTextElement` `generateView` overrides had nullable `BaseActivity`/`theme`/`textColor`/`textSize` (original: non-null). The `RedditPreparedMessage` overrides carried the outlier nullable `getBody`. De-nulled the base + the `generateView` overrides and aligned `RedditPreparedMessage.getBody` to the faithful non-null `View` form.

**Net (third batch):** build 658 → 636 across 138 files (−22, cumulative −1,939 / 75% from the 2,575 baseline). The `reddit/prepared` subreddit cache/data-flow and the render family are fully resolved; the remaining counts are the heterogeneous per-file long tail (MainMenuListingManager 24, PostListingFragment 20, PostSubmitContentFragment 19, CommentListingFragment 19, FeatureFlagHandler 19, the `reddit/url` classes, the image/video view families).

### Build-repair units (2026-08-18, fourth batch — 636 → 500)

Continued the faithful-de-null root-cause strategy; five commits closed four more systemic root causes:

- **`51b65248` de-null `FingerTracker.FingerListener` callbacks + `mFingers` to faithful form.**
  The `FingerListener` base interface was over-nulled to `onFingerDown(Finger?)`/`onFingerUp(Finger?)` and `mFingers` to `Array<Finger?>` (`arrayOfNulls`); the original Java declares `void onFingerDown(Finger finger)` / `void onFingerUp(Finger finger)` (non-null) and `private final Finger[] mFingers`. De-nulled the base + the `mFingers` init; the two overrides that had kept non-null (`VideoGestureHandler`/`ImageViewDisplayListManager`) now resolve and the nullable ones still satisfy the base (contravariance).

- **`4fbae015` de-null core functional/`Optional` type family to faithful form** (largest unit of the batch).
  The converter over-nulled the central `common/` functional types — `FunctionOneArgWithReturn.Param?`, `FunctionOneArgNoReturn.Param?`, `Consumer.T?` (original Java: plain non-null type params) — and mangled Java method references into SAM lambdas with dangling type-variable annotations (`{ obj: Param? -> ... }` → "Unresolved reference 'Param'"). It also over-nulled every `Optional<X?>` / `GenericFactory<X?, T?>` type argument across ~38 files (original `Optional<E>` / `GenericFactory<E, T>` never had nullable type args; `mValue` is the only nullable member). De-nulled the 4 interfaces, stripped the dangling annotations (faithful method-reference form), and de-nulled all `Optional`/`GenericFactory` type args.

- **`6d8163b2` clean up last stragglers of the functional/`Optional` de-null.**
  Five follow-on fixes completing the unit: `General.ignoreIOException`'s `GenericFactory<E, IOException?>` type arg, `SerializeUtils.fromConstant`'s `.toTypedArray().length` (Kotlin arrays use `.size`), `RedditFlairChoice.fromJsonList`'s inner `ArrayList<RedditFlairChoice?>` + `Optional.empty/of<MutableList<RedditFlairChoice?>?>()`, and a dangling `E?` lambda annotation in `SubredditSearchQuickLinks`.

- **`07298f14` fix `PostListingURL` `order` shadowing + nullable override returns in the `reddit/url` listing classes.**
  The base `PostListingURL` declares `open val order: PostSort?` (from the Java `getOrder()`), but `SubredditPostListURL`/`MultiredditPostListURL` re-declared `order` as a plain constructor property *and* added a recursive `override val order get() = order` — two `order` properties collided ("Conflicting declarations" + every `order` use became "Overload resolution ambiguity"). The constructor property is now `override val order` (faithful: it *is* the override of the base open val) and the recursive getter is gone. Also de-nulled the overrides' `humanReadablePath(): String?` / `humanReadableName(...): String?` returns (base `RedditURL` declares them non-null `String`).

- **`d777d723` de-null string-set prefs accessors to faithful form.**
  `PrefsUtility.getStringSet` returned over-nulled `MutableSet<String>?` (original Java: non-null `Set<String>`), `SharedPrefsWrapper.getStringSet`/`Editor.putStringSet` used `MutableSet<String?>?` element types (original: `Set<String>`), and `FeatureFlagHandler`'s private `getStringSet` + `getAndSetFeatureFlag` params / `AppbarItemStrings.returnValue` followed suit. Also `featureFlag.id` (nested enum private `id`, inaccessible from the outer Kotlin class) → the existing `getId()`. `FeatureFlagHandler.kt` is now at 0 errors.

**Net (fourth batch):** build 636 → 500 across 125 files (−136, cumulative −2,075 / 81% from the 2,575 baseline). The `FingerTracker`, core functional/`Optional`, `reddit/url` listing, and string-set-prefs root causes are fully resolved; the remaining counts are the heterogeneous per-file long tail (MainMenuListingManager 23, CommentListingFragment 19, PostListingFragment 18, the image/video view families, PostSubmitContentFragment 13, MainMenuFragment 13, MainActivity 13).

## Build-repair units (2026-08-19) — 500 → 186

Twelve commits across the 2026-08-19 session cleared the entire `views` cluster, the `views/glview` + `views/imageview` families, the `reddit/prepared/markdown` subpackage, the `reddit/prepared/common` functional fixups, the `io` change-data wiring, and the `fragments` + `reddit/url` clusters. Build went 500 → 186 (cumulative −2,389 / 93% from the 2,575 baseline).

1. **`65b3401b` — de-null `UpdateNotifier` + `BaseActivity` base signatures to faithful form.** The converter over-nulled the `UpdateNotifier` interface (E type param, `addListener`/`removeListener` args, the internal `LinkedList<WeakReference<E>>`, and the abstract `notifyListener` — original Java: all non-null E), breaking `RedditAccountManager`'s `UpdateNotifier<RedditAccountChangeListener>` override. De-nulled the interface to faithful form. Also `BaseActivity.onActivityResult`'s permissions array de-nulled to `Array<String>`, and `RefreshableActivity`/`BaseActivity` `onSharedPreferenceChangedInner`'s prefs/key/changedKey params de-nulled (original Java non-null).
2. **`e2fe59db` — drop trailing parens at property-call sites (7).** The converter turned Java `isX()`/`getX()` getters into Kotlin `val` properties but left call sites invoking them as functions: `RedditCommentListItem.isComment`, `RedditFlairChoice.isEmpty`, `RRGLRenderable.isAnimating`, and `Optional.isPresent` are all `val` properties — the call sites read `item.isComment()` / `flair.isEmpty()` / `mScene!!.isAnimating()` / `file.isPresent()` and failed with "Expression of type Boolean cannot be invoked as a function". Removed the spurious parens at the seven affected call sites.
3. **`3fcfc2fb` — de-null MainMenu listing + subscription-list prefs accessors to faithful form.** `PrefsUtility.pref_pinned_subreddits` / `pref_blocked_subreddits` / `pref_subreddits_list` / `pref_menus_mainmenu_shortcutitems` were over-nulled (original Java: non-null `List<SubredditCanonicalId>` / `List<String>` / `EnumSet<MainMenuShortcutItems>`); `MainMenuListingManager.setSubreddits`/`setMultireddits` took `MutableCollection` (original: immutable `Collection<...>`); the `mMultiredditHeaderItem` field, the two `Collections.sort` type args, and the `setSubredditsError`/`setMultiredditsError` `ErrorView` params followed suit. De-nulled to faithful form, closing the MainMenuListingManager cluster.
4. **`82fbd74c` — restore `RedditChangeDataIO` to faithful static-singleton form + wiring.** A Hilt-conversion pass had botched `RedditChangeDataIO` into an orphaned `@ViewModelScoped` class: nothing in any DI module provided it, `runInitialReadInThisThread()`/`getInstance()` had zero callers, the `mContext` and dataFileLocation/dataFileWriteTmpLocation refs were dangling, and the static `notifyUpdateStatic()` entry point was dropped. Restored the original Java shape — private-constructor class with static `INSTANCE` singleton, `getInstance(context)`, and `notifyUpdateStatic()` (with the `STATIC_UPDATE_PENDING` latch) — so the non-Hilt `RedditChangeDataManager` can request a flush.
5. **`2da70eef` — restore `HtmlRawElementInlineErrorMessage` to faithful abstract-class form.** The original Java was `public abstract class HtmlRawElementInlineErrorMessage extends HtmlRawElement` with a private constructor and static `create`/`appendError` methods; the initial conversion collapsed it into an `object` with instance functions. Converted back to `abstract class` with a `companion object` holding the `create`/`appendError` functions so the type shape matches the original.
6. **`04015278` — fix `views/imageview` cluster (CoordinateHelper, MultiScaleTileManager, ImageViewDisplayListManager).** `CoordinateHelper`: the converter dropped `setScale()` (leaving only a raw `scale` property) and collapsed the no-arg `getPositionOffset()` into the result-out-param overload, and over-nulled `translateScreen()` — restored `setScale()` and de-nulled `translateScreen()` to match the original Java; offset callers now use the `positionOffset` property. `MultiScaleTileManager`: constructor (imageTileSource/thread/listener) de-nulled to non-null (the loader ctor they feed already requires non-null). `ImageViewDisplayListManager` conformed to the restored base signatures.
7. **`c92e063b` — fix `views/glview` renderable hierarchy (RRGLRenderable base + Scale/Translation/Blend).** The Java `isAdded()`/`isVisible()`/`isAnimating()` methods became Kotlin `val` properties but call sites in `RRGLRenderableGroup`/`RRGLRenderableTexturedQuad` still used the function form — converted to property access. `startRender()` on `RRGLRenderable` was over-nulled (`RRGLMatrixStack?`) though its body passes the stack straight to the non-null abstract `renderInternal()` — de-nulled to `RRGLMatrixStack`.
8. **`ef14da98` — fix `reddit/prepared/markdown` subpackage converter artifacts + over-nulled types.** `MarkdownParser`: `parse()` takes non-null `CharArray` (faithful to Java), lines built with `Array()` instead of `arrayOfNulls`, the missing no-op `else` branch for the EMPTY case in the inner type switch added, `outputParagraphs` is `ArrayList<MarkdownParagraph>` (Java held non-null). `MarkdownParagraph`: `type` non-null, `links` non-null `MutableList<Link>`, `Link.title`/`url` de-nulled (Java fields are plain), `val j` → `var j` in the URL loop (j is reassigned — the converter dropped the mutation), and when-branches compare against `' '.code`/`'('.code`/`')'.code` because Java tokens are ints (char-literal branches never matched). `MarkdownParagraphGroup`: `paragraph.raw` nullable for EMPTY paragraphs (restored), and the `CODE` branches' null-guard logic corrected.
9. **`b79a54d0` — fix `mapIfNotNull` call sites + `RedditParsedComment` flair scoping.** `UnaryOperator` declared as `fun interface` (so `UrlEncodedString::decoded`, now a property, can no longer be used as a SAM reference); `RedditPreparedMessage`/`NewMessageChecker` pass the decoded mapper as an explicit lambda at every `mapIfNotNull` call site. `RedditParsedComment.getFlairEmotes` takes `List<MaybeParseError<FlairEmoteData>>` (non-null list element, faithful to Java); inside the `CacheRequestCallbacks.runOnUiThread` runnable, the local `val flair` in the outer scope shadows the member — disambiguated with `this@RedditParsedComment.flair`.
10. **`56c34f66` — fix `views` cluster (comment/post/inbox item views, video, webview, liststatus).** `RedditCommentListItem.asComment()`/`asLoadMore()` de-nulled to non-null returns (the Java methods throw on a non-comment / non-load-more item, so they are total and non-null) — fixes the cascade of 'nullable receiver' and 'argument type mismatch' errors in `RedditCommentView`, `LoadMoreCommentsView`, `CommentListingRequest`, `CommentListingFragment`, and `FilteredCommentListingManager`. `FlingableItemView`/`RedditPostView`/`IndentView`/`ExoPlayerWrapperView`: the converter wrapped the TypedArray read in a `run { }` block — a local scope that cannot initialize the enclosing member `val` fields (rrIconFfLeft/Right/Tick, rrPostTitleCol/ReadCol, mLineBuffer, mTimeTextView/mSpeedTextView); unwrapped so the member fields initialize. The `RRChoreographer` singleton pattern was restored where the converter had inlined it, and the `mPost`/`mRequest` field usages conformed.
11. **`aba70762` — fix converter nullability drift in the `reddit/url` cluster.** Base `RedditURL.generateJsonUri()` declared non-null `Uri` though the Java base is an unannotated platform type and `OpaqueSharedURL` returns null — declared `Uri?` and asserted (`generateJsonUri()!!`) in the base `toString()`/`humanReadablePath()` which never observe null. `parseProbablePostListing`/`parseProbableCommentListing` fallbacks now pass `uri!!` to the `UnknownPostListURL`/`UnknownCommentListURL` constructors (Java passes a non-null `Uri`). `PostListingURL.after()`/`limit()` and `CommentListingURL.after()`/`limit()` declared to return nullable though every implementation returns a non-null instance — abstracts made non-null to match Java. `SearchPostListURL.order` shadowed the base `PostListingURL.order` without the `override` modifier — declared `override var order` (secondary constructors still assign it) so it overrides the base getter as the Java field did, and `when(order)` gained the `else -> {}` branch for statement exhaustiveness. `UserProfileURL.username` was `String?` though Java's field is `@NonNull` — de-nulled, `humanReadableName()` de-nulled (base returns `String`), and `parse()` builds `Array<String>` pathSegments (Java `String[]`). `UserCommentListingURL.parse()` likewise builds `Array<String>`; `PostCommentListingURL.deconstruct()` asserts the query parameter before `PostCommentSort.lookup()` (Java passes a non-null String to the non-null lookup); `PostCommentListingURL.humanReadableName()` returns `String` (base type).
12. **`921220c9` — fix converter nullability drift in the `fragments` cluster + comment-listing chain.** `PostListingFragment`: `mPostListingURL` is `@NonNull` in Java — asserted (`mPostListingURL!!`) where its `generateJsonUri()`/`after()`/as-cast results feed non-null parameters; the `subreddit` field is `@Nullable` — captured `this@PostListingFragment.subreddit` in the async Runnable so the smart-cast on the local survives (no concurrent-mutation smart cast on the mutable property); `listing.children` is `ArrayList<MaybeParseError<RedditThing>>`; `CacheManager.getInstance()` non-null; `controller.uri` non-null. `CommentListingFragment`: the constructor `urls` param and the `mAllUrls`/`mUrlsToDownload`/`mUser` fields are non-null finals in Java — de-nulled the chain (`ArrayList<RedditURL>` ctor param, `mUrlsToDownload = LinkedList(mAllUrls)`); `makeNextRequest` takes a non-null `Context`; the onSwipe/Runnable bodies reference `this@CommentListingFragment.post` so the guard's smart-cast applies; `onCommentClicked`'s `when` gained `else -> {}` for the `CommentAction` dispatch; `onCommentListingRequestPostDownloaded` passes the local `post` (same value just assigned to `this.post`) to the non-null parameter instead of the non-smart-castable property. `CommentListingRequest`: `mFragment`/`mCommentListingURL` are non-null finals (de-nulled in ctor); `topLevelComments` is `ArrayList<MaybeParseError<RedditThing>>`; `onThingDownloaded`'s `timestamp` non-null (caller passes a constructed `TimestampUTC`); `createCommentListingCacheRequest` asserts `mUrl.generateJsonUri()!!`. `RedditCommentListItem`: `mFragment`/`mActivity`/`mCommentListingUrl` are non-null finals — de-nulled both constructors. `CommentListingController`: `get(parent...)` parent non-null (Java `@NonNull`) and it constructs `listOfOne<RedditURL>(non-null)`. `MoreCommentsListingActivity`: `mUrls` is `ArrayList<RedditURL>` (Java `List<RedditURL>`). `UserPropertiesDialog`: `getTitle`'s `Objects.requireNonNull<RedditUser?>` explicit type argument made the result nullable (Java infers the non-null platform type) — dropped the explicit type arg and asserted `name!!`; the six `if (user.is_X)` reads of `@Nullable` `Boolean` fields became `user.is_X == true` (Java auto-unboxed after its own null check; Kotlin cannot smart-cast a property re-read). `ShareOrderDialog` + `ShareOrderAdapter`: `orderedAppList` is `MutableList<ResolveInfo>` (Java `List<ResolveInfo>`, adapter body already asserts items); `prioritizeTopApps` handles non-null elements; `pref_behaviour_sharing_dialog_data_get()`'s `String?` asserted before `split()`; `context!!` where the non-null `Context` is required. `WebViewFragment`: `mActivity` smart-cast sites assert (`mActivity!!`) — a mutable property that cannot smart-cast; `fullscreenViewFrame` is a non-null `FrameLayout` (Java `FrameLayout`); `html` asserted before `loadHtmlUTF8WithBaseURL` (Java non-null `String`); the redirect-loop comparison uses `url.equals(currentUrl)` (Java `String.equals(UriString)` is always false — preserved).

**Net (2026-08-19):** build 500 → 186 across 60+ files (−314, cumulative −2,389 / 93% from the 2,575 baseline). The `views` cluster, the `glview`/`imageview` families, the `markdown` subpackage, the `mapIfNotNull`/flair functional fixups, the `io` change-data wiring, the `fragments` cluster, and the `reddit/url` cluster are all at 0 errors. The remaining counts are the heterogeneous long tail (CacheManager 12, MainActivity 12, ImageViewActivity 12, RedditListingManager 8, then 2–4 each across the reddit mid-layer, common, work, cache, and activities clusters).

## Build-repair units (2026-08-20) — 186 → 160

One commit closed the `cache` cluster + the third-party `GifDecoder` (build verified 186 → 160):

1. **`5602e60e` — fix converter nullability/visibility drift in the `cache` cluster + `GifDecoder`.** `GifDecoder` (third-party, faithful to the original Java): the `gct`/`lct`/`act`/`prefix`/`suffix`/`pixelStack`/`pixels` fields are uninitialized Java `protected` array fields (default null) — the nullable vals the converter emitted are now explicitly initialized to `null` to match; the `GifFrame` nested class was `private static` in Java but the `protected frames` property exposes the type (a Kotlin compile error) — made the class package-visible; and two `val` locals the loop body mutates (the app buffer, the `i` counter) became `var`. `CacheDbManager`: `select()`/`readEntriesFromCursor()` returned `MutableList<CacheEntry?>` but the Java signatures are non-null `List<CacheEntry>` (the cursor reader only ever adds constructed `CacheEntry` instances) — de-nulled both return types + the internal `ArrayList`. `CacheEntry`: `session` was `UUID?` but the Java field is `public final UUID session`, always assigned from `UUID.fromString` — de-nulled; `mimetype` stays nullable (assigned from a nullable cursor read, consumers already guard). `CacheManager`: `getSessions()` took `UriString?` but the Java signature is `@NonNull final UriString url` — de-nulled; the `WritableCacheFile`/`ReadableCacheFile` inner `private constructor`s were inaccessible from the enclosing class's own call sites — `internal constructor` instead; `WritableCacheFile.init` referenced `preferredCacheLocation` via the inner class's implicit outer resolution — qualified `this@CacheManager.preferredCacheLocation`; `ReadableCacheFile.lookupMimetype()` passed `entry.mimetype` (`String?`) to non-null `Optional.of<String>` — asserted `entry.mimetype!!` (the Java caller treats it non-null after the `isPresent` guard). `PrioritisedDownloadQueue`: `add()` took `manager: CacheManager?` but the Java signature is non-null `final CacheManager manager` (and `CacheDownload`'s constructor requires it) — de-nulled; `nextRedditInQueue` was a nullable property though the Java getter loops until the set is non-empty (total, non-null return) — property made non-null with `next!!` at the return, and the `RedditQueueProcessor` inner class's `this.nextRedditInQueue` (resolving against the inner class) qualified with `this@PrioritisedDownloadQueue`; `CacheContentProvider.onCreate()` passed `getContext()` (`Context?`) to non-null `CacheManager.getInstance` — asserted `getContext()!!`.

**Net (2026-08-20, batch 1):** build 186 → 160 (−26, cumulative −2,415 / 94% from the 2,575 baseline). The `cache` cluster (CacheManager, CacheDbManager, CacheEntry, PrioritisedDownloadQueue, CacheContentProvider) and `GifDecoder` are at 0 errors; the remaining counts are the heterogeneous long tail (the `fragments/postsubmit` cluster, MainActivity, ImageViewActivity, RedditListingManager, RedditUser, then 2–5 each across the reddit mid-layer, common, work, activities, and adapters clusters).

## Build-repair units (2026-08-20) — 160 → 0

Six commits closed the remaining long tail (build verified at each step):

1. **`856e6cf1` — `fragments/postsubmit` cluster + `common/streams`.** `PostSubmitContentFragment`/`PostSubmitSubredditSelectionFragment`: nullability drift in the AndroidCommon/RedditAPI/CacheManager call sites + `Stream` usage. Root cause: the `common/streams` package (Stream/FilterStream/IteratorStream/CollectionStream/Predicate) had been over-nulled by the converter — de-nulled to the faithful Java (non-null) signatures, which also cleared the errors the two fragments pulled from it.
2. **`6eda9b1a` — `activities` cluster + listing controllers.** MainActivity, ImageViewActivity, CommentEdit/CommentListing/InboxListing/PostListing/ImgurUpload, ViewsBaseActivity: nullability/visibility drift; `PostListingController`/`CommentListingController` `uri` fields de-nulled; `MainActivityCompose` had a redundant `RedReaderTheme` wrapper (the wrapper activity already applies the Compose context theme) — removed.
3. **`0dd7b288` — listing-manager adapters + `RedditUser`.** `RedditListingManager`/`FilteredCommentListingManager`/`PostListingManager` constructor params de-nulled to faithful form; `RedditUser` fields; `SessionListDialog`/`SessionListAdapter` conformed.
4. **`bdb827c0` — `common/` cluster + scaffolding prune.** Alarms, CachedValue, GenericFactory, Void, TriggerableThreadGroup, EventListenerSet, MediaUtils, PrioritisedCachedThreadPool, SharedPrefsWrapper, PrefsBackup, FileUtils, FeatureFlagHandler, LinkHandler nullability/signature drift. Pruned the orphaned Phase-3 `work/` package (WorkManager scaffolding with no remaining references) and `di/NetworkModule.kt` (its `provideNetworkModule` wiring in `ApplicationModule` was removed with it).
5. **`4e094724` — `reddit/`, `prepared/`, `url/` + long tail.** Converter nullability/signature drift across the reddit mid-layer (RedditAPI, RedditPostListItem, PreparedPost, PostActions, SubredditDetails, html/ + prepared/ bodies, OKHTTPBackend, BodyElementTextSpanned, ReportDialog, …). The last 11 errors were **platform declaration clashes**: `val`/`var` properties whose generated accessors collided with the explicit legacy `fun getX()`/`fun setX()` accessors the converter had added — resolved with `@get:JvmName`/`@set:JvmName` (no call-site changes). Build reaches **0 errors**.
6. **`24f9c88f` — compileSdk 36 → 37.** `assembleDebug` then failed on a pre-existing infra issue (not a conversion error): Compose BOM `2026.08.00` resolves `compose-ui:1.12.0`, which requires `compileSdk ≥ 37`. Installed `platforms;android-37.1`, bumped `sdk-compile` to `"37"` (the catalog value is parsed with `.toInt()`, so a plain integer string — `"37.1"` would crash), kept `sdk-target = "36"`. `assembleDebug` → **BUILD SUCCESSFUL** (39 MB APK).

**Net (2026-08-20, batch 2):** build 160 → 0 (cumulative −2,575 / 100%). `src/main` is 100% Kotlin and green.

## Phase 7 + 8 — test sources converted and verified (2026-08-20)

Three commits converted all 16 Java test files and made the suite green:

1. **`84893dfb` — unit test source-set layout + Hilt/Robolectric wiring.** The 5 instrumented Compose tests (Main/Settings/Inbox/UserProfile/CommentListScreen) were misplaced in `src/test` — moved to `src/androidTest` (they use `createComposeRule`, androidTest-only). `PostListScreenTest` deleted (referenced a non-existent `PostListScreen`); `CommentRepositoryTest`/`PostRepositoryTest` deleted (placeholder `assertTrue(true)`). `PostListViewModelTest`: added the `isVideo`/`isCrosspost` constructor params. `hilt-android-testing` added to the catalog + `kspTest`/`testImplementation` wiring; `HiltIntegrationTest` got `@Config(application = HiltTestApplication)` (Robolectric instantiates the manifest Application, not Hilt's, so `HiltAndroidRule`'s `GeneratedComponentManager` check needs it); `MPDParserTest` pinned `@Config(sdk = 35)` (Robolectric 4.16 needs Java 21 for the default SDK-36 sandbox; toolchain is Java 17).
2. **`bead4cc1` — the 12 legacy Java unit tests → Kotlin.** `Optional.of`/`ofNullable` and `StringUtils.join` moved into a companion object during the conversion (no longer `@JvmStatic`), which broke every Java static call site. Kotlin conversion notes: `Optional.empty()`/`of()` need explicit type arguments (no inference from the assertion context); `isExpired`/`isPresent` are properties; `StringUtils.join` takes a `MutableCollection` (`mutableListOf`); `MemoryDataStream.getInputStream()` → `inputStream` property; byte `+=` → explicit `toByte()` cast; `EdgeToEdgeInsetsTest` wires `ComposePrefsSingleton` + a directly-constructed `RedditAccountManager` in `@Before` (Robolectric doesn't run `RedReader.onCreate`) and its scrim test now targets `PMSendActivity` (its original target, `ChangelogActivity`, is now a Compose wrapper whose insets are handled by the composition instead of the legacy `ViewsBaseActivity` manual-scrim path); `MarkdownTokenizerTest` `findCloseWellBracketed` char literals → `.code`.
3. **`59243c1d` — the 4 legacy Java instrumented tests → Kotlin + androidTest breakage.** BackNavigationUITest/BasicUITest/UITestReadSelfPost/UITestUtils converted (same API-drift reason). Also fixed pre-existing androidTest breakage from the Compose/Nav3 modernization that had left the source set unbuildable: `StartupBenchmark` called a `measureRepeated` signature that doesn't exist in benchmark-macro 1.3.3 and a non-existent `pressBack()` (now `device.pressKeyCode`/`Until.hasObject` with `iterations`+`compilationMode`); `CommentListScreenTest`/`SettingsScreenTest` were missing the `onNodeWithContentDescription` import.

**Net (2026-08-20):** `testDebugUnitTest` **BUILD SUCCESSFUL — 88 tests, 0 failures** (19 suites). `src/test` is 19 .kt / 0 .java; `src/androidTest` is 10 .kt / 0 .java. The repo contains **no Java files at all**.

## Runtime launch (2026-08-21) — first on-device run, two startup crashes fixed

The build and unit tests had been green since 2026-08-20, but neither runs the app process. The first real emulator launch (AVD `emulator_redreader`, API 34, KVM) exposed two **runtime** startup crashes that static compilation and Robolectric could not see. Both are fixed and verified on-device: the app process survives, `MainActivityCompose` renders the main screen, and the system back button works.

1. **`51d81655` — lazily resolve Hilt singletons from the legacy `getInstance` accessors.** First crash: `IllegalStateException: CacheManager not initialized by Hilt`, thrown from `CacheContentProvider.onCreate()`. ContentProviders are installed by `ActivityThread` during `handleBindApplication → installContentProviders`, which runs **before** `Application.onCreate()`. The Hilt singletons were only wired in `RedReader.onCreate()` via `setInstance`, so any `getInstance()` in that window (the cache provider, plus components started before the Application object exists) hit the not-initialized throw. The original Java `CacheManager.getInstance()` was a lazy constructor singleton; the Hilt migration had replaced it with a throw-on-null. Restored lazy behaviour in `CacheManager` **and** `RedditAccountManager`: when the static instance isn't wired yet, resolve the singleton through a Hilt entry point on the root `SingletonComponent` (widened the existing `RedReader.CacheManagerEntryPoint` to also expose `RedditAccountManager`). Hilt memoizes the root component (`ApplicationComponentManager` double-checked lock) and its providers (`DoubleCheck`), so this returns the *same* instance `RedReader.onCreate()` injects later — no "initialize twice". (Initial misdiagnosis — "Hilt manifest rewrite / `Hilt_RedReader` subclass not applied" — was disproven by inspecting the APK's dex: `RedReader extends Hilt_RedReader` is present; the bytecode transform *was* applied and the manifest correctly names `RedReader`.)
2. **`72589dfb` — provide a root `NavigationEventDispatcherOwner` for `NavDisplay`.** Second crash (after the Hilt fix): `IllegalStateException: No NavigationEventDispatcher was provided via LocalNavigationEventDispatcherOwner`, in `MainActivityCompose`. `NavDisplay` (navigation3-ui 1.0.1) installs `NavigationBackHandler → NavigationEventHandler`, which reads `LocalNavigationEventDispatcherOwner`; at RedReader's androidx versions that local defaults to `null` and the view-tree fallback is never attached, because `ComposeBaseActivity.setContentCompose` sets content via `ComposeView.setContent` directly (not activity-compose `setContent`, whose 1.10.1 `setOwners` also doesn't attach a navigation owner). The nav3-recipes reference only works because it pins activity-compose 1.13.0 + Navigation 3 1.2.0. Fix: `ComposeBaseActivity.setContentCompose` now wraps content in `CompositionLocalProvider(LocalNavigationEventDispatcherOwner.provides(remember { root no-input dispatcher }))` — satisfies `NavDisplay`'s owner lookup without adding a second back source. Since Navigation 3 1.0.x exposes no back API to the Activity, system back is routed into the stack the existing way: `MainActivityCompose` owns the `NavigationState` at activity scope (moved out of `AppNavGraph`, which now takes it as a parameter) and overrides `baseActivityOnBackPressed`/`baseActivityMustInterceptBack` to pop via the `Navigator` while `NavigationState.canGoBack()` is true, falling through to the default finish at the root.

**Net (2026-08-21):** app launches on the emulator, renders the Compose main screen (toolbar + frontpage/popular/all list), survives the "report previous crash" dialog from the pre-fix runs, and the system back button is wired. `testDebugUnitTest` still green (88 tests, 0 failures). The earlier "BLOCKER: app crashes on startup" note is resolved.

## Compose UI interactive (2026-08-21) — navigation fix, Hilt launcher, auth + config pipeline

Three commits took the Compose UI from "launches and renders" to "interactive end-to-end". All verified on the emulator (`emulator_redreader`, API 34):

1. **`22195c37` — fix the Navigation 3 frozen back stack.** Root cause of the "tapping frontpage does nothing" symptom: `NavigationState.backStack` (the list handed to `NavDisplay`) was a `by lazy` that copied the per-top-level stacks into a combined list **once**; routes pushed later never flowed into it, so `NavDisplay` rendered a frozen stack forever. The recipe's 1.2.0 form uses the stable `NavBackStack` directly, but RedReader is pinned to navigation3 1.0.1. Fix: `NavigationState` now exposes `activeBackStack` — the live `SnapshotStateList` for the current top-level route — and `AppNavGraph`/`AdaptiveNavigation` pass it as `NavDisplay(backStack = …)`. Verified: tapping a main-list row navigates to `r/<subreddit>` (the post list screen composes).
2. **`9dbd6446` — make `MainActivityCompose` a Hilt component holder.** Navigating into a child route crashed with `IllegalStateException: ViewModels can only be used with @AndroidEntryPoint-annotated Activity or Fragment` at `hiltViewModel()` in `RealPostListScreen` — the first `hiltViewModel()` call in the tree (the legacy UI never injected ViewModels into an Activity; it used the singleton `getInstance` accessors). Annotated `MainActivityCompose` with `@AndroidEntryPoint`; KSP generated `Hilt_MainActivityCompose` (the same superclass substitution the Hilt transform applies to `RedReader`). Verified: the post list screen composes and its `PostListViewModel` issues a real Reddit listing request (which fails cleanly with "must specify the Reddit client ID" — the documented self-compile requirement, not a code fault).
3. **`34e5eb85` — wire the Compose auth and client-ID config pipeline.** The Compose screens were unreachable by a signed-in user: the `OAuthLogin` route's `onOAuthComplete` was a TODO stub (a completed login discarded the callback URL), nothing navigated to `OAuthLogin`, and Compose Settings had no client-ID override field. Now: `AppNavGraph`'s OAuthLogin entry resolves the host activity and calls `RedditOAuth.completeLogin` (code → token exchange → account saved), mirroring the legacy `AccountListDialog` path; the Main entry observes `RedditAccountManager` (`addUpdateListener`) and passes the live username to `MainScreen`, which gained an account row ("Sign in to Reddit" → OAuth route; `u/<name>` when signed in); Compose Settings gained a `StringSetting` item type and a Network category with the "Reddit client ID override" field writing via the new `PrefsUtility.pref_reddit_client_id_override_set` (null/blank clears the entry — `putString(null)` is the `SharedPrefsWrapper`'s remove semantics; the wrapper's `Editor` has no `remove`). Verified on-device: the account row renders, tapping it loads Reddit's **real** OAuth login page in the WebView, and the override field renders in Settings → Network with Save.

Also on 2026-08-21 (repo hygiene + docs, all verified): `ee13abe8` moved 12 loose one-off conversion scripts into `scripts/` (history preserved as renames) and merged the stale root `build_check.sh`'s per-file filter into `scripts/build_check.sh`; `d7f9c88b` + `e579213e` bumped `targetSdk` 36 → 37 (aapt2 badging confirms `targetSdkVersion:'37'`; app still launches clean on the API-34 device); `87dee072` refreshed seven stale/incorrect AGENTS.md entries against the live tree.

**Net (2026-08-21, interactive):** the Compose UI is interactive end-to-end. Live content still requires a Reddit OAuth client ID + account — the pipeline is complete (sign-in row → OAuth WebView → `completeLogin` → account saved → `PostListViewModel` live fetch), gated only on the user's client ID (Settings → Network → client-ID override, or a build-injected `reddit_auth.txt` per CONTRIBUTING.md). `testDebugUnitTest` still green (88 tests, 0 failures).

## Instrumented tests green (2026-08-21) — `connectedDebugAndroidTest` verified on-device

The 12 Compose screen instrumented tests (Main/Settings/CommentList/Inbox/UserProfile) and the 9 surviving `BackNavigationUITest` cases were all failing on the first real-device run. Each failure class has a distinct root cause, all fixed:

1. **`5b955c62` — get the Compose instrumented-test suite green on-device.**
   - **Compose-test host resolution:** `createComposeRule()` launches a plain `ComponentActivity` to host `setContent`; with no matching declaration in the app package the intent resolves to the *test* process ("resolved to different process") and every Compose test fails. Declared `androidx.activity.ComponentActivity` in the app manifest (and dropped the now-redundant `ui-test-manifest` dependency).
   - **Hilt component-holder host:** screens that call `hiltViewModel()` (Inbox/UserProfile/CommentList) need an `@AndroidEntryPoint` host. An `@AndroidEntryPoint` declared in the **androidTest** source set is not part of the app APK's `SingletonComponent`, so its `GeneratedInjector` is never wired and `inject()` throws `ClassCastException`. Added `compose/ui/HiltTestHostActivity` in the **app (main)** source set so it joins the app's Hilt graph.
   - **`CommentListViewModel` was a real in-app crash:** it was a plain `ViewModel` with a `(Context, postId)` constructor, so `hiltViewModel()` could never construct it. Made it `@HiltViewModel` with `@Inject constructor(@ApplicationContext)` and moved the changing `postId` into a `fetchComments(postId)` call triggered by `RealCommentListScreen`'s `LaunchedEffect(postId)` (matching the post-list screen's pattern).
   - **Test-side fixes:** `CommentListScreenTest` content wrapped in `RRComposeContextTest` (provides `LocalComposeTheme`/`LocalComposePrefs`/`LocalLauncher` that the error/loading views consume); `MainScreenTest` clicks the settings `Icon` by content description; `SettingsScreenTest` scrolls the `LazyColumn` to reach the below-the-fold categories; `UserProfileScreenTest` accepts the loading indicator *or* the terminal error/Retry view (the anonymous fetch fails fast on the host, so the loading frame is transient).
2. **`f9bb95cd` — fix the htmlView WebView-history back bug the tests surfaced, and drop dead `MainActivity` UI tests.** `HtmlViewActivity` (a `ComposeBaseActivity`) never consumed system back to walk the WebView's own history — `ComposeBaseActivity` deliberately routes system back through `BaseActivity`'s `OnBackPressedCallback` (a Compose `BackHandler` there is a no-op, and its `canGoBack()`-as-state form would race the real WebView state), so back closed the activity immediately (`DESTROYED` instead of `RESUMED`). Fixed at the designed override point: `HtmlViewScreen` gained an `onWebViewCreated` callback (the top-bar back button now also walks history first), and `HtmlViewActivity` overrides `baseActivityOnBackPressed()` (consume the press with `WebView.goBack()` while `canGoBack()` is true — a synchronous read of the real WebView state) and `baseActivityMustInterceptBack()` (report current history for the predictive-back path). Also removed the instrumented tests that target the retired `MainActivity` (removed from the manifest in the Compose migration, so an unregistered activity can never launch): `BasicUITest`, `UITestReadSelfPost`, the orphaned `UITestUtils` helper, and the three `mainActivity_*` cases in `BackNavigationUITest`.

**`StartupBenchmark` (3 tests) — pre-existing environment failure, not a code fault.** `MacrobenchmarkRule` (benchmark-macro 1.3.3) auto-grants *all* of the app's runtime permissions; the app's `READ/WRITE_EXTERNAL_STORAGE` are declared `maxSdkVersion="28"`, so on the API-34 emulator `pm grant` fails ("Failed to grant permissions"). The rule has no constructor to pass an explicit permission set. These 3 fail identically before and after the Compose work.

**Net (2026-08-21, instrumented):** `connectedDebugAndroidTest` on `emulator-5554` (API 34) runs **25 tests — 21 pass, 1 skipped** (the API-36-only predictive-back case), **3 fail** (the pre-existing `StartupBenchmark` permission grants). All 12 Compose screen tests and all 9 surviving `BackNavigationUITest` cases (including the previously-failing `htmlView_withHistory_backNavigatesHistoryThenExits`) pass. `testDebugUnitTest` still green (88 tests, 0 failures).

## Compose Settings — About items wired (2026-08-21) — first Compose-migration cutover

The Compose `SettingsScreen` is the primary settings UI reached from the main screen (the settings gear), but its **About** category was still all TODO stubs. The cutover survey first established what *isn't* a safe cutover: every manifest Activity is reachable (the Compose flow reaches the legacy stack through `RRComposeContext`'s `LocalLauncher` escape hatch, deep links reach `LinkDispatchActivity`, and legacy callers still `startActivity` each other — e.g. `RedditTermsActivity` → `MainActivity`), so there is no dead Activity to retire wholesale. The settings flow itself can't be cut over yet: the legacy `SettingsFragment` covers ~240 preferences (the Compose screen has ~18), and the Compose flow's own `Dest.Settings` launcher still opens that legacy `SettingsActivity`. So the first increment completes a category inside the Compose screen where the replacement is already the primary UI:

- **`SettingsScreen` About items are now real.** `SettingsScreen` gained an `onNavigateToChangelog` callback (threaded through `SettingsContent` → the plain `getSettingsCategories(context, ...)` builder, since category construction is not composable and can't read `LocalContext`). Wired: **Changelog** → `navigator.navigate(Changelog)` (the in-app Compose Changelog route, replacing the legacy `ChangelogActivity` wrapper for this entry point); **License** → `HtmlViewActivity.showAsset(context, "license.html")` (the existing asset, same helper the legacy `SettingsFragment` uses); **GitHub** → `ACTION_VIEW` to the project's GitHub page (guarded by `runCatching`).
- **Call sites updated:** `AppNavigation` + `AdaptiveNavigation` pass `navigator.navigate(Changelog)`; `SettingsScreenTest`'s three call sites pass a no-op callback.
- **On-device verified (2026-08-21):** all four About rows render (Version "RedReader 1.26", Changelog, License, GitHub); tapping **Changelog** navigates to the in-app Compose Changelog screen (release notes for 1.26 render, focus stays on `MainActivityCompose`) and system back returns to Settings; tapping **License** opens `HtmlViewActivity` with the license document. `testDebugUnitTest` green (88/0) and the 5 Compose screen instrumented-test classes re-run green on `emulator-5554`.

## Compose inbox — real Reddit fetch + reachability (2026-08-21) — second cutover increment

The Compose inbox flow was a dead end: `InboxViewModel.loadInbox()` returned a hardcoded empty list for anyone who "had an account" (anon included), and nothing in the app could navigate to the `Inbox` route, so even the stub was unreachable. Both gaps closed, using the established `PostListViewModel` fetch pattern:

- **`InboxViewModel.loadInbox()` now fetches the real inbox** from `/message/inbox.json?mark=true&limit=100` (the same URL and `mark=true` server-side read-marking the legacy `InboxListingActivity` uses) via `CacheRequest` + `CacheManager.makeRequest` + `decodeRedditThingFromStream`, with `Priority.API_INBOX_LIST` / `FileType.INBOX_LIST` / `DownloadStrategyIfNotCached`. The listing's children are mapped to `InboxItem` by `toInboxItem()` (a `RedditThing.Message` → `MESSAGE`; a `RedditThing.Comment` → `COMMENT_REPLY`/`POST_REPLY` by `link_id` presence; unknown kinds dropped). Anonymous users (blank username, e.g. the auto-seeded `anon` account) get the deterministic "Sign in to view your inbox" error state instead of a fake empty list.
- **`markAsRead` / `markAllAsRead` now update local state** (recompute `unreadCount`), matching the legacy behaviour — the server-side mark already happens on fetch, and the legacy app had no per-item mark-as-read endpoint (it re-fetched).
- **The inbox is now reachable:** `MainScreen` gained an `onNavigateToInbox` callback and a "Messages" list item; `AppNavigation` wires it to `navigator.navigate(Inbox)`. `InboxScreen`'s top-bar "mark all as read" button now calls the ViewModel's real `markAllAsRead()` (the param got a `viewModel.markAllAsRead()` default, and the two navigation call sites dropped their dead TODO stubs).
- **Tests:** `InboxScreenTest.inboxScreen_displaysEmptyState` → `displaysContentArea` (anonymous on the test host now resolves to the terminal sign-in error, so it asserts on either terminal rendering via `onAllNodesWithText(...).fetchSemanticsNodes().isNotEmpty()`).
- **On-device verified (2026-08-21):** the main screen shows the "Messages" row; tapping it navigates to the Compose Inbox screen, which renders the real anonymous flow ("Sign in to view your inbox" + Retry) — i.e. the new fetch path executes live, and system back returns to the main screen. All 5 Compose screen instrumented-test classes re-run green on `emulator-5554`; `testDebugUnitTest` green (88/0).

## Legacy inbox activity retired (2026-08-21) — third cutover increment

With the Compose inbox now fetching real data and reachable, the legacy `InboxListingActivity` became the first Activity with a complete retirement path: every remaining caller could be re-routed to the Compose inbox, and its two data-shaping dependencies were used by *only* it.

- **New-message notification re-routed.** `NewMessageChecker`'s notification content intent now targets `MainActivityCompose` with a cold-start deep-link extra (`EXTRA_DEEP_LINK` = `"inbox"`). Because `MainActivityCompose` uses the standard launch mode, every notification tap creates a fresh instance, so the extra is handled in `onCreate` (guarded on `savedInstanceState == null`).
- **Cold-start deep-link support.** `NavigationState` gained `navigateTo(root, child)` (switch to the top-level route, reset its stack to the base, push the child); `MainActivityCompose` applies `deepLinkRoute(...)` in `onCreate` — `"inbox"` lands on `Main` + `Inbox`. Unknown routes fall through to the default main screen.
- **Legacy main-menu inbox items re-routed.** `MainActivity`'s inbox / sent-messages / modmail menu actions now all open the Compose inbox via the same deep-link (the Compose inbox models the unified inbox only; sent/modmail are not yet modeled).
- **Retired files (4).** `InboxListingActivity.kt` (511 lines), its exclusive dependencies `RedditPreparedMessage.kt` (the message data-shaper, which also carried the `InboxType` enum) and `RedditRenderableInboxItem.kt` (the inbox-item interface), and the inbox view-holder `RedditInboxItemView.kt`. `RedditRenderableComment` dropped the inbox interface from its supertypes (it now implements `RedditRenderableCommentListItem` directly) and the two inbox-click overrides + their dead imports. The `InboxListingActivity` manifest entry was removed.
- **On-device verified (2026-08-21):** launching `MainActivityCompose` with the `"inbox"` deep-link extra opens the Compose Inbox directly (rendering the real anonymous "Sign in to view your inbox" flow) and system back returns to the main screen. `compileDebugKotlin`/`compileDebugAndroidTestKotlin` green; `testDebugUnitTest` green (88/0); all 5 Compose screen instrumented-test classes re-run green on `emulator-5554`.

## Legacy ChangelogActivity retired (2026-08-21) — fourth cutover increment

`ChangelogActivity` was the thinnest legacy Activity left: a 36-line `ComposeBaseActivity` that rendered `ChangelogScreen` — the *same* composable the in-app Compose route already shows — with `finish()` as its back action. Its only caller was the legacy `SettingsFragment`'s changelog preference. With the cold-start deep-link mechanism already in place from the inbox cutover, retiring it was a pure re-route:

- **Legacy settings changelog link re-routed.** `SettingsFragment`'s changelog preference now targets `MainActivityCompose` with a `"changelog"` deep-link extra.
- **Changelog deep link.** `MainActivityCompose.deepLinkRoute()` handles `DEEP_LINK_CHANGELOG` via `NavigationState.navigateTo(Settings, Changelog)`, so the changelog opens *under the Settings top level* — meaning system back returns to the Compose settings screen (matching how the in-app settings flow reaches it).
- **Retired file (1).** `ChangelogActivity.kt` deleted; its manifest entry removed; the stale unit-test comment in `EdgeToEdgeInsetsTest` that referenced it was refreshed to a generic "Compose activities" note.
- **On-device verified (2026-08-21):** launching `MainActivityCompose` with the `"changelog"` deep-link extra opens the Compose Changelog screen (release notes for 1.26 render) and system back returns to the Compose **Settings** screen. `compileDebugKotlin` green; `testDebugUnitTest` green (88/0); the 5 Compose screen instrumented-test classes re-run green on `emulator-5554`.

## Legacy SubredditSearchActivity retired (2026-08-21) — fifth cutover increment

`SubredditSearchActivity` was the thinnest legacy Activity left (43 lines) — a `ComposeBaseActivity` wrapper around `SubredditSearchScreen`, the *same* composable the in-app Compose `SubredditSearch` route already shows. It was in fact a **worse** implementation: its `onSubredditSelected` was a TODO stub that just `finish()`ed, whereas the in-app route navigates to `PostList(subreddit)` using the real `@HiltViewModel` + `SubredditRepository` search fetch. Its only live caller was the legacy `MainActivity`'s "find subreddit" menu action, so retiring it was a single re-route — and it fixed a dead-end (selecting a subreddit in the legacy flow went nowhere):

- **Legacy main-menu search item re-routed.** `MainActivity`'s `MENU_MENU_ACTION_FIND_SUBREDDIT` now targets `MainActivityCompose` with a `"search"` deep-link extra.
- **Search deep link.** `MainActivityCompose.deepLinkRoute()` handles `DEEP_LINK_SEARCH` via `NavigationState.navigateTo(Main, SubredditSearch)`, so the Compose search screen opens under the Main top level (back returns to the main screen) and a selected subreddit navigates to `PostList(subreddit)`.
- **Retired file (1).** `SubredditSearchActivity.kt` deleted; its manifest entry removed.
- **On-device verified (2026-08-21):** launching `MainActivityCompose` with the `"search"` deep-link extra opens the Compose subreddit search screen ("Search Subreddits" + the "Type to search subreddits" prompt) and system back returns to the main screen. `compileDebugKotlin` green; `testDebugUnitTest` green (88/0); the 5 Compose screen instrumented-test classes re-run green on `emulator-5554`.

## Legacy AlbumListingActivity retired (2026-08-22) — sixth cutover increment

`AlbumListingActivity` was the cleanest of the remaining thin wrappers: a 57-line `ComposeBaseActivity` around `AlbumScreen` — the *same* composable the in-app Compose route shows — with no exclusive data dependencies. Its only live caller was `LinkHandler`'s `AlbumViewMode.INTERNAL_LIST` branch (the imgur / reddit-gallery album links), which previously launched the legacy activity with the album URL as the intent data + a `"post"` extra.

- **Album link handling re-routed.** `LinkHandler`'s album branch now targets `MainActivityCompose` with an `"album"` deep-link extra plus the album URL in a second extra (`EXTRA_ALBUM_URL`), instead of `AlbumListingActivity`.
- **Album route added.** `Screens.kt` gains the `Album(url)` NavKey (16th route) and `AppNavigation.kt` wires `entry<Album>` to the existing, already-functional `AlbumScreen` (grid/list/cards modes, album fetch, per-mode settings).
- **Album deep link.** `MainActivityCompose`'s deep-link handler gains `DEEP_LINK_ALBUM`, landing on `Main` + `Album(url)` — so the album opens under the Main top level and system back returns to the main screen (the fourth cold-start deep-link route: `inbox` / `changelog` / `search` / `album`).
- **Retired file (1).** `AlbumListingActivity.kt` deleted; its manifest entry removed.
- **On-device verified (2026-08-22):** launching `MainActivityCompose` with the `"album"` deep-link extra (a nonexistent imgur URL) cold-starts the activity, renders the Compose `AlbumScreen` — the "Not Found (404)" card is `AlbumScreen`'s own `RRErrorView`, proving the route — and system back returns to the main screen. `compileDebugKotlin` green; `testDebugUnitTest` green (88/0); full `connectedDebugAndroidTest` re-run green (21/25 pass, 1 skip, 3 pre-existing `StartupBenchmark` env failures).

## Legacy CommentReplyActivity retired (2026-08-22) — seventh cutover increment

`CommentReplyActivity` was the last of the thin Compose wrappers with a complete retirement path: a 55-line `ComposeBaseActivity` around `CommentReplyScreen` — the *same* composable the in-app Compose `CommentReply` route already shows. Its `onSubmit` was a TODO stub (matching the in-app route's, so re-routing caused no functional change), and the legacy activity ignored its own `PARENT_MARKDOWN_KEY` extra (it only read `PARENT_ID_AND_TYPE_KEY`). Its two live callers — `RedditAPICommentAction`'s `REPLY` branch and `RedditPostActions`' `Action.REPLY` branch — each launched it with the parent's `idAndType`, so retiring it was two re-routes.

- **Post/comment reply actions re-routed.** Both callers now target `MainActivityCompose` with a `"comment_reply"` deep-link extra plus the parent's `idAndType` string (a `String`, where the legacy code passed a `Parcelable` that `getStringExtra` never retrieved — a latent bug the re-route also fixed).
- **CommentReply deep link.** `MainActivityCompose`'s deep-link handler gains `DEEP_LINK_COMMENT_REPLY`, landing on `Main` + `CommentReply(postId, commentId)`. A `parseCommentReplyIds` helper splits the id-and-type: `"t3_<id>"` (a post) → that post id + null comment id; `"t1_<postId>_<commentId>"` (a comment) → `"t3_<postId>"` + the comment id, since Reddit comment ids nest under the post id (the fifth cold-start deep-link route: `inbox` / `changelog` / `search` / `album` / `comment_reply`).
- **Retired file (1).** `CommentReplyActivity.kt` deleted; its manifest entry removed.
- **On-device verified (2026-08-22):** launching `MainActivityCompose` with the `"comment_reply"` deep-link extra and a post id (`t3_abc`) renders the Compose `CommentReplyScreen` titled **"Reply to Post"** (back arrow + send icon + "Write your reply…" field); a comment id (`t1_abcxyz_ghij`) renders **"Reply to Comment"**; system back returns to the main screen. `compileDebugKotlin` green; `testDebugUnitTest` green (88/0); full `connectedDebugAndroidTest` re-run green (21/25 pass, 1 skip, 3 pre-existing `StartupBenchmark` env failures).

## Legacy RedditTermsActivity retired (2026-08-22) — eighth cutover increment

`RedditTermsActivity` was the last thin Compose wrapper around a screen that already has an in-app Compose route (`RedditTerms`): a 57-line `ComposeBaseActivity` around `RedditTermsScreen` — the *same* composable the in-app `entry<RedditTerms>` already shows. It accepted a `launchMainOnClose` flag; its only live callers (`RRComposeContext`'s `Dest.RedditTerms` and `ErrorView`'s `ACCEPT_REDDIT_TERMS` resolution) both passed `false`, and its only `true` caller was the first-launch terms gate in the legacy `MainActivity.onCreate` — which is **dead code**, since the legacy `MainActivity` is no longer in the manifest (`MainActivityCompose` is the sole launcher) and nothing else starts it.

- **Accept-terms path re-routed.** `ErrorView`'s `ACCEPT_REDDIT_TERMS` resolution and `RRComposeContext`'s `Dest.RedditTerms` now target `MainActivityCompose` with a `"terms"` deep-link extra (the sixth cold-start deep-link route: `inbox` / `changelog` / `search` / `album` / `comment_reply` / `terms`), landing on `Settings` + `RedditTerms`. The in-app route renders the identical `RedditTermsScreen` with `launchMainOnClose=false` (its default), so the live behaviour is unchanged.
- **Dead first-launch gate removed.** The `launch(this, true)` terms gate in the legacy `MainActivity.onCreate` (and its now-unused import) was deleted; it could never run on the current launcher.
- **Retired file (1).** `RedditTermsActivity.kt` deleted; its manifest entry removed.
- **On-device verified (2026-08-22):** launching `MainActivityCompose` with the `"terms"` deep-link extra cold-starts the activity and renders the Compose `RedditTermsScreen` (title "Reddit User Agreement" with the View User Agreement / Accept & Continue / Decline buttons); system back returns to the Settings screen. `compileDebugKotlin` green; `testDebugUnitTest` green (88/0).

## Post/comment-listing links re-routed to Compose (2026-08-22) — ninth cutover increment

The first main-phase increment moved the **core content path** (subreddit post listings and post comment listings) from the legacy view-based `PostListingActivity`/`CommentListingActivity` onto the in-app Compose routes, which already render the live-data `Real*` screens backed by Hilt ViewModels. This is a re-route of `LinkHandler`'s dispatch, not an Activity retirement — the two legacy Activities are still needed for the listing types the Compose routes don't cover yet (multireddit/user/search post listings, user/unknown comment listings).

- **Subreddit post-listing links.** `LinkHandler`'s `SUBREDDIT_POST_LISTING_URL` arm now extracts the subreddit from the `SubredditPostListURL` and, when present, opens `MainActivityCompose` with a `"post_listing"` deep-link extra (the seventh cold-start deep-link route) + the subreddit in `EXTRA_POST_LISTING_SUBREDDIT`, landing on `Main` + `PostList(subreddit)` — the in-app `RealPostListScreen` (`PostListViewModel` builds `/r/<subreddit>.json`). Frontpage/all/popular listings (no subreddit) and the multireddit/user/search/unknown types still open the legacy `PostListingActivity`.
- **Post comment-listing links.** The `POST_COMMENT_LISTING_URL` arm extracts the post id from the `PostCommentListingURL` and, when present, opens `MainActivityCompose` with a `"comment_listing"` deep-link extra (the eighth route) + the post id in `EXTRA_COMMENT_LISTING_POST_ID`, landing on `Main` + `CommentList(postId)` — the in-app `RealCommentListScreen` (`CommentListViewModel` via `PostCommentListingURL.forPostId`). User/unknown comment listings still open the legacy `CommentListingActivity`.
- **On-device verified (2026-08-22):** launching `MainActivityCompose` with the `"post_listing"` deep-link extra (subreddit `test`) renders the Compose `PostList` screen titled **`r/test`** (showing the client-ID error, as expected without a Reddit client ID); the `"comment_listing"` extra (post id `12345`) renders the Compose `CommentList` screen titled **"Comments"**; system back returns to the main screen in both cases. `compileDebugKotlin` green; `testDebugUnitTest` green (88/0).

## In-app PostList generalized + user-submitted links re-routed (2026-08-22) — tenth cutover increment

The in-app `PostList` route now renders **any post listing**, not just subreddits — and the Main screen's "frontpage" item, which previously 404'd, is fixed. `PostListViewModel`'s listing fetch was generalized from the hardcoded `r/<subreddit>/` URL to a path-driven mapping (empty/`frontpage` → root `/`, `popular` → `/r/popular/`, `all` → `/r/all/`, `u/...` → `/u/...`, anything else → `/r/<path>/`), and the screen title is now derived from the listing path (frontpage / popular / all / `u/<user>/submitted` / `r/<subreddit>`) instead of the hardcoded `r/$subreddit`.

- **Frontpage 404 fixed.** The Main screen passes the literal strings `frontpage` / `popular` / `all` to `PostList`; the old ViewModel built `r/frontpage/`, `r/popular/`, `r/all/` — `r/frontpage` doesn't exist, so the frontpage item 404'd. The generalized mapping sends them to the real Reddit root/popular/all listings, and the parser resolves all of them (`FRONTPAGE` / `POPULAR` / `ALL` types).
- **User-submitted links re-routed.** `LinkHandler`'s `USER_POST_LISTING_URL` arm is split out: `u/<user>/submitted` links (the anonymous `SUBMITTED` type, no session needed) now open `MainActivityCompose` with the `post_listing` deep link + listing path `u/<user>/submitted`. Saved/hidden/voted user listings (which need that user's OAuth session) and the multireddit/search/unknown arms still open the legacy `PostListingActivity` — those need extra URL handling in the in-app ViewModel.
- **On-device verified (2026-08-22):** the `post_listing` deep link renders the Compose `PostList` screen with the correct title for each variant — **`frontpage`**, **`popular`**, **`u/testuser/submitted`**, and **`r/test`** (regression check) — all reaching the client-ID error state (expected without a Reddit client ID), which is reached *after* the listing URL parses successfully. `compileDebugKotlin` green; `testDebugUnitTest` green (88/0).

## In-app CommentList generalized + user-comment links re-routed (2026-08-22) — eleventh cutover increment

The in-app `CommentList` route now renders a **user's comment listing** in addition to a post's comments — and the in-app user-profile "Comments" card, which previously routed a comment listing through the post-list route (a pre-existing stub that could never render), now navigates to the `CommentList` route with the user's comment listing. `CommentListViewModel`'s fetch was generalized from the hardcoded `PostCommentListingURL.forPostId(postId)` to a path-driven mapping (a bare post id → `/comments/<post-id>/`, a `u/<user>/comments` path → `/u/<user>/comments/`), and the screen title is derived from the path (a post's comments → "Comments"; a user's → `u/<user>/comments`).

- **Comment-listing fetch generalized.** `CommentListViewModel.fetchComments(listingPath)` maps the path to the matching Reddit comment-listing URL via `RedditURLParser.parseProbableCommentListing` (a `UserCommentListingURL` for the user path, a `PostCommentListingURL` for the post path — both pass the `is CommentListingURL` guard). The `Single`-listing response path (a plain comment listing with no post header) was already handled, so a user's comment listing renders with no post-header card.
- **User-profile "Comments" card fixed.** The in-app `UserProfile` entry's `onNavigateToComments` now navigates to `CommentList("u/<user>/comments")` instead of `PostList("u/<user>/comments")` — the latter is a post-list route that cannot render a comment listing, so the card was a dead end.
- **User-comment links re-routed.** `LinkHandler`'s `USER_COMMENT_LISTING_URL` arm is split out: `u/<user>/comments` links now open `MainActivityCompose` with the `comment_listing` deep link + listing path `u/<user>/comments`. Unknown comment listings still open the legacy `CommentListingActivity`.
- **On-device verified (2026-08-22):** the `comment_listing` deep link renders the Compose `CommentList` screen with the correct title for each variant — **"Comments"** (post id `12345`) and **`u/testuser/comments`** (user path) — both reaching the client-ID error state (expected without a Reddit client ID), which is reached *after* the comment-listing URL parses successfully. `compileDebugKotlin` green; `testDebugUnitTest` green (88/0).

## In-app UserProfile screen fixed + user_profile deep link (2026-08-22) — twelfth cutover increment

The in-app `UserProfileScreen` (reachable via author taps in the post list) shipped with three bugs that this increment fixes, and a `user_profile` cold-start deep link was added so the in-app profile is reachable for on-device verification (and is the entry point the user-profile link re-route — the final migration target — will use).

- **Faked karma split.** `KarmaSummary` computed "Post" = `karma/2` and "Comment" = `karma - karma/2` — it literally halved the total instead of using the real per-category karma the `UserProfileViewModel` already fetched from `about.json` (`link_karma` / `comment_karma`). Now the `Ready` state carries `linkKarma` / `commentKarma` and the three Karma cards show the real Total / Post / Comment values.
- **Broken "Employee" badge.** The badge was gated on `isGold` (a copy-paste of the Gold chip) with a Star icon. Now it's gated on the real `is_employee` field (added to the `Ready` state) with a `Badge` icon.
- **Placeholder avatar.** `UserHeader` drew a static `Person` icon and ignored `iconUrl`. Now a `UserAvatar` composable loads the user's real avatar via the existing `NetWrapper.fetchImage` (cache + scale + anonymous account), falling back to the placeholder icon when there's no avatar URL or the load fails.
- **`user_profile` deep link added.** A ninth cold-start deep-link route: `EXTRA_USER_PROFILE_USERNAME` → `Main` + `UserProfile(username)`. This makes the in-app profile reachable for on-device verification and is the entry point the user-profile link re-route (the final migration target) will use.
- **Live testing enabled.** The client-ID override (`pref_reddit_client_id_override`) + the app-internal terms pref (`accepted_reddit_user_agreement`) were set on the emulator (from `redreader-client-id.md`, test-only — see the LLM-wiki `live-api-client-id` page for the restrictions). This made the in-app `PostList` route render **live Reddit content** for the first time (a real r/test post), validating the generalized fetch path against the real API. Note: `/user/<name>/about.json` is **blocked anonymously by Reddit (HTTP 403)** even with a valid anonymous bearer token — this is a Reddit-side restriction affecting the legacy `RedditAPI.getUser` and the in-app `UserProfileViewModel` identically, so the profile's karma/avatar can't be live-verified with these test credentials (it renders 0 karma + placeholder, which is the same data the legacy dialog would have shown). The karma/badge/avatar fixes are build- + compile-verified.
- **Verification.** `compileDebugKotlin` + `assembleDebug` green; `testDebugUnitTest` green (88/0); on-device the `user_profile` deep link cold-starts the in-app `UserProfile` screen (title `u/testuser`, no crash), and the existing `UserProfileScreenTest` instrumented cases still pass.

## In-app user profile completed + legacy UserProfileDialog retired (2026-08-22) — thirteenth cutover increment

The in-app `UserProfile` screen now carries the same actions the legacy `UserProfileDialog` fragment offered, so `LinkHandler`'s user-profile links open the Compose route and the legacy dialog is retired. This completes the user-profile leg of the migration (the dialog was a fragment, not an Activity — it was reached from `LinkHandler`'s `USER_PROFILE_URL` arm, not from the manifest).

- **Real block/unblock.** `UserProfileViewModel.blockUser`/`unblockUser` (previously no-op stubs — they set a fake "Blocked User" state / reloaded) now call the real Reddit API: `blockUser` → `RedditAPI.blockUser` (`/api/block_user`), and `unblockUser` mirrors the legacy two-step flow — `RedditAPI.getUser` for the current account to read its fullname, then `RedditAPI.unblockUser` (`/api/unfriend`, with that fullname as the `container` field). Success flips `isBlocked` in the `Ready` state.
- **Block feedback + re-login.** A 403 from block (`block_user` permission missing) raises a `BlockFeedback.PermissionDenied` event the screen surfaces as a dialog offering to re-run `OAuthLoginActivity` and complete the login on the callback URL (result code 123), mirroring the legacy dialog's `launchAndCompleteLogin`; other failures surface an error dialog.
- **Parity surface.** The screen now shows the account age (from `created_utc` via `TimeFormatHelper`), Suspended / Friend / You badges, a "More info" link opening the existing Compose `UserPropertiesDialog`, and a send-message row (signed-in only, opens `PMSendActivity` with the profiled user as recipient — replacing the in-app `onSendMessage` TODO that navigated to an empty `CommentReply`). The `Ready` state gains `isSuspended`/`isFriend`/`isBlocked`/`isSelf`/`canBlock`/`canMessage`, `accountAge`, and the raw `RedditUser`.
- **Block section gating.** Matches the legacy: hidden when anonymous or viewing your own profile; Block asks for confirmation, Unblock is immediate.
- **Re-route.** `LinkHandler`'s `USER_PROFILE_URL` arm now builds the `user_profile` cold-start deep link (username in `EXTRA_USER_PROFILE_USERNAME`) instead of calling the legacy `UserProfileDialog.show`.
- **Retired files (3).** `fragments/UserProfileDialog.kt` (491 lines), `res/layout/user_profile_dialog.xml`, and the unused `compose/ui/UserProfileDialog.kt` stub (a `TODO: Implement block` placeholder, referenced nowhere). `UserPropertiesDialog` (fragments) is retained — it's the target of the "More info" chip.
- **Verification.** `compileDebugKotlin` + `assembleDebug` green; `testDebugUnitTest` green (88/0); on-device the `user_profile` deep link cold-starts the in-app `UserProfile` screen (title `u/testuser`, no crash, reaching the expected client-ID error state — the `Ready` branch with karma/badges/avatar is gated on a successful `about.json` fetch, which is Reddit-403'd anonymously, so block/unblock and the parity surface are build- + compile-verified); the existing `UserProfileScreenTest` instrumented cases still pass.

## In-app PostList generalized to multireddits + user listings (2026-08-22) — fourteenth cutover increment

The in-app `PostList` route now covers the remaining pure-path listing types the Compose route couldn't render before, and the last non-search callers of the legacy `PostListingActivity` are re-routed to it. Search listings (and unknown post listings) are the only listing types that still open the legacy activity — they are not yet modeled by the in-app route.

- **Multireddit support.** `PostListViewModel`'s listing-path mapping gains a `m/` branch: `m/<name>` builds `https://www.reddit.com/me/m/<name>/` (the default user's own multireddit) and `u/<user>/m/<name>` builds `https://www.reddit.com/u/<user>/m/<name>/`, and `RedditURLParser` recognizes both as `MultiredditPostListURL`. `resolveTitle` now keeps any `u/…` or `m/…` path as the screen title (previously only `u/…/submitted` was kept; `u/<user>/saved` etc. would have been titled `r/u/<user>/saved`).
- **User listing types broadened.** The `u/<user>/…` mapping already built the right URL for any type, so this increment only needed the title fix to cover `saved` / `hidden` / `upvoted` / `downvoted` (previously only `submitted` was routed; saved/hidden/voted still opened the legacy activity).
- **Re-routes.** `LinkHandler`'s `SUBREDDIT_POST_LISTING_URL` arm now maps frontpage/all/popular to the in-app route too (identified by `SubredditPostListURL.Type`, not just a non-null subreddit — previously they fell through to the legacy activity); its `USER_POST_LISTING_URL` arm now routes all five types (previously submitted-only); and a new `MULTIREDDIT_POST_LISTING_URL` arm opens `m/<name>` / `u/<user>/m/<name>` in the in-app route. `RedditPostActions`' `GOTO_SUBREDDIT` action (the post's "view subreddit" menu item) also opens the in-app `PostList` route instead of the legacy activity.
- **Still legacy:** search post listings (`SEARCH_POST_LISTING_URL`, reached from the legacy search flow) and unknown post listings — the in-app `PostList` route has no search-query model yet, so those keep opening `PostListingActivity`. The legacy activity remains in the manifest for them.
- **Verification.** `compileDebugKotlin` + `assembleDebug` green; `testDebugUnitTest` green (88/0); on-device the `post_listing` deep link cold-starts the in-app `PostList` screen with the correct title for the new variants — **`m/test`** (multireddit) and **`u/testuser/saved`** (user-saved) — both reaching the expected client-ID error state *after* the listing URL parses, with system back returning to the main screen.

## In-app PostList search listings modeled + re-routed (2026-08-22) — fifteenth cutover increment
The fifteenth increment (2026-08-22) **completed the in-app post-listing route** by modeling **search** post listings — the last *modeled* listing type that still opened the legacy `PostListingActivity` (after the ninth–fourteenth increments had re-routed subreddits, frontpage/popular/all, every user post listing, and multireddits).
- **`PostList` carries a `searchQuery`** (`navigation/Screens.kt`): `data class PostList(val subreddit: String, val searchQuery: String? = null)`. When `searchQuery` is present the route is a search listing; the (existing) `subreddit` field holds the search *location* (a subreddit name, a multireddit `m/<name>` / `u/<user>/m/<name>`, or blank for a global search).
- **`PostListViewModel` builds the search URI** (`navigation/PostListViewModel.kt`): `fetchPosts(listPath, searchQuery)` / `fetchList` — when `searchQuery != null` it builds a `SearchPostListURL` via `SearchPostListURL.build(location, query)` (a null/blank location → a global `/search?q=…` URI; `m/<name>` → `/me/m/<name>/search`; `u/<user>/m/<name>` → `/user/<user>/m/<name>/search`; a bare subreddit name → `/r/<sub>/search?restrict_sr=on`), and caches/parses it exactly like any other `PostListingURL`. The non-search path is unchanged. The screen title is derived as `Search: <q>` (global) or `<location>: <q>` (e.g. `r/linux: kernel`, `m/test: alpha`), with a bare subreddit location rendered `r/<sub>`.
- **`RealPostListScreen`** (`navigation/PostListScreen.kt`): new `searchQuery: String? = null` parameter; the fetch `LaunchedEffect(subreddit, searchQuery)` passes it through, so a search listing fetches the search results instead of a plain listing.
- **Both Nav3 graphs** (`AppNavigation.kt` + `AdaptiveNavigation.kt`) pass `searchQuery = key.searchQuery` to `RealPostListScreen` for the `PostList` entry.
- **Deep link** (`activities/MainActivityCompose.kt`): the `post_listing` cold-start deep link now also reads a new `EXTRA_POST_LISTING_SEARCH_QUERY` extra and constructs `PostList(subreddit, searchQuery)`.
- **Re-routed** (`common/LinkHandler.kt`): the `SEARCH_POST_LISTING_URL` arm now maps a `SearchPostListURL` to its location (subreddit / `m/<name>` / `u/<user>/m/<name>` / blank) + query and re-routes to the in-app `PostList` route via the `post_listing` deep link (setting `EXTRA_POST_LISTING_SEARCH_QUERY`). `UNKNOWN_POST_LISTING_URL` is the *only* listing arm left opening the legacy `PostListingActivity` (a genuinely unmodeled listing type).
- **Verification:** `compileDebugKotlin` + `assembleDebug` + `testDebugUnitTest` green (88 tests, 0 failures, 0 skipped). On-device, the `post_listing` deep link with a search query opened the in-app `PostList` screen — the subreddit-restricted search rendered the title **"r/linux: kernel"** and the multireddit search rendered **"m/test: alpha"** (each in the expected client-ID error state, confirming the `SearchPostListURL` built correctly); the global-search title (`Search: <q>`) is a 3-line branch of the same title logic. The full connected suite matched the established baseline (the 3 pre-existing `StartupBenchmark` env failures).
- **Net effect:** the in-app `PostList` route now renders **every modeled post-listing type** — subreddits, frontpage/popular/all, all five user post listings, multireddits, and searches. The legacy `PostListingActivity` is retained only as a fallback for `UNKNOWN_POST_LISTING_URL` (and the session-scoped user saved/hidden/voted lists it hosts, which the Compose route reaches via the default account). The post-listing leg of the migration is complete except for the genuinely-unmodeled `UNKNOWN` fallback.

## Legacy listing stack retired (2026-08-22) — sixteenth cutover increment

With the in-app `PostList`/`CommentList`/`UserProfile` routes covering every modeled listing type (ninth–fifteenth increments) and `LinkHandler` no longer routing any deep link to the legacy listing Activities, the entire legacy listing stack was confirmed unreachable and retired. The reachability check: `LinkHandler`'s dispatch covers every `RedditURLParser.parse()` result (which returns only a matched URL or `null` — the `UNKNOWN_POST_LISTING_URL` / `UNKNOWN_COMMENT_LISTING_URL` arms were dead, so their legacy-activity fallbacks could never run), `LinkDispatchActivity` routes all external deep links through `LinkHandler`, and the legacy `MainActivity` was already out of the manifest (`MainActivityCompose` is the sole launcher).

- **Deleted (24 source files + 1 layout + 3 manifest entries).** The Activities `PostListingActivity` / `CommentListingActivity` / `MoreCommentsListingActivity`, the manifest-dead legacy `MainActivity` (its only remaining role — the first-launch terms gate — was removed with `RedditTermsActivity` in the eighth increment), `RefreshableActivity` (base of the deleted listing Activities; its manifest entry went too), `PostListingFragment` / `CommentListingFragment`, `PostListingController` / `CommentListingController`, and their exclusive view/adapter/request/action classes: `SearchListingHeader`, `SubredditSearchQuickLinks` (+ its layout), `RedditPostView`, `RedditCommentView`, `LoadMoreCommentsView`, `RedditPostHeaderView`, `RedditPostListItem`, `RedditCommentListItem`, `CommentListingRequest`, `RedditAPICommentAction`, `PostListingManager`, `FilteredCommentListingManager`, `RedditListingManager`, `GroupedRecyclerViewItemRRError`, and `FlingableItemView` (used only by `RedditCommentView`).
- **`PostSelectionListener` relocated.** It was nested inside the deleted `RedditPostView`, but it is implemented by the *live* `ImageViewActivity` and `WebViewFragment` (the image-viewer and in-app web view host a tap-to-open-post) and cast to by the *live* `RedditPostActions`. Moved to a top-level interface `org.quantumbadger.redreader.PostSelectionListener`; the three importers were repointed.
- **`RedditPreparedPost` un-bound from the view world.** It implemented `RedditChangeDataManager.Listener` and held an `mBoundView: RedditPostView` purely to refresh the (now deleted) post view on data changes — `bind()`/`unbind()`/`onRedditDataChange()` and the interface were the only consumers, so all were dropped. The self-contained thumbnail machinery (`downloadThumbnail` / `getThumbnail` / `ThumbnailLoadedCallback`) is retained (no view dependency).
- **Dead pref accessor removed.** `PrefsUtility.pref_menus_comment_context_items()` read a string-set pref into `RedditAPICommentAction.RedditCommentAction` (an enum that lived in the deleted `RedditAPICommentAction`) and was read by *only* the deleted `CommentListingFragment` — removed, along with its import and a stale `PostListingFragment` reference in a comment.
- **Live guards repointed.** `BaseActivity.closeIfNecessary()` (the "closing all" guard that keeps the main activity open) and `RedditPostActions`' `COMMENTS_SWITCH`/`LINK_SWITCH` guards now test `MainActivityCompose` instead of the deleted legacy `MainActivity` (same semantics — "is this the main screen?"). `OptionsMenuUtility`'s `CLOSE_ALL` guard was statically always-true once the legacy `MainActivity` was gone (its `add()` takes a `ViewsBaseActivity`, a hierarchy branch disjoint from `ComposeBaseActivity`, and the menu is never built for the main activity), so the item is now added unconditionally.
- **Instrumented tests pruned.** `BackNavigationUITest`'s five `postListing_*` back-navigation tests `ActivityScenario.launch`ed the deleted `PostListingActivity` (the same class of dead test the twelfth/thirteenth increments dropped for the manifest-removed legacy `MainActivity`); they and their three exclusive helpers (`intentFor`, `dispatchBack`, `TEST_SUBREDDIT_URL`) were removed. Back navigation on the Compose main screen is covered by the Navigation 3 `NavigationState` (system back routed through `baseActivityOnBackPressed`/`baseActivityMustInterceptBack`), not by a per-Activity guard.
- **Verification.** `compileDebugKotlin` + `assembleDebug` green; `testDebugUnitTest` green (88 tests, 0 failures); on-device the app launches to the Compose main screen and the `post_listing` (`r/test`) + `user_profile` (`u/testuser`) deep links still cold-start their in-app Compose screens (client-ID error state, as expected without a Reddit client ID), with system back returning to the main screen; the connected suite ran at the new 20-test baseline (17 pass, the 3 pre-existing `StartupBenchmark` `pm grant` env failures). `main` .kt 482 → 459; total 508 → 485.

## Orphaned listing-stack components pruned (2026-08-22) — seventeenth cutover increment

The 16th increment's mass deletion of the legacy listing stack left a handful of listing-stack components with **zero remaining references** — their only consumers were among the 24 deleted files. This increment finishes the cleanup: a full-corpus reference sweep (every `.kt` in `src/main`, `src/test`, `src/androidTest`, plus `AndroidManifest.xml` and all `res/` XML, so both code and layout-`<include>` references are covered) found nine such files, all deleted:

- **Session-listing dialog chain.** `SessionListDialog` (the "which account" chooser the legacy listing Activities opened when no default account was set), its exclusive adapter `SessionListAdapter`, and the `SessionChangeListener` interface it both implemented — referenced by nothing else (the live `AccountListDialog` account manager uses the newer `RedditAccountChangeListener`).
- **`CommentPropertiesDialog`.** The comment "more info" dialog opened only from the deleted `RedditCommentView`/`CommentListingFragment` comment-action path (the in-app Compose comment screens have no properties dialog yet; the post-side `PostPropertiesDialog` — still used by `RedditPostActions` — is distinct and retained).
- **`PostListingHeader`.** The subreddit-header view the deleted `PostListingFragment` pinned above its list.
- **`SwipableItemView` / `CommentSubThreadView` / `LoadingView`.** Legacy listing-item views referenced only by the deleted adapters/managers (`SwipableItemView` was the base the deleted `RedditCommentView`/`RedditPostView` extended; `CommentSubThreadView` the collapsed-comment expander; `LoadingView` the list-loading footer).
- **`GroupedRecyclerViewItemLoadingSpinner`.** The in-list "loading more" spinner item used only by the deleted `RedditListingManager`/`PostListingManager`/`FilteredCommentListingManager`.

No live code touched: the sweep confirmed each file's top-level type appears in no surviving `.kt`, manifest, or resource file (one near-miss caught during verification: `subreddit_header_toolbar.xml` is `<include>`d by the live main-menu `subreddit_item_view.xml`, so it stays). `main` .kt 459 → 450; total 485 → 476. `compileDebugKotlin` + `assembleDebug` + `testDebugUnitTest` (88 tests, 0 failures) green; on-device launch clean.

## Six second-generation orphan classes pruned (2026-08-22) — eighteenth cutover increment

Deleting the nine orphaned components in the 17th increment exposed a further **six** files whose only references were to the now-deleted classes (a delete-and-rescan-to-fixed-point sweep):

- **`GroupedRecyclerViewItemView`** — the base list-item view the deleted `GroupedRecyclerViewItemLoadingSpinner`/`RedditPostView`/`RedditCommentView` extended.
- **`SubredditItemViewHolder`** — the main-menu subreddit row holder (its `subreddit_item_view.xml` layout and the `subreddit_header_toolbar.xml` it includes lingered as resources until the 19th).
- **`VH3TextIcon`** — the three-line text+icon view holder bound only by the deleted listing/menu adapters.
- **`RRDHMAnimation`** — the animated-drawable helper for the deleted listing views.
- **`SwipeHistory`** — the view-swipe gesture tracker used only by the deleted swipe-to-action listing views.
- **`LiveDHM`** — the live-displayable helper referenced only by `RRDHMAnimation`.

Each verified unreferenced across the full corpus (all `.kt` in main/test/androidTest + manifest + res XML). `main` .kt 450 → 444; total 476 → 470; compile + unit (88/88) + on-device launch green.

## Orphaned resources + dead view classes pruned (2026-08-22) — nineteenth cutover increment

Deleting the legacy view classes left behind the **resources they inflated**: a reference sweep of all `res/` XML against every `.kt`, the manifest, and all other res XML (including `values/` style references) found **36 resources** with zero remaining consumers — 21 layouts (`reddit_post`, `reddit_comment`, `main_single`, `main_double`, `avatar`, `karma`, `no_items_yet`, `load_more_posts`, `comment_reply`, `cached_header`, `fling_hint`, `post_header_toolbar`, `search_listing_header`, `subreddit_item_view`, `subreddit_search_listing`, `inline_images_question_view`, `list_item_3_text_icon`, `dialog_mainmenu_custom`, `main_menu_subreddit_search_view`, `subreddit_header_toolbar`, `reddit_terms_activity`), 12 post-list item/button drawables (plus the `ic_ff_*`/`arrow_*_bold_*`/`play_icon_*` assets they used), 2 quick-link-button colors, and the `slide_in_from_bottom` animation. Two traps made this a closure sweep rather than a one-shot deletion:

- **Mutually-closed dead pair.** `SubredditToolbar.kt` inflates `subreddit_header_toolbar.xml`, and that layout defines the `@+id/subreddit_toolbar_button_*` view IDs the class reads via `R.id.*` — each references the other, so neither is deletable in isolation, yet neither is referenced by anything outside the pair. Deleted via a build-driven closure loop: drop the layout, let the compiler name the dead class, verify it externally unreferenced, delete it.
- **Third-generation orphan.** that deletion exposed `IndentView.kt` (its only referrer was `SubredditToolbar`); a final orphan rescan caught and deleted it.

The build is the over-deletion net (AAPT2 fails on any still-referenced resource; `compileDebugKotlin` on a wrongly-deleted view class) — final state: `assembleDebug` + `testDebugUnitTest` green, on-device launch renders the Compose main screen. `res` XML 195 → 159; `main` .kt 444 → 442; total 470 → 468.

## In-app Compose image viewer (2026-08-22) — twentieth cutover increment

Goal: give the in-app Compose UI a full-screen image display so the
*unambiguously-still* case no longer needs the legacy `ImageViewActivity`
(1280 lines — image/GIF/album/video, pinch-zoom tile source, ExoPlayer/VLC,
bezel menu). Animated GIFs, video, and album (multi-image) URLs keep the
legacy activity as the safety net.

- **New `compose/ui/ImageScreen.kt`** (213 lines): `ImageScreen(url,
  onBackPressed)` loads via `fetchImage` (the cache-backed loader `NetImage`
  uses, scaled to a 2048 px longest axis) and renders the `ImageBitmap`
  full-screen with two-finger pinch-zoom (`detectTransformGestures`, clamped
  1×–4×), panning while zoomed (clamped so the image can't be dragged off),
  and double-tap to toggle zoom. A slim top bar (`RRIconButton` back +
  filename title) mirrors `AlbumScreen`'s bar; `NetRequestStatus.Failed`
  shows the standard `RRErrorView`.
- **`navigation/Screens.kt`**: + `Image(url: String)` `@Serializable NavKey`
  (17 routes).
- **`navigation/AppNavigation.kt`** (`AppNavGraph`): + `entry<Image>` child
  route on `Main` (same shape as the `Album` entry, so system back pops to
  the previous screen).
- **`activities/MainActivityCompose.kt`**: + `DEEP_LINK_IMAGE` deep link
  (`EXTRA_IMAGE_URL` extra → `Main` + `Image(url)` child).
- **`common/LinkHandler.kt`**: + `isDirectStillImage(url)` predicate —
  i.redd.it direct uploads, or any URL ending in a still-image extension
  (.jpg/.jpeg/.png/.webp); excludes animated-GIF hosts (gfycat/redgifs/giphy),
  video hosts (streamable/v.redd.it), album URLs, and page URLs that need
  host-API resolution (imgflip/makeameme/deviantart). The image branch of
  `onLinkClicked` re-routes those to the Compose route (a `MainActivityCompose`
  deep-link intent); everything else keeps the legacy `ImageViewActivity`.

Verification: `compileDebugKotlin` + `assembleDebug` green; unit 88/88.
On-device (`emulator-5554`): a direct still-image deep link
(`deeplink=image` + `IMAGE_URL=https://picsum.photos/640/480`) renders the
photo full-screen with the back bar — the first in-app image display; system
back returns to the Main screen. Connected suite: 20 tests (17 pass, 0 skip,
3 environment-only `StartupBenchmark` `pm grant` fails).

Commits: code `3407ab63`, AGENTS `2c44f7da`.

Next leg: the remaining `ImageViewActivity` surfaces (animated GIF / video /
album multi-image swipe + bezel menu) or another content screen (`PostSubmit`
/ `CommentEdit` full rewrites).

## Compose image viewer gains animated-GIF support (2026-08-22) — twenty-first cutover increment

Goal: extend the in-app Compose image viewer (added in the twentieth) to
the *direct `.gif` file* case, so animated GIFs also no longer need the
legacy `ImageViewActivity` — keeping the legacy activity only for
API-resolved GIF hosts (gfycat / redgifs / giphy), video, and album
(multi-image) URLs.

- **New `compose/net/NetWrapper.fetchGif()`**: fetches the GIF raw (the
  same `readRemainingAsBytes` the legacy `playGIFWithMovie` path uses) and
  decodes it into an `android.graphics.Movie` via `GIFView.prepareMovie`
  (the same `Movie.decodeByteArray` + "Invalid GIF" guard). `OutOfMemoryError`
  and decode failures map to the standard `RRError` (same as `fetchImage`).
- **`compose/ui/ImageScreen`**: new `isGif` parameter. The GIF case renders
  the `Movie` with the legacy `GIFView` (via `AndroidView`) wrapped in
  `ZoomableGif` — the same two-finger pinch-zoom / pan / double-tap gesture
  layer as the still-image `ZoomableImage` — with spinner / error states
  matching the still case.
- **`navigation/Screens.kt`**: `Image(url, isGif = false)` `NavKey` gains
  the flag.
- **`navigation/AppNavigation.kt`** (`AppNavGraph`): `entry<Image>` passes
  `isGif` through to `ImageScreen`.
- **`activities/MainActivityCompose.kt`**: + `EXTRA_IMAGE_GIF` boolean extra
  on the image deep link (`Image(url, isGif)`).
- **`common/LinkHandler.kt`**: + `isDirectGifFile(url)` predicate (direct
  `.gif` file URLs; API-resolved GIF hosts deliberately excluded — their
  URLs don't end in `.gif` after host resolution) and the image branch of
  `onLinkClicked` now re-routes those to the Compose route (with
  `EXTRA_IMAGE_GIF` set) alongside the existing still-image re-route.

Verification: `compileDebugKotlin` + `assembleDebug` green; unit 88/88.
On-device (`emulator-5554`): the direct `.gif` deep link renders the GIF
*animating* in the in-app viewer (frame-to-frame pixel diffs confirm the
`Movie` advances; e.g. the 3-frame "Rotating earth" Wikimedia GIF rotates).
Note for on-device testing: `am start -e KEY true` passes a **String**, so
`getBooleanExtra` falls back to `false` (renders the still path) — use
`--ez KEY true` for a real boolean; the in-app `putExtra` path is unaffected.
Connected suite: 20 tests (17 pass, 0 skip, 3 environment-only
`StartupBenchmark` `pm grant` fails).

Commits: code `d5bd04c9`, AGENTS `f8384d3d`.

Next leg: the remaining `ImageViewActivity` surfaces (video via media3 /
album multi-image swipe + bezel menu) or another content screen
(`PostSubmit` / `CommentEdit` full rewrites).

## Compose image viewer gains album multi-image swipe (2026-08-22) — twenty-second cutover increment

Goal: tap an image in the in-app album (`AlbumScreen`) and swipe between the
album's images in the Compose image viewer — the last image-bearing behaviour
of the legacy `ImageViewActivity` before video. Albums the Compose viewer can
serve directly get the pager; everything else keeps the legacy activity as
the safety net.

- **`compose/ui/ImageScreen`**: new `albumUrl` / `albumIndex` parameters.
  Album mode resolves the album via `fetchAlbum` and shows a
  `HorizontalPager` over the images (swipe left/right, opening at the tapped
  index), each page a still or GIF per its `ImageInfo.mediaType`, with an
  "N / M" position indicator. The single still/GIF cases were factored into
  a shared `MediaImage` composable (spinner / error / zoom states) so the
  album pages and the single-image route render identically.
- **`navigation/Screens.kt`**: `Image(url, isGif, albumUrl?, albumIndex)`
  `NavKey` carries the album context as a plain URL string (not the whole
  `AlbumInfo`), keeping the key a serializable value.
- **`navigation/AppNavigation.kt`** (`AppNavGraph`): `entry<Image>` passes
  `albumUrl` / `albumIndex` through to `ImageScreen`.
- **`activities/MainActivityCompose.kt`**: + `EXTRA_IMAGE_ALBUM_URL` /
  `EXTRA_IMAGE_ALBUM_INDEX` extras on the image deep link.
- **`common/LinkHandler.kt`**: + `isAlbumDirectlyFetchable(album)` gate —
  the album must contain no `VIDEO`-typed images and every image's
  `original` URL must be a direct still or `.gif` file URL. The image branch
  of `onLinkClicked` routes in-album images that pass it to the Compose route
  (album extras set), checked *before* the single-image re-route; albums with
  video, page/API-URL images, and API-resolved GIF hosts keep the legacy
  `ImageViewActivity`. (Imgur animated images map to `MediaType.VIDEO` with a
  `.mp4` original, so an imgur album containing any GIF correctly stays
  legacy.)

Verification: `compileDebugKotlin` + `assembleDebug` green; unit 88/88.
On-device (`emulator-5554`): the single still-image and GIF deep links still
work (regression-checked); the album deep link navigates into album mode
("Gallery" title) and renders the standard error view for an unresolvable
album (no Reddit client ID set on the emulator, so a live album couldn't be
loaded — full data verification is structural, like the listing screens).
Connected suite: 20 tests (17 pass, 0 skip, 3 environment-only
`StartupBenchmark` `pm grant` fails).

Commits: code `b66caa22`, AGENTS `699ee9d8`.

Next leg: the final `ImageViewActivity` surface — video (media3
`ExoPlayerView` in Compose) — or another content screen
(`PostSubmit` / `CommentEdit` full rewrites).

## Compose image viewer gains video playback (2026-08-22) — twenty-third cutover increment

Goal: play direct video file URLs in the Compose image viewer so it covers
every directly-fetchable image type — the final step before the legacy
`ImageViewActivity` is only needed for host-API-resolved media.

- **`compose/net/NetWrapper.kt`**: + `fetchVideoStream(uri)` — the same
  cache-backed `fetchFile` pipeline as `fetchImage`/`fetchGif`, but returns
  the `FileRequestMetadata` (whose `streamFactory` is the cache-backed
  `GenericFactory`) instead of decoding, so the stream can feed a media3
  `DataSource`.
- **`compose/ui/ImageScreen`**: + `isVideo` param. `MediaImage` gains a video
  branch feeding the fetched `streamFactory` to a new `VideoImage` composable,
  which embeds the legacy `ExoPlayerWrapperView` (a self-contained media3
  `PlayerView` wrapper: builds its own `ExoPlayer`, autoplays, honours the
  video zoom / playback-controls prefs, has its own control bar) via
  `AndroidView`, fed the same `ExoPlayerSeekableInputStreamDataSource` +
  `ProgressiveMediaSource` the legacy `ImageViewActivity.playWithExoplayer`
  builds (same cache pipeline); `onRelease` calls the wrapper's `release()`.
  Album pages now render `VIDEO`-typed images through this path.
- **`navigation/Screens.kt`**: `Image(url, isGif, isVideo, albumUrl?, albumIndex)`.
- **`navigation/AppNavigation.kt`** (`AppNavGraph`): `entry<Image>` passes
  `isVideo` through to `ImageScreen`.
- **`activities/MainActivityCompose.kt`**: + `EXTRA_IMAGE_VIDEO` extra on the
  image deep link.
- **`common/LinkHandler.kt`**: + `isDirectVideoFile` (direct video file
  extensions — `.mp4` / `.webm` / `.m4v` / `.mkv` / `.3gp` / `.mov` — excluding
  page URLs that need host-API resolution) and the image branch of
  `onLinkClicked` re-routes standalone direct video file URLs to the Compose
  route; `isAlbumDirectlyFetchable` now accepts direct-video-file images (they
  play in the `ExoPlayerWrapperView`), while page/API-URL images still keep
  the legacy activity.

Verification: `compileDebugKotlin` + `assembleDebug` green; unit 88/88.
On-device (`emulator-5554`): a direct `.mp4` deep link plays in the Compose
viewer (top bar "sample-5s.mp4"; frame diffs across captures confirm the
`ExoPlayerWrapperView` is advancing the looping video), and the still + GIF
deep links still render/animate (regression). Connected suite: 20 tests (17
pass, 0 skip, 3 environment-only `StartupBenchmark` `pm grant` fails).

Commits: code `e446b991`, AGENTS `addfcaf3`.

Remaining legacy `ImageViewActivity` territory: API-resolved GIF / video
hosts (gfycat / redgifs / giphy / streamable / v.redd.it) and albums
containing page-URL images that need host resolution. Next leg: one of those,
or `PostSubmit` / `CommentEdit` full rewrites.

## Post submission moved in-app (2026-08-23) — twenty-fourth cutover increment

Goal: make the Compose `PostSubmit` route a real, submit-capable screen
(replacing `PostSubmitActivity` + its two fragments) so the + action on the
`PostList` screen posts without leaving the in-app navigation.

- **`navigation/PostSubmitViewModel.kt` (new)** — `@HiltViewModel` holding the
  form state (subreddit / type / title / body / URL + a `SubmitUiState`
  StateFlow: Idle / Submitting / Success / Error). `submit(activity)` builds
  the `api_type=json` `api/submit` request exactly as the legacy
  `PostSubmitContentFragment` did (kind self|link, sr, title, text|url) and
  issues it through the cache pipeline as a `CacheRequest` with a
  `CacheRequestJSONParser` listener — no `AppCompatActivity` needed for the
  request itself (callbacks post via `runOnUiThread`, the same pattern the
  other navigation ViewModels use). The response parsing mirrors
  `RedditAPI.SubmitJSONListener` (json.errors → error; `"success": false`
  anywhere → rejected; otherwise `data.things[0].data.permalink` / `url` →
  success). Flair selection and Imgur upload are intentionally out of scope
  (no `flair_id` in the request; no "Upload to Imgur" type).
- **`compose/ui/PostSubmitScreen.kt` (rewritten)** — now driven by the
  ViewModel (`hiltViewModel()` + `collectAsStateWithLifecycle`): Text/Link
  type chips, 300-char title counter, body (Text) or URL (Link) field,
  submit button with a submitting spinner + error text, and an in-screen
  **subreddit picker dialog** over the account's subreddit history
  (`RedditSubredditHistory.getSubredditsSorted(defaultAccount)` — the same
  source as the legacy picker) with prefix-then-substring ranking, a search
  box, and a "Post to r/<text>" action for subreddits not in the history.
- **`navigation/AppNavigation.kt`** — `entry<PostSubmit>` wires
  `onSubmitted = { navigator.goBack() }` (was a TODO no-op + a
  SubredditSearch placeholder for the picker).
- **`navigation/AdaptiveNavigation.kt`** — the (dead) adaptive scaffold's
  `PostSubmitScreen` call site updated to the new signature.
- **`activities/MainActivityCompose.kt`** — new deep link: `"post_submit"` →
  Main+PostSubmit(subreddit), subreddit in `EXTRA_POST_SUBMIT_SUBREDDIT`.

Verification: `compileDebugKotlin` + `assembleDebug` green; unit 88/88.
On-device (`emulator-5554`): the `post_submit` deep link renders the full
form (r/test subreddit card, Text/Link chips, title 0/300, URL field,
Submit button); the subreddit picker dialog shows the account's subreddit
history (r/art, r/reddit, r/askscience, …) with search + "Post to
r/test" / Cancel. Actual submission is live-auth-gated (needs a signed-in
account) — same as the other content routes.

Commits: code `ba7587bd`, AGENTS `dc3230d7`.

Remaining legacy post-submit territory: flair selection + `ImgurUploadActivity`
image upload (25th), after which `PostSubmitActivity` + its two fragments can
be retired. Other remaining content legs: `CommentEditActivity` (comment
edit) and the settings flow (`SettingsFragment`).

## Legacy post-submit stack retired (2026-08-23) — twenty-fifth cutover increment

Goal: port the two deferred pieces of post submission (flair selection +
Imgur upload) into the Compose `PostSubmit` route and delete the legacy
`PostSubmitActivity` + its two fragments + `ImgurUploadActivity`.

- **`navigation/PostSubmitViewModel.kt`**: + `FlairState` (Loading / None /
  Available(choices) / Unavailable) + `loadFlairFor(sr)` — the same POST
  `<sr>/api/flairselector` request the legacy `requestSubredditDetails()`
  issued (`is_newlink=true` body, `choices` parsed via
  `RedditFlairChoice.fromJsonList`); 404/403/other failures map to
  `Unavailable` (flair simply hidden). + `ImgurState` (Idle / Uploading /
  Success(url, summary) / Error) + `uploadImgur(activity, uri)` — reads the
  picked image (10MB cap, the legacy `ImgurUploadActivity`'s limit), then
  issues the same multipart `api.imgur.com/3/image` request
  (`Multipart`/`FormDataBinary("image", bytes)`, IMGUR_API queue, anonymous
  account) and reports `data.id` -> `https://imgur.com/<id>`. `submit()` now
  includes `flair_id` when a flair is selected.
- **`compose/ui/PostSubmitScreen.kt`**: + flair dropdown (an
  `ExposedDropdownMenuBox` shown while `FlairState` is Loading/Available;
  "No flair" + one item per choice; selection feeds `flair_id` to the
  submission) and an "Upload to Imgur" `AssistChip` below the link-post URL
  field (photo picker via `rememberLauncherForActivityResult(GetContent)`;
  uploading spinner / success summary / error text). A share launch
  pre-fills the URL from the route's `shareUrl` and opens the subreddit
  picker up front when no subreddit was given.
- **`navigation/Screens.kt`**: `PostSubmit(subreddit, shareUrl?)` — the
  route carries the shared text.
- **`activities/MainActivityCompose.kt`** + **`AndroidManifest.xml`**: the
  app's `ACTION_SEND` (text/plain) intent-filter moved from the (deleted)
  `PostSubmitActivity` to `MainActivityCompose`, which on a cold-start share
  launch navigates straight to `PostSubmit("", sharedText)` — the same
  behaviour the legacy activity gave (subreddit selection first, shared text
  as the link URL). + `EXTRA_POST_SUBMIT_SHARE_URL` extra for the deep link.
- **Deleted** (the whole legacy post-submit surface):
  `activities/PostSubmitActivity.kt`, `activities/ImgurUploadActivity.kt`,
  `fragments/postsubmit/PostSubmitContentFragment.kt`,
  `fragments/postsubmit/PostSubmitSubredditSelectionFragment.kt`, and
  `res/layout/post_submit.xml` (its only inflater). Repo 470 -> 466 .kt /
  444 -> 440 in src/main; layouts 24 -> 23.

Verification: `compileDebugKotlin` + `assembleDebug` green; unit 88/88.
On-device (`emulator-5554`): the `post_submit` deep link renders the full
form including the "Upload to Imgur" chip (no flair field for r/test, as
expected); an `ACTION_SEND` text/plain launch opens the form with the URL
field pre-filled from the shared text and the subreddit picker up front
(UI-dump-confirmed). Flair/Imgur submission is live-auth-gated, like the
other content routes.

Commits: code `0765a8d4`, AGENTS `52899778`.

The post-submission content leg is now fully in-app. Remaining legacy
content screens: `CommentEditActivity` (comment edit) and the settings flow
(`SettingsFragment`).

## Toolchain & emulator setup

Everything builds and runs against a self-contained toolchain under
`/opt/data/redreader-project/` — there is **no system Java** and **no system
Android SDK** on this host. Verified 2026-08-22 (user `hermes`,
`HOME=/opt/data/home`, `ANDROID_SDK_ROOT` already exported in the shell).
This is the setup that reproduces and verifies the two runtime startup
crashes in "Runtime launch (2026-08-21)" and every on-device check below.

### Layout

| Thing | Path / value |
|-------|--------------|
| Repo | `/opt/data/redreader-project/RedReader` (branch `java-to-kotlin-conversion`) |
| JDK (build + emulator) | `/opt/data/redreader-project/jdk-17.0.17+10` — Temurin OpenJDK **17.0.17+10** (no system java; set `JAVA_HOME` before gradle / `avdmanager`) |
| Android SDK | `/opt/data/redreader-project/android-sdk` (exported `ANDROID_SDK_ROOT`; `local.properties` → `sdk.dir`) |
| Platforms | `android-36`, `android-37.0`, `android-37.1` present (compose-ui 1.12.0 needs compileSdk ≥ 37) |
| NDK | declared `27.3.13750724` in the catalog; **installed by CI only** — not on the local box (the app builds without it) |
| Working AVD | `emulator_redreader` — x86_64, API 34 (google_apis), pixel; at `$HOME/.android/avd/` |
| Emulator binary | `/opt/data/redreader-project/android-sdk/emulator/emulator` — version 37.1.11.0 |
| adb | `/opt/data/redreader-project/android-sdk/platform-tools/adb` |
| KVM | `/dev/kvm` passed in (mode 660, `root:kvm`); `hermes` is in the `kvm` group (gid 993) |

### Build env (what `scripts/` already export)

```bash
export JAVA_HOME=/opt/data/redreader-project/jdk-17.0.17+10
export ANDROID_SDK_ROOT=/opt/data/redreader-project/android-sdk
cd /opt/data/redreader-project/RedReader
./gradlew compileDebugKotlin --no-daemon   # scripts/build_check.sh / verify_unit.sh wrap this
```

Toolchain pins (from `gradle/libs.versions.toml` + `build.gradle.kts`):
AGP **9.3.1** · Kotlin **2.4.10** · Gradle **9.6.1** · Compose BOM **2026.08.00**
(resolves `compose-ui` 1.12.0) · `androidx-activity-compose` **1.10.1** ·
Navigation 3 `androidx.navigation3` **1.0.0** (resolves **1.0.1**) ·
`lifecycle-viewmodel-navigation3` 2.11.0-beta01 · NDK 27.3.13750724 (CI).
Bytecode target is Java 17. CI (`.github/workflows/build.yml`) runs **JDK 21** and
installs the declared NDK from the catalog via `sdkmanager`; local dev uses JDK 17 —
both emit identical 17-bytecode, so the split is not a correctness issue.

### Emulator (KVM) launch

The AVD boots only under KVM, and the `hermes` shell does not auto-pick up the `kvm`
group, so wrap the launch in `sg kvm` and run it in the background:

```bash
export ANDROID_SDK_ROOT=/opt/data/redreader-project/android-sdk
export JAVA_HOME=/opt/data/redreader-project/jdk-17.0.17+10
sg kvm -c "$ANDROID_SDK_ROOT/emulator/emulator -avd emulator_redreader \
  -no-window -no-audio -no-boot-anim -gpu swiftshader_indirect \
  -no-snapshot -port 5554"
```

It boots in ~20–33 s; `adb devices` then shows `emulator-5554` (device). The
emulator dies mid-session (often right after a gradle run) — relaunch it whenever
`adb devices` comes back empty.

> **Pitfall:** the `kvm` group in `/etc/group` can vanish (container `/etc` reset), so
> `sg kvm` fails with "no such group" and the emulator won't start. Restore with
> passwordless sudo: `sudo -n groupadd -g 993 kvm && sudo -n usermod -aG kvm hermes`.
> `avdmanager` also needs `JAVA_HOME` + `ANDROID_SDK_ROOT` set.

### On-device test targets

`connectedDebugAndroidTest` and the interactive checks run against `emulator-5554`
(API 34). Note the 3 `StartupBenchmark` tests fail on `pm grant` because the app's
`READ/WRITE_EXTERNAL_STORAGE` is `maxSdkVersion="28"` and can't be granted on API 34
(pre-existing environment issue, not a code fault).

**Where the runtime fixes live:** the two startup crashes this setup reproduces
(`CacheManager not initialized by Hilt` — ContentProvider ordering; and
`No NavigationEventDispatcher was provided via LocalNavigationEventDispatcherOwner`
— the Nav3 back-navigation owner) are fixed in "Runtime launch (2026-08-21)".
The overall Nav3/Compose migration state is in "Compose UI interactive (2026-08-21)"
and Architecture.md §1/§5.

## Reference repos (local checkouts)

Reference material under `/opt/data/redreader-project/` (sibling to `RedReader/`),
cloned read-only for pattern reference — none of it is part of the RedReader build.

- **`nav3-recipes/`** — official Navigation 3 recipes. Pins Navigation 3
  **1.2.0-SNAPSHOT** + `activity-compose` **1.13.0**. The reference behind the
  `72589dfb` back-owner fix ("Runtime launch (2026-08-21)"): RedReader's
  `LocalNavigationEventDispatcherOwner` provider + Activity-scope back override
  exist only because RedReader is on the older versions where the declarative back
  API isn't auto-attached.
- **`nowinandroid/`** — canonical Compose-first architecture reference
  (multi-module, Hilt, Room, WorkManager). Not Nav3 (legacy `navigation-compose`) —
  an idiom/structure reference, not a navigation reference.
- **`compose-samples/`** — official `android/compose-samples` (6 independent sample
  projects: JetLagged, JetNews, Jetcaster, Jetchat, Jetsnack, Reply).
  **JetNews is the one that matters for RedReader:**
  - A *news/post-list* app — the closest domain match to RedReader.
  - **Version-aligned with RedReader's toolchain** — AGP **9.3.1**, Kotlin
    **2.4.10**, Compose BOM **2026.08.00**, identical to RedReader's pins — so it's
    a compilable reference without a toolchain change.
  - A complete **Navigation 3 1.2.0-alpha07** implementation (`navigation3-runtime`
    + `navigation3-ui`, `lifecycle-viewmodel-navigation3` **2.11.0** stable,
    `activity-compose` **1.13.0**) — the newer surface where RedReader's back hack
    is unnecessary.
  - Mirrors RedReader's in-flight structure ~1:1 — `ui/navigation/` has
    `Navigator.kt` (`navigate`/`goUp`/`PopUpTo`) and `NavigationState.kt`
    (per-top-level `backStacks`, `primaryTopLevelKey`, `topLevelKey`,
    `toDecoratedEntries`); `JetnewsNavDisplay.kt` (`NavDisplay` +
    `rememberSceneState` + `SharedTransitionLayout`); a deep-link package
    (`Uri.handleDeepLink(): List<NavKey>?`); nav3-scoped ViewModels
    (`viewModel(factory = …, key = <NavKey>)`).
  - **Canonical back handling — the target state RedReader is moving toward:**
    `JetnewsNavDisplay` uses `rememberNavigationEventState` +
    `NavigationBackHandler` (`androidx.navigationevent.compose`). That is the
    declarative replacement for RedReader's `LocalNavigationEventDispatcherOwner`
    provider (`72589dfb`) + the `baseActivityOnBackPressed` /
    `baseActivityMustInterceptBack` override in `MainActivityCompose`. When
    RedReader moves to nav3 1.2.0 + activity-compose 1.13.0, port this pattern.
  - The other 5 samples are **not** Nav3 (legacy `navigation-compose`/fragment) —
    idiom references for theming, adaptive layouts (Reply, Jetcaster
    multi-form-factor), animation, and custom layouts, not for navigation.
- **`kotlin-docs/`** — source of the official Kotlin language docs (JetBrains
  `kotlin-web-site`, ~303 topic pages under `docs/`). The language reference for
  the Java→Kotlin conversion: nullability, SAM / `fun interface`, type-parameter
  variance, `override` + visibility, `!!`/smart-cast, and `val`/`var` mutation
  rules — the same constructs the "Build-repair units" de-null and
  converter-drift fixes resolve against. Read-only; not part of the build.

## Methodology

- **Per-file isolation:** fix one file, verify build, commit.
- **Oracle:** per-file error JSON from baseline build; A/B build after each file.
- **Root cause over per-line edits:** prefer de-nulling the base type (when original Java supports it) over scattering `!!` at call sites.
- **Faithful to original Java:** type arguments follow what the original Java declares, not a blanket nullable convention. Use `git show <pre-conversion-commit>:<file>.java` as ground truth.
- **Commit cadence:** per logical unit (per cluster/package), message states the specific cause + fix — no error-reduction numbers.

## Compose migration roadmap (`.hermes` plan — snapshot 2026-08-20)

The detailed working plan for the Compose migration is in the session plan file
`.hermes/plans/2026-08-20_193009-compose-ui-migration.md` (under
`/opt/data/redreader-project/`). It decomposes "Next steps" item 2 into a gap
table + phases C1–C7 with per-phase verification gates. **Snapshot from
2026-08-20** — C1 (OAuth login + account state) has since landed
(`34e5eb85`, `9dbd6446`), so read the table as the original gap inventory,
not the live state.

**Gap inventory (as of 2026-08-20):**

| # | Gap | Severity |
|---|-----|----------|
| G1 | No login entry point in the Compose world; the `OAuthLogin` route was a TODO that just `goBack()`ed | **Critical** — app read-only/bricked for new users |
| G2 | No account state on home: no account chip, no account list/switch, no sign out | High |
| G3 | No first-launch flow (Reddit Terms acceptance, changelog announcement) | Medium |
| G4 | Post list: no link→WebView, no vote, menu items TODO (share/save/report), no pagination | High |
| G5 | Comment list: no post header, no link click, no vote/save/report, no reply wiring, no pagination | High |
| G6 | Write actions unimplemented: submit post, reply, inbox load/mark-read/send | High |
| G7 | Subreddit search is Room-local only (network search/popular/subscribed unconnected) | Medium |
| G8 | Home is 3 hardcoded tabs; legacy MainMenu had subscribed lists + search/inbox entries | Medium |
| G9 | Deep links: `MainActivityCompose` had no intent handling (legacy routed via `LinkDispatchActivity`) | Medium |
| G10 | Settings menu TODOs: storage chooser, changelog, license, GitHub | Low |
| G11 | Dead code: unreferenced `AdaptiveNavigation.kt` + the whole legacy UI (`activities/`, `fragments/`, `adapters/`, `views/`, …) | Cleanup |
| G12 | `AlbumScreen` existed but had no route to it | Low-Medium |

**Phases:** C1 login & account state → C2 post-list interactions (links, vote, menu, pagination, thumbnails) → C3 comment detail (header, links, actions, reply wiring, pagination) → C4 write flows (submit, real inbox, network subreddit search, real home menu) → C5 deep links + settings menu → C6 legacy UI removal (the payoff: triage the dead, batch-delete per package, clean the manifest) → C7 tests + wiki.

**Verification gates (no emulator):** `compileDebugKotlin` 0 errors → `assembleDebug` BUILD SUCCESSFUL → `testDebugUnitTest` green → code review against the legacy file named in each task.

**Already-available API surface for wiring:** `RedditAPI.submit/.comment/.editComment/.action/.markAllAsRead/.report/.searchSubreddits/.popularSubreddits/.subscribedSubreddits/.getUser/.sendReplies`; `RedditOAuth.completeLogin(activity, uri, onDone)` (full login incl. `addAccount` + `defaultAccount`); `RedditAccountManager.addAccount/getDefaultAccount/getAccounts/removeAccount/defaultAccount=`.

**Risks (from the plan):** no emulator → UI verified by compile + unit tests + review, not visually (highest-risk: WebView interop, vote-state UI); `RedditOAuth.completeLogin` takes an `AppCompatActivity` (verify the Compose activity chain reaches one); the post-header (C3.1) may need a second request; scope control — C1 + C2.1 links + C3.2 links is the minimal usable app.

## Next steps

The migration is complete and the Compose UI is interactive end-to-end (verified 2026-08-21): navigation into child routes, back, the OAuth WebView, and the client-ID override all work on the emulator. Live content is gated only on a Reddit OAuth client ID + signed-in account (set via Settings → Network → client-ID override, or a build-injected `reddit_auth.txt`). Remaining work:

1. **Live-content verification (DONE for post lists, 2026-08-22):** with the client-ID override + terms pref set on the emulator (from `redreader-client-id.md`, test-only), the in-app `PostList` route rendered a real r/test post end-to-end, and the r/popular feed loaded live. Remaining: comment-list + user-profile live verification — the latter is blocked because Reddit 403s `/user/<name>/about.json` anonymously (needs a signed-in OAuth account, out of scope for test credentials).
2. **Compose migration (main phase — in progress):** replace the legacy Activities/Fragments with the new Compose screens, one by one — post list → comment list → inbox → user profile — then retire each retired legacy Activity from the manifest. Done so far: the Compose Settings **About** items are wired (Changelog → in-app Compose route, License → `HtmlViewActivity.showAsset("license.html")`, GitHub → `ACTION_VIEW`); the Compose **inbox** fetches the real Reddit inbox via `CacheRequest` (with local mark-as-read state) and is reachable from the main screen's "Messages" row; **six legacy thin-Compose-wrapper Activities are retired** — `InboxListingActivity`, `ChangelogActivity`, `SubredditSearchActivity`, `AlbumListingActivity`, `CommentReplyActivity`, `RedditTermsActivity` — and the **entire legacy listing stack is retired** (sixteenth increment — the `PostListingActivity`/`CommentListingActivity`/`MoreCommentsListingActivity` Activities, their fragments/controllers/views/adapters, the manifest-dead legacy `MainActivity`, plus the `PostSelectionListener` relocation and the five `postListing_*` instrumented-test removals); the **user profile is now fully in-app** (thirteenth increment — real block/unblock, account age, badges, send-message, more-info; the legacy `UserProfileDialog` fragment retired, user-profile links open the in-app `UserProfile` route); the **in-app post-listing route is complete** (fourteenth + fifteenth increments — `PostListViewModel` maps multireddits `m/<name>` → `/me/m/<name>/` and `u/<user>/m/<name>`, the title now keeps `u/`/`m/` paths, `LinkHandler` + `RedditPostActions.GOTO_SUBREDDIT` re-route the remaining pure-path listings — frontpage/all/popular by URL type, all five user listing types, and multireddits — and the `PostList` route now also models **search** listings via a `searchQuery` (building a `SearchPostListURL`, title `Search: <q>` / `<location>: <q>`, with `LinkHandler`'s search links re-routed through a new `EXTRA_POST_LISTING_SEARCH_QUERY` extra); only the not-yet-modeled `UNKNOWN_POST_LISTING_URL` still opens the legacy `PostListingActivity`); and the **core content path is re-routed** — subreddit post-listing and post comment-listing links now open the in-app Compose `PostList`/`CommentList` routes (live-data `Real*` screens) instead of the legacy listing Activities, and the in-app `PostList` was generalized (tenth increment) to render frontpage / popular / all and `u/<user>/submitted` listings (fixing the Main screen's frontpage 404) with `LinkHandler`'s user-submitted links re-routed to it, and the in-app `CommentList` was generalized (eleventh increment) to render a user's comment listing (`u/<user>/comments`) with `LinkHandler`'s user-comment links re-routed to it (the in-app user-profile "Comments" card, previously a dead-end stub through the post-list route, now navigates to the `CommentList` route). The in-app user-profile screen had its bugs fixed (twelfth increment — real karma split, Employee badge, avatar via `fetchImage`), and **live Reddit API testing** is now enabled via the client-ID override (first live content rendered on the in-app `PostList` route); `/user/<name>/about.json` remains blocked anonymously by Reddit (403), so profile karma/avatar can't be live-verified with test credentials. The **legacy listing stack was retired** (sixteenth increment) — `PostListingActivity`/`CommentListingActivity`/`MoreCommentsListingActivity` (plus their fragments/controllers/views/adapters and the manifest-dead legacy `MainActivity`) are deleted; the in-app Compose `PostList`/`CommentList`/`UserProfile` screens are the only listing paths, and the nine listing-stack components orphaned by that deletion were pruned (seventeenth increment). The six second-generation orphan classes they exposed were pruned (eighteenth increment), and the orphaned resources — 36 layouts/drawables/colors/anim plus the `SubredditToolbar`/`subreddit_header_toolbar` dead pair and `IndentView` — were pruned (nineteenth increment). The settings flow as a whole still lands on the legacy `SettingsFragment` (~240 preferences vs the Compose screen's ~18), and the remaining Activities (image viewing, post/comment submission, OAuth) are still reachable via the Compose flow's `LocalLauncher` escape hatch, deep links, or legacy callers.
3. **Instrumented test execution (done for the Compose + live-legacy suites):** `connectedDebugAndroidTest` now runs green on the emulator (`emulator_redreader`, API 34) — all 12 Compose screen tests and the 9 surviving `BackNavigationUITest` cases pass (2026-08-21). Only the 3 `StartupBenchmark` tests fail, on a pre-existing `pm grant` environment issue (the app's legacy `READ/WRITE_EXTERNAL_STORAGE` is `maxSdkVersion="28"` and can't be granted on API 34). The `postListing_*`/`htmlView_*` cases depend on the public `redreader_public_test` subreddit content (and a client ID for anything authenticated).
4. **`androidTest`/`benchmark` hygiene (optional):** the 3 `StartupBenchmark` permission grants would pass on a device that still has the legacy storage permissions changeable (API ≤ 28); on API 34+ they need the `maxSdkVersion` permissions dropped or a custom grant rule. A device run will also confirm the startup timings are sane.

## Commit log (recent, 2026-08-16 → 2026-08-22)

Recent commits moved the build from 2,575 → 0 (−100%), converted all test sources, made the first on-device launch work, made the Compose UI interactive end-to-end, got the Compose instrumented-test suite green on-device, and continued the Compose-migration cutover:

- `8c966b83` AGENTS.md: refresh counts (468 .kt — 442 main) + document the orphaned-resource prune.
- `f378e3b2` Prune the 36 orphaned resources + 2 dead view classes — nineteenth cutover increment. Res-XML reference sweep (incl. values/ style refs) vs every .kt + manifest + other res XML: 36 layouts/colors/drawables/anim had zero remaining consumers (all inflated only by deleted legacy listing views). `SubredditToolbar` ↔ `subreddit_header_toolbar` formed a mutually-closed dead pair (the layout defines the `@+id/subreddit_toolbar_button_*` IDs the class reads) — deleted via a build-driven closure loop. Their deletion exposed `IndentView` (third generation), deleted. res XML 195 → 159; main .kt 444 → 442.
- `61b3e7a6` AGENTS.md: refresh counts (470 .kt — 444 main) + note the six second-generation orphans.
- `19448a29` Prune the six second-generation orphaned listing-stack classes — eighteenth cutover increment. Deleting the nine orphans exposed `GroupedRecyclerViewItemView`, `SubredditItemViewHolder`, `VH3TextIcon`, `RRDHMAnimation`, `SwipeHistory`, `LiveDHM` (delete-and-rescan-to-fixed-point sweep); each verified unreferenced across the full corpus. main .kt 450 → 444.

- `547d9e1d` AGENTS.md: refresh counts (476 .kt — 450 main) + document the orphaned listing-stack component prune.
- `f296fb08` Prune the nine orphaned listing-stack components — seventeenth cutover increment. The 16th's mass deletion of the legacy listing stack left `SessionListDialog`/`SessionListAdapter`/`SessionChangeListener`, `CommentPropertiesDialog`, `PostListingHeader`, `SwipableItemView`, `CommentSubThreadView`, `LoadingView`, and `GroupedRecyclerViewItemLoadingSpinner` with zero remaining references (their only consumers were among the 24 deleted files); a full-corpus reference sweep (all `.kt` in main/test/androidTest + manifest + res XML) confirmed each unreferenced, so they were deleted. `main` .kt 459 → 450.

- `a4f51bc5` AGENTS.md: refresh counts (485 .kt — 459 main) + document the legacy listing-stack retirement (in-app `PostList`/`CommentList`/`UserProfile` are the only listing paths).
- `775bfa72` Retire the now-unreachable legacy listing stack — sixteenth cutover increment. With the in-app `PostList`/`CommentList`/`UserProfile` routes covering every modeled listing type and `LinkHandler` no longer routing any deep link to the legacy listing Activities (the `UNKNOWN_*_LISTING_URL` arms unreachable — `RedditURLParser.parse()` never returns them), the cluster was deleted: 24 source files (`PostListingActivity`/`CommentListingActivity`/`MoreCommentsListingActivity`, the manifest-dead legacy `MainActivity`, `RefreshableActivity`, the two listing fragments, the two listing controllers, `SearchListingHeader`, `SubredditSearchQuickLinks` + layout, `RedditPostView`, `RedditCommentView`, `LoadMoreCommentsView`, `RedditPostHeaderView`, `RedditPostListItem`, `RedditCommentListItem`, `CommentListingRequest`, `RedditAPICommentAction`, `PostListingManager`, `FilteredCommentListingManager`, `RedditListingManager`, `GroupedRecyclerViewItemRRError`, `FlingableItemView`) + 3 manifest entries; the live `PostSelectionListener` relocated to a top-level interface (repointed `ImageViewActivity`/`WebViewFragment`/`RedditPostActions`), `RedditPreparedPost` dropped its orphaned change-listener binding, `PrefsUtility.pref_menus_comment_context_items()` removed, `BaseActivity`/`RedditPostActions`/`OptionsMenuUtility` guards repointed to `MainActivityCompose`, and the five `postListing_*` `BackNavigationUITest` cases + 3 helpers removed. `main` .kt 482 → 459.

- `187f6282` / `7a20a415` (2026-08-22) — **In-app PostList search listings modeled + re-routed** (fifteenth cutover increment): `PostList` carries a `searchQuery`; `PostListViewModel` builds a `SearchPostListURL` (global / subreddit / multireddit) with the title `Search: <q>` / `<location>: <q>`; the `post_listing` deep link gains `EXTRA_POST_LISTING_SEARCH_QUERY`; `LinkHandler`'s `SEARCH_POST_LISTING_URL` arm re-routes to the in-app `PostList` route — only `UNKNOWN_POST_LISTING_URL` still opens the legacy `PostListingActivity`.
- `114ec441` Generalize in-app PostList to multireddits + all user post listings + re-route the remaining listing entry points — fourteenth cutover increment. `PostListViewModel` maps `m/<name>` → `/me/m/<name>/` (and `u/<user>/m/<name>` to that user's multireddit) and keeps `u/`/`m/` paths as the screen title (previously `u/<user>/saved` etc. would have been titled `r/u/…`); `LinkHandler` re-routes the remaining pure-path post listings to the in-app `PostList` route — the SUBREDDIT arm now covers frontpage/all/popular (by `SubredditPostListURL` type) in addition to subreddits, the USER arm covers all five types (previously submitted-only), and a new MULTIREDDIT arm opens `m/<name>` / `u/<user>/m/<name>`; `RedditPostActions`' `GOTO_SUBREDDIT` (the post's "view subreddit" action) opens the in-app route too. Search and unknown post listings are not yet modeled by the in-app route and still open the legacy `PostListingActivity`.
- `b890492a` Complete the in-app user profile + retire the legacy `UserProfileDialog` — thirteenth cutover increment. The in-app `UserProfile` screen now offers the legacy dialog's full action set: `UserProfileViewModel`'s block/unblock (no-op stubs) now call the real `RedditAPI.blockUser`/`unblockUser` (the unblock is the legacy two-step — fetch the current user's fullname, then `/api/unfriend` with it as the `container`), a 403 raises a permission-denied event that offers an OAuth re-login, and the `Ready` state gains isSuspended/isFriend/isBlocked/isSelf/canBlock/canMessage + accountAge (from `created_utc`) + the raw `RedditUser`. The screen renders the account age, Suspended/Friend/You badges, a "More info" link (Compose `UserPropertiesDialog`), a signed-in-only send-message row (opens `PMSendActivity`), and a Block/Unblock section (hidden for anonymous/own profile; Block confirms first). `LinkHandler`'s `USER_PROFILE_URL` arm now opens the `user_profile` deep link instead of the legacy dialog, which is retired (`fragments/UserProfileDialog.kt`, its layout, and the unused `compose/ui/UserProfileDialog.kt` stub) — completing the user-profile leg of the migration. `main` .kt count 484 → 482.
- `2c16ef10` Fix in-app user-profile screen bugs + add `user_profile` deep link — twelfth cutover increment. `UserProfileScreen` shipped with three defects: the Post/Comment karma cards showed `karma/2` and `karma-karma/2` (a faked split) instead of the real `link_karma`/`comment_karma` the ViewModel already fetched (the `Ready` state now carries `linkKarma`/`commentKarma`); the "Employee" badge was gated on `is_gold` (a copy-paste of the Gold chip), now gated on the real `is_employee` field with a `Badge` icon; the header drew a static `Person` icon and ignored `iconUrl`, now a `UserAvatar` composable loads the real avatar via `NetWrapper.fetchImage` (cache + scale, placeholder fallback). Also added the ninth cold-start deep-link route (`EXTRA_USER_PROFILE_USERNAME` → `Main` + `UserProfile(username)`) so the in-app profile is reachable for on-device verification and is the entry point the user-profile link re-route (the final migration target) will use. Live Reddit API testing was enabled on the emulator via the client-ID override (a real r/test post rendered on the in-app `PostList` route); `/user/<name>/about.json` is blocked anonymously by Reddit (HTTP 403), so the profile karma/avatar is build- + compile-verified, not live-data-verified.
- `4ce7a424` AGENTS.md: document the `"user_profile"` deep-link extra (in-app profile reachable).
- `b9508aa3` Generalize the in-app `CommentList` to user comment listings + re-route `LinkHandler`'s user-comment (`u/<user>/comments`) links to it — eleventh cutover increment. `CommentListViewModel`'s fetch was hardcoded to `PostCommentListingURL.forPostId(postId)`; it now maps a listing path to the matching Reddit comment-listing URL (a bare post id → `/comments/<post-id>/`, a `u/<user>/comments` path → `/u/<user>/comments/`) via `parseProbableCommentListing`. The screen title is derived from the path (post → "Comments", user → `u/<user>/comments`) via a `title` StateFlow. The in-app user-profile "Comments" card now navigates to the `CommentList` route (it previously routed a comment listing through the post-list route, a dead end). Unknown comment listings still open the legacy `CommentListingActivity`. On-device verified: `comment_listing` deep link renders the Compose `CommentList` screen titled "Comments" (post id) and `u/testuser/comments` (user path).
- `001ed45a` AGENTS.md: document the generalized `comment_listing` deep-link extra (listing path, not just post id).
- `dc345169` AGENTS.md: document the generalized `post_listing` deep-link extra (listing path, not just subreddit).
- `540339ce` Generalize the in-app `PostList` to any post listing + re-route `LinkHandler`'s user-submitted (`u/<user>/submitted`) links to it — tenth cutover increment. `PostListViewModel`'s fetch was hardcoded to `r/<subreddit>/`; it now maps a listing path to the matching Reddit listing URL (empty/`frontpage` → root, `popular` → `/r/popular/`, `all` → `/r/all/`, `u/...` → `/u/...`, else `/r/<path>/`), which fixes the Main screen's frontpage item (previously 404'd on `r/frontpage`). The screen title is derived from the path via a `title` StateFlow (frontpage / popular / all / `u/<user>/submitted` / `r/<subreddit>`) instead of the hardcoded `r/$subreddit`. Session-scoped user listings (saved/hidden/voted) + multireddit/search/unknown still open the legacy `PostListingActivity`. On-device verified: `post_listing` deep link renders the Compose `PostList` screen titled `frontpage` / `popular` / `u/testuser/submitted` / `r/test`, each reaching the client-ID error state after the listing URL parses.

- `8198930f` AGENTS.md: document the `"post_listing"` + `"comment_listing"` deep-link extras (core content path on Compose).
- `c67de42e` Re-route subreddit post-listing + post comment-listing links to the in-app Compose routes — ninth cutover increment (`LinkHandler`'s `SUBREDDIT_POST_LISTING_URL`/`POST_COMMENT_LISTING_URL` arms → Compose `PostList(subreddit)` / `CommentList(postId)` via the `"post_listing"` / `"comment_listing"` deep links with the subreddit/post id in a second extra; multireddit/user/search/unknown + frontpage/all/popular still open the legacy listing Activities; on-device verified "r/test" PostList + "Comments" CommentList + back).
- `e0647512` AGENTS.md: refresh file counts (510 .kt — 484 main) + document the `"terms"` deep-link extra.
- `68c8f471` Retire the legacy RedditTermsActivity — eighth cutover increment (ErrorView's ACCEPT_REDDIT_TERMS resolution + RRComposeContext's Dest.RedditTerms → Compose `RedditTerms` route via the `MainActivityCompose` `"terms"` deep link, Settings + `RedditTerms`; the dead first-launch terms gate in the legacy `MainActivity` removed; `RedditTermsActivity` + manifest entry deleted; on-device verified the "Reddit User Agreement" screen + back to Settings).
- `813428bb` AGENTS.md: refresh file counts (511 .kt — 485 main) + document the `"comment_reply"` deep-link extra.
- `78e983d9` Retire the legacy CommentReplyActivity — seventh cutover increment (legacy post/comment "reply" actions in `RedditAPICommentAction` + `RedditPostActions` → Compose `CommentReply` route via the `MainActivityCompose` `"comment_reply"` deep link, Main + `CommentReply(postId, commentId)`, parent id-and-type in a second extra; `parseCommentReplyIds` splits `t3_`/`t1_` ids; `CommentReplyActivity` + manifest entry deleted; on-device verified "Reply to Post" / "Reply to Comment" titles + back).
- `a2b98bb1` AGENTS.md: refresh file counts (512 .kt — 486 main) + document the `Album` NavKey and the `"album"` deep-link extra.
- `6a15dd41` Retire the legacy AlbumListingActivity — sixth cutover increment (`LinkHandler`'s imgur/reddit-gallery album links → Compose `Album` route via the `MainActivityCompose` `"album"` deep link, Main + `Album(url)`, URL in a second extra; new `Album(url)` NavKey + `entry<Album>` wired to the existing `AlbumScreen`; `AlbumListingActivity` + manifest entry deleted; on-device verified the 404 `RRErrorView` for a nonexistent imgur URL proves the route).
- `cbea027b` Retire the legacy SubredditSearchActivity — fifth cutover increment (legacy main-menu "find subreddit" item → Compose subreddit search via the `MainActivityCompose` "search" deep link, Main + SubredditSearch; the in-app route's `PostList(subreddit)` navigation replaces the wrapper's TODO stub; `SubredditSearchActivity` + manifest entry deleted).
- `538433f8` Retire the legacy ChangelogActivity — fourth cutover increment (legacy settings changelog link → Compose Changelog via the `MainActivityCompose` "changelog" deep link, opened under the Settings top level so back returns to settings; `ChangelogActivity` + manifest entry deleted; stale test comment refreshed).
- `a4b15e41` Retire the legacy InboxListingActivity — third cutover increment (NewMessageChecker notification + legacy main-menu inbox items → Compose inbox via a cold-start deep link on `MainActivityCompose`; `NavigationState.navigateTo(root, child)`; deleted `InboxListingActivity`, `RedditPreparedMessage` (incl. the `InboxType` enum), `RedditRenderableInboxItem`, `RedditInboxItemView`; `RedditRenderableComment` now implements the base comment-list-item interface directly; manifest entry removed).
- `1be79f6c` Wire the Compose inbox to the real Reddit fetch and make it reachable — second cutover increment (`InboxViewModel.loadInbox()` → `/message/inbox.json?mark=true&limit=100` via `CacheRequest` + `decodeRedditThingFromStream`; `toInboxItem()` maps Message/Comment children; local mark-as-read state; `MainScreen` "Messages" row → `navigator.navigate(Inbox)`; `InboxScreen` mark-all button → ViewModel).
- `52f9b81c` Wire the Compose Settings About category — first Compose-migration cutover (SettingsScreen `onNavigateToChangelog` callback threaded through the non-composable category builder; Changelog → in-app Compose route, License → `HtmlViewActivity.showAsset("license.html")`, GitHub → `ACTION_VIEW`; call sites + test updated; on-device verified).
- `f9bb95cd` Fix the htmlView WebView-history back bug (HtmlViewActivity overrides baseActivityOnBackPressed/baseActivityMustInterceptBack; HtmlViewScreen onWebViewCreated callback) + drop dead MainActivity-targeting UI tests (BasicUITest, UITestReadSelfPost, UITestUtils, 3 mainActivity_* cases).
- `5b955c62` Get the Compose instrumented-test suite green on-device (declare ComponentActivity host + HiltTestHostActivity in main for hiltViewModel(); CommentListViewModel → @HiltViewModel + fetchComments(postId); test-side theme/scroll/loading fixes).
- `34e5eb85` Wire the Compose auth and client-ID config pipeline (OAuthLogin entry → `RedditOAuth.completeLogin`; Main account row observing `RedditAccountManager`; Settings `StringSetting` + Network client-ID override field; `pref_reddit_client_id_override_set`).
- `9dbd6446` Make `MainActivityCompose` a Hilt component holder (`@AndroidEntryPoint`) so `hiltViewModel()` in the Compose screens resolves.
- `22195c37` Fix the Navigation 3 frozen back stack (`NavigationState.activeBackStack` — live per-top-level `SnapshotStateList` — passed to `NavDisplay`).
- `72589dfb` Fix second startup crash: provide a root `NavigationEventDispatcherOwner` for `NavDisplay` (ComposeBaseActivity provides the local; system back routed through the activity-scope NavigationState).
- `51d81655` Fix startup crash: lazily resolve Hilt singletons (CacheManager + RedditAccountManager) from the legacy `getInstance` accessors via a widened entry point.
- `59243c1d` Convert the 4 legacy Java instrumented tests to Kotlin + fix androidTest source set breakage (StartupBenchmark signature, missing compose-ui-test import).
- `bead4cc1` Convert the 12 legacy Java unit tests to Kotlin (Optional/StringUtils companion-object drift; Robolectric singleton wiring in EdgeToEdgeInsetsTest; scrim test retargeted to PMSendActivity).
- `84893dfb` Fix unit test source set layout and Hilt/Robolectric test wiring (move 5 Compose tests to androidTest, drop 3 dead tests, hilt-android-testing + HiltTestApplication + MPD sdk pin).
- `24f9c88f` Bump compileSdk to 37 for Compose BOM 2026.08.00 (compose-ui 1.12.0).
- `4e094724` Fix converter nullability + signature drift across reddit/, prepared/, url/ and long tail (+ `@get:JvmName` clash fixes → 0 errors).
- `bdb827c0` Fix converter nullability drift across common/ + prune orphaned Phase-3 WorkManager scaffolding.
- `0dd7b288` Fix converter nullability drift in the listing-manager adapters + RedditUser.
- `6eda9b1a` Fix converter nullability/visibility drift across the activities cluster + listing controllers.
- `856e6cf1` Fix converter nullability drift in the postsubmit fragments + de-null common/streams to faithful form.

- `5602e60e` fix converter nullability/visibility drift in the cache cluster + GifDecoder.
- `dab33759` rebase the build scripts onto the new /opt/data/redreader-project layout (JAVA_HOME + repo cd paths; scratch dumps → redreader-project/tmp/).
- `921220c9` fix converter nullability drift in the fragments cluster + comment-listing chain.
- `aba70762` fix converter nullability drift in the `reddit/url` cluster.
- `56c34f66` fix `views` cluster (comment/post/inbox item views, video, webview, liststatus).
- `b79a54d0` fix `mapIfNotNull` call sites + `RedditParsedComment` flair scoping.
- `ef14da98` fix `markdown` subpackage converter artifacts + over-nulled types.
- `c92e063b` fix `views/glview` renderable hierarchy (RRGLRenderable base + Scale/Translation/Blend).
- `04015278` fix `views/imageview` cluster (CoordinateHelper, MultiScaleTileManager, ImageViewDisplayListManager).
- `82fbd74c` restore `RedditChangeDataIO` to faithful static-singleton form + wiring.
- `2da70eef` restore `HtmlRawElementInlineErrorMessage` to faithful abstract-class form.
- `65b3401b` fix interface overrides broken by over-nulled base signatures (`UpdateNotifier`, `BaseActivity`).
- `e2fe59db` remove trailing parens on property-call sites (isX() -> isX).
- `3fcfc2fb` de-null MainMenu listing + subscription-list accessors to faithful form.
- `d777d723` de-null string-set prefs accessors to faithful form.
- `07298f14` fix `PostListingURL` `order` shadowing + nullable override returns in the `reddit/url` listing classes.
- `6d8163b2` clean up last stragglers of the functional/`Optional` de-null.
- `4fbae015` de-null core functional/`Optional` type family to faithful form.
- `51b65248` de-null `FingerTracker.FingerListener` callbacks + `mFingers` to faithful form.
- `77a444a2` de-null `RedditRenderableCommentListItem` render family to faithful form.
- `eaa38711` de-null `RedditSubredditManager` data flow + JSON/stream callback `timestamp` family to faithful form.
- `b7bbe73f` de-null `HtmlRawElement`/`BodyElement` collection family to faithful `@NonNull` form.
- `e2506438` de-null `CacheRequestCallbacks.onDataStreamComplete` `timestamp` to faithful form.
- `29a0b241` de-null `SessionChangeListener` `type` param + `VH1Text.text` to faithful form.
- `3113dc83` convert controller `setSession`/`setSort` calls to property assignment.
- `022a5ac6` de-null `RedditAccountManager` default account accessors to faithful form.
- `cd722e32` prune one-off conversion scripts; keep the 8 reusable (drop stale `read_*`/`investigate*`/`fix_*.py`/overrides pipeline, `argmismatch.json`, `__pycache__`; gitignore `__pycache__/`+`*.pyc`).
- `762c8892` consolidate all build-fix scripts into `scripts/`.
- `f130d8f8` drop stray `import java.lang.annotation.Retention` (systemic) + fix `@IntDef` array-literal form.
- `79923a46` de-null Json wrapper base classes to faithful `@NonNull` form.
- `907eb77e` drop 7 Java-style instance-member imports (invalid in Kotlin).
- `5c47a32e` restore `RedditOAuth` as an `object` (undo Hilt class conversion) + fix 7 in-file errors.
- `dbaf1c47` de-null `GroupedRecyclerViewAdapter.Item` + `HeaderRecyclerAdapter` generics + `internal` nested members.
- `a6586ac1` SettingsFragment nullability, missing imports, SAM interfaces (+ `RedReader.packageInfo` visibility).
- `9590238e` align `SubredditSubscriptionStateChangeListener` impls to faithful signature.
- `41238721` drop over-strict `protected` on handler/json overrides.
- `67948b81` de-null `common/collections` + `io/` base types to faithful nullability (Phase 5 root-cause unit).
- `05d888d3` subreddit data/list requesters conformed to faithful `CacheDataSource` type args.
- `a8594f35` Phase 4d family — `io/RequestResponseHandler`, `io/CacheDataSource`, `RedditAPIMultiredditListRequester`.
- earlier in-session: navigation + Compose rewire, `reddit/url` 30 files, `reddit/prepared/html`, `views/video`, `views/bezelmenu`, `FileInputStream` qualification, `SCHEME_HTTPS` fix, Hilt subscription-manager fixes.
