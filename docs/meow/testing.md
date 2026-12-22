# Testing: inherited suite, known gaps, priorities

Moved from `CLAUDE.md` (old section 5). The rules and the gate are in `CLAUDE.md`
sections 5 and 6. Read this when you add tests or touch the test configuration.

### What we actually inherited

Not "nearly empty". `app/src/test` carries a working JVM/Robolectric suite —
**15 files under `app/src/test/java/com/limelight/`: 10 test classes holding 51
`@Test` methods, plus 5 helpers.** This is the inherited snapshot. The suite has grown
with our own `meow/` tests: on 2026-12-22 `grep -rc '@Test' app/src/test` finds 781
annotations in 93 files. The last recorded gate run reported 414 passing tests on
2026-09-24. Count with the command, not from this file.

| Area | Classes | `@Test` |
| --- | --- | --- |
| Startup / lifecycle | `StartupCrashTest`, `StartupTest`, `SimpleStartupTest` | 32 |
| Layout inflation | `LayoutInflationTest` | 1 |
| `profiles/` | `ProfilesManagerTest`, `ProfilesActivityUiTest`, `ProfilesNavigationTest`, `ProfilesOverlayTest`, `OverlayPreferencesTest` | 16 |
| Text input | `ui/StreamViewCommitTextTest` | 2 |

Helpers, not tests: `shadows/ShadowMoonBridge`, `shadows/ShadowGameManager`,
`shadows/ShadowBackdropFrameRenderer`, `TestLogSuppressor`, `ProfileTestHelper`.

Stack: JUnit 4.13.2, Robolectric 4.17, Mockito 5.19.0, `androidx.test:core` 1.7.0.
Robolectric 4.17 is what allows `compileSdk 37` (4.16 could not compile any test against
the API 37 stubs); unit-test JVMs get `--add-opens=java.base/jdk.internal.access=ALL-UNNAMED`
because its SDK 36+ sandbox needs it on JDK 17+. The sandbox for SDK 36/37 also **requires a
JDK 21 runtime** — on JDK 17 Robolectric fails with "Android SDK 37 requires Java 21". Run
Gradle on JDK 21 (CI does); the app still compiles to Java 17 bytecode.
`testOptions.unitTests.includeAndroidResources = true` lets real layout XML inflate.

There is a `robolectric.properties` at the repo root naming
`ShadowBackdropFrameRenderer`, and **it does nothing**. Robolectric reads that file
as a classpath resource, so it would have to live in `app/src/test/resources/` — a
directory that does not exist. Nothing copies it into the test classpath (`find
app/build -name robolectric.properties` after a test run comes back empty), and no
`@Config` names the shadow, so `ShadowBackdropFrameRenderer` is dead code. Shadows
that actually apply are the ones listed per class: `ShadowMoonBridge` and
`ShadowGameManager`. Do not assume the global file is protecting you. Moving it into
`app/src/test/resources/` would activate it, which is a behaviour change and wants
its own commit and its own test run.

```bash
./gradlew testNonRoot_gameReleaseUnitTest    # the gate task (release variant)
```

Report: `app/build/reports/tests/testNonRoot_gameReleaseUnitTest/index.html`.
Conventions for adding to the suite live in `android_test_setup.md`.

**The real hole is instrumented tests: `app/src/androidTest` does not exist — zero.**
Anything decoder-, surface-, or device-specific is verified only by hand on a real
phone today. That is what rule 5 in `CLAUDE.md` section 5 (runtime verification) exists to compensate for.

So: treat the JVM suite as a safety net that already works and must stay green —
never delete a failing inherited test to get a green gate. Our own code is held to a
higher bar than what we inherited.

### Priority order for new tests

Ordered by what is actually uncovered, not by what sounds important:

1. **Instrumented tests (`app/src/androidTest`)** — the one genuinely empty bucket.
   Decoder negotiation and surface lifecycle cannot be reached from Robolectric.
2. **Gesture/touch handling** — the area we are actively changing, and absent from
   the inherited suite.
3. **Keyboard/input mapping** — `StreamViewCommitTextTest` covers `commitText` only.
4. **Preference parsing and migration** — `OverlayPreferencesTest` covers the overlay
   subset; everything else is uncovered (inherited snapshot: `DefaultsMigrationTest` has
   since been added).
5. **Anything in `meow/`** — covered by rule 1 in `CLAUDE.md` section 5, listed here for completeness.
