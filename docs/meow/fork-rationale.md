# Fork rationale: why Artemis, why additive-only, why applicationId and not namespace

Moved from `CLAUDE.md` (old sections 1 and 2). Read this before you propose changing the
base fork, re-basing onto `moonlight-stream/moonlight-android`, or renaming the
`com.limelight` namespace. Counts and dates below were measured on the dates given;
re-measure before acting on them (commands in `docs/meow/upstream-sync.md`).

`moonmeow` forks **Artemis** (`ClassicOldSong/moonlight-android`, branch
`moonlight-noir`), not the original `moonlight-stream/moonlight-android`.

The founding reason was *"upstream is dormant while Artemis is not"*. **That premise
no longer holds as written.** Upstream revived in 2026-08; Artemis went quiet. The
fork is still correct, but on a different ground — read the new one, because the old
one will mislead you.
**Why we still base on Artemis.** Not because upstream is dead — it is not — but
because `moonlight-noir` is **555 commits ahead of `moonlight-stream/master`** (551 on
2026-09-03; Artemis' Right-Alt merge added 4), and
those commits *are* the product moonmeow is built on: explicitly tuned for
desktop/office use rather than gaming — custom virtual buttons, multiple mouse modes
(touchpad / multi-touch / local cursor), custom resolutions. Re-basing onto revived
upstream means abandoning or re-porting all 555. See the conflict measurement below
for what that would cost.

### Decision: cherry-pick from revived upstream, never merge it

*Decided and measured 2026-09-03.*

Both bases are now partially alive — Artemis holds the features, upstream ships the
toolchain and security work — so the tempting move is to merge upstream back in.
**Do not.** A full merge of `origin-upstream/master` conflicts on **26 paths** from a
merge base of 2024-11-14, and they are not just translations:

`Game.java`, `ControllerHandler.java`, `KeyboardTranslator.java`,
`XboxOneController.java`, `MediaCodecDecoderRenderer.java`, `VideoDecoderRenderer.java`,
`MoonBridge.java`, `UiHelper.java`, `callbacks.c`, `Android.mk`, the
`moonlight-common-c` submodule pin, both `build.gradle`s, `AndroidManifest.xml`, plus
12 resource files (10 of them `values-*/strings.xml`, plus `values/arrays.xml` and
`xml/locales_config.xml`).

Decoder, input and JNI conflicting at once, resolved by hand, is precisely the trap the
additive-only rule in `CLAUDE.md` exists to prevent. So the rule is: **take individual fixes, never the branch.**


### Branding: applicationId only, never the namespace

Shipped:
- `applicationId` → `meow.alxnko.moonmeow` (`.debug` variant)
- App label → "Moonmeow", UI strings rebranded in the 6 locales that carried the
  Artemis name (en, fr, ru, vi, zh-rCN, zh-rTW). There are 33 `values-*` dirs and 29
  `strings.xml` files, but the rest never mentioned it — "all 33 locales" was wrong.
  Strings whose *destination* is still Artemis-owned (the release and Obtainium
  links, the `artemistics` performance-log address) deliberately still say Artemis;
  renaming the label without the destination makes the app lie.
- Own release signing key

Deliberately **not** changed: the `com.limelight` Java namespace.

A full namespace rename was implemented, verified, and then reverted. It worked —
including the mangled JNI symbols — but it touched **170 files / 696 occurrences**,
which would conflict on every future upstream merge, and **nothing about it is
visible to a user**. The applicationId is what separates our install from Moonlight
and Artemis; the namespace is invisible.

**If you are ever asked to rename the namespace, re-read this section first.**

That work is recoverable from reflog if the project ever hard-forks and abandons
upstream tracking — it is not lost, just deliberately unmerged.
