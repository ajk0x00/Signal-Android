# Upstream sync — 2026-12-15

Branch: `sync/upstream-2026-12-15` (based on `main` + one merge commit of `signalapp/Signal-Android`).

| | Before | After |
|---|---|---|
| Upstream base | 8.37.1 (`aa38b25d`) | 8.39.4 (`5242e9cd`) |
| Upstream commits brought in | — | 172 |
| Fork-only commits | 75 (non-merge) | preserved |

## Conflict resolutions (7 files)

| File | Resolution |
|---|---|
| `stories/landing/StoriesLandingFragment.kt`, `StoriesLandingItem.kt` | upstream deleted them (Compose landing); fork's changes ported below |
| `stories/landing/StoriesLandingState.kt` | upstream fields + fork's `savedStoryCount`; upstream's removal of `loadingState` taken as-is |
| `stories/landing/StoriesLandingViewModel.kt` | took upstream's rewrite; re-added the saved-story count refresh (on `ScreenResumed`, off the event loop, errors logged) and the two new events |
| `stories/dialogs/StoryContextMenu.kt` | upstream's signature + fork's `onSaveToCloud` / `onSaveAllToCloud` callbacks, `canSaveAll` and cloud menu items |
| `feature/app-settings/.../AppSettingsState.kt` | union: fork's `showLabsPreferences` + upstream's `onDeviceBackupsEnabled` — then removed `showLabsPreferences` (dead always-true flag; the Labs row renders unconditionally, same behaviour) |
| `gradle/verification-metadata.xml` | upstream base + the 111 fork-only components inserted in sorted order (the fork file had been reformatted wholesale by a different serializer) |

## Ported to the Compose stories landing (upstream `10a28b69`)

Upstream converted the stories list to Compose. The fork's saved-stories affordances were re-implemented there:

- `StoriesLandingState.savedStoryCount`, counted in the ViewModel via `SavedStoriesRepository`
- `StoriesLandingEvent.SavedStoriesClicked` / `SaveStoryToCloudClicked`; matching `StoriesLandingAction.OpenSavedStories` / `SaveStoryToCloud(messageId)`
- `SavedStoriesRow` composable + `SAVED_STORIES_ROW` test tag (shown when count > 0, after the story rows)
- "Save to cloud" item in the Compose row context menu (`MENU_SAVE_TO_CLOUD`)
- `StoriesLandingEntry` handles both actions (`SavedStoriesActivity.intent(...)`, `SaveStoryToCloudJob.enqueue(...)`)

Removed as dead after the port: `stories/saved/SavedStoriesItem.kt`, `res/layout/stories_landing_item_saved_stories.xml` (their strings/plurals stay — the Compose row uses them).

## Still unverified

- **Not compiled.** This host has no Android SDK. Verification is CI: `verify-compile.yml` and `build-debug-apk.yml` run on the PR.
- `gradle/verification-metadata.xml` is a union, not regenerated: it may contain stale entries (older versions of artifacts upstream bumped). Run `./gradlew updateVerificationMetadata` after the first successful build to prune it.

## Fork cleanups applied after the debloat audit of fork-only code (`aa38b25d..origin/main`)

- `SaveStoryToCloudJob`: exceptions now return `Result.retry(defaultBackoff())` instead of `Result.failure()` (the job had `setMaxAttempts(3)` but could never retry); blocking upload runs on `Dispatchers.IO`.
- `ConversationRepository`: slash commands (`/ask`, `/topic`, `/judge`, `/rapabout`) no longer fire for edited or scheduled messages.
- Removed dead code and resources: `CloudStorageObjectInfo`, `CloudStorageServiceHelper.listObjects`, `SavedStoryDatabase.replaceAll` / `getLastSyncTimestamp` / `setLastSyncTimestamp`, `CloudStorageValues.lastSyncTimestamp`, unused strings (`MediaPreviewActivity__save_to_cloud`, `SaveStoryToCloudJob__error` / `__success`, `SavedStoryViewerActivity__loading` / `__playback_error`), unused layout `saved_story_viewer_activity.xml`, duplicate `preferences__mirror_front_camera_videos` in the app module.
- `ChatsSettingsScreen`: hardcoded `"AI Features"`, `"AI Model"`, `"Select AI Model"`, `"Cancel"` moved to string resources.
- `GroqApiClient`: error body is no longer logged in full; the thrown message is capped at 200 chars.
- `upload_apk.py`: dropped the hardcoded `/home/deepunabhi/...` path; CI workflows lost the dead `GEMINI_API_KEY` env.

Reported but deliberately not changed (product/security decisions):

- `cloud_storage_config.json` (service-account key, `devstorage.read_write`) is packaged into APKs and injected by CI — anyone with an APK can read/write the whole bucket.
- Saved stories are partitioned by `Recipient.self().profileName` — user-controlled, not unique; same-name users share a prefix.
- `prompts.xml` contains personal details of named people, baked into every APK.
- `GROQ_API_KEY` sits in `BuildConfig` (extractable); `google-cloud-storage` SDK is heavy for simple blob I/O; the saved-stories JSON store is plaintext and written non-atomically.
