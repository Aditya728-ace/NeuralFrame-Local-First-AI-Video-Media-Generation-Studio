 <div align="center">

# 🎬 NeuralFrame

### Your Ideas. Your AI. Your Creative Studio.

**A Local-First AI Media Generation & Video Production Platform**

<br/>

Transform creative ideas into complete multimedia projects — from AI-generated images and narration to scene-based video production and final rendering.

<br/>

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Ollama](https://img.shields.io/badge/Ollama-Local_AI-black?style=for-the-badge)](https://ollama.com/)
[![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)](https://ffmpeg.org/)
[![Pytest](https://img.shields.io/badge/Pytest-Testing-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)](https://pytest.org/)

<br/>

**💡 Imagine → 🎨 Generate → 🎙️ Narrate → 🎞️ Produce → 🚀 Export**

</div>

---

## 🌌 Overview

**NeuralFrame** is a local-first AI media studio designed to turn creative prompts into structured multimedia projects.

It combines locally hosted language models, image generation, text-to-speech, camera-motion video creation, and automated video rendering into one unified workflow.

Instead of managing multiple disconnected AI tools, NeuralFrame brings the creative production pipeline into a single application.

### ✨ What Makes NeuralFrame Different?

- 🧠 AI-powered storyboard planning using Ollama.
- 🎨 Local image generation using Stable Diffusion.
- 🎙️ Text-to-speech narration with pyttsx3 and Piper.
- 🎥 Scene-based video generation with camera-motion effects.
- 🎬 Automated final video rendering using FFmpeg.
- 📝 Automatic captions, metadata, and thumbnails.
- 🔄 Resume failed projects without losing completed scenes.
- 🛠️ Edit and regenerate individual scenes without rebuilding everything.

---

## 📊 Studio Capabilities

| Capability | Description |
|---|---|
| 🧠 AI Storyboarding | Prompt-to-storyboard generation |
| 🎨 Image Generation | Local Stable Diffusion / external image server |
| 🎙️ Voice Generation | pyttsx3 and Piper TTS |
| 🎞️ Video Generation | Scene-based camera-motion clips |
| 🎬 Final Rendering | FFmpeg-powered video assembly |
| 📝 Captions | SRT export and burned-in subtitles |
| 🔊 Audio Production | Narration, background music and SFX |
| 🔄 Project Management | Edit, duplicate, resume and export |

---

## 🏗️ Production Pipeline

```mermaid
flowchart TD
    A["💡 Creative Idea"] --> B["🧠 Ollama Storyboard Planner"]
    B --> C["📖 Script & Scene Planning"]
    C --> D["🎨 AI Keyframe Generation"]
    C --> E["🎙️ Narration Generation"]
    D --> F["🎥 Scene Motion Generation"]
    E --> G["🔊 Audio Processing"]
    F --> H["🎬 FFmpeg Video Assembly"]
    G --> H
    H --> I["📝 Captions & Transitions"]
    I --> J["🔍 Quality Control"]
    J --> K["🚀 Final MP4 Export"]
```

---

## 🚀 Features

### 🧠 1. AI-Powered Storyboard Generation

Turn a simple creative idea into a structured video production plan.

- Ollama-powered prompt understanding.
- Automated scene planning.
- Validated storyboard generation.
- Style Bible for visual consistency.
- Scene-specific narration and visual prompts.
- Structured project metadata.

### 🎨 2. AI Image Generation

Generate visual assets locally.

- Stable Diffusion Turbo integration.
- GPU-accelerated generation.
- Automatic VRAM management.
- Automatic1111 / Forge API support.
- Dedicated image output directory.

### 🎙️ 3. Intelligent Voice Generation

Convert scene narration into audio.

- pyttsx3 offline text-to-speech.
- Piper TTS integration.
- Configurable voice selection.
- Scene-wise narration generation.
- Audio asset management.

### 🎥 4. Scene-Based Video Generation

Transform generated keyframes into motion-based video clips.

- Camera-motion effects.
- Scene duration configuration.
- Camera movement controls.
- Scene-level regeneration.
- Individual clip management.

### 🎬 5. Automated Final Video Rendering

Bring all generated assets together using FFmpeg.

- Crossfade, fade, wipe, and cut transitions.
- Fade-in and fade-out effects.
- Narration synchronization.
- Background music with voice ducking.
- Sound effects integration.
- Loudness normalization.
- Subtitle rendering.

### 🛡️ 6. Automated Quality Control

Final videos are checked before export.

- Asset availability validation.
- File-size verification.
- Video duration verification.
- Audio presence and silence checks.
- Final output validation.

The final MP4 is created only after passing the configured quality checks.

### 🔄 7. Advanced Project Management

Manage creative projects without restarting the entire generation process.

| Feature | Functionality |
|---|---|
| ✏️ Edit Scene | Modify narration, prompts, camera, transitions and duration |
| 🔁 Regenerate | Rebuild only changed assets |
| ⏯️ Resume | Continue incomplete projects |
| 📋 Duplicate | Create variations of existing projects |
| 📦 Export ZIP | Export project assets and documentation |
| 🧪 Quality Check | Run validation on demand |
| 🕘 Version History | Preserve the last two replaced versions |

---

## 🖥️ Application Phases

NeuralFrame has been developed through multiple progressive phases.

| Phase | Development | Capabilities |
|---|---|---|
| 01 | Foundation | Flask backend, dashboard, Ollama detection and model selection |
| 02 | Media Engine | Image, audio and camera-motion video generation |
| 03 | Ultimate Generator | AI storyboard planning and scene generation |
| 04 | Final Production | Rendering, captions, music, SFX and quality control |
| 05 | Project Management | Scene editing, regeneration, resume, duplicate and export |

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, Flask |
| AI Orchestration | Ollama |
| Language Models | Local instruction-tuned LLMs |
| Image Generation | Stable Diffusion Turbo |
| External Image Backend | Automatic1111 / Forge API |
| Text-to-Speech | pyttsx3, Piper |
| Video Processing | FFmpeg |
| Media Generation | Camera-motion effects |
| Testing | Pytest |
| Environment | Windows, CUDA, Local GPU |

---

## 📂 Project Structure

```text
NeuralFrame/
│
├── app.py
├── requirements.txt
├── requirements-ai.txt
│
├── models/
│   ├── music/
│   ├── sfx/
│   └── piper/
│
├── output/
│   ├── images/
│   ├── audio/
│   └── video/
│
├── projects/
│   └── <project-id>/
│       ├── project.json
│       ├── script.txt
│       ├── storyboard.json
│       ├── final.mp4
│       ├── thumbnail.png
│       ├── metadata.txt
│       ├── captions/
│       │   └── captions.srt
│       ├── scenes/
│       ├── images/
│       └── audio/
│
├── history/
│
└── tests/
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10+
- Ollama
- FFmpeg 4.3+
- Git
- NVIDIA GPU recommended for local image generation

### 1. Clone the Repository

```powershell
git clone https://github.com/YOUR-USERNAME/NeuralFrame.git

cd NeuralFrame
```

### 2. Create Virtual Environment

```powershell
python -m venv .venv

.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
pip install -r requirements.txt
```

### 4. Launch NeuralFrame

```powershell
python app.py
```

Open the application:

**http://127.0.0.1:5000**

---

## 🎨 Enable AI Image Generation

NeuralFrame supports local GPU image generation and external Automatic1111 / Forge servers.

### Option A: Local GPU

Install CUDA-enabled PyTorch:

```powershell
pip install torch --index-url https://download.pytorch.org/whl/cu121
```

Install AI dependencies:

```powershell
pip install -r requirements-ai.txt
```

The first generation downloads the configured image model, approximately 2–5 GB.

The default SD-Turbo configuration is intended for GPUs with around 4 GB VRAM.

### Option B: Automatic1111 / Forge

Start the image generation server with API and memory optimization enabled:

```powershell
webui-user.bat --api --medvram
```

Select the server in NeuralFrame Settings.

---

## 🎙️ Enable Better Voice Generation

Install Piper:

```powershell
pip install piper-tts
```

Place Piper voice model files inside:

```text
models/piper/
```

Each voice requires:

- `.onnx`
- `.onnx.json`

Select Piper from Settings.

---

## 🎬 Ultimate Generator Workflow

1. Start Ollama.
2. Download a lightweight instruction model:

```powershell
ollama pull llama3.2:3b
```

3. Open NeuralFrame.
4. Select the Ollama model in Settings.
5. Open **Ultimate Generator**.
6. Enter your creative idea.
7. Press **GENERATE VIDEO**.

NeuralFrame then:

- Plans the storyboard.
- Creates scene narration.
- Generates scene keyframes.
- Produces camera-motion clips.
- Assembles the final video.
- Adds audio, transitions and captions.
- Validates the final output.

Your completed project is saved under:

```text
projects/<project-id>/
```

---

## 🧪 Testing

Run the automated test suite:

```powershell
pytest -q
```

---

## 🔮 Future Possibilities

- More advanced AI video generation backends.
- Additional local LLM integrations.
- Improved visual consistency across scenes.
- Advanced timeline-based editing.
- More audio and video effects.
- Expanded export formats.
- Additional creative automation workflows.

---

## 👨‍💻 Developer

<div align="center">

### Aditya Jayant Ahirrao

**AI/ML Developer | Python | Generative AI | Intelligent Automation**

[![GitHub](https://img.shields.io/badge/GitHub-Aditya728--ace-181717?style=for-the-badge&logo=github)](https://github.com/Aditya728-ace)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/aditya-ahirrao-733b6026b/)

---

### 🎬 NeuralFrame

**From a Single Idea to a Complete Video Production Workflow.**

*Built with Python, Local AI, and Creative Engineering.*

⭐ If you find NeuralFrame interesting, consider starring the repository!

</div>
