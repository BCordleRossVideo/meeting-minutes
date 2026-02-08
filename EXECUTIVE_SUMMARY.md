# Meetily - Executive Summary

## What It Is

Meetily is a **privacy-first AI meeting assistant** packaged as a desktop application. It captures audio from meetings, transcribes speech to text locally, and generates AI-powered summaries — all without sending data to the cloud by default. The tool is designed for professionals and organizations that require full control over sensitive meeting data.

## Problem Statement

Existing meeting transcription tools (Otter.ai, Fireflies, etc.) require uploading audio to third-party servers. This creates data sovereignty and compliance risks for enterprises handling confidential discussions. Meetily eliminates this by running all processing on the user's machine.

## Core Capabilities

| Capability | How It Works |
|---|---|
| **Audio Capture** | Records microphone + system audio simultaneously with professional-grade mixing (EBU R128 loudness normalization, RMS-based ducking) |
| **Local Transcription** | Whisper.cpp and NVIDIA Parakeet run on-device with GPU acceleration (Metal, CUDA, Vulkan) |
| **AI Summarization** | Supports local LLMs via Ollama, plus optional cloud providers (Claude, Groq, OpenRouter) |
| **Meeting Storage** | SQLite database with full CRUD, search, and pagination |
| **Crash Recovery** | Dual-layer backup (IndexedDB + SQLite) recovers transcripts after unexpected shutdowns |

## Architecture

```
Desktop App (Tauri 2.x)
├── Frontend: Next.js 14 + React 18 + TypeScript
│   └── 15+ component modules, 20+ custom hooks, 6 React contexts
├── Rust Core: Audio capture, mixing, VAD filtering, transcription
│   ├── Audio Pipeline: Ring buffer sync, professional mixing, noise reduction
│   ├── Whisper Engine: GPU-accelerated local speech-to-text
│   └── Parakeet Engine: ONNX-based fast alternative transcription
└── Optional Backend: FastAPI (Python) for LLM integration and sync
```

The system uses two parallel audio paths:
1. **Recording path** — professional-grade mixed audio saved to disk
2. **Transcription path** — VAD-filtered speech segments sent to Whisper (reduces processing load by ~70%)

## Technology Stack

- **Desktop Shell**: Tauri 2.x (Rust + Web)
- **Frontend**: Next.js 14, React 18, TypeScript, Tailwind CSS, Shadcn/Radix UI
- **Audio Processing**: cpal, ebur128, nnnoiseless (neural noise reduction), rubato (resampling)
- **Transcription**: whisper-rs (Whisper.cpp bindings), ONNX Runtime (Parakeet), Silero VAD
- **Backend**: FastAPI, SQLite (aiosqlite), pydantic-ai
- **LLM Providers**: Ollama (local), Claude, Groq, OpenRouter, custom OpenAI-compatible endpoints

## Platform Support

| Platform | Audio Backend | GPU Acceleration |
|---|---|---|
| macOS | ScreenCaptureKit + CoreAudio | Metal + CoreML (auto) |
| Windows | WASAPI | CUDA (NVIDIA), Vulkan (AMD/Intel) |
| Linux | ALSA / PulseAudio | CUDA, Vulkan |

## Key Differentiators

1. **Full local processing** — transcription and summarization can run entirely on-device with no network dependency
2. **Professional audio engineering** — broadcast-standard loudness normalization, neural noise reduction, and multi-device synchronization via ring buffers
3. **Dual transcription engines** — Whisper for accuracy, Parakeet for speed
4. **GPU acceleration** — compile-time feature flags produce optimized binaries per platform (Metal/CUDA/Vulkan/CPU)
5. **Single-binary distribution** — Tauri packages everything into one desktop installer

## Repository Structure

```
meeting-minutes/
├── frontend/          # Tauri desktop app (Rust + Next.js)
│   ├── src/           #   React/TypeScript UI
│   └── src-tauri/     #   Rust audio, transcription, database
├── backend/           # FastAPI server (Python)
├── llama-helper/      # Ollama model management sidecar
├── scripts/           # Build and utility scripts
└── docs/              # Architecture and build documentation
```

## Current State

The project is at **v0.2.0** with recent work focused on:
- Database migration robustness for a PRO tier
- Transcript pagination and virtualization (80-90% performance improvement for large meetings)
- Bluetooth audio device support with automatic resampling
- FFmpeg integration for advanced audio format handling
- Onboarding flow and analytics improvements

## License

MIT License — open source, permissive for commercial use.
