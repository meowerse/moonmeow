# Upstream sync: measurements, cherry-pick data, submodule history

Moved from `CLAUDE.md` (old sections 1, 2 and 4). The rules are in `CLAUDE.md` section 4.
This file holds the dated numbers and the worked examples behind them. Read it when you
plan a sync, cherry-pick an upstream commit, or need to know why the submodule is a fork.
All counts are snapshots; re-measure with the commands below.

*Verified 2026-09-03 against `6c05251f`; the table and counts re-measured 2026-09-24
after the second sync (branch `sync/upstream-2026-09-24`). Re-measure before acting on
it.*

Read the **behind** counts as the load-bearing ones: how far we are *ahead* of a
base grows every time we commit, so it drifts by the time you read this. How far we
are *behind* only moves when they commit.

| | Last commit | vs our HEAD | Releases |
| --- | --- | --- | --- |
| `moonlight-stream/moonlight-android` (`master`) | 2026-09-12 (`b48494cb`, "Version 12.2") | **55 commits by `rev-list`** (54 + 1 merge) — but only 32 not taken in any form, 25 of them Weblate translations (see below); ~646 they lack | **v12.2, 2026-09-12** (after v12.1, 2024-02-28) |
| `ClassicOldSong/moonlight-android` (`moonlight-noir`) | 2026-09-09 (`c5cf27f4`) | **0 commits we lack** — fully current; ~91 they lack | — |

**`rev-list` cannot see cherry-picks.** A picked commit gets a new SHA, so the 55 stays 55
however much we take. What moved on 2026-09-24, classified per upstream non-merge commit
(the `(cherry picked from commit …)` trailers plus `git cherry`):

| Status | Count | Commits |
| --- | --- | --- |
| Picked (trailer) | 19 | 8 on 2026-09-03 (PR #13); `b3a7e32a` `c2e224eb` `8d720748` `9d8b073c` (compileSdk hunk) `6d4c64a5` `ad861490` `31b70030` `5c0c2390` `4eb24a8d` `801dba1b` `98c12beb` on 2026-09-24 |
| Already on our tree, no pick needed | 3 | `9221a0ca` (JDK 17), `583f662a` (8BitDo vendor ID, from Artemis), `3df0103a` (Artemis dropped every < API 21 path) |
| Deliberately not taken | 7 | `0dc4c4fe` (its common-c bump to `874ac95` is inside our pin; its JNI/Java half — µs decode-unit timestamps with epoch normalisation in `MediaCodecDecoderRenderer`, `LI_CTYPE_STEAM` / `LI_CCAP_DUAL_TOUCHPAD` constants — is not: our `callbacks.c` converts µs to ms instead, adapted when the pin moved), `4b2221d3` targetSdk 36 (runtime behaviour change, wants its own PR), `1fa0e2a0` NDK r29 (no pick needs it), `3f114ac7` `578f38f6` AppVeyor (we run GitHub Actions), `b55b4b6d` + `b48494cb` (new-locale entries and upstream's version bump) |
| Weblate translations | 25 | none apply, even with line endings normalised: Artemis rewrote those `strings.xml` files, and `fr` is one of our rebranded locales |

The keyboard-capture half of `ddb674a9` is still out (see `TOUCHPOINTS.md` in this directory).

**The code revived, and on 2026-09-12 so did the releases.** 31 of those 55 upstream
commits landed in 2026-08/09 (26 in 2026-09, 5 in 2026-08); the rest tail back through
2024-12. This section used to say releases were frozen at v12.1 (2024-02-28) and that
upstream was a source of patches, not shipped versions. v12.2 (2026-09-12) ended that.
We still take patches, not releases — `b48494cb` is only their version bump — but do not
assume upstream is unreleased.

Note `master` and `next` in the Artemis repo are **stale** (2024-07-16 and 2024-09-11)
and 573 / 470 commits behind `moonlight-noir` respectively. Always track
`moonlight-noir` — and do not confuse `upstream/master` (Artemis's stale branch) with
`origin-upstream/master` (the real moonlight-stream one).


Re-verify the numbers above with:

```bash
git remote add origin-upstream https://github.com/moonlight-stream/moonlight-android.git  # if absent
git fetch origin-upstream && git fetch upstream
git log -1 --date=short --format='%h %ad %s' origin-upstream/master
git rev-list --left-right --count HEAD...origin-upstream/master        # ~646   55
git rev-list --left-right --count HEAD...upstream/moonlight-noir       #  ~91    0
#   ^ left column is ours-only and drifts as we commit; the right column is the one
#     that matters. Measured 610/54 at 6c05251f, 646/55 and 91/0 on 2026-09-24.
git rev-list --count origin-upstream/master..upstream/moonlight-noir   # 555
git log --date=format:'%Y-%m' --format='%ad' HEAD..origin-upstream/master | sort | uniq -c
gh release list -R moonlight-stream/moonlight-android | head -1        # v12.2, 2026-09-12
git merge-tree --write-tree --name-only HEAD origin-upstream/master 2>/dev/null \
  | sed -n '2,/^$/p' | grep -c .                                       # 26
```

**Cherry-pick feasibility, measured the same day.** Of 10 candidate upstream fixes,
only 2 apply strict-clean; the other 8 need `-3way` because Artemis rewrote the
surrounding context. Expect to read every hunk.

| Commit | What | Applies |
| --- | --- | --- |
| `b9c5eddd` | missing shift modifier for plus key | clean |
| `6d4c64a5` | disable producer throttling on the video surface | clean |
| `abde6021` | controller LED crash/ANR fix | 3-way |
| `3c6a0d12` | rumble broken by deprecated API call | 3-way |
| `0711e236` | UiHelper failing on Meta Quest | 3-way |
| `583f662a` | 8BitDo vendor in `XboxOneController` | 3-way |
| `280454fd` | Xbox Series S/X in `XboxOneController` | 3-way |
| `ddb674a9` | Android 16.1 keyboard capture | 3-way |
| `8974dcda` | Android 15/16 keycodes | 3-way |
| `68adf9ec` | no H.264 constraint/`level_idc` edits on Oreo+ | 3-way |

`31b70030` (libopus 1.6.1 + openssl 4.0.2 — native security deps) is a special case
and the `git apply` check **lies about it**. It fails both strict and 3-way with:

```
error: cannot apply binary patch to '.../libopus/arm64-v8a/libopus.a'
       without full index line
```

That is an artefact of `git show` emitting abbreviated binary patches — it says
nothing about `git cherry-pick`, which works on trees and is not affected. Note this
commit does **not** touch the `moonlight-common-c` submodule at all; it re-vendors
prebuilt native libs. It is 173 files: `Android.mk`, ~160 `openssl/include/**`
headers, and binary `libopus.a` / `libcrypto.a` / `libssl.a` archives. Of those 173,
our tree already matches its parent on 125 and diverges on 48 (`Android.mk` plus ~47
openssl headers), so a real cherry-pick will need merging but is not blocked.

*Measured 2026-09-24:* the real cherry-pick of `31b70030` was clean, and the resulting
`openssl/` and `opus/` trees are byte-identical to upstream's. The "diverges on 48" above
does not reproduce: `git diff --name-only 31b70030^ <our tree> --` over that commit's 173
paths lists only `Android.mk`, both at `6c05251f` and on 2026-09-24.

**The general lesson:** `git apply --check` is a cheap screen for source patches and
useless for anything with binary or submodule content. When it fails, look at *why*
before concluding a commit is unportable.

**Line endings are the other trap.** Many of our Java and resource files are CRLF
(`ControllerHandler.java`, `KeyboardTranslator.java`, `XboxOneController.java`,
`MediaCodecDecoderRenderer.java`, the non-English `strings.xml` files); upstream's are
LF. A plain `git cherry-pick` into one of those conflicts on *every line* of the file,
which reads like a total rewrite and is not. Check with `git show HEAD:<path> | grep -c
$'\r'`, then apply upstream's diff with its hunk lines converted to CRLF and keep the
file CRLF. Never convert the file to LF to make a pick apply: that is a whole-file diff
and every later sync conflicts on it.

Test any candidate before committing to it:

```bash
git show <sha> | git apply --check -          # strict
git show <sha> | git apply --check --3way -   # 3-way fallback
```

### The submodule is part of the sync, and it is a fork

This section used to stop at the app repo. Since 2026-08-25 that is a hole:
`app/src/main/jni/moonlight-core/moonlight-common-c` tracks
`meowerse/moonmeow-common-c` branch `meow` (renamed from `moonlight-common-c`; the old name redirects), not upstream (see the history below). A sync
that merges only the app repo leaves the protocol core behind silently — the pin
does not move on its own, and nothing warns you.

After the app-repo merge:

```bash
cd app/src/main/jni/moonlight-core/moonlight-common-c
git remote -v                      # origin = meowerse fork
git fetch real                     # moonlight-stream/moonlight-common-c; add it if absent
git log --oneline HEAD..real/master | wc -l
git checkout meow
git merge real/master              # NEVER rebase: it would move the pin under the parent
```

Then bump the pin in the parent repo and **rebuild before trusting it** — the JNI
hazard in `CLAUDE.md` section 1 applies to every change here, and `nm -D` alone does not prove it. Grep the
slash-form `FindClass` strings too.

Our own additions on `meow` are public API (`LiSendViewportEvent`,
`LiSendViewportEventForced`, `ConnListenerSetViewport`/`ConnListenerSetViewportV2`,
`LiSendCursorSubscribe`, `ConnListenerCursorPosition`, `LiSendReceiverReport`,
`ConnListenerBitrateApplied`, `LiGetMeowVideoNetworkStats`), so a conflict there is a
real API decision, not a formatting one. Read both sides. The wire format is
`moonlight-common-c/docs/meow-protocol.md`.

**Since 2026-09-24 `meow` shares history with `real/master`.** It used to be an orphan
branch, which is why `git merge real/master` above needed `--allow-unrelated-histories`
the first time. It no longer does: `meow` was re-grafted with a merge commit whose
parents are the old `meow` tip (`78488f25`, still reachable — never force-push `meow`)
and `real/master` `62e0663`. Every later sync is a plain `git merge real/master`.

### Upstream reality check — we track forks, verify against originals

*Measured 2026-08-24; the app-repo rows re-measured 2026-09-03 and both rows again
2026-09-24. Re-measure before acting on it.*

This section used to say "upstream is dormant" is true of the **Android app** and
false of the **protocol core**. The second half still holds. **The first half no
longer does** — the app repo revived in 2026-08 (`fork-rationale.md`). Both moonlight-stream repos are
now alive, and the fork we branched from is the quiet one:

| | Last commit | Status |
| --- | --- | --- |
| `moonlight-stream/moonlight-android` (original app) | 2026-09-12 (`b48494cb`) | **active again, and releasing**: v12.2 on 2026-09-12. 55 commits by `rev-list`, of which 32 are not taken in any form, 25 of those translations |
| `moonlight-stream/moonlight-common-c` (protocol core) | 2026-09-08 (`62e0663`) | **actively developed**; our pin `1869ace` contained `62e0663` when bumped (2026-09-24), 0 behind then. Re-measure |

The old text explained the app repo's recent "last pushed" away as the `weblate`
translation bot pushing to a side branch, and concluded "we are 0 behind / 571 ahead
of it, so there is genuinely nothing to sync from the app." **Both halves are now
wrong**: `master` itself moved, and on 2026-09-03 we were **54 commits behind it**. It is still not
archived — 350 open issues, 37 open PRs — so it remains a maintenance gap rather than
a dead project, but there is now real work to pull. Pull it as cherry-picks (`CLAUDE.md` section 4),
never as a merge (26 conflicting paths, measured there).

**The trap** — historical, kept because the lesson is not. Until 2026-08-25
`.gitmodules` pointed the protocol core at a *fork*, not the original
(`ClassicOldSong/moonlight-common-c`); it now points at `meowerse/moonmeow-common-c`
branch `meow`, which is still a fork:

*Historical, measured 2026-08-24:* the pin was then `c999436` (2025-09-01), **39 commits
behind** the original and 6 ahead. *Current, 2026-09-24:* the pin is the `meow` tip
`1869ace`, which contains `real/master` `62e0663` — 0 behind at the time of the bump.
`git submodule status` reports it clean, because clean only means "matches the pin" — it
says nothing about whether the pin is current, and a submodule's `origin` may not be the
project's origin at all.

What those 39 commits included (all merged into `meow` since):

- `7b026e7` Harden RTSP handling for malformed Session headers and oversized responses — **security**
- `518b244` Rewrite MbedTLS codepaths to use the modern PSA APIs
- `1f76427` Switch to upstream nanors with native SIMD and GFNI runtime dispatching — FEC performance
- `703a069` Bump enet, `e41355e` Bump nanors
- `2600bea` Add support for controllers with dual touchpads

**Why we cannot just repoint at the original.** Of the 6 commits we are ahead, 4
are merges; only two are real patches, and our JNI calls both functions they add:

```c
int LiSendExecServerCmd(uint8_t cmdId);   // 84af637
int LiSendEmptyPayload();                 // c999436
```

Neither symbol exists in `moonlight-stream/moonlight-common-c`. Repointing without
porting them breaks the JNI build. Verify before touching this:

```bash
grep -rhoE 'Li[A-Za-z]+\(' app/src/main/jni/moonlight-core/*.c | sort -u
```

**`sunmeow` (corrected 2026-12-22).** This text used to say sunmeow inherits the same
Apollo pin `c999436`. That was true while sunmeow was based on Apollo. sunmeow is now based
on Sunshine and pins `moonlight-stream/moonlight-common-c` itself (`62e0663`, no fork), so
only moonmeow carries the `meow` fork of the protocol core.

**DONE, 2026-08-25 — and it grew a second purpose.** The submodule now points at
`meowerse/moonlight-common-c` (now `meowerse/moonmeow-common-c`) branch **`meow`**. It carries the two patches above
*and* the client→host viewport message that foveated streaming is built on
(`LiSendViewportEvent`, `LiSendViewportEventForced`, `ConnListenerSetViewport`,
control packet `0x3003`).

**Extended, 2026-09-24 (owner-approved).** `meow` also carries echo v2 (the frame index
a crop takes effect on), the host→client cursor position (`0x3004`) and the client→host
receiver report with the host's applied-bitrate answer (`0x3005`), and was merged with
`real/master` `62e0663`. The pin is `1869ace`.

That second part was an escalation of the "never touch moonlight-common-c" rule, raised and approved: **no Java-layer route
existed.** No message in the existing protocol can carry a rectangle from client to
host, and the whole feature is a new host behaviour. that rule's stated premise — *"nothing
a user complains about is in the protocol"* — is simply false for this one feature.

**This is not a general licence.** The rule stands for everything else and the bar
for a second exception is unchanged: show that no Java-layer route exists, then ask.

**The permanent cost, so nobody rediscovers it the hard way:** the pin no longer
tracks anything upstream directly. Every sync now has two steps, not one — see the
submodule procedure in `CLAUDE.md` section 4 — and `LiSendViewportEventForced` is *public API on our
fork alone*. If merging upstream into `meow` ever becomes expensive, the exit is to
upstream the viewport message itself and retire the fork.

### Every sync check measures against the ORIGINAL, not the fork we branched from

Being current with a fork tells you nothing about being current with the project.
For any submodule or remote, add the real upstream and count:

```bash
git -C <submodule> remote add real https://github.com/moonlight-stream/moonlight-common-c.git
git -C <submodule> fetch real
git -C <submodule> rev-list --count <our-pin>..real/master
```

Do this for the protocol core on the same monthly cadence as the app sync above.

## Why the submodule is a fork (from old section 2)

Sealed does not mean unmaintained: our pin is a fork's, `meowerse/moonmeow-common-c`
branch `meow`. Since 2026-09-24 that branch is merged with the real project's `master` at
`62e0663` (security fixes included) and shares history with it, so "how far behind are we"
is an ordinary `rev-list` count again. Before that it was upstream `874ac95` plus our
viewport additions, 3 behind; earlier still this said 39 behind, which was the old
ClassicOldSong pin `c999436`. `git submodule status` clean does not mean current; measure
against the real project as shown above.
