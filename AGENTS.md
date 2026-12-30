# AGENTS.md

**Stop. Read the [README.md](./README.md) before doing anything.**

If you are an AI agent or a contributor using AI-assisted tooling, you must read and follow the contributing guidelines in the README before opening a pull request.

Key points:

- **Ask before submitting a PR.** Do not open unsolicited pull requests. See the [Pull Requests](./README.md#pull-requests) section.
- **Search existing discussions and issues first.** Do not create duplicate reports or requests.
- **Follow the project's code style and architecture.** Do not restructure, refactor, or "improve" code that wasn't requested.

PRs that ignore these guidelines will be closed.

---

# Local fork notes (schtritoff/capyreader TTS fork)

This folder is a local clone of the `schtritoff/capyreader` fork at `/root/projects/capyreader-tts`.
Upstream is `https://github.com/jocmp/capyreader` (remote `upstream`); fork origin is `https://github.com/schtritoff/capyreader`.

**Do not open unsolicited PRs/issues against upstream `jocmp/capyreader`.** This fork exists to build a signed APK with read-aloud/TTS for personal Obtainium use.

## What this fork adds

Port of the TTS read-aloud feature from `mjhfunctionalashtanga/capyreader` branch `read-aloud` / upstream PR #2186 onto current upstream main. Key files:

- `app/src/main/java/com/capyreader/app/ui/articles/audio/ArticleTextToSpeech.kt` — HTML→plain text, chunking (~3500 chars), `TextToSpeech.synthesizeToFile`, voice/language selection; handles engines without voice enumeration (SherpaTTS) via `isLanguageAvailable` + language detection.
- `.../ui/articles/audio/AudioPlayerController.kt` — `readAloud()` progressive synthesis into WAV chunks, media3 controller, position/duration, skip/pause/resume/stop.
- `.../ui/articles/audio/PlaylistTimeline.kt` — treats synthesized chunks as one seekable timeline.
- `.../ui/articles/audio/MediaPlaybackService.kt` — `DefaultDataSource` wrapping OkHttp cache for `file://` WAV playback; timeline-aware ±skip.
- `.../ui/articles/detail/ArticleTopBar.kt` — read-aloud/transport buttons and speed menu.
- `.../ui/articles/detail/ReadAloudSpeedMenu.kt` — speed/pitch/voice dropdown (needs `@OptIn(ExperimentalMaterial3Api::class)`).
- `.../ui/articles/detail/ArticleView.kt` — wires controller/preferences to top bar.
- `app/src/main/AndroidManifest.xml` — `<queries>` entry for `android.intent.action.TTS_SERVICE`.
- `app/src/main/java/com/capyreader/app/preferences/AppPreferences.kt` — `readAloudSpeed`, `readAloudPitch`, `readAloudVoice`.
- `app/src/main/res/values/strings.xml` — read-aloud strings.

TTS playback uses the app's existing media3 `MediaPlaybackService` (same one used for podcast enclosures), giving notification/lock-screen controls and screen-off playback. `AudioPlayerController` keeps the existing `player`/`isBuffering`/`currentAudio` flows for `AudioMiniPlayer`.

## Build and release (GitHub Actions only)

Do not install Java/Android SDK or other dev dependencies on the host. Builds run in GitHub Actions via `.github/workflows/release-tts.yml`; Docker is only used if a local `keytool` is needed.

- Release trigger: push tag `v*-tts*` (e.g. `v2026.12.1219-tts.2`) or manual `workflow_dispatch` with a `tag` input.
- Before a new release, bump `versionCode` and `versionName` in `app/build.gradle.kts` (current fork suffix style: `2026.12.1219-tts.N`, versionCode `1219NNN` or similarly monotonic).
- Workflow command: `./gradlew clean assembleFreeRelease --stacktrace`; asset name `app-free-release.apk`, package `com.capyreader.app`, free flavor (no Google services).
- Signing: workflow decodes secret `ENCODED_RELEASE_KEYSTORE` to `release.keystore` and writes `secrets.properties` from `PROP_KEY_ALIAS`, `PROP_KEY_PASSWORD`, `PROP_STORE_PASSWORD`. All four are set as GitHub Actions secrets on the fork.
- Local secret copies (never commit; already gitignored/excluded): `release.keystore`, `secrets.properties`, `signing.env`. Keep them backed up — future Obtainium updates require the same signing key.
- Downloaded release artifacts live in `dist/` (git-excluded, not committed).
- Release notes/process are also in `TTS_NOTES.md`.

## Obtainium / install notes

- Obtainium source: `https://github.com/schtritoff/capyreader`; release asset `app-free-release.apk`.
- Official Capy Reader is signed with a different key and same package name: uninstall the official app before first install (local app data is lost, sync account must be re-added). Future fork releases update normally.
- Read-aloud uses the system default TTS engine; SherpaTTS requires the matching language voice model downloaded in SherpaTTS. UI language (e.g. Serbian) may differ from article language; `ArticleTextToSpeech` detects article language / available voices.

## Weekly upstream sync (GitHub Actions)

`.github/workflows/sync-upstream.yml` runs every Monday at 06:00 UTC (and can be run manually via `workflow_dispatch`):

1. Reads the latest **stable** upstream GitHub release from `jocmp/capyreader` (`prerelease == false`, so nightly tags are ignored).
2. Compares it with `.github/upstream-release` (last upstream release merged into the fork). If same, it exits without doing anything.
3. Otherwise fetches the upstream release tag, merges it into fork `main` with `--no-ff`/`--no-commit`, and:
   - increments `versionCode` in `app/build.gradle.kts` by 1;
   - sets `versionName` to `<upstream-tag>-tts.1`;
   - updates `.github/upstream-release` and commits the merge.
4. Pushes `main`, creates/pushes tag `v<upstream-tag>-tts.1`, then calls the reusable `release-tts.yml` workflow to build and publish the APK (`GITHUB_TOKEN` pushes do not trigger `push` workflows automatically, hence the explicit `workflow_call`).
5. If the merge conflicts, it aborts the merge, opens/comments on a fork issue titled `Upstream sync failed for <tag>`, and fails the run. Resolve locally, update `.github/upstream-release`, bump version and push a release tag, or re-run after fixing.

Manual `workflow_dispatch` of `release-tts.yml` requires an **existing** tag (the workflow checks out `inputs.tag`). Normal releases are created by pushing a `v...-tts...` tag locally or by the weekly sync workflow.

## Working in this folder

- Project folder: `/root/projects/capyreader-tts` (repo root; git branch `tts-read-aloud`, also pushed to fork `main`).
- Remote `origin` = fork, fetch/push branch/history there. Keep release tags on commits whose tree was actually built.
- Use `gh` (authenticated as `schtritoff`) for GitHub operations and `gh run watch <run-id> -R schtritoff/capyreader` to monitor builds.
- Check `git status` before committing; never add `release.keystore`, `secrets.properties`, `signing.env`, or `dist/` to git.

