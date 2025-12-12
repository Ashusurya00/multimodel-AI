📘 Multi-Model AI Application — Text, Image & Audio Generator

A unified AI system built with Transformers, Diffusers, and Gradio — optimized for Google Colab.

🚀 Overview

This project is a complete multi-modal AI application capable of generating:

📝 Text (Powered by Phi-2 LLM)

🎨 Images (Fast generation using SD-Turbo)

🎵 Audio (Text-to-Speech using gTTS)

All accessible from a single Gradio interface, designed to run efficiently on free or paid Google Colab GPUs without heavy dependencies.

✨ Key Features

✔ Text Generation using lightweight Phi-2 model
✔ Ultra-fast Image Generation using Stable Diffusion Turbo
✔ High-quality Text-to-Speech audio using Google TTS
✔ 3-tab interface (Text, Image, Audio) with a clean UX
✔ Optimized for Colab Python 3.12
✔ No gated models, no heavy downloads
✔ Runs on T4, L4, P100, A100 GPUs

🧠 Technologies Used
Task	Model	Library
Text Generation	Phi-2	🤗 Transformers
Image Generation	SD-Turbo	Diffusers
Audio Generation	gTTS	Google Text-to-Speech
Frontend	Gradio	Web UI
📦 Installation

Use this project directly inside Google Colab.

Install required packages:

!pip install transformers diffusers accelerate safetensors gradio gtts sentencepiece

🛠️ How It Works

After installing dependencies, the script:

Loads the Phi-2 model for natural language outputs

Loads SD-Turbo for ultra-fast image generation

🎮 Usage
📝 Text Generation

Enter a prompt

Select token limit

AI outputs creative & structured text

🎨 Image Generation

Enter any image prompt

Generates realistic or artistic images in seconds

🎵 Audio Generation

Enter text

Produces an MP3 audio output

🚧 Limitations

⚠ SD-Turbo is optimized for speed, not hyper-realism
⚠ gTTS requires internet for speech generation
⚠ Not intended for production deployment — UI only

🧭 Roadmap

 Add voice selection for TTS

 Add image upscaling (Real-ESRGAN)

 Add video generation support

 Add chat-style text generator

 Add GPU memory fallback mode

 ⭐ Support

If you like this project, please consider giving it a star ⭐ on GitHub — it motivates future improvements!

Loads Google TTS for speech synthesis

Builds an interactive Gradio app with three tabs
