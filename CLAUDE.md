# moonmeow - agent rules

Android streaming client. Fork of **ClassicOldSong/moonlight-android** (Artemis), branch
`moonlight-noir`. Companion host: `sunmeow`. `AGENTS.md` points here. Section numbers are
cited from code, `ci.yml` and `TOUCHPOINTS.md`; keep them stable.

Reference docs (read when the task needs them):
- `docs/meow/fork-rationale.md`: why Artemis, why applicationId not namespace. Read before proposing a new base or a namespace rename.
- `docs/meow/upstream-sync.md`: dated upstream measurements, cherry-pick data, submodule history. Read when you plan a sync or pick.
- `docs/meow/testing.md` and `android_test_setup.md`: inherited suite, known gaps, test conventions. Read when you add tests or touch test config.
- `docs/meow/TOUCHPOINTS.md`: the registry of upstream edits. Read before editing an upstream file.

## 1. What this repo is

- Base: Artemis `moonlight-noir` (its `master` and `next` are stale), not `moonlight-stream/moonlight-android` (its `master` is
  the "real upstream", remote `origin-upstream`; remote `upstream` is Artemis). Run
  `git remote -v` first: remote names are local and have been confused before.
- Take real-upstream fixes as individual cherry-picks, never merge that branch: a full merge
  conflicts on 26 paths (decoder, input, JNI), measured 2026-09-03.
- applicationId is `meow.alxnko.moonmeow`. The Java namespace stays `com.limelight`.
  A full rename was built and reverted (170 files, invisible to users). Do not rename it.
- Launch with the full component: `meow.alxnko.moonmeow/com.limelight.PcView`. The
  shorthand `.PcView` expands against the applicationId and fails with "Activity class
  does not exist", which looks like a crash.
- JNI binds by mangled name (`Java_com_limelight_nvstream_jni_MoonBridge_*`) and the C side
  uses `FindClass(env, "com/limelight/nvstream/jni/MoonBridge")`. Any package change must
  update both, or the app builds and dies at launch. `nm -D` does not prove it. Also run:
  `grep -rn 'com/limelight' app/src/main/jni --exclude-dir=moonlight-common-c`

## 2. Additive-only (prime directive)

Never modify an upstream file in place when you can add a new one. In order, stop at the
first that works:
1. New class in the `meow/` package (`app/src/main/java/com/limelight/meow`).
2. Subclass or wrap an upstream class.
3. One-line hook in an upstream file that calls into `meow/`. Nothing more.
4. Multi-line upstream edit: needs a `MEOW-TOUCH` marker (section 3) and a PR rationale.

Forbidden without human sign-off: renaming upstream symbols, files or namespaces;
reformatting upstream files; changing an upstream signature; drive-by cleanups.

Never touch the `moonlight-common-c` submodule (protocol core, at
`app/src/main/jni/moonlight-core/moonlight-common-c`). If you think you need a protocol
change, show that no Java-layer route exists, then escalate. The one approved exception is
the viewport/cursor/receiver-report messages on branch `meow` of
`meowerse/moonmeow-common-c` (history in `docs/meow/upstream-sync.md`; its own rules are
in that repo's CLAUDE.md). A change there needs a pin bump here.

## 3. Touch-point registry

```java
// MEOW-TOUCH(zoom): forward touch events to our zoom controller
if (MeowZoom.onTouch(event)) return true;   // <- the entire edit
```

Every marker is recorded in `docs/meow/TOUCHPOINTS.md`. Before each sync run
`git grep -n 'MEOW-TOUCH' -- app/src`. Keep it short: a growing registry means features are
welded into upstream code. Files outside `app/src` (for example `proguard-rules.pro`) are
recorded in the registry without the token, so the grep stays exact.

Repairing an inherited test that upstream drift broke needs no marker (it moves toward
upstream): fix in place, explain the cause in the commit. A test edited for one of our
features does get a marker.

## 4. Syncing with upstream

Monthly at minimum.

- Artemis (`upstream/moonlight-noir`): merge.
  `git merge-tree --write-tree --name-only HEAD upstream/moonlight-noir` shows conflicts
  without touching the tree. Run `git branch backup/sync-$(date +%Y%m%d)` before resolving.
- Real upstream (`origin-upstream/master`): cherry-pick individual fixes with `-x`. Test a
  candidate with `git show <sha> | git apply --check -` (add `--3way`). `--check` is
  useless for binary or submodule content: find out why it failed before calling a commit
  unportable.
- Never `--ours`/`--theirs` or `-X ours/theirs`. Read both sides of every hunk; if a side's
  intent is unclear, stop and ask a human. Delete-versus-edit and renames lose content most.
- Loss check after committing the merge: `git log --oneline HEAD..backup/sync-<date>` must print
  nothing (no commit of ours is missing), read `git diff backup/sync-<date>` for dropped lines,
  and `git grep -nE '^(<<<<<<<|=======|>>>>>>>)'` (no markers). A merge resolution
  is new, unreviewed code: run the gate.
- CRLF trap: many Java and resource files are CRLF (`ControllerHandler.java`,
  `KeyboardTranslator.java`, non-English `strings.xml`), upstream's are LF, so a plain
  cherry-pick conflicts on every line. Check `git show HEAD:<path> | grep -c $'\r'`, convert
  the diff's hunks to CRLF, keep the file CRLF. Never convert a file to LF to make a pick apply.
- Submodule: the sync is two steps. After the app merge, in the submodule:
  `git fetch real` (remote `real` = `moonlight-stream/moonlight-common-c`, add if absent),
  `git checkout meow`, `git merge real/master`. Never rebase `meow` or force-push it (the
  old tip `78488f25` must stay reachable). Bump the pin here, rebuild, and re-run the JNI
  grep from section 1. `git submodule status` clean says nothing about currency: count
  `rev-list <pin>..real/master` against the real project.

## 5. Testing

1. Every class in `meow/` ships with unit tests.
2. Every bug fix starts with a failing test.
3. Extract logic from Activities and Views into plain classes so it is testable.
4. Anything touching the decoder or surface needs an instrumented test (they break per
   device; JVM tests miss them). That means creating `app/src/androidTest`, which does not
   exist yet.
5. Runtime verification is mandatory for UI changes (below).

Never delete a failing inherited test to get green. Run Gradle on JDK 21 (CI
does): Robolectric needs it for SDK 36/37. The app still compiles to Java 17 bytecode.

Runtime check:

```bash
./gradlew assembleNonRoot_gameRelease
adb install -r app/build/outputs/apk/nonRoot_game/release/*arm64-v8a*.apk
adb logcat -c && adb shell am start -n meow.alxnko.moonmeow/com.limelight.PcView
sleep 5 && adb logcat -b crash -d      # must be empty
```

A green build is not a running app: this repo shipped one that crashed on launch.
`robolectric.properties` at the repo root is not on the test classpath and does nothing.

## 6. The gate: run before every push

```bash
./gradlew assembleNonRoot_gameRelease      # lintVital runs here
./gradlew testNonRoot_gameReleaseUnitTest  # all must pass
```

Then the runtime check in section 5. Red gate: nothing gets pushed. CI (`ci.yml`, on pull
requests and pushes to `moonlight-noir`) runs `lintVitalNonRoot_gameRelease`, the unit
tests and `assembleNonRoot_gameDebug`; it does not build the signed release or run the
device check. Never add a lint baseline to silence `lintVital`: fix the cause (it once
failed on 12 dead strings, which were deleted).

## 7. Signing

The release keystore and `keystore.properties` live outside git (`.gitignore` covers
`keystore.properties`, `*.jks`, `local.properties`). Never commit them, and CI fails if they
are tracked. Back up both off-machine: Android needs the same key to update an
installed app, and losing it means every user uninstalls and loses settings and paired
hosts. Check before any commit that adds build files.

## 8. Security

- Never weaken pairing: the PIN exchange stops arbitrary network devices streaming the host.
- Never log secrets: no certificates, keys or PINs in logcat.
- Validate host-supplied data before use.
- New dependencies need justification: this app holds credentials for the user's desktop.

## 9. Working in parallel and reporting

One feature per branch, in its own `meow/` class. Two agents must not edit the same upstream
file in a cycle (coordinate through `TOUCHPOINTS.md`). Rebase on the synced base before a PR.
Report verified (output shown), assumed and not done (and why); "should work" is not a status.
