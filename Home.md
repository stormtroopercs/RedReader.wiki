# RedReader Java → Kotlin Migration Roadmap

**Status:** ✅ All 519 main-source Java files converted to Kotlin (0 Java left in `src/main`). Build drives compile error count down to zero, then Phase 7 converts the 16 remaining test sources.

## Build status

| Metric | Value (2026-08-17) |
|--------|-------------------|
| Current build errors | **838** |
| Baseline (2026-08-16) | 2,575 |
| Reduction | **−1,737 (67%)** |
| Source files (main) | 498 .kt, 0 .java (100% Kotlin) |
| Source files (test) | 16 .java to convert (12 in `src/test`, 4 in `src/androidTest`); 16 .kt already present |

Top 20 files by current error count (2026-08-17):

| File | Errors |
|------|--------|
| `reddit/RedditAPI.kt` | 32 |
| `activities/MainActivity.kt` | 30 |
| `fragments/PostListingFragment.kt` | 30 |
| `adapters/MainMenuListingManager.kt` | 28 |
| `fragments/CommentListingFragment.kt` | 25 |
| `reddit/api/RedditOAuth.kt` | 23 |
| `common/FeatureFlagHandler.kt` | 19 |
| `fragments/postsubmit/PostSubmitContentFragment.kt` | 19 |
| `views/imageview/ImageViewDisplayListManager.kt` | 18 |
| `reddit/url/SubredditPostListURL.kt` | 17 |
| `views/RedditCommentView.kt` | 17 |
| `fragments/MainMenuFragment.kt` | 16 |
| `reddit/api/RedditPostActions.kt` | 15 |
| `reddit/url/MultiredditPostListURL.kt` | 15 |
| `views/video/ExoPlayerWrapperView.kt` | 15 |
| `reddit/prepared/html/HtmlRawElement.kt` | 14 |
| `activities/ImageViewActivity.kt` | 12 |
| `cache/CacheContentProvider.kt` | 12 |
| `cache/CacheManager.kt` | 12 |
| `fragments/UserProfileDialog.kt` | 12 |

## Phases

1. ✅ **Phase 1 — Baseline.** Captured 2,575 `compileDebugKotlin` errors as per-file JSON oracle.
2. ✅ **Phase 2 — Mechanical pass.** Fixed `val`↔`var`, `open` modifiers, property/function conversion mismatches.
3. ✅ **Phase 3 — API renames.** `newInstance`→`getNewInstance`, `putParcelable`→`getPutParcelable`, `newInstance`→`getNewInstance`, etc.
4. ✅ **Phase 4 — Family fixes (4a–4d).** Fixed systematic nullability families, including the Hilt-injected subscription managers.
5. 🔄 **Phase 5 — Per-file cleanup.** Long-tail nullability/type errors. In progress — the faithful de-null root-cause unit and the six build-repair units below are done; ~838 errors remain.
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

## Methodology

- **Per-file isolation:** fix one file, verify build, commit.
- **Oracle:** per-file error JSON from baseline build; A/B build after each file.
- **Root cause over per-line edits:** prefer de-nulling the base type (when original Java supports it) over scattering `!!` at call sites.
- **Faithful to original Java:** type arguments follow what the original Java declares, not a blanket nullable convention. Use `git show <pre-conversion-commit>:<file>.java` as ground truth.
- **Commit cadence:** per logical unit (per cluster/package), message states the specific cause + fix — no error-reduction numbers.

## Next steps

1. `reddit/RedditAPI.kt` (32) — the `Uri.Builder?`/`JsonValue?` nullable-receiver cluster + `RequestFailureType`/`key`/`value` unresolved refs.
2. `activities/MainActivity.kt` (28) + `adapters/MainMenuListingManager.kt` (27) + `fragments/PostListingFragment.kt` (27) — the large per-file leaf clusters (nullability, missing imports, a few listener overrides).
3. The `reddit/url` overload-ambiguity cluster (SubredditPostListURL 17, MultiredditPostListURL 15, PostListingController 4) — `order`/`PostListingURL` member hiding.
4. Phase 6: reach green (0 errors).
5. Phase 7: convert 16 Java test sources.

## Commit log (recent, 2026-08-16 → 2026-08-17)

Recent commits moved the build from 2,575 → 838 (−67%):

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
