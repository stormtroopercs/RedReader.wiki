# RedReader Java → Kotlin Migration Roadmap

**Status:** ✅ All 519 main-source Java files converted to Kotlin (0 Java left in `src/main`). Build drives compile error count down to zero, then Phase 7 converts the 16 remaining test sources.

## Build status

| Metric | Value (2026-08-17) |
|--------|-------------------|
| Current build errors | **1,008** |
| Baseline (2026-08-16) | 2,575 |
| Reduction | **−1,567 (61%)** |
| Source files (main) | 498 .kt, 0 .java (100% Kotlin) |
| Source files (test) | 16 .java to convert (12 in `src/test`, 4 in `src/androidTest`); 16 .kt already present |

Top 20 files by current error count (2026-08-17):

| File | Errors |
|------|--------|
| `settings/SettingsFragment.kt` | 45 |
| `reddit/RedditAPI.kt` | 36 |
| `activities/MainActivity.kt` | 34 |
| `fragments/PostListingFragment.kt` | 30 |
| `adapters/MainMenuListingManager.kt` | 28 |
| `fragments/CommentListingFragment.kt` | 25 |
| `reddit/api/RedditOAuth.kt` | 23 |
| `fragments/postsubmit/PostSubmitContentFragment.kt` | 21 |
| `fragments/MainMenuFragment.kt` | 19 |
| `common/FeatureFlagHandler.kt` | 19 |
| `views/imageview/ImageViewDisplayListManager.kt` | 18 |
| `views/RedditCommentView.kt` | 17 |
| `reddit/url/SubredditPostListURL.kt` | 17 |
| `views/SubredditToolbar.kt` | 16 |
| `views/video/ExoPlayerWrapperView.kt` | 15 |
| `reddit/url/MultiredditPostListURL.kt` | 15 |
| `reddit/api/RedditPostActions.kt` | 15 |
| `reddit/prepared/html/HtmlRawElement.kt` | 14 |
| `activities/InboxListingActivity.kt` | 13 |
| `views/imageview/BoundsHelper.kt` | 12 |

## Phases

1. ✅ **Phase 1 — Baseline.** Captured 2,575 `compileDebugKotlin` errors as per-file JSON oracle.
2. ✅ **Phase 2 — Mechanical pass.** Fixed `val`↔`var`, `open` modifiers, property/function conversion mismatches.
3. ✅ **Phase 3 — API renames.** `newInstance`→`getNewInstance`, `putParcelable`→`getPutParcelable`, `newInstance`→`getNewInstance`, etc.
4. ✅ **Phase 4 — Family fixes (4a–4d).** Fixed systematic nullability families, including the Hilt-injected subscription managers.
5. 🔄 **Phase 5 — Per-file cleanup.** Long-tail nullability/type errors. In progress.
6. ⬜ **Phase 6 — Green build.** Reach 0 errors.
7. ⬜ **Phase 7 — Test sources.** Convert 16 Java test files to Kotlin.
8. ⬜ **Phase 8 — Verify.** Run unit tests, confirm parity.

## Phase 4d — completed (closed 2026-08-17)

- `io/RequestResponseHandler` + `io/CacheDataSource` locked to the **faithful mixed model**: non-null generics except `timestampBound` + `timeCached` (nullable, per original Java). A/B-verified: naive full de-null rejected (+33 errors); faithful accepted (+3).
- `io/WritableObject.timestamp` de-nulled at the interface (root fix, 12 mismatches eliminated).
- `reddit/api/RedditAPIMultiredditListRequester` nested `Key` fully-qualified in its own supertype list (Kotlin rule).
- Both subscription managers: companion-level static `db` reconstructed (Hilt migration had dropped the lazy init) and listener/handler type args conformed.
- Committed as `a8594f35` (Phase 4d family) and `05d888d3` (two requesters).

## Phase 5 — faithful de-null root-cause unit (in progress, uncommitted)

Root cause of the largest remaining per-file clusters (MainMenuFragment, SubredditToolbar, MainActivity, the 2 subscription managers, RedditChangeDataIO): **the converter over-nulled entire base-type families** that the original Java declares non-null. Fixed at the interface level per the original Java (`git show 2479dfa0^:` as ground truth):

- **`common/collections`** — `Stream`, `MapStream`, `MapStreamRethrowExceptions`, `CollectionStream` (map/collect/`mapRethrowExceptions` bounds), `WeakReferenceListManager`, `WeakReferenceListHashMapManager` (listener/operator signatures).
- **`io/`** — `RawObjectDB` (all generics + method signatures), `WritableObject`, `UpdatedVersionListener` + `UpdatedVersionListenerNotifier`, `WritableHashSet`, `ThreadedRawObjectDB`, `WeakCache`, `PermanentCache`.
- **`reddit/`** — `RedditSubredditHistory`, `things/RedditSubreddit`, `things/SubredditCanonicalId` (Comparable/WritableObject bounds).
- **Consumers conformed** — `RedditSubredditSubscriptionManager`, `RedditMultiredditSubscriptionManager` (notifier + type args).

Residual in this family: 2 manager one-line arg mismatches + `RedditChangeDataIO` (5 unresolved refs — separate small cluster).

### Two converter bugs found and fixed along the way

1. **`java.lang.annotation.Retention`/`Target` import shadowing** — the converter imported the Java annotation classes into a few files, shadowing Kotlin's auto-imported `kotlin.annotation.*` and producing "AnnotationRetention but RetentionPolicy expected" errors. Fixed in `WritableObject.kt`; remaining affected files: `MainMenuFragment`, `BezelSwipeOverlay`, `RedditURLParser` (+1).
2. **`RawObjectDB` self-syntax** — `super(...)` call left in an init block instead of the primary constructor (moved to `SQLiteOpenHelper(...)` delegation), and unqualified `Boolean.TYPE` (×3) now written `java.lang.Boolean.TYPE`.

## Methodology

- **Per-file isolation:** fix one file, verify build, commit.
- **Oracle:** per-file error JSON from baseline build; A/B build after each file.
- **Root cause over per-line edits:** prefer de-nulling the base type (when original Java supports it) over scattering `!!` at call sites.
- **Faithful to original Java:** type arguments follow what the original Java declares, not a blanket nullable convention.
- **Commit cadence:** per logical unit (per cluster/package), message states the specific cause + fix — no error-reduction numbers.

## Next steps

1. Finish the de-null unit: conform remaining consumers (`RedditSubredditManager`, `RedditChangeDataManager`, `Constants`, `PrefsUtility` enum/list getters, `getDefaultAccount`, `AnnouncementDownloader`, `onRedditDataChange` impls), fix the annotation-import shadowing, conform the UI ripple (`MainMenuFragment`, `SubredditToolbar`, `MainMenuListingManager`, `MainActivity`).
2. Commit the de-null unit + push.
3. Long tail: `RedditAPI` (36), `SettingsFragment` (45), and the top-20 table above.
4. Phase 6: reach green (0 errors).
5. Phase 7: convert 16 Java test sources.

## Commit log (this session, 2026-08-16 → 2026-08-17)

Nine commits moved the build from 1,501 → 1,008, plus the uncommitted de-null unit above:

- `96011a12` navigation + Compose rewire — `NavDisplay`, `NavKey`, `ComposeActivity` family; launcher rewired to `MainActivityCompose`.
- `987a86f1` `reddit/url` — 30 files, `getNewInstance` rename + `getURL`/`toString` overrides.
- `81c90d98` `reddit/prepared/html` + `common/html` — `HtmlElement`/`HtmlRawElement`/`HtmlTagElement`/`HTMLViewUtils`.
- `547964b9` `reddit/api` — `RedditAPIIndividualCommentDataRequester` and 3 comment-URL classes.
- `e879c24b` `views/video` — `ExoPlayerWrapperView`/`VideoView`/`VideoControllerView`.
- `60e8c0c8` `views/bezelmenu` — `BezelSwipeOverlay`/`BezelSwipeGestureDetector`/`OnBezelSwipeListener`.
- `a8594f35` Phase 4d family — `io/RequestResponseHandler`, `io/CacheDataSource`, `RedditAPIMultiredditListRequester`.
- `05d888d3` two `reddit/api` requesters conformed to the faithful model.
- plus earlier in-session commits: `FileInputStream`→`java.io.FileInputStream` qualification, `SCHEME_HTTPS` unqualified reference fix, Hilt-injected subscription-manager fixes.
