# Nabu Voice Studio — Onboarding Spec

Date: 2026-05-19
Status: Gate 2 draft
Implementation reference: `projects/nabu/onboarding-prototype.html`

## Overview

First-run onboarding accepts the user, sets up their offline voice model, and delivers them to `Import Content`.

The flow is linear with a visible four-step progress rail (Account → Device → Model → Ready) shown on screens S2-S5. The progress rail hides on S0 (Welcome), S1 (Create Account), and S6 (Import Content).

## Screen Sequence

```
S0 Welcome
  → tap "Get started" → S1
  → tap "I already have an account" → S1 (sign-in variant, phase 2)
S1 Create Account
  → tap "Create account" → S2
  → tap "Continue local-only" → S2 (skip account, store prefs locally)
S2 Device Check
  → auto-advances after device profile completes → S3
S3 Choose Voice Model
  → tap "Download voice model" → S4
S4 Download Model
  → auto-advances when download+verify+install completes → S5
S5 Ready
  → tap "Start importing" → S6
S6 Import Content
  → main app entry; onboarding complete
```

## Progress Rail

Visible on: S2, S3, S4, S5

Four steps:
1. Account (checks when S2 opens)
2. Device (active on S2, checks after device profile)
3. Model (active on S3, checks after download starts)
4. Ready (active on S5, checks on arrival)

Step 1 is treated as complete if the user created an account OR chose local-only. It never blocks progress; it only communicates that the setup track was entered.

## Screen Specifications

### S0 — Welcome

Purpose: Set context, establish trust, prime the offline promise.

States: default

Copy:
- Title: Nabu Voice Studio
- Body: Turn text into spoken audio. Right on your phone, offline.
- Primary CTA: Get started
- Secondary link: I already have an account
- Privacy note: Your documents stay on this device by default.

Behavior:
- Tap "Get started" → S1 (create account variant)
- Tap "I already have an account" → future S1 sign-in variant (MVP: same S1, but pre-fills "Sign in" heading)

Edge cases:
- If the user force-closes and reopens, restart from S0. Do not attempt to resume a half-completed onboarding.
- If the user previously completed onboarding and re-arrives here (e.g. data clear), show S0; the existing installed model check happens in S2.

### S1 — Create Account

Purpose: Capture account for marketing sync and preference storage. Allow local-only path.

States: default, validating, error

Default copy:
- Title: Create your account
- Subtitle: Your voice preferences sync online, but your documents and audio stay on this phone.
- Fields:
  - Email: you@example.com
  - Password: At least 8 characters
  - First name: How should we call you? (optional, subtitle)
- Consent checkbox: Send me product updates and tips (you can unsubscribe anytime)
- Primary CTA: Create account
- Secondary link: Continue local-only
- Privacy note: Your documents and generated audio never leave this device.

Validating state:
- CTA shows spinner, disabled
- Fields are non-editable

Error states:
- Invalid email: inline field error "Enter a valid email address"
- Weak password: inline field error "Use at least 8 characters"
- Email already registered: inline field error "This email already has an account. Sign in instead." with link
- Network error: inline banner "Couldn't reach our servers. Check your connection or continue local-only." with tap-to-skip
- Timeout: same as network error after 10s

Behavior:
- On valid submit → POST to account API → on success → S2
- On "Continue local-only" → confirmation dialog: "Continue without an account? You can create one later from Settings. Your voice model and audio will still work offline." → confirm → S2 with isLocalOnly=true
- Store auth token or localOnly flag in secure local storage

Edge cases:
- If account API is unreachable, do not block. Offer local-only as the primary path after a short timeout.
- Do not ask for document/storage permissions on this screen.
- Marketing consent default: unchecked.

### S2 — Device Check

Purpose: Profile the device, communicate compatibility, build trust that the right model will be chosen.

States: checking, result-compatible, result-unsupported

Checking state (shown for ~2s):
- Title: Checking this phone
- Subtitle: Finding the best offline voice model for your device.
- Spinner animation
- No CTA visible

Result-compatible state:
- Title: Checking this phone
- Subtitle: Finding the best offline voice model for your device.
- Device card shows:
  - Device name (model marketing name or "Android device")
  - Android version, RAM
  - Spec badges: CPU ABI, free storage, runtime support
  - Green check: ✓ Compatible — Balanced performance
- Primary CTA: View voice model

Result-unsupported state (MVP: rare, but required):
- Device card shows detected specs
- Warning: This phone may not support the current voice model. You can continue but generation may be limited.
- Primary CTA: View voice model (still allowed)
- Note: Do not block. Let the user proceed and the model will fail gracefully at download if truly incompatible.

Behavior:
- On mount, run DeviceProfile.collect() asynchronously
- After profile completes (or 2s minimum for perceived thoroughness), show result
- Tap CTA → S3

Data collected:
- Android API level
- CPU ABI (ro.product.cpu.abi)
- Total RAM / memory class
- Free internal storage
- ONNX Runtime / NNAPI availability hint (if detectable)
- Device model string (Build.MODEL)

Edge cases:
- If profiling throws, show result-compatible with "Android device / specs unavailable" and proceed
- Do not ask for any permissions during device check
- The 2s minimum delay is intentional — it prevents the screen from flickering on fast devices

### S3 — Choose Voice Model

Purpose: Show the recommended model, disclose storage cost, get user commitment to download.

States: default, wifi-only toggled

Default copy:
- Title: Your voice model
- Subtitle: Recommended for your phone. You'll download it once and everything works offline after that.
- Model card (selected, recommended):
  - Badge: Best for this phone
  - Title: Nabu Balanced Voice
  - Quality line: Natural quality · 3 voice styles
  - Stats: 📦 420 MB download · 💾 510 MB installed
  - Voices: 🎤 Sarah, David, Emily
- Wifi-only toggle: Download over Wi-Fi only (default on)
- Primary CTA: Download voice model
- Footnote: ~510 MB will be used on your phone. You can remove it anytime in Settings.

MVP: Only one model card is shown (Balanced). Future gate: add Lite and Studio options.

Behavior:
- Model card is pre-selected
- Wifi-only toggle stores preference in local prefs
- Tap CTA → S4
- If wifi-only is on and connection is cellular, show confirmation: "You're on mobile data. Download anyway?" with Continue/Cancel

Edge cases:
- If device is unsupported from S2, add a warning line under the model card: "Your phone may not support this model. You can try anyway."
- If free storage is below 1.5x installed size, show warning: "You may need to free up space. You have X GB free, this model needs 510 MB."
- If free storage is below installed size, disable download and show: "Not enough storage. Free up at least 510 MB to continue."

### S4 — Download Model

Purpose: Download the model file, verify integrity, install, and confirm readiness.

States: downloading, verifying, installing, error-retry

Downloading state:
- Title: Downloading voice model
- Subtitle: Nabu Balanced Voice
- Card:
  - Phase: Downloading…
  - Detail: X MB of 420 MB
  - Progress bar: animated fill
  - Percentage: XX%
  - Remaining: ~XX MB remaining
- Footnote: Keep the app open while downloading.

Verifying state (auto-transitions after 100%):
- Phase: Verifying…
- Detail: Checking file integrity
- Progress bar: 100%, switches to green

Installing state (auto-transitions after verify):
- Phase: Installed
- Detail: Nabu Balanced Voice is ready
- Progress bar: 100%, green
- Auto-advances to S5 after 1.2s

Error state:
- Title: Download paused
- Card shows error detail: "The download was interrupted. Check your connection."
- Primary CTA: Retry download
- Footnote remains

Behavior:
- Download runs in foreground service
- Progress updates every ~300ms via callback
- On 100%, run checksum verification against model catalog
- On verify pass, register model in local ModelRegistry
- Sync selected model ID to account prefs (if online)
- Auto-advance to S5

Edge cases:
- App backgrounded: Continue download via foreground service notification
- Network lost: Pause, show error state with retry
- Verification fails: Show "Download was corrupted. Retrying…" and restart download automatically (max 2 auto-retries, then manual retry)
- Storage fills during download: Show "Not enough storage. Free up space and retry."
- User taps back: Confirm "Cancel download? You'll need to download again later." with Stay/Cancel

### S5 — Ready

Purpose: Celebrate completion, preview voice, hand off to main app.

States: default

Copy:
- Title: You're all set
- Subtitle: Nabu Balanced Voice is installed and ready. Everything works offline now.
- Checkmark icon (green circle, white check)
- Voice preview card:
  - Avatar: generic persona icon
  - Name: Sarah
  - Label: Warm · Preview available
  - Play button: generates and plays a short (~3s) sample locally
- Primary CTA: Start importing

Behavior:
- Play button generates the shortest possible sample from the installed model (a preset sample string, not user content)
- Play button shows playing state while sample generates/plays
- Tap CTA → S6
- Mark onboarding complete in local prefs + sync to account

Edge cases:
- If sample generation fails, show card without play button: "Sarah · Warm" (just informational)
- No internet required for this screen
- If account sync is pending from earlier network failure, queue it silently; do not block

### S6 — Import Content

Purpose: Main app entry after onboarding. This is where Phase 1 begins.

States: default (all four import cards active)

Copy:
- Title: Import content
- Subtitle: Choose what you want to turn into audio.
- Cards:
  - 📋 Paste Text / Write or paste anything
  - 📄 Import PDF / From your phone or cloud
  - 🔗 Article Link / Paste a URL
  - 📖 EPUB / E-book files
- Offline badge: 📡 Offline ready — Balanced Voice installed
- Tucked link: Advanced / Lab

Behavior:
- Each card is tappable and navigates to the appropriate import/editor screen (Phase 2)
- The offline badge is informational only (reflects installed model state)
- Advanced / Lab → existing Nabu workbench screens
- No back navigation to onboarding once on S6

Edge cases:
- If user reopens the app, skip onboarding and land here directly
- If model is somehow missing (user deleted files), show a "Voice model needed" banner with link to re-download

## Navigation Rules

- No back button from S2, S3, S4 during first run. The user must complete setup.
- Back from S1 returns to S0.
- The Android system back button on S5 should be handled as: confirm exit app.
- Once on S6, onboarding screens are removed from the back stack.
- If app is killed during S4 (download), resume download on next launch from a persistent download manager.

## Data Flow

### Local Storage

```
onboardingState:
  completed: boolean
  currentStep: "welcome"|"account"|"device"|"model"|"download"|"ready"|"done"
  isLocalOnly: boolean
  deviceProfile: DeviceProfile | null
  selectedModelId: string | null
  downloadProgress: number (0-100)
  downloadPhase: "idle"|"downloading"|"verifying"|"installing"|"error"
  accountCreated: boolean
  marketingConsent: boolean
```

### API Endpoints (account service)

```
POST /api/account
  body: { email, password, firstName?, marketingConsent }
  response: { userId, token, preferences }

POST /api/account/signin
  body: { email, password }
  response: { userId, token, preferences }

PUT /api/account/preferences
  auth: Bearer token
  body: { selectedModelId?, defaultVoiceId?, defaultSpeed?, onboardingCompleted?, marketingConsent? }
  response: { ok }

GET /api/account/preferences
  auth: Bearer token
  response: { selectedModelId, defaultVoiceId, defaultSpeed, onboardingCompleted, marketingConsent }
```

### Model Catalog (bundled JSON)

```json
{
  "version": 1,
  "models": [
    {
      "id": "nabu-balanced-v1",
      "displayName": "Nabu Balanced Voice",
      "qualityTier": "balanced",
      "supportedAbis": ["arm64-v8a", "armeabi-v7a"],
      "minApiLevel": 26,
      "minRamMb": 3000,
      "minStorageMb": 600,
      "downloadSizeMb": 420,
      "installedSizeMb": 510,
      "checksumSha256": "<placeholder>",
      "voicePresets": ["sarah-warm", "david-pro", "emily-friendly"],
      "recommendationCopy": "Natural quality that fits your phone's storage and runs smoothly offline."
    }
  ]
}
```

## Recommendation Algorithm

```
function recommend(d: DeviceProfile, catalog: ModelCatalog): RecommendationResult {
  compatible = catalog.models.filter(m =>
    d.abi in m.supportedAbis
    AND d.apiLevel >= m.minApiLevel
    AND d.ramMb >= m.minRamMb
    AND d.freeStorageMb >= m.installedSizeMb * 1.5
  )

  if compatible is empty:
    return { compatible: false, reason: "No voice model supports this device yet." }

  // MVP: one model only, so return it
  return {
    compatible: true,
    recommended: compatible[0],
    reason: "Natural quality that fits your phone's storage and runs smoothly offline."
  }
}
```

V2 expansion: when multiple models exist, sort by quality tier, then by smallest installed size within the tier the device can support.

## Visual Constants

From wireframe + prototype:

- Background: `#faf6f0` (cream)
- Primary CTA: `#e8a87c` (warm peach)
- Success/Ready: `#5b8c5a` (muted green)
- Text primary: `#2d2518` (dark brown)
- Text secondary: `#6b5e4e` (medium brown)
- Text muted: `#8a7e6e` (light brown)
- Card background: `#ffffff`
- Card border: `#e0d8cc`
- Progress rail inactive: `#e0d8cc`
- Font: system default sans-serif
- Button radius: 16px
- Card radius: 18px
- Input field radius: 14px

## Acceptance Criteria for Gate 2

- [ ] Fresh install lands on S0 Welcome
- [ ] S1 shows account creation with visible "Continue local-only"
- [ ] S1 validates email/password before proceeding
- [ ] S2 profiles the device and shows device card with specs
- [ ] S3 shows one model card with download/installed sizes
- [ ] S3 wifi-only toggle works and warns on cellular
- [ ] S4 downloads with progress, transitions through downloading→verifying→installing
- [ ] S4 retry works after simulated failure
- [ ] S4 auto-advances to S5 on success
- [ ] S5 shows ready state with voice preview card
- [ ] S5 "Start importing" lands on S6
- [ ] S6 shows four import cards and offline-ready badge
- [ ] Progress rail is visible on S2-S5 and hidden on S0, S1, S6
- [ ] Progress rail dots transition correctly (active→done) at each step
- [ ] App restart after onboarding lands directly on S6
- [ ] Account prefs sync (or queue) after onboarding complete
- [ ] Local-only path works without network
- [ ] No document/storage permissions requested before S6
