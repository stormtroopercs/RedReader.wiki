# RedReader Java → Kotlin Migration Roadmap

**Status:** ✅ All 519 main-source Java files converted to Kotlin (0 Java left in `src/main`). Build drives compile error count down to zero, then Phase 7 converts the 16 remaining test sources.

## Build status

| Metric | Value (2026-08-19) |
|--------|-------------------|
| Current build errors | **186** |
| Baseline (2026-08-16) | 2,575 |
| Reduction | **−2,389 (93%)** |
| Source files (main) | 498 .kt, 0 .java (100% Kotlin) |
| Source files (test) | 16 .java to convert (12 in `src/test`, 4 in `src/androidTest`); 16 .kt already present |

Top 20 files by current error count (2026-08-19):

| File | Errors |
|------|--------|
| `cache/CacheManager.kt` | 12 |
| `activities/MainActivity.kt` | 12 |
| `activities/ImageViewActivity.kt` | 12 |
| `adapters/RedditListingManager.kt` | 8 |
| `reddit/RedditPostListItem.kt` | 4 |
| `reddit/RedditAPI.kt` | 4 |
| `common/PrefsBackup.kt` | 4 |
| `activities/MainActivityCompose.kt` | 4 |
| `work/NewMessageWorker.kt` | 3 |
| `listingcontrollers/PostListingController.kt` | 3 |
| `common/Optional.kt` | 3 |
| `common/LinkHandler.kt` | 3 |
| `common/Alarms.kt` | 3 |
| `cache/PrioritisedDownloadQueue.kt` | 3 |
| `activities/InboxListingActivity.kt` | 3 |
| `activities/CommentListingActivity.kt` | 3 |
| `work/WorkManagerInitializer.kt` | 2 |
| `reddit/SubredditDetails.kt` | 2 |
| `reddit/APIResponseHandler.kt` | 2 |
| `di/NetworkModule.kt` | 2 |

## Phases

1. ✅ **Phase 1 — Baseline.** Captured 2,575 `compileDebugKotlin` errors as per-file JSON oracle.
2. ✅ **Phase 2 — Mechanical pass.** Fixed `val`↔`var`, `open` modifiers, property/function conversion mismatches.
3. ✅ **Phase 3 — API renames.** `newInstance`→`getNewInstance`, `putParcelable`→`getPutParcelable`, `newInstance`→`getNewInstance`, etc.
4. ✅ **Phase 4 — Family fixes (4a–4d).** Fixed systematic nullability families, including the Hilt-injected subscription managers.
5. 🔄 **Phase 5 — Per-file cleanup.** Long-tail nullability/type errors. In progress — the faithful de-null root-cause unit, the earlier build-repair units, and the 2026-08-18/19 batches below are done; 186 errors remain.
6. ⬜ **Phase 6 — Green build.** Reach 0 errors.
7. ⬜ **Phase 7 — Test sources.** Convert 16 Java test files to Kotlin.
8. ⬜ **Phase 8 — Verify.** Run unit tests, confirm parity.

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

## Methodology

- **Per-file isolation:** fix one file, verify build, commit.
- **Oracle:** per-file error JSON from baseline build; A/B build after each file.
- **Root cause over per-line edits:** prefer de-nulling the base type (when original Java supports it) over scattering `!!` at call sites.
- **Faithful to original Java:** type arguments follow what the original Java declares, not a blanket nullable convention. Use `git show <pre-conversion-commit>:<file>.java` as ground truth.
- **Commit cadence:** per logical unit (per cluster/package), message states the specific cause + fix — no error-reduction numbers.

## Next steps

1. `cache/CacheManager.kt` (12) + `activities/MainActivity.kt` (12) + `activities/ImageViewActivity.kt` (12) + `adapters/RedditListingManager.kt` (8) — the four largest remaining clusters (nullability + a few missing imports / listener overrides).
2. The 4-error files (`reddit/RedditPostListItem`, `reddit/RedditAPI`, `common/PrefsBackup`, `activities/MainActivityCompose`) then the 2–3-error long tail across `reddit` (SubredditDetails, APIResponseHandler), `common` (Optional, LinkHandler, Alarms, MediaUtils, GenericFactory, CachedValue, Stream, TimestampUTC, Void, FileUtils, EventListenerSet, GenerationalCache, Alarms, SharedPrefsWrapper, TriggerableThreadGroup, PrioritisedCachedThreadPool, MemoryDataStream, CachedThreadPool), `cache` (PrioritisedDownloadQueue, CacheDbManager, CacheContentProvider), `work` (NewMessageWorker, WorkManagerInitializer), `activities` (InboxListingActivity, CommentListingActivity, CommentEditActivity, ViewsBaseActivity, ImgurUploadActivity), `listingcontrollers` (PostListingController), `di` (NetworkModule), `http` (OKHTTP), `image`, `receivers`, `adapters` (the rest), and `jp/tomorrowkey/android/gifplayer/GifDecoder`.
3. Phase 6: reach green (0 errors).
4. Phase 7: convert 16 Java test sources.
5. Phase 8: verify.

## Commit log (recent, 2026-08-16 → 2026-08-19)

Recent commits moved the build from 2,575 → 186 (−93%):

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
