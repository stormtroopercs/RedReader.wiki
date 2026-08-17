# RedReader Java → Kotlin Migration — Roadmap

> Status page for the in-flight conversion of RedReader from Java to Kotlin.
> Companion to `docs/Kotlin-Conversion-Error-Scope.md` (repo), which is the
> detailed error-scope record. This wiki page is the project roadmap: what's
> done, what remains, in what order, and the rules of the road.
>
> **Branch:** `java-to-kotlin-conversion`
> **Toolchain:** Kotlin 2.4.10 · AGP 9.3.1 · compileSdk/targetSdk 36 · JDK 17
> **Gate:** `./gradlew compileDebugKotlin` (run via `build_check.sh`)

---

## 1. Goal

Convert the entire RedReader codebase from Java to Kotlin with a working,
hybrid app (legacy Activities/Fragments coexisting with new Compose screens),
reaching a green `compileDebugKotlin`, then green test compilation (16 Java
test sources), preserving behavior against the original Java semantics
(`git show 2479dfa0^:<path>` is ground truth).

## 2. Progress

| Milestone | Status |
|---|---|
| Mechanical conversion of 519 source files (converter output lands) | ✅ done |
| Phase 0 — base-class & singleton accessors | ✅ done |
| Phase 1 — converter corruption sweep (`=`/`!=`/imports/escapes) | ✅ done |
| Phase 2 — nullability pass (override params, `Optional<E?>`, `EnumSet`/`EnumMap` bounds) | ✅ bulk done |
| Phase 3 — getter/setter → property conversion (call sites + `override val`) | ✅ done |
| Phase 4 — enums, interfaces, generics | 🔄 **mostly done** — Sort enums, `AppbarItemsPref`, `PrefsUtility` `EnumSet` + cache-age chain, `asObject`/`getObject` all fixed; **remaining: `RequestResponseHandler` / `CacheDataSource` / `CacheRequestJSONParser.Listener` interface family (the largest coherent root cause)** |
| Hand-written `navigation/` + `compose/` rewire onto the real converted API | ✅ **done (0 errors in bucket)** |
| Phase 5 — per-file long tail | 🔄 in progress (case-by-case) |
| Phase 6 — iterate to green `compileDebugKotlin` | ⏳ pending |
| Phase 7 — 16 Java test sources → compile | ⏳ pending |

Error count trajectory (for context): 2,719 → 2,575 → … → 1,501 (rewire
start) → 1,101 (Phase 4c) → current 1,096. Full per-commit trajectory lives
in the repo doc, §1.

## 3. What remains (the work to be done)

### 3.1 The interface-family cascade — biggest remaining root cause
The converter over-nulled the base interfaces `RequestResponseHandler`,
`CacheDataSource`, and `CacheRequestJSONParser.Listener` (original Java: all
non-null parameters/returns). Because Kotlin override params are invariant,
the over-nulled bases match no impl → ~134 `overrides nothing` / "not
abstract" errors across ~45 files.

**Fix shape:** de-null the three base interfaces to match original Java, then
normalize the impl signatures. Impl nullability is *split* (some already
non-null, some nullable), so this must be one coordinated, compiler-verified
multi-file pass — the riskiest remaining change (a wrong base ripple touches
45 files).

### 3.2 Per-file long tail (the rest)
| Bucket | Count | Fix shape |
|---|---|---|
| Type mismatch / argument (nullable receivers, API-shape drift) | ~382 | Case-by-case vs original Java |
| Safe-call `?.` on nullable (over-nullable return types) | ~145 | Per call site |
| Unresolved refs (renamed/dropped members, imports) | ~141 | Point at converted name / restore import |
| Access-privilege (`Cannot weaken protected`, private refs) | ~52 | Fix modifiers |
| Return-type not a subtype | ~42 | Align override return type |
| Long tail (inner-class ctor, `break`/`continue`, `when` exhaustive, `val` reassigned, `Optional` return, must-init) | ~200 | Per file |

**Top-offender files** (each 20+ errors): `SettingsFragment` (45),
`RedditAPI` (36), `PostListingFragment` (30), `MainActivity` (28),
`CommentListingFragment` (25), `RedditOAuth` (23 — missing imports
`RedditAccountManager`/`RequestFailureType`), `MainMenuListingManager` (22),
`PostSubmitContentFragment` (21), `FeatureFlagHandler` (19).

### 3.3 After green compile
- **Phase 7:** the 16 remaining Java test sources (unit + androidTest) —
  next gate after `compileDebugKotlin` passes.

## 4. Rules of the road (methodology)

1. **Root cause over per-line edits.** Each commit fixes one logical cluster
   (one file family / one root cause), never scattered single lines.
2. **Original Java is ground truth.** Verify against
   `git show 2479dfa0^:<path>` before changing semantics; the converter
   *does* corrupt, but the current Kotlin API surface has also evolved —
   don't blindly rewrite from Java.
3. **Compiler-verified.** Every change is validated by a fresh
   `compileDebugKotlin` before commit; for multi-file cascades, do an A/B
   build (change stashed vs applied) to confirm no collateral.
4. **Commit per logical unit, push, then pause for direction.** Commit
   messages name the specific cause and fix (no reduction numbers).
5. **Cascades are expected.** Fixing a base can change the error set;
   re-baseline after each pass.
6. **Over-reach caution.** When a base de-nulling "breaks" downstream callers,
   check the original Java first — usually the *downstream* consumers are the
   over-nulled side, and the faithful fix de-nulls the bounded chain rather
   than reverting the base.

## 5. Known environment gotchas

- `export JAVA_HOME=/opt/data/jdk-17.0.17+10` before any Gradle run.
- Use `build_check.sh` for compile+count (inline gradle commands trip the
  command parser).
- `/tmp` can be wiped between terminal sessions — rebuild `/tmp/compile.log`
  and `/tmp/kc_cp.txt` when missing.
- Kotlin oracle (`kt_oracle.py`): classpath must include
  `kotlin-compiler-embeddable` + `kotlin-stdlib` + annotations +
  `kotlinx-coroutines`; `-no-stdlib` must come *after* the compiler class
  name. Missing pieces silently suppress errors (false "no-error").

## 6. Repo tooling

| Script | Purpose |
|---|---|
| `build_check.sh` | compile + error count (`[FILE_FILTER]` optional) |
| `kt_oracle.py` | Kotlin 2.4.10 pattern oracle for candidate syntax |
| `fix_getters.py`, `apply_propconvert.py`, `fix_override_null*.py`, `plan_ov5.py` | bulk converters/planners used during Phases 2–3 |
| `docs/Kotlin-Conversion-Error-Scope.md` | detailed error-scope record (per-commit trajectory, taxonomy) |

---

*Updated: 2026-08-16 (branch `java-to-kotlin-conversion`).*
