# Nabu Voice Studio PRD

Date: 2026-05-19
Status: Gate 0 locked v0.2 · Gate 1 skipped · Gate 2 in-progress
Owner: Dustin / Nabu product exploration

## Product Summary

Nabu Voice Studio is a mobile app that turns text, PDFs, articles, EPUBs, and scripts into spoken audio locally on the user's phone.

The ultimate product scope is iOS and Android. The MVP may prioritize one platform, but the product and architecture should be designed so the core concepts are portable across both platforms.

The first-run experience creates an account, stores lightweight preferences online, recommends the best compatible offline voice model for the user's phone, downloads and verifies that model, then moves the user into the core workflow:

`Import Content -> Choose Voice -> Generate & Export`

## Product Promise

Create useful narration directly on a phone without relying on expensive cloud voice tools or constant connectivity.

## Primary Users

- Mobile-first creators making voiceovers from scripts or posts.
- Educators, tutors, and students turning written material into study audio.
- Small business/social marketers creating simple voice content.
- Accessibility/read-aloud users who want private local processing.
- Field or training users in low-bandwidth settings.

## Platform Strategy

Ultimate scope:
- iOS and Android.

MVP priority:
- Android-first implementation.
- iOS-aware architecture.
- Treat iOS as a first-class future target, not an afterthought.

Architecture principle:
- Keep product models, stage gates, model catalog fields, recommendation logic, account/preference schema, import/generation concepts, and export requirements platform-neutral where possible.
- Keep platform-specific implementation behind Android/iOS adapters:
  - device profiling
  - model download/storage
  - local inference runtime
  - document picker/share sheet
  - audio encoding/playback/export

Important reality:
- The current Nabu codebase is Android/Kotlin-oriented. The MVP implementation should start there, while keeping product contracts, model catalog concepts, account/preference schema, and core flow portable for iOS.

## Gate 0 Locked Decisions

- MVP platform: Android-first implementation, iOS-aware architecture.
- Device/model strategy: one `Balanced` model path for MVP. Do not introduce Lite/Studio tiers yet.
- First demo path: `account -> model recommendation -> model download -> paste text -> choose Sarah -> generate -> play -> export`.
- Account policy: show account creation, but include a very visible `Continue local-only` option.
- Privacy boundary: preferences/account data may sync online; imported content, documents, and generated audio stay local by default.
- Gate 1 owns implementation readiness: capture Alex's existing Nabu test results, lock the Balanced device/model spec, and translate known low-end Android performance into build requirements.

## Core User Jobs

1. I want to turn a document or text into audio quickly.
2. I want the app to pick a voice model that actually works on my phone.
3. I want to know how much storage the voice model will use before downloading.
4. I want to create and export audio even when I am offline after setup.
5. I want my preferences remembered without uploading my private content.

## MVP Flow

### First-Run Onboarding

1. Create account
   - User enters email/password or magic link.
   - User can optionally add name/use case.
   - User sees marketing/preference sync consent.
   - App creates minimal online profile.
   - App shows a very visible `Continue local-only` option for users who do not want an account during setup.

2. Device check
   - App inspects Android version, CPU ABI, memory class, free storage, and available runtime/acceleration hints.
   - App determines whether the phone can support the MVP `Balanced` model path.

3. Offline model recommendation
   - App recommends the single MVP `Balanced` model when compatible.
   - The model card shows download size and installed size.
   - If the phone cannot support the Balanced model, the app should explain that the current MVP is not supported on this device.

4. Model download
   - App downloads selected model.
   - Progress is visible.
   - App supports retry after failure.
   - App verifies file integrity before marking setup complete.

5. Ready
   - App confirms offline voice model is installed.
   - App offers a short voice preview.
   - User taps `Start importing`.

### Main App Flow

1. Import Content
   - Paste Text
   - Import PDF
   - Article Link
   - EPUB
   - Later: Android share-sheet import

2. Preview Content
   - Show extracted/editable text.
   - Show title, word count, estimated duration, and extraction warnings.
   - User can continue, edit, or cancel.

3. Choose Voice
   - Voice cards: Sarah/Warm, David/Professional, Emily/Friendly.
   - Preview button per voice.
   - Speed slider, default 1.0x.
   - Offline availability badge.

4. Generate & Export
   - Generate narration locally.
   - Show progress by chunk.
   - Show waveform/review playback.
   - Export/save audio.
   - Share via Android share sheet.

## Functional Requirements

### Account & Preferences

- Create account or sign in.
- Show `Continue local-only` as a first-class visible option.
- Store minimal profile online:
  - user id
  - email
  - created timestamp
  - marketing consent timestamp
  - onboarding completed timestamp
  - device class summary
  - selected model profile id
  - default voice id
  - default speed
  - language/locale preference
- Store local preferences for offline use.
- Queue sync if account database is temporarily unavailable.
- If user chooses local-only, store all preferences locally and allow account creation later.

### Privacy Boundary

- Do not upload imported text, documents, or generated audio by default.
- Account system is for marketing consent and preference sync, not content storage.
- Any future cloud backup/import feature must require explicit user opt-in.

### Device Profiling

- Capture Android API level.
- Capture supported CPU ABIs.
- Capture RAM class/available memory where Android permits.
- Capture free storage.
- Detect supported runtime hints where feasible.
- Produce a simple user-facing compatibility result for the MVP Balanced model:
  - supported
  - unsupported
  - unknown/needs testing

### Model Catalog

Each model profile must include:

- id
- display name
- quality tier
- supported ABIs
- minimum Android/API requirement
- minimum RAM/storage requirement
- download size
- installed size
- checksum/integrity metadata
- compatible voice presets
- recommendation copy

For MVP:
- Include one Balanced model profile only.
- Do not add Lite/Studio model tiers until after the Balanced path is implemented and real usage suggests a need.

### Recommendation Engine

- Must return a deterministic recommendation from device profile + model catalog.
- Must explain the recommendation in one sentence.
- Must filter out incompatible models.
- Must show storage requirements before download.
- For MVP, must recommend the single Balanced model when compatible.

### Model Download

- Download selected model.
- Show progress and current state.
- Support retry after network failure.
- Verify checksum before marking installed.
- Register installed model locally.
- Sync selected model id to user preferences.

### Content Import

- Paste Text works first.
- PDF/EPUB reuse existing Nabu extraction.
- Article Link can ship later if it is brittle; MVP may ask user to paste article text.
- Extraction failures must be visible and recoverable.

### Voice Generation

- Voice presets hide engine complexity.
- Generation runs locally after model install.
- Short text must generate end-to-end in the first usable demo.
- Long generation must support progress and cancellation.

### Export

- Target: MP3.
- MVP fallback: WAV if MP3 is not ready.
- UI must not say `Save MP3` until MP3 export works.
- Share through Android share sheet.

## Non-Functional Requirements

- Offline generation must work after setup.
- Setup must recover from interrupted downloads.
- App must not crash if account/preference sync is unavailable.
- Main flow should use large touch targets and minimal technical language.
- Avoid exposing engine names unless user opens Advanced/Lab.
- All risky assumptions should be validated by stage gates before expanding scope.
- Lightweight operation is a hard constraint, especially for simple/low-end Android devices.
- The app must be careful with storage, RAM, battery, and heat.
- The MVP should define explicit minimum device targets before engineering commits to model choices.
- Core product requirements should be written in platform-neutral terms so iOS can follow without redefining the product.

## Additional Constraints To Decide

Gate 0 locked the product decisions above. These remaining constraints move to Gate 1 as implementation-readiness inputs, not as blockers to prove feasibility:

- Minimum supported Android version.
- Target low-end Android device class: RAM, storage, CPU/ABI, and age.
- Initial iOS support target: iPhone generation, iOS version, and minimum storage.
- Required offline model size ceiling for the MVP Balanced model.
- Acceptable first-generation time for short text and medium text.
- Maximum acceptable installed storage footprint.
- Battery/thermal tolerance for long generation.
- Whether onboarding requires internet only once, or whether app install can include one tiny bundled starter voice.
- Backend choice for account/preferences.
- Privacy/legal posture for marketing consent, deletion, and data export.
- Supported languages/locales for MVP.
- Accessibility requirements: screen reader support, text size, voice preview clarity.
- Monetization assumptions: free, paid app, freemium, subscription, or pay-per-voice-pack.
- Analytics boundary: track setup/generation events without storing private content.

## Stage Gates

### Gate 0: Product Contract

Question:
Do we agree on the first-run setup and main product loop?

Required outputs:
- PRD v0.2 approved.
- Wireframe approved.
- MVP cutline approved.
- Privacy boundary approved.
- Platform strategy approved: ultimate iOS + Android, MVP platform priority chosen.
- Minimum device target draft approved.
- Core portability boundaries approved.

Exit criteria:
- Team agrees the demo path is `account -> model recommendation -> model download -> paste text -> choose Sarah -> generate -> play -> export`.
- Team agrees MVP is Android-first implementation with iOS-aware architecture.
- Team agrees only the Balanced model path ships in the first MVP contract.
- Team agrees `Continue local-only` is a visible onboarding option.
- Team agrees remaining technical numbers move to Gate 1.

Status:
- Locked by Dustin on 2026-05-18.

### Gate 1: Implementation Readiness / Constraint Capture — SKIPPED

Skipped 2026-05-18 per Dustin: Alex has already tested Nabu on inexpensive Android devices and the code is suitable. Moving directly to Gate 2 implementation.

Any unknown constraints that would have been captured here (exact model sizes, RAM footprints, min API level, unsupported devices) will be discovered during Gate 2 build and backfilled into the model catalog and device profiling code.

### Gate 2: Onboarding Prototype — IN PROGRESS (2026-05-19)

Question:
Can a first-time user complete account setup and model install without help?

Deliverables produced:
- Clickable HTML prototype: `projects/nabu/onboarding-prototype.html`
- Full onboarding spec: `projects/nabu/onboarding-spec.md`
- Data models & contracts: `projects/nabu/nabu-voice-studio-data-models.md`

Required engineering outputs:
- Compose onboarding screens (S0-S6 from spec).
- Account/profile preference backend.
- Device recommendation UI.
- Download/progress/retry UI.
- Ready screen with voice preview.
- Progress rail component.

Exit criteria:
- Fresh install reaches `Ready`.
- Preferences sync online and persist locally.
- Failed download can retry.
- User lands on `Import Content`.

### Gate 3: Core Narration MVP

Question:
Can the app produce useful local narration from pasted text?

Required outputs:
- Paste text import.
- Content preview.
- Voice preset selection.
- Speed setting.
- Local generation.
- Playback/review.
- Save/share.

Exit criteria:
- User can create, play, and export audio from pasted text.
- App state survives normal navigation/recomposition.
- Short generation is stable across repeated runs.

### Gate 4: Document Import Expansion

Question:
Can the app handle real user documents well enough to avoid demo failure?

Required outputs:
- PDF import.
- EPUB import.
- Extraction warnings.
- Word count/estimated duration.
- Document edge-case testing.

Exit criteria:
- Representative PDFs and EPUBs become usable narration drafts.
- Failed extraction has a clear recovery path.
- Long content constraints are visible to users.

### Gate 5: Export Quality

Question:
Can users save/share files in the format and size they expect?

Required outputs:
- MP3 export path or explicit WAV fallback.
- Android share sheet.
- File naming.
- Storage cleanup/recent projects.

Exit criteria:
- Exported audio opens in normal Android apps.
- File size is acceptable for sharing.
- UI labels match real format.

### Gate 6: Beta Readiness

Question:
Is this stable enough for outside testers?

Required outputs:
- Crash/failure instrumentation.
- Setup completion analytics.
- Generation success/failure analytics.
- Privacy copy reviewed.
- TestFlight-equivalent Android distribution path chosen.
- Feedback form or tester interview script.

Exit criteria:
- 5-10 testers can install, set up, generate, and export without developer handholding.
- Top blockers are known and prioritized.

## Success Metrics

Activation:
- Account created.
- Model recommendation viewed.
- Model download completed.
- First generation completed.

Core value:
- Time from install to first generated audio.
- Generation success rate.
- Export/share completion rate.
- Repeat generation within 7 days.

Quality:
- Crash-free setup sessions.
- Download failure/retry rate.
- Average generation time for short and medium text.
- Storage-related failure rate.

Research:
- Users bring their own content.
- Users ask to keep/test the app.
- Users describe a weekly use case without prompting.

## Open Questions

- Which exact Nabu voice model should be the first default?
- What are real download and installed sizes per model?
- How prominent should `Continue local-only` be visually relative to account creation?
- What backend should hold account/preferences?
- Is MP3 export feasible quickly on Android without adding risky dependencies?
- What target Android phones should define the MVP Balanced device floor?
- Should Article Link ship in V1 or wait until paste/PDF/EPUB are strong?
- What is the minimum Android device class we are willing to support?
- What iPhone/iOS version should define the eventual iOS baseline?
- Should the first MVP be Android-first because the existing repo is Android/Kotlin, or should iOS feasibility be spiked in parallel before committing?
- Can the model catalog and recommendation logic be shared as a small platform-neutral spec even if implementation is native per platform?

## MVP Recommendation

Build the narrowest useful demo, Android-first because the current Nabu repository already contains Android/Kotlin local voice/document primitives:

`Create account or continue local-only -> recommend Balanced model -> download verified model -> paste text -> choose Sarah -> generate locally -> play -> export`

The long-term product is iOS + Android, but the first build path is Android-first and iOS-aware. Do not expand into article extraction, advanced voice controls, extra model tiers, chat, or model marketplace until this loop works on a real target phone.
