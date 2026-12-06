# Health Passport

**A free, open-source Android app for your own medical records, with every AI model running on your phone.** Scan prescriptions and lab results, record and transcribe doctor visits, and ask questions about your health history. No account, no cloud, no analytics, and it works offline after a one-time model download.

[Google Play](https://play.google.com/store/apps/details?id=com.carlkho.healthpassport) · [Website](https://carlkho-minerva.github.io/health-passport-android/) · [How it compares](https://carlkho-minerva.github.io/health-passport-android/compare.html) · [Desktop demo](https://www.youtube.com/watch?v=nOmOFmkr5FY)

> **Grand Champion, Qualcomm × Nexa AI On-Device Bounty ($6,500)** · Apr 2026 · **Google H2S Semifinalist**

[![Health Passport website](docs/preview.png)](https://carlkho-minerva.github.io/health-passport-android/)

## What it does

| | |
|---|---|
| **Scan medical documents** | Point the camera at a prescription, lab report, insurance card or clinic note. PaddleOCR reads it on the phone and files it into your vault. [More](https://carlkho-minerva.github.io/health-passport-android/offline-medical-document-scanner.html) |
| **Private health vault** | Records sorted by body system, timeline, medications and protocols, as plain markdown files. Android file-based encryption at rest. [More](https://carlkho-minerva.github.io/health-passport-android/private-health-records-without-cloud.html) |
| **Transcribe doctor visits** | Record an appointment; Parakeet transcribes it on the phone and files the notes next to your labs. No per-recording fees. [More](https://carlkho-minerva.github.io/health-passport-android/clinic-visit-transcription.html) |
| **Ask your records** | "What are my current medications?" is answered by Gemma 4 E2B on the phone, from your own vault. |

## Who it's for

- People who want their medical documents on their phone and nowhere else
- Caregivers keeping a parent's or child's prescriptions, labs and visit notes in one place
- People whose records are spread across clinics, cities and countries

## Cost and requirements

Free on Google Play: no ads, no in-app purchases, no subscription. Apache 2.0. Android 8.1+, 4 GB RAM or more; the AI models (a few GB) download once on first launch. Snapdragon 8 Gen 2 or newer runs them on the NPU; other phones use CPU/GPU.

**Limits:** Android only (no iPhone). No cloud backup or multi-device sync, by design. It doesn't import from hospital patient portals; you scan or type records in. It is a records tool, not a medical device.

**v1.4: Gemma 4 E2B (Google AI Edge LiteRT-LM)** is now the primary LLM, replacing Nexa SDK's Qwen3-4B for health Q&A and reasoning.

---

## The Problem

I rotate across seven global cities every semester as a Minerva student. Manila, Mumbai, Taipei, San Francisco. Each new country means re-explaining my complete medical history — prescriptions buried in camera roll photos, lab reports in three languages, no structured record I can hand a doctor.

This affects 50M+ international travelers. Medical continuity breaks at every border. Existing health apps require cloud upload, creating compliance nightmares across jurisdictions.

## The Solution

On-device AI pipeline, auto-downloaded on first launch:

| Model | Role | SDK | Size |
|-------|------|-----|------|
| **Gemma 4 E2B** | Primary LLM — health Q&A + grounded reasoning | Google AI Edge LiteRT-LM | ~2.6 GB |
| **PaddleOCR** | Document scanner | Nexa SDK | ~100 MB |
| **Parakeet ASR** | Speech-to-text | Nexa SDK | ~300 MB |
| **EmbedGemma** | Memory / embeddings | Nexa SDK | ~300 MB |
| **OmniNeural-4B** | Vision analysis (optional) | Nexa SDK | ~4 GB |
| **Qwen3-4B NPU** | LLM fallback (NPU devices) | Nexa SDK | ~4 GB |

First launch auto-downloads Gemma 4 E2B + PaddleOCR + Parakeet ASR. The smart router picks the right model automatically.

---

## Architecture

```mermaid
graph TB
    subgraph UI["User Interface"]
        TEXT[Text Box]
        CAM[Camera]
        MIC[Audio]
        VAULT[Vault Browser]
    end

    subgraph ROUTER["Smart Pipeline Router"]
        R1["text → RAG Lookup → Gemma 4"]
        R2["image → OCR → Save → Gemma 4"]
        R3["audio → ASR → RAG → Gemma 4"]
    end

    subgraph INFERENCE["On-Device Inference"]
        G4["Gemma 4 E2B\nLiteRT-LM · GPU/CPU"]
        OCR["PaddleOCR\nNexa SDK · NPU"]
        ASR["Parakeet ASR\nNexa SDK · NPU"]
        EMB["EmbedGemma\nNexa SDK · NPU"]
    end

    subgraph STORAGE["Health Vault · On-Device"]
        HV["health_vault/\neyes.md, meds.md, ..."]
        HR["health_records/\nscan_2026-04-07.md, ..."]
    end

    TEXT --> R1
    CAM --> R2
    MIC --> R3
    R1 --> G4
    R2 --> OCR
    R2 --> G4
    R3 --> ASR
    R3 --> G4
    G4 --> STORAGE
    OCR --> STORAGE
    STORAGE --> G4
    EMB --> STORAGE
```

---

## What You Can Do

**Conversational queries** — "What's my current eye prescription?", "List my active medications", "Show my February health timeline." Gemma 4 E2B answers from your local Health Vault using RAG.

**Document scanning** — Point the camera at a prescription or lab report. PaddleOCR extracts the text, saves it to the vault, then Gemma 4 analyzes it. One tap.

**Voice input** — Speak naturally. Parakeet ASR transcribes, the app searches your vault, and Gemma 4 answers. Same chat interface as text.

**Vault browsing** — Browse by body system, timeline, or protocol. Every file is markdown. Tap to view, edit, save.

**Grounded answers** — Responses are built from your actual health records. Gemma 4 does not guess at medical facts outside your vault.

---

## Technical Stack

| Component | Details |
|-----------|---------|
| Primary LLM | Gemma 4 E2B via `com.google.ai.edge.litertlm:litertlm-android:latest.release` |
| LLM Fallback | Nexa SDK `ai.nexa:core:0.0.24` (Qwen3-4B NPU, Llama-3.2-3B) |
| Language | Kotlin 1.9.22 |
| Target | API 34 (min API 27) |
| UI | Material Design 3, custom dark theme |
| Markdown | Markwon v4.6.2 (tables, strikethrough, linkify) |
| Architecture | Single-activity, coroutine-based model management |

### Color Palette

```
#070707  background     #0D0D0D  surface
#111111  card           #F2F2F2  text
#808080  secondary      #4D4D4D  tertiary
#10B981  accent green   #1A1A1A  border
```

### Health Vault Structure

```
assets/health_vault/
  01_Body_Systems/   — eyes, cardiovascular, allergies
  02_Timeline/       — chronological medical events
  03_Protocols/      — active medications, routines
  04_System_Prompt/  — RAG system prompt
```

---

## Building

```bash
# Prerequisites: OpenJDK 17+, Android SDK API 27-34, ARM64 device

./gradlew assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

## Demo

- [GitHub Pages](https://carlkho-minerva.github.io/health-passport-android/)
- [Desktop Demo](https://www.youtube.com/watch?v=nOmOFmkr5FY)
- [Google Play](https://play.google.com/store/apps/details?id=com.carlkho.healthpassport)
- [Somach Deck](https://carlkho.com/projects/health-passport/slides.html)

---

## Project Structure

```
app/src/main/
  java/com/nexa/demo/
    MainActivity.kt (~3850 lines)
      checkFirstLaunch()      — Auto-download setup modal
      showSetupModal()        — Welcome + sequential model install
      downloadModelSuspend()  — Coroutine-bridged download
      loadModel()             — Type-specific model loading
      streamResponseToChat()  — Real-time token streaming
      handlePreloadedQuery()  — RAG response handlers
      browseVaultFolder()     — Recursive file browser
      showFileContent()       — Markdown viewer + editor
    ChatAdapter.kt
  res/
    layout/activity_main.xml
    values/colors.xml, themes.xml
    drawable/btn_*.xml
  assets/health_vault/
```

---

## Performance (Snapdragon 8 Elite)

| Metric | Value |
|--------|-------|
| Time to First Token | 446 ms |
| Prefill Throughput | 1,049 tok/s |
| Decode Throughput | 19 tok/s |
| Average Response | ~220 tokens |
| OCR Scan Time | < 1 second |
| APK Size | 299 MB |
| Concurrent NPU Models | Up to 6 |

---

## Development Context

**Carl Vincent Kho** · Minerva University '26 · kho@uni.minerva.edu

The vault structure comes from my [md-health](../../../md-health/) system — a markdown-based health knowledge base I've maintained across seven countries. This app makes that system conversationally queryable, entirely on-device.

---

## License

Apache 2.0

## Links

- [NexaSDK](https://nexa.ai)
- [Qualcomm AI](https://www.qualcomm.com/developer)
- [Architecture & Plan](docs/PLAN.md)

---

NexaSDK v0.0.24 · Kotlin 1.9.22 · Snapdragon 8 Elite · Material Design 3 · Markwon 4.6.2
