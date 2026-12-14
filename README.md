# Vertex AI `gemini-transcribe-live-1` Quickstart

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/chenxuejie/gemini-transcribe-live-1-quickstart/blob/main/gemini_transcribe_live_1_quickstart.ipynb)

Quickstart Jupyter/Colab notebook demonstrating real-time bidirectional streaming Speech-to-Text with **`gemini-transcribe-live-1`** over the Vertex AI `BidiGenerateContent` WebSocket API.

## What's Included

- **Multi-Region REP WebSocket Endpoint**: Connects to `us` or `eu` via `wss://aiplatform.{location}.rep.googleapis.com/ws/google.cloud.aiplatform.v1beta1.LlmBidiService/BidiGenerateContent`
- **Automatic Language Identification (`languageCode` Output)**: Receives ISO 639-1 `languageCode` (e.g., `"zh"`, `"en"`, `"de"`) in Final `inputTranscription` payloads when `language_codes` is omitted (`auto` mode)
- **Explicit `language_codes` & Script Steering**: Steers Simplified vs Traditional Chinese (`zh-CN` vs `zh-TW`) and Cantonese (`yue-Hant-HK` vs `yue-Hans-CN`)
- **Code-Switching + `custom_vocabulary` Biasing**: Mixed-language streaming transcription with domain term biasing
- **Configurable VAD & Voice-Command Post-Processing**: Custom `silence_duration_ms`, manual VAD mode, and optional trailing punctuation stripping for NLP pipelines

## Quick Start

1. Click the **Open In Colab** badge above (or open `gemini_transcribe_live_1_quickstart.ipynb` in Jupyter).
2. Set `PROJECT_ID` to your Google Cloud Project ID and choose `LOCATION` (`"us"` or `"eu"`).
3. Run all cells.
