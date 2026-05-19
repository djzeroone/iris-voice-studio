# Nabu Voice Studio Wireframe

Date: 2026-05-19
Status: Draft v0.1
Companion image: `nabu-voice-studio-wireframe.png`

## Flow Map

First run:

`Welcome -> Create Account -> Device Check -> Choose Model -> Download Model -> Ready -> Import Content`

Returning user:

`Import Content -> Preview Content -> Choose Voice -> Generate & Export`

Recovery flows:

- Account sync unavailable -> queue preference sync locally.
- Model download fails -> retry or choose smaller model.
- Insufficient storage -> show required space and cleanup guidance.
- Import extraction fails -> edit/paste text manually.

## Screen 0: Welcome

Purpose:
Set context before account creation.

Content:
- `Nabu Voice Studio`
- `Create narration on your phone, offline after setup.`
- Primary CTA: `Get started`
- Secondary link: `I already have an account`
- Privacy note: `Your documents stay on this device by default.`

## Screen 1: Create Account

Purpose:
Capture account for marketing and synced preferences.

Fields:
- Email
- Password or magic-link flow
- Optional name/use case
- Marketing/product updates consent

CTA:
- `Create account`

Notes:
- Keep this screen short.
- Avoid asking for document/content permissions here.

## Screen 2: Device Check

Purpose:
Explain that Nabu is choosing the right offline model.

Content:
- `Checking this phone`
- Detected summary:
  - Android version
  - storage available
  - performance tier
- Loading/check state
- Result: `Balanced Android device`

CTA:
- Auto-advance or `View model options`

## Screen 3: Choose Offline Model

Purpose:
Let user accept recommendation or pick another compatible model.

Cards:
- Recommended: `Nabu Balanced Voice`
  - `Best for this phone`
  - download size
  - installed size
  - supported voices
- Alternative: `Lite Voice`
  - smaller download
- Alternative: `Studio Voice`
  - higher quality, only if supported

CTA:
- `Download selected model`

Notes:
- Incompatible models should be hidden or clearly disabled.
- The recommendation should be explainable in one line.

## Screen 4: Download Model

Purpose:
Show setup progress and make download reliability visible.

Content:
- Selected model name
- Download size
- Installed size
- Circular or linear progress
- Current status:
  - downloading
  - verifying
  - installing
  - ready

Actions:
- Pause
- Retry
- Choose smaller model

## Screen 5: Ready

Purpose:
Confirm offline voice setup is complete.

Content:
- Success checkmark
- Installed model name
- Available voices
- Preview voice button

CTA:
- `Start importing`

## Screen 6: Import Content

Purpose:
Main product entry after onboarding.

Actions:
- Paste Text
- Import PDF
- Article Link
- EPUB

Secondary:
- Recent projects
- Advanced/Lab link tucked away

## Screen 7: Preview Content

Purpose:
Prevent bad imports from becoming bad audio.

Content:
- Title
- Editable extracted text
- Word count
- Estimated duration
- Extraction warnings

CTA:
- `Choose voice`

## Screen 8: Choose Voice

Purpose:
Pick human-friendly voice preset.

Cards:
- Sarah / Warm
- David / Professional
- Emily / Friendly

Controls:
- Preview voice
- Speed slider
- Offline available badge

CTA:
- `Generate audio`

## Screen 9: Generate & Export

Purpose:
Generate, review, save, and share.

Content:
- Waveform
- Play/pause
- Progress percent
- Status text

Actions:
- Save MP3 when MP3 is real
- Save WAV fallback for MVP
- Share
- Regenerate

## Navigation Rules

- No bottom tab bar in primary flow.
- Use a simple setup progress rail during onboarding.
- Keep technical details hidden unless they affect user choice.
- Advanced/Lab is available but not part of the main path.

## Wireframe Acceptance

- A non-technical user can understand why an account is needed.
- The user sees exactly how much model storage is required.
- The user cannot reach generation without an installed compatible model.
- The handoff from setup to import is obvious.
- Privacy promise is visible before the account step completes.
