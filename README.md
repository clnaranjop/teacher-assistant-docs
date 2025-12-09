# Teacher Assistant - Assets & Documentation

This repository contains public assets and documentation for the Teacher Assistant Android application.

## Contents

### AI Model
- **gemma3-1b-it-int4.task** (529 MB) - Gemma 3 1B INT4 quantized model for on-device AI question generation

### Model Details

**Model:** Gemma 3 1B IT INT4
**Size:** 529 MB
**Format:** .task (MediaPipe LLM compatible)
**Source:** [LiteRT Community on Hugging Face](https://huggingface.co/litert-community/Gemma3-1B-IT)
**License:** Gemma License
**Performance:** ~47 tokens/second on CPU

### Usage

The Teacher Assistant app automatically downloads this model on first use of the AI question generation feature. The download happens in the background with progress tracking.

**Requirements:**
- 530 MB free storage
- WiFi connection (recommended for initial download)
- 4GB RAM minimum
- Android device

### Features

The AI model enables:
- Automatic quiz question generation
- Multiple question types (multiple choice, true/false, short answer)
- Configurable difficulty levels (easy, medium, hard)
- Topic-based question generation
- 100% offline operation after initial download

### Technical Details

**Framework:** MediaPipe LLM Inference API
**Runtime:** LiteRT (formerly TensorFlow Lite)
**Quantization:** INT4 for mobile optimization
**Inference:** On-device, no internet required after download

### Play Store Assets

Coming soon:
- App screenshots
- Feature graphics
- Privacy policy
- Terms of service
- App description and promotional text

## Download URL

The model can be downloaded from:
```
https://github.com/[username]/teacher-assistant-assets/releases/download/v1.0/gemma3-1b-it-int4.task
```

## Credits

**Model:** Google DeepMind - Gemma 3 1B
**Conversion:** LiteRT Community
**Integration:** Teacher Assistant Team

---

For the Teacher Assistant app source code, please contact the development team.
