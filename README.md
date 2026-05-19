# Iris — Offline Voice Studio

Turn text into spoken audio, entirely on-device. No cloud, no internet required after initial model download.

**Status:** Wireframe / MVP prototype  
**Platforms:** Android-first, iOS-aware  
**Stack target:** On-device AI voice synthesis (ONNX runtime)

## Quick links

- **Live prototype:** Open `prototype.html` in any browser
- [PRD](./prd.md)
- [Onboarding spec](./onboarding-spec.md)
- [Data models](./data-models.md)
- [Build plan](./build-plan.md)
- [Wireframe notes](./wireframe-notes.md)

## MVP flow

1. Create account (or skip — local-only option always visible)
2. Device check → model recommendation
3. Download voice model (~420 MB, one-time)
4. Import content (paste text, PDF, article link, EPUB)
5. Preview + choose voice with playback
6. Generate audio offline
7. Save / Share / Regenerate
8. Saved library with share, download, delete

## What's in this repo

| File | Purpose |
|------|---------|
| `prototype.html` | Interactive clickable wireframe — full onboarding + generation flow + saved library |
| `prd.md` | Product requirements — MVP scope, gates, decisions |
| `onboarding-spec.md` | Detailed onboarding flow spec |
| `data-models.md` | User, device, model, generation data structures |
| `build-plan.md` | Technical build plan — architecture, phases, constraints |
| `wireframe-notes.md` | Wireframe design notes |
| `wireframe.svg` / `wireframe.png` | Visual wireframe |
| `logo.jpg` | App logo |

## Product decisions (locked)

- Android-first, iOS-aware
- Balanced (single model tier for MVP — no Lite/Pro)
- First demo path: Account → Device Check → Model Recommendation → Download → Paste Text → Choose Voice → Generate → Play → Export
- Always-visible "Continue local-only" option
- Offline-first: documents and audio never leave the device
