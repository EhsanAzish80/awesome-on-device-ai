# Awesome On-Device AI (Apple Platforms) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![CC0](https://img.shields.io/badge/license-CC0-blue.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

> Run AI models **on** the iPhone, iPad, Mac, and Vision Pro — not in someone else's datacenter.

A curated list of frameworks, libraries, model runners, apps, models, and learning resources for building AI that runs locally on Apple silicon. Private by default, zero inference cost, works offline.

Maintained by [Ehsan Azish](https://github.com/EhsanAzish80) · PRs welcome — see [contributing](CONTRIBUTING.md).

**Last reviewed:** August 2026.

## Scope & quality bar

- The AI inference or analysis must run on the Apple device; cloud-only wrappers do not qualify.
- Apple silicon must be a first-class target, with a native Apple framework or a credible Metal, Core ML, or MLX path.
- Entries should be maintained, usable, and linked to a primary source rather than a listicle.
- Commercial apps are welcome when they are useful proof that on-device AI can ship. Maintainer-owned apps are disclosed separately.

## Contents

- [Start here: which framework?](#start-here-which-framework)
- [Apple frameworks](#apple-frameworks)
- [Inference engines & model runners](#inference-engines--model-runners)
- [Swift libraries](#swift-libraries)
- [On-device RAG & embeddings](#on-device-rag--embeddings)
- [Speech & audio](#speech--audio)
- [Image generation & vision](#image-generation--vision)
- [Apps that run models locally](#apps-that-run-models-locally)
- [Maintainer's apps](#maintainers-apps)
- [Models for Apple silicon](#models-for-apple-silicon)
- [Sample code & example apps](#sample-code--example-apps)
- [Learning](#learning)
- [Related lists](#related-lists)

## Start here: which framework?

| You want to… | Use |
|---|---|
| Add LLM features with zero model management, free, offline | **Foundation Models** (`SystemLanguageModel`, iOS 26+) |
| Same code, but bigger models when the device can't cope | **Foundation Models + Private Cloud Compute** (iOS 27) |
| Run a specific open-weights model (Qwen, Gemma, Llama…) in Swift | **MLX Swift** (`mlx-swift-lm`) — or `MLXLanguageModel` via Foundation Models on iOS 27 |
| Ship your own custom/converted model with AOT compilation | **Core AI** (iOS 27) or **Core ML** (everywhere else) |
| Classic ML: vision, OCR, speech, embeddings, translation | **Vision / Speech / Natural Language / Translation** — no model shipping at all |
| Maximum portability incl. Linux/Android | **llama.cpp** / **ExecuTorch** |
| Transcription that's fast and production-proven | **WhisperKit** (Core ML) or **whisper.cpp** |

## Apple frameworks

- [Foundation Models](https://developer.apple.com/documentation/foundationmodels) - Swift API for Apple's on-device LLM: guided generation with `@Generable`, tool calling, streaming. iOS 26+. As of iOS 27: image input, free Private Cloud Compute tier, and the `LanguageModel` protocol that lets any provider (MLX models, Claude, Gemini) sit behind the same `LanguageModelSession` API.
- [Core AI](https://developer.apple.com/machine-learning/) - New at WWDC26: framework for running your own custom models on-device with ahead-of-time compilation, PyTorch conversion tooling, and Metal 4 transformer kernels. The modern path for shipping custom LLMs.
- [Core ML](https://developer.apple.com/documentation/coreml) - The workhorse for shipping converted models (vision, audio, classic ML) with automatic CPU/GPU/Neural Engine dispatch. [coremltools](https://github.com/apple/coremltools) converts from PyTorch.
- [MLX](https://github.com/ml-explore/mlx) - Apple's array framework for Apple silicon — the research-friendly way to run and fine-tune open models locally. NumPy-like API, lazy evaluation, unified memory.
- [Vision](https://developer.apple.com/documentation/vision) - Text recognition, subject lifting, body/hand pose, barcode, face landmarks — on-device, no model required.
- [Speech](https://developer.apple.com/documentation/speech) - `SpeechAnalyzer` (iOS 26+) brought fast on-device transcription to all apps; predecessor `SFSpeechRecognizer` still works back to iOS 10.
- [Natural Language](https://developer.apple.com/documentation/naturallanguage) - Tokenization, language ID, sentiment, and `NLEmbedding` word/sentence vectors — the zero-dependency way to do on-device semantic search.
- [Translation](https://developer.apple.com/documentation/translation) - On-device text translation with downloadable language packs.
- [Create ML](https://developer.apple.com/documentation/createml) - Train classifiers, object detectors, and style transfer models on your Mac, no Python required.
- [App Intents](https://developer.apple.com/documentation/appintents) - How your app's actions become visible to Siri and Apple Intelligence. Mandatory since SiriKit's deprecation at WWDC26.

## Inference engines & model runners

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - The lingua franca of local inference. First-class Metal support; GGUF models run on everything from an iPhone to a Mac Studio.
- [MLX LM](https://github.com/ml-explore/mlx-lm) - Run and fine-tune LLMs with MLX from Python or the command line; pairs with the `mlx-community` quantized model zoo.
- [Ollama](https://github.com/ollama/ollama) - One-command local model server (`ollama run qwen3`). The easiest on-ramp; great as a local backend for Mac apps.
- [LM Studio](https://lmstudio.ai) - Polished desktop app for discovering, downloading, and serving GGUF/MLX models with an OpenAI-compatible local API.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Whisper speech-to-text in C/C++ with Core ML acceleration on Apple silicon.
- [ExecuTorch](https://github.com/pytorch/executorch) - PyTorch's on-device runtime with Metal/CoreML/MPS backends — the portable path if you also ship Android.
- [Cactus](https://github.com/cactus-compute/cactus) - Cross-platform kernels and runtime designed for running LLMs, VLMs, and TTS on phones.

## Swift libraries

- [mlx-swift](https://github.com/ml-explore/mlx-swift) - Official Swift API for MLX: arrays, autograd, and Metal acceleration inside your app.
- [mlx-swift-lm](https://github.com/ml-explore/mlx-swift-lm) - LLMs and VLMs in pure Swift on MLX — load a Hugging Face model ID, get streaming generation on-device.
- [swift-transformers](https://github.com/huggingface/swift-transformers) - Hugging Face's Swift toolkit: Hub downloads, tokenizers, and Core ML inference utilities.
- [LLM.swift](https://github.com/eastriverlee/LLM.swift) - Lightweight llama.cpp wrapper — GGUF models in SwiftUI apps with a few lines.
- [SwiftLlama](https://github.com/ShenghaiWang/SwiftLlama) - Another clean llama.cpp Swift binding, async/await-first.
- [OpenFoundationModels](https://github.com/1amageek/OpenFoundationModels) - Open re-implementation of the Foundation Models API surface — same code, any model, older OS targets.
- [SpeziLLM](https://github.com/StanfordSpezi/SpeziLLM) - Stanford's modules for local, cloud, and fog LLM execution — built for health apps where privacy is non-negotiable.
- [WhisperKit](https://github.com/argmaxinc/WhisperKit) - Production on-device transcription (Core ML, streaming, word timestamps) from Argmax. Powers many shipping Mac/iOS apps.

## On-device RAG & embeddings

- [VecturaKit](https://github.com/rryam/VecturaKit) - Swift vector database built for on-device RAG, with MLX embedders and MLTensor under the hood.
- [similarity-search-kit](https://github.com/ZachNagengast/similarity-search-kit) - On-device text embeddings + semantic search in Swift, with pluggable model backends.
- [USearch](https://github.com/unum-cloud/usearch) - Tiny, fast HNSW vector index with native Swift bindings — good when you need scale without a server.
- [ObjectBox Swift](https://github.com/objectbox/objectbox-swift) - Embedded database with an on-device vector index — persistence and ANN search in one dependency.
- [NLEmbedding](https://developer.apple.com/documentation/naturallanguage/nlembedding) - Don't forget the built-in option: Apple's word/sentence embeddings, zero dependencies, all platforms.

## Speech & audio

- [WhisperKit](https://github.com/argmaxinc/WhisperKit) - See above — the reference for on-device transcription in Swift.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Minimal-dependency Whisper with Core ML encoder support; runs on iPhone.
- [mlx-audio](https://github.com/Blaizzy/mlx-audio) - TTS, STT, and speech-to-speech on MLX — local voice cloning and generation on Apple silicon.
- [FluidAudio](https://github.com/FluidInference/FluidAudio) - On-device speaker diarization, VAD, and Parakeet transcription in Swift.
- [SpeechAnalyzer](https://developer.apple.com/documentation/speech) - Apple's fast on-device transcription API (iOS 26+) — often all you need before reaching for Whisper.

## Image generation & vision

- [apple/ml-stable-diffusion](https://github.com/apple/ml-stable-diffusion) - Apple's official Core ML Stable Diffusion: conversion tools + Swift package for in-app image generation.
- [Draw Things](https://drawthings.ai) - The most capable local image-gen app on Apple platforms (SD, SDXL, FLUX, video models) — with an open-source [community core](https://github.com/drawthingsai/draw-things-community). Runs on iPhone.
- [Mochi Diffusion](https://github.com/MochiDiffusion/MochiDiffusion) - Native SwiftUI Mac app for Core ML Stable Diffusion — lean, fast, Neural Engine-friendly.
- [mlx-vlm](https://github.com/Blaizzy/mlx-vlm) - Vision-language models (Qwen-VL, LLaVA-class) running locally via MLX.
- [FastVLM](https://github.com/apple/ml-fastvlm) - Apple's efficient VLM family designed for on-device speed — includes an iOS demo app.

## Apps that run models locally

*Chat & assistants:*

- [fullmoon](https://github.com/mainframecomputer/fullmoon-ios) - Open-source iOS chat with local models via MLX — the cleanest "local ChatGPT on iPhone" starting point.
- [PocketPal AI](https://github.com/a-ghorbani/pocketpal-ai) - Open-source iOS/Android app running GGUF models fully offline.
- [Enchanted](https://github.com/AugustDev/enchanted) - Native SwiftUI client for Ollama across iOS/macOS/visionOS.
- [LLM Farm](https://github.com/guinmoon/LLMFarm) - Power-user iOS app for experimenting with many local model families and sampling settings.
- [Private LLM](https://privatellm.app) - Commercial iOS/macOS local-LLM app; useful benchmark for what ships on the App Store.
- [Jan](https://github.com/menloresearch/jan) - Open-source desktop assistant that runs models locally with an OpenAI-compatible server.

*Transcription & voice:*

- [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper) - Local Whisper transcription for Mac, from Jordi Bruin.
- [superwhisper](https://superwhisper.com) - Local voice-to-text dictation for macOS, built on on-device models.

*Images:* see [Image generation & vision](#image-generation--vision).

## Maintainer's apps

The following commercial apps are built by this list's maintainer, [Ehsan Azish](https://github.com/EhsanAzish80). They are included as concrete, shipping examples across different on-device AI workloads—not as endorsements or paid placements.

- [ECHO Survival AI](https://apps.apple.com/us/app/echo-survival-ai/id6756616533) - iPhone survival assistant combining Apple Foundation Models or downloadable local models with on-device knowledge retrieval for offline guidance.
- [Sorto: Smart Email Assistant](https://apps.apple.com/us/app/sorto-smart-email-assistant/id6760287842) - iPhone, iPad, and Mac email triage that classifies and ranks messages with Apple's on-device Foundation Models framework.
- [Filmforge](https://apps.apple.com/us/app/filmforge/id6767486665) - Native Mac video toolkit with local speech transcription, subject-aware reframing, segmentation, stabilization, and audio cleanup.
- [Pictureforge](https://apps.apple.com/us/app/pictureforge/id6778430605) - Native Mac image editor using Apple Vision and Core ML for subject selection, background removal, upscaling, denoising, and auto-enhancement.
- [Imminent](https://apps.apple.com/us/app/imminent/id6762452154) - Apple Vision Pro preparation workspace that generates interview, presentation, meeting, and study material with Foundation Models on-device.

## Models for Apple silicon

- [mlx-community](https://huggingface.co/mlx-community) - Thousands of pre-quantized MLX models — the first place to look before converting anything yourself.
- [Apple on Hugging Face](https://huggingface.co/apple) - Apple's official releases: Core ML models, OpenELM, FastVLM, DCLM.
- [OpenELM](https://github.com/apple/corenet) - Apple's open-source efficient LLM family (270M–3B) in CoreNet, designed for on-device use.
- [TheBloke's spiritual successors: GGUF quants](https://huggingface.co/models?library=gguf) - Filter Hugging Face by GGUF to find llama.cpp-ready quantizations of nearly everything.
- Small models that punch above their weight on-device (as of mid-2026): **Qwen3 4B/8B**, **Gemma 3n / Gemma 3 4B**, **Llama 3.2 1B/3B**, **Phi-4-mini** — all available in MLX and GGUF form.

## Sample code & example apps

- [Foundation-Models-Framework-Example](https://github.com/rudrankriyam/Foundation-Models-Framework-Example) - The community's most complete Foundation Models playground (Rudrank Riyam).
- [FoundationChat](https://github.com/Dimillian/FoundationChat) - A full chat app built on Foundation Models by Thomas Ricouard.
- [mlx-swift-examples](https://github.com/ml-explore/mlx-swift-examples) - Official examples: LLM chat, VLM, embedders, Stable Diffusion, MNIST — in Swift.
- [mlx-examples](https://github.com/ml-explore/mlx-examples) - Python-side reference implementations for MLX (LoRA, Whisper, diffusion, and more).
- [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) - Google's showcase of on-device model demos — a useful cross-platform comparison point.

## Learning

- [Foundation Models docs](https://developer.apple.com/documentation/foundationmodels) + [WWDC26: What's new in Foundation Models](https://developer.apple.com/videos/play/wwdc2026/241/) - Start here for the Apple-native path, including the iOS 27 `LanguageModel` protocol.
- [Apple Machine Learning Research](https://machinelearning.apple.com) - Papers and posts explaining how Apple's on-device stack actually works.
- [MLX documentation](https://mlx-framework.org) - Official MLX docs across Python, Swift, and C++.
- [Exploring AI on Apple Platforms](https://www.rudrank.com) - Rudrank Riyam's ongoing Foundation Models & MLX writing — the most consistent independent coverage.
- [Hugging Face: swift-transformers docs](https://github.com/huggingface/swift-transformers) - README and examples double as the best intro to Core ML LLM inference.

## Related lists

- [awesome-mlx](https://github.com/antranapp/awesome-mlx) - MLX-specific resources.
- [awesome-mobile-llm](https://github.com/stevelaskaridis/awesome-mobile-llm) - LLMs on mobile, cross-platform and research-oriented.
- [Awesome-CoreML-Models](https://github.com/likedan/Awesome-CoreML-Models) - The classic Core ML model zoo list.
- [awesome-core-ai](https://github.com/john-rocky/awesome-core-ai) - Resources for Apple's new Core AI framework.

---

**Contributing:** one great link beats ten okay ones — see [CONTRIBUTING.md](CONTRIBUTING.md). Licensed [CC0](LICENSE).
