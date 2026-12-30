# Capy Reader TTS fork

Fork of [jocmp/capyreader](https://github.com/jocmp/capyreader) with article read-aloud (TTS) ported from
[mjhfunctionalashtanga/capyreader `read-aloud`](https://github.com/mjhfunctionalashtanga/capyreader/tree/read-aloud) / PR #2186 onto current main.

## Releases / Obtainium

- Releases: https://github.com/schtritoff/capyreader/releases
- Obtainium: add `https://github.com/schtritoff/capyreader`
- Direct latest APK: https://github.com/schtritoff/capyreader/releases/latest/download/app-free-release.apk
- Package: `com.capyreader.app` (free flavor), signed with the fork's own release key.
  The official Capy Reader has a different signature: uninstall it before installing this APK.
  Future releases from this fork update normally in Obtainium.

## Using read-aloud

- Open an article -> toolbar voice icon (RecordVoiceOver) starts reading from the top.
- While reading: skip back 10s, play/pause, skip forward 10s, stop; speed menu (gauge icon) offers
  speed, pitch and voice (Automatic picks an installed voice matching the article language).
- Works with the system TTS engine, including SherpaTTS (download the matching language model in SherpaTTS first).
- Playback runs through media3, so it continues with the screen off and shows notification/lock-screen controls.

## Releasing

1. Bump `versionCode` / `versionName` in `app/build.gradle.kts`.
2. Commit, then push a tag matching `v*-tts*`, e.g. `git tag v2026.12.1219-tts.2 && git push origin v2026.12.1219-tts.2`.
3. The `Release TTS APK` GitHub Actions workflow builds `assembleFreeRelease` and publishes the APK.
   (It can also be run manually with a tag input.)

## Weekly automatic upstream sync

`.github/workflows/sync-upstream.yml` runs weekly (Monday 06:00 UTC) and checks only upstream stable releases
(non-prerelease, non-draft tags; `-nightly` tags are ignored). When a new stable release appears it merges the
release tag into `main`, bumps `versionCode`/`versionName` (`<tag>-tts.1`), updates `.github/upstream-release`,
pushes tag `v<tag>-tts.1`, and calls `release-tts.yml` to build/publish the APK. Merge conflicts abort the sync
and open/update a fork issue.

Signing secrets are stored in the fork (`ENCODED_RELEASE_KEYSTORE`, `PROP_KEY_ALIAS`,
`PROP_KEY_PASSWORD`, `PROP_STORE_PASSWORD`). The local copy is in `release.keystore`,
`secrets.properties`, and `signing.env` (all excluded from git; back them up to keep update signing working).
