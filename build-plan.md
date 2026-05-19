# Nabu Voice Studio Build Plan

Date: 2026-05-19
Repo inspected: https://github.com/mewmix/nabu, branch `latest`, HEAD `2325cc3f75902ee8b1aaba0b46d4423b6b00655e`
Reference image: three-screen Android concept for `Nabu Voice Studio`, plus first-run onboarding requirement from Dustin on 2026-05-18.

## Product Goal

Turn Nabu into a focused Android app that lets a user create an account, install the best-fit offline voice model for their phone, import written content, choose a local voice, generate narration offline, then save or share the result.

The product promise should be narrow and obvious:

> Import content. Choose a voice. Generate and export audio offline.

This is not a general AI workbench, chatbot, model demo, or library manager. The concept image is a three-step creator flow:

0. First-run setup: `Create Account` -> `Choose Offline Voice Model` -> `Download Model` -> `Ready`
1. `Import Content`
2. `Choose Voice`
3. `Generate & Export`

## First-Run Onboarding Requirements

The first-time user flow should happen before the main `Import Content` screen.

Purpose:

- Capture a lightweight user account for lifecycle marketing, onboarding follow-up, feature announcements, and retention.
- Store user preferences in a small online database so preferences can survive reinstall/device changes.
- Inspect the Android device and recommend the most efficient compatible offline voice model.
- Make model size, storage impact, and readiness obvious before the user enters the main workflow.

Required first-run screens:

1. `Create Account`
   - Email/password or magic-link account creation.
   - Optional name/use-case field for personalization and marketing segmentation.
   - Clear consent language for product updates and preference sync.
   - User preference sync target: selected voice, speed, language, model choice, recent onboarding state, and marketing consent.

2. `Find Best Offline Voice`
   - Inspect device capability locally:
     - Android version/API level
     - CPU ABI
     - RAM class
     - free storage
     - available accelerator/runtime support where detectable
     - battery/thermal constraints where feasible
   - Recommend a default model profile:
     - `Best for this phone`
     - `Smaller download`
     - `Higher quality`
   - Let the user choose the recommendation or another compatible model.
   - Show estimated model size before download.

3. `Download Voice Model`
   - Show chosen model, file size, expected disk space after install, and whether Wi-Fi is recommended.
   - Download with progress, pause/retry, and failure recovery.
   - Verify model file integrity before marking ready.
   - Register installed model in local storage and synced preference DB.

4. `Ready`
   - Confirm the offline voice engine is installed.
   - Offer a tiny voice preview if possible.
   - Continue into `Import Content`.

Important product constraint:

- Account creation is useful for marketing and preference sync, but it must not undermine the offline promise. The core generation path should still run locally after setup. If the account/database is unavailable, the app should degrade gracefully with local-only preferences where practical.

Online database requirements:

- Minimal account profile:
  - user id
  - email
  - created timestamp
  - marketing consent
  - onboarding completed timestamp
  - device class summary
  - selected model profile id
  - default voice id
  - default speed
  - language/locale preference
- Do not store imported documents, generated audio, or private text by default.
- Treat content privacy as part of the product promise: user files stay on device unless the user explicitly shares/exports them.

Model recommendation requirements:

- Use a model catalog shipped with the app or fetched during setup.
- Each model profile should include:
  - id
  - display name
  - quality tier
  - required runtime
  - supported ABIs
  - minimum RAM/storage
  - download size
  - installed size
  - supported voices/languages
  - expected speed/quality notes
- Recommendation should be deterministic and explainable in one line, e.g. `Recommended because it fits your phone and uses 420 MB less storage than High Quality.`

Onboarding exit criteria:

- User account exists or local-only fallback is explicitly selected if allowed.
- User preference record is created or queued for sync.
- A compatible offline model is installed and verified.
- App can generate a short local voice preview.
- User lands on the main `Import Content` screen.

## Visual Requirements From The Concept

The app should match the concept's product shape:

- App name shown simply as `Nabu Voice Studio`.
- Cream/off-white background.
- Warm peach primary cards/buttons.
- Muted green secondary action.
- Large rounded rectangular touch targets.
- Minimal top chrome; no bottom tab bar in the primary flow.
- Simple black line icons for import actions.
- Voice cards with avatar, name, style label, and preview play button.
- Speed control with slider and 1.0x value.
- Small `Offline available` badge.
- Waveform-centered generation/review screen.
- Large central play button on waveform.
- Progress label and percent.
- Primary export CTA: `Save MP3`.
- Secondary CTA: `Share`.

First-run onboarding should use the same visual language:

- Cream/off-white background.
- Warm peach primary CTA.
- Muted green success state.
- Rounded setup cards, but no dense technical dashboard.
- Device/model details summarized in human language.
- Model size shown prominently before download.
- Setup progress shown as a short four-step rail: `Account`, `Device`, `Model`, `Ready`.

This visual direction matters because it forces the architecture to serve a very simple workflow. Existing Nabu lab screens should move behind an Advanced/Lab entry, not compete with this flow.

## App Requirements

### Screen 1: Import Content

The first screen is a clean import menu with four primary actions:

- `Paste Text`
- `Import PDF`
- `Article Link`
- `EPUB`

Required behavior:

- Paste text opens a text editor/import sheet.
- Import PDF uses Android document picker and current PDF extraction.
- EPUB uses Android document picker and current EPUB extraction.
- Article Link accepts a URL, fetches readable article text where feasible, and gracefully explains when extraction fails.
- Imported content becomes a narration draft.
- The app should show a short preview/edit step before voice selection if extraction needs confirmation.

Implementation note:

- PDF/EPUB/TXT extraction already exists through `TextExtractor` and `DocumentReader`.
- Article Link is the biggest new ingestion path. V1 can support pasted article text first, then URL extraction with a small readable-content fetcher.

### Screen 2: Choose Voice

The second screen should expose voices, not engines.

Visible voice cards in the concept:

- `Sarah` - `Warm`
- `David` - `Professional`
- `Emily` - `Friendly`

Required behavior:

- Each voice has an avatar or generated/persona image.
- Each voice has a one-tap preview play button.
- Voice cards map to internal Nabu engine/style/model settings through `VoicePreset`.
- User can adjust speed with a slider.
- Current speed value is visible, default `1.0x`.
- Offline availability is clear before generation.
- Engine/runtime/model details are hidden by default.

Implementation note:

- Current Nabu exposes Kokoro, Supertonic, and Soprano details too directly for this app.
- Add curated voice presets over the existing TTS stack.
- Keep advanced style/mixer controls available only under `Advanced`.

### Screen 3: Generate & Export

The third screen is both generation status and review/export.

Required behavior:

- Show waveform visual.
- Show large play/pause button.
- Show `Progress: ...` and percent.
- During generation, progress advances by chunk.
- After generation, status becomes complete and playback is available.
- User can save audio.
- User can share audio through Android share sheet.

Export target:

- The concept says `Save MP3`.
- Existing Nabu export appears WAV-oriented.
- Product requirement should be MP3, but implementation can phase this:
  - MVP: generate WAV internally and export WAV if MP3 encoder is not yet available.
  - Target V1: encode/export MP3 and use `Save MP3` in the UI.

## Current Repo Reality

Nabu already contains most hard technical primitives:

- Android/Kotlin/Jetpack Compose app.
- TTS engines: Kokoro, Supertonic, Soprano through ONNX Runtime.
- Document ingestion via `TextExtractor`: PDF, EPUB, TXT/text fallback.
- Chunking into playable units via `DocumentReader`.
- Book playback workflow in `BookScreen` and `BookViewModel`.
- Project persistence through `ProjectManager` / SQLite.
- Pregenerated line-audio cache.
- Audio save/export helpers using WAV.
- Bottom navigation currently exposes Basic, Mixer, Book, Chat, More.

The gap is not core capability. The gap is productization:

- One guided flow instead of multiple lab tabs.
- Voice presets instead of engine settings.
- A reusable generation service instead of generation logic inside UI.
- Export/share designed around a finished audio artifact.
- MP3 target instead of only WAV.

## Product Architecture

### Recommended Approach

Build `Nabu Voice Studio` as the default surface inside the existing Android app module first.

Do not fork a separate app yet. Existing internals are tied to Android context, model managers, settings managers, TTS managers, and Compose screens. A new focused product layer can reuse what already works while hiding lab complexity. Add onboarding as a readiness gate before the Voice Studio flow.

### New Package

Likely package:

- `app/src/main/java/com/mewmix/nabu/voicestudio/`

Create:

- `VoiceStudioFlow.kt`
- `OnboardingFlow.kt`
- `CreateAccountScreen.kt`
- `DeviceModelRecommendationScreen.kt`
- `ModelDownloadScreen.kt`
- `OnboardingReadyScreen.kt`
- `ImportContentScreen.kt`
- `PasteTextScreen.kt`
- `ArticleLinkScreen.kt`
- `ContentPreviewScreen.kt`
- `ChooseVoiceScreen.kt`
- `GenerateExportScreen.kt`
- `VoiceStudioViewModel.kt`
- `NarrationDraft.kt`
- `NarrationProject.kt`
- `VoicePreset.kt`
- `UserProfile.kt`
- `DeviceCapabilityProfile.kt`
- `OfflineModelProfile.kt`
- `ModelCatalog.kt`
- `ModelRecommendationService.kt`
- `ModelDownloadManager.kt`
- `NarrationGenerator.kt`
- `AudioExporter.kt`

Keep existing `BookScreen`, `MixerScreen`, `BasicScreen`, and `Chat` screens accessible from an Advanced/Lab menu.

## Data Model

Add a product-specific model instead of overloading book playback state.

`NarrationProject` should store:

- id
- title
- source type: pasted text, pdf, epub, article link, txt
- source URI or URL when applicable
- extracted/editable text
- chunks
- selected voice preset id
- speed
- generation status
- progress percent
- generated audio path/URI
- export format
- created/updated timestamps

`VoicePreset` should store:

- id
- display name
- style label
- avatar asset
- preview sample asset or generated sample
- engine key
- model/style config
- default speed
- offline availability state

`UserProfile` should store:

- user id
- email
- display name or optional first name
- marketing consent
- onboarding completed state
- synced preference version

`DeviceCapabilityProfile` should store:

- Android API level
- CPU ABI
- RAM class
- free storage at setup
- available runtime/accelerator hints
- device performance tier: low, balanced, high

`OfflineModelProfile` should store:

- id
- display name
- quality tier
- download size
- installed size
- minimum RAM/storage
- supported ABI/runtime list
- bundled voice presets
- recommendation copy

`UserPreferences` should store locally and sync online:

- selected model profile id
- default voice preset id
- default speed
- language/locale
- onboarding completed timestamp
- marketing consent timestamp

## Implementation Phases

### Phase 0 - First-Run Account And Model Setup

Goal: make a new install reach a verified offline voice-ready state before the user imports content.

Tasks:

- Add `OnboardingFlow` before `VoiceStudioFlow`.
- Build account creation/sign-in screen.
- Add minimal online profile/preference sync API.
- Add local account/session state so onboarding is not repeated unnecessarily.
- Add `DeviceCapabilityProfile` collection.
- Add `ModelCatalog` with compatible offline model profiles and model sizes.
- Add `ModelRecommendationService`.
- Build model recommendation screen with:
  - recommended model
  - smaller/lighter alternative
  - higher-quality alternative when device supports it
  - storage size shown before download
- Add `ModelDownloadManager` with progress, retry, integrity check, and installed-model registration.
- Add ready screen that confirms local voice model availability and moves into `Import Content`.

Acceptance:

- Fresh install asks user to create/sign into an account.
- Account/profile preferences can be stored online.
- Device inspection produces a recommended model.
- User can choose the recommendation or another compatible model.
- Model size is visible before download.
- Download progress reaches `Done` only after integrity verification.
- The main app opens only after a compatible offline model is installed or the app explicitly enters a constrained local-only fallback.

### Phase 1 - Product Shell Matching The Concept

Goal: make the app open as `Nabu Voice Studio` and follow the three-screen flow.

Tasks:

- Add `VoiceStudioFlow` as the default post-onboarding route.
- Remove bottom-tab navigation from the primary flow.
- Build the three main screens:
  - `Import Content`
  - `Choose Voice`
  - `Generate & Export`
- Add simple step state in `VoiceStudioViewModel`.
- Add visual styling constants for cream background, peach buttons, green share button, rounded cards, and simple icon buttons.
- Add Advanced/Lab entry for existing Nabu screens.

Acceptance:

- Fresh app open shows `Nabu Voice Studio` and the `Import Content` screen.
- User can move through the three concept screens with placeholder/generated data.
- Existing lab screens are still reachable, but no longer the main experience.

### Phase 2 - Import Content

Goal: make the import buttons real.

Tasks:

- Implement `Paste Text`.
- Wire Android document picker for `Import PDF`.
- Wire Android document picker for `EPUB`.
- Reuse `TextExtractor` for PDF/EPUB/TXT extraction.
- Add `Article Link` input screen.
- For Article Link V1, support:
  - pasted URL
  - basic fetch/readability extraction if network is available
  - clear fallback asking user to paste article text if extraction fails
- Add `ContentPreviewScreen` for title, editable text, word count, estimated duration, and extraction warnings.

Acceptance:

- User can create a narration draft from pasted text.
- User can create a narration draft from PDF and EPUB.
- Bad extraction is visible before generation.
- Article Link fails gracefully instead of pretending to work.

### Phase 3 - Voice Presets

Goal: replace engine choice with human voice choice.

Tasks:

- Create `VoicePreset` abstraction over current TTS engine/style/model settings.
- Define default presets:
  - `Sarah` / `Warm`
  - `David` / `Professional`
  - `Emily` / `Friendly`
- Map each preset to working local Nabu TTS settings.
- Add preview generation/playback per preset.
- Add speed slider, default `1.0x`.
- Add offline availability badge based on required model files.
- Add missing-model CTA that downloads/selects the needed local model where current Nabu supports that.

Acceptance:

- User selects from named voices, not engines.
- Preview buttons play short samples.
- Speed setting persists into generation.
- User knows whether a voice is available offline before tapping generate.

### Phase 4 - Narration Generation Service

Goal: extract reusable generation from existing Book flow.

Tasks:

- Move full-book/full-text generation logic out of `BookScreen` into `NarrationGenerator`.
- Input:
  - chunks or text
  - `VoicePreset`
  - speed
  - output format target
- Output:
  - generated audio file path/URI
  - duration
  - status metadata
- Add progress by chunk.
- Add cancellation.
- Persist generation state.
- Handle partial failure/retry.
- Keep screen awake or use a foreground/background-safe generation path for longer content.

Acceptance:

- A pasted short text can generate complete local narration.
- Progress updates reach 100%.
- Generated output can be played on the `Generate & Export` screen.
- Generation survives normal UI recomposition without restarting.

### Phase 5 - Waveform Review And Export

Goal: make the final screen match the concept and produce a useful file.

Tasks:

- Build waveform visualization:
  - MVP: generated static waveform from audio amplitude or chunk timing.
  - Later: interactive scrub waveform.
- Add large central play/pause button.
- Add progress label and percent.
- Add `Save MP3` button.
- Add `Share` button using Android share sheet.
- Add `AudioExporter`:
  - existing WAV export path first
  - MP3 encoder integration for target V1
- Save to user-visible media/documents location.
- Store export URI in project.

Acceptance:

- User can play generated narration.
- User can save the result.
- User can share the result to another Android app.
- If MP3 is unavailable in MVP, UI truthfully says `Save WAV`; switch to `Save MP3` only when MP3 export works.

### Phase 6 - Recent Projects And Recovery

Goal: make the app usable repeatedly without becoming a project-management app.

Tasks:

- Persist narration projects.
- Add a small recent drafts/projects area below the four import buttons, or behind a compact history button.
- Resume unfinished draft/generation.
- Let user rename project/output.
- Let user delete local draft/output.

Acceptance:

- A generated narration is discoverable after app restart.
- A draft survives app restart.
- User can clean up outputs.

### Phase 7 - Polish, Tests, And Device Reality

Goal: make the app reliable enough for a real Android demo.

Tasks:

- Add unit tests for:
  - `VoicePreset` mapping
  - narration project serialization
  - text/chunk estimation
  - bad extraction states
  - generation failure paths
- Add instrumented smoke test:
  - open app
  - paste text
  - choose Sarah/Warm
  - generate short audio
  - play
  - share/save intent appears
- Measure:
  - short text generation time
  - medium PDF generation time
  - memory pressure
  - output file size WAV vs MP3

Acceptance:

- Short text flow works repeatedly after app restart.
- Demo path is stable on the target Android phone.
- Long-content constraints are documented in-app or in release notes.

## Main Refactors Needed

1. Add first-run onboarding and model readiness gate.
   - The product needs account capture, synced preferences, device inspection, compatible model selection, model size disclosure, download, verification, and a `Done` state before import.
   - This should be implemented as a product layer, not scattered across voice/import screens.

2. Pull narration generation logic out of `BookScreen`.
   - Current full-book save logic is too UI-coupled.
   - Product flow needs a service callable from ViewModel/tests.

3. Add a Voice Studio project model.
   - Current project/book state is playback-oriented.
   - Voice Studio needs source, extracted text, chunks, voice preset, speed, generation status, and exported output.

4. Add `VoicePreset`.
   - The product sells Sarah/David/Emily-style voice choices.
   - Kokoro/Supertonic/Soprano should become implementation details.

5. Add article URL ingestion.
   - This is visible in the concept and not covered by the prior PDF/EPUB/TXT plan.
   - Scope carefully; URL readability can be brittle.

6. Add MP3 export path.
   - Concept says `Save MP3`.
   - Existing WAV export is useful but not enough for the final product promise.

7. Replace primary navigation.
   - The current bottom-nav workbench structure conflicts with the concept.
   - The product should feel like one focused flow, with lab tools tucked away.

## MVP Cutline

The smallest demo that matches the image:

1. Fresh install opens onboarding.
2. User creates account.
3. App inspects device and recommends an offline voice model.
4. User sees model size, downloads the model, and reaches `Done`.
5. App opens to `Nabu Voice Studio`.
6. `Paste Text` works.
7. Three voice cards appear: Sarah, David, Emily.
8. Speed slider works.
9. One voice generates local narration.
10. Final screen shows waveform, play button, progress complete, save, and share.
11. Export can be WAV internally, but UI should only say `Save MP3` once MP3 is real.

Next additions, in order:

1. PDF import.
2. EPUB import.
3. MP3 export.
4. Article Link extraction.
5. Recent projects.

This ordering protects the core loop before spending time on brittle article extraction or long-document edge cases.

## Biggest Risks

- Account creation can add friction before the user sees value. Keep it short and make the offline setup benefit clear.
- Marketing/preference sync must not create privacy confusion. Do not upload user documents or generated audio by default.
- Device/model recommendation can become a support burden if it is not deterministic and transparent.
- Model downloads can fail on weak connections; retries, integrity checks, and partial downloads matter.
- MP3 export may require adding an encoder dependency or Android MediaCodec path.
- Long-form generation may be slow/hot on lower-end Android devices.
- PDF extraction quality may damage perceived voice quality.
- Article Link extraction is inherently unreliable across websites.
- Current generated output is WAV-oriented and may produce large files.
- Model download/setup friction can break the offline promise if not handled cleanly.
- Existing UI-coupled generation logic needs refactoring before the final screen can be robust.

## Recommendation

Build `Nabu Voice Studio` as a product layer over Nabu's existing offline TTS/document stack. The concept should be treated as the MVP contract, with a required first-run setup in front of it: create account, inspect device, recommend compatible offline model, disclose model size, download/verify, then enter the three-screen content flow.

The technical path is straightforward: keep the current engines, extraction, and playback capabilities; add a setup/readiness layer for account and model install; hide engine complexity behind a guided Compose flow and a reusable `NarrationGenerator`. Prove the end-to-end loop with account creation -> model download -> pasted text first, then add PDF/EPUB, MP3, article links, and recent projects.
