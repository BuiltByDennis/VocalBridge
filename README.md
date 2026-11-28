# VocalBridge — Kasa Me

**A voice technology that learns how you speak.**

VocalBridge (Kasa Me) is a personalised, on-device speech recognition system for people whose speech is poorly recognised by conventional speech-to-text systems. It is built for the University of Ghana HCI Lab hackathon.

The core principle: **the system adapts to the speaker, rather than forcing the speaker to adapt to the system.**

## Who it is for

- People with atypical or impaired speech
- Caregivers and communication partners
- Anyone who needs reliable communication over generic transcription accuracy

## How it works

Kasa Me runs on-device (Flutter, Android-first, iOS-compatible) with Sherpa-ONNX + ONNX Runtime. Audio is captured at 16 kHz, cleaned up with voice activity detection, recognised by a compact streaming ASR model, and then re-ranked by a personalisation engine:

- Personal vocabulary and phrasebook
- Phrase biasing and word-confusion mappings
- Pronunciation patterns and correction history
- Context-aware candidate re-ranking

Corrections never retrain the neural model on the spot. Instead, repeated corrections build evidence (1 occurrence → tentative, 3 → probable, 5+ → learned), and every learned mapping supports undo, reset, manual editing, and deletion. Calibration is staged: a quick 10–15 phrase session to get going, then 30–60 utterances covering vowels, consonants, numbers, names, and everyday communication.

High-impact communication — medication, dosage, money, phone numbers, names, addresses, emergency commands — uses stricter confidence thresholds, and the app never silently transforms uncertain speech into a dangerous interpretation.

## Speech providers

- **Lab API (default)** — University of Ghana HCI Lab subscription platform
- **Khaya AI (selectable)** — switches automatically when offline; Khaya-only when offline

## Languages

| Language | Status |
|---|---|
| Ghanaian English (en_GH) | Production-ready |
| Twi | Confirmed, opened |
| Ewe | Opened, native-speaker review pending |
| Dagbani | Off |

Language support is modular. Where training data is insufficient, support is labelled experimental rather than production-ready. The wav2vec2 fine-tune is parked until audio, a GPU venue, and dataset-terms checks are in place.

## Status

Hackathon app, under active development. Teaching must stick and show in later display and speech, and a deleted word stays deleted. Data deletion and a privacy notice for voice data are still outstanding.

## Accessibility

Accessibility is a standing rule for this app, not a feature:

- Large touch targets, high contrast, scalable text
- Screen-reader compatibility (TalkBack)
- Simple interaction, strong visual and haptic state feedback
- Optional slower interaction mode

## Dataset

`UGAkan-ImpairedSpeechData — A Dataset of Impaired Speech in the Akan Language` is included in the repo root as a zip. It is the dataset used for the hackathon submission (licence: not available — see the submission notes before redistributing it).

## Project structure

```text
kasa_me/            # Flutter app
research/           # Research notes and background
colab.md            # Colab / training notes
PROJECT_CONTEXT.md  # Full design context (architecture, calibration, safety)
setup_flutter.sh    # Flutter SDK setup (Linux)
setup_android.sh    # Android SDK setup (Linux)
setup_env.sh        # Environment setup
```

## Getting started

The setup scripts (`setup_flutter.sh`, `setup_android.sh`) were written for the original dev machine — their paths (e.g. `/home/tjay/flutter`) are hardcoded, so edit them to match your machine before running, or install Flutter 3.24+ and the Android SDK (API 34) yourself.

```bash
cd kasa_me
flutter pub get
flutter run
```

See `PROJECT_CONTEXT.md` for the full design context: architecture, calibration stages, correction system, language strategy, offline-integrity rules, and evaluation metrics.

## Privacy

All personalisation data stays on the device. Raw audio is not retained by default; keeping calibration recordings is opt-in only. The app is testable with networking completely disabled.
