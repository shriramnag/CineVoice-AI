# CineVoice AI

🎙️ **CineVoice AI** — Multilingual Text-to-Speech, Voice Design & Voice Cloning powered by **VoxCPM2** for Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shriramnag/CineVoice-AI/blob/main/CineVoice_AI_Colab.ipynb)
[![GitHub Repo](https://img.shields.io/badge/GitHub-CineVoice--AI-181717?style=flat&logo=github)](https://github.com/shriramnag/CineVoice-AI)
[![Author](https://img.shields.io/badge/Author-Shriram%20Nag-667eea?style=flat&logo=github)](https://github.com/shriramnag)

---

## ✨ Features
- **Text-to-Speech** — Natural prosody across 30+ languages and 48kHz audio output
- **Voice Design** — Create custom voices from natural-language descriptions (no reference audio required)
- **Voice Cloning** — Clone timbre, accent, and speaking style from a 5–30s reference clip
- **Ultimate Cloning** — Maximum-fidelity cloning using reference audio + exact transcript
- **Gradio Web UI** — Clean interactive interface with seed locking for reproducible outputs
- **Google Drive Persistent Cache** — Optional built-in Colab toggle to cache model weights in Drive
- **T4 GPU Optimized** — Ready for free Google Colab T4 GPU (16GB VRAM)

---

## 🚀 Open in Google Colab

Click the badge below to launch **CineVoice AI** directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shriramnag/CineVoice-AI/blob/main/CineVoice_AI_Colab.ipynb)

### Quick Start
1. Open the notebook using **Open in Colab** above.
2. Go to **Runtime → Change runtime type → T4 GPU**.
3. *(Optional)* Toggle `ENABLE_DRIVE_CACHE` in the **Google Drive Persistent Cache** cell to save model weights across sessions.
4. Run all cells in order — the public Gradio UI link will appear at the bottom.

---

## 💾 Optional: One-Click Google Drive Persistent Cache

The Colab notebook includes a toggleable **Google Drive Persistent Cache** cell. If you ever need to configure it manually in a Colab cell before loading the model:

```python
from google.colab import drive
import os

print("🔗 Mounting Google Drive...")
drive.mount('/content/drive')

CACHE_DIR = '/content/drive/MyDrive/CineVoice_AI_cache'
os.makedirs(CACHE_DIR, exist_ok=True)

os.environ['HF_HOME'] = CACHE_DIR
os.environ['HF_HUB_CACHE'] = CACHE_DIR
os.environ['HUGGINGFACE_HUB_CACHE'] = CACHE_DIR

print(f"✅ Persistent cache enabled: {CACHE_DIR}")
print("🚀 Future launches will be MUCH faster.")
```

---

## 🙏 Credits
- Created & maintained by **[Shriram Nag](https://github.com/shriramnag)**
- Powered by **[openbmb/VoxCPM2](https://huggingface.co/openbmb/VoxCPM2)**
