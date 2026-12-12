# CineVoice AI

🎙️ **CineVoice AI** — Multilingual Text-to-Speech, Voice Design & Voice Cloning for Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shriramnag/CineVoice-AI/blob/main/CineVoice_AI_Colab.ipynb)
[![GitHub Repo](https://img.shields.io/badge/GitHub-CineVoice--AI-181717?style=flat&logo=github)](https://github.com/shriramnag/CineVoice-AI)
[![Author](https://img.shields.io/badge/Author-Shriram%20Nag-667eea?style=flat&logo=github)](https://github.com/shriramnag)

---

## ✨ Features
- **Turbo T4 GPU Inference** — KV-prefix attention optimization + T4 FP16 Tensor Core acceleration + cached reference encoding (`build_prompt_cache` reuse)
- **Fast Model Downloads** — High-performance Xet downloads to fast local Colab SSD with automatic checksum/header verification
- **Text-to-Speech** — Natural prosody across 30+ languages and 48kHz audio output
- **Voice Design** — Create custom voices from natural-language descriptions (no reference audio required)
- **Voice Cloning** — Clone timbre, accent, and speaking style from a 5–30s reference clip
- **Ultimate Cloning** — Maximum-fidelity cloning using reference audio + exact transcript
- **Long-Script Support (10–15+ min Audio)** — Automatically splits long scripts into sentence chunks, locks voice consistency across chunks, and streams stitched audio to disk without T4 GPU OOM
- **Gradio Web UI** — Standalone mobile-friendly link + seed locking and live chunk progress
- **Google Drive Persistent Cache** — Optional built-in Colab toggle that stores verified model weights on Google Drive safely

---

## 🚀 Open in Google Colab

Click the badge below to launch **CineVoice AI** directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shriramnag/CineVoice-AI/blob/main/CineVoice_AI_Colab.ipynb)

### Quick Start
1. Open the notebook using **Open in Colab** above.
2. Go to **Runtime → Change runtime type → T4 GPU**.
3. *(Optional)* Toggle `ENABLE_DRIVE_CACHE` in the **Google Drive Persistent Cache** cell to save verified model files across sessions.
4. Run all cells in order and wait for **Load CineVoice AI Model** to finish.
5. Tap the generated `https://....gradio.live` link to open the studio in a standalone browser tab — paste short or long 10–15 min scripts directly!

---

## 💾 Optional: One-Click Google Drive Persistent Cache

The Colab notebook includes a built-in toggleable **Google Drive Persistent Cache** cell that downloads weights to fast local SSD at full speed, validates checkpoints, and syncs clean files to `/content/drive/MyDrive/CineVoice_AI_cache/model_files` so future launches are much faster without Drive FUSE corruption.

---

## 👤 Author
- Created & maintained by **[Shriram Nag](https://github.com/shriramnag)**
