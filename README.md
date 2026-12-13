# CineVoice AI

🎙️ **CineVoice AI** — Multilingual Text-to-Speech, Voice Design & Voice Cloning for Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shriramnag/CineVoice-AI/blob/main/CineVoice_AI_Colab.ipynb)
[![GitHub Repo](https://img.shields.io/badge/GitHub-CineVoice--AI-181717?style=flat&logo=github)](https://github.com/shriramnag/CineVoice-AI)
[![Author](https://img.shields.io/badge/Author-Shriram%20Nag-667eea?style=flat&logo=github)](https://github.com/shriramnag)

---

## ✨ Features
- **🔒 Locked Voice Core (`v1.0-locked-core`)** — Verified studio voice cloning & human realism DSP locked in place across updates
- **⚡ Turbo T4 GPU Inference & Voice Caching** — KV-prefix attention optimization + T4 FP16 Tensor Cores + in-memory prompt cache reuse (`Speed Profiles` for 12-step locked studio quality or 6–8 step fast generation)
- **🏷️ Custom Named Outputs (WAV + MP3 + SRT)** — Automatically names generated files from your Creator Name and pasted script `# Title Heading`, exporting 48kHz WAV, fast 192kbps MP3, and synced `.srt` subtitles
- **🤖 Smart Script & AI Intro Cleaner** — Filters ChatGPT/AI intro/outro chatter, Markdown formatting, and `[00:00]` timestamps while keeping 10–15+ min scripts smooth and OOM-safe
- **💾 Reusable Voice Presets & Google Drive Sync** — Save encoded voice profiles on Google Drive so you can clone without re-uploading audio, plus auto-save named outputs to Drive
- **🎵 Optional BGM Auto-Ducking & Single-Line Fixer** — Mix background music that automatically ducks under voice, or regenerate a single line/chunk in seconds without re-running the full script
- **Fast Model Downloads** — High-performance Xet downloads to fast local Colab SSD with automatic checksum/header verification
- **Text-to-Speech & Voice Design** — Natural prosody across 30+ languages and 48kHz audio output
- **Voice Cloning & Ultimate Cloning** — High-fidelity voice cloning from 5–30s audio (plus transcript-guided continuation mode)

---

## 🚀 Open in Google Colab

Click the button or link below to launch **CineVoice AI** directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shriramnag/CineVoice-AI/blob/main/CineVoice_AI_Colab.ipynb)

👉 **[Launch CineVoice AI in Google Colab](https://colab.research.google.com/github/shriramnag/CineVoice-AI/blob/main/CineVoice_AI_Colab.ipynb)**

### Quick Start
1. Open the notebook using **Open in Colab** above.
2. Go to **Runtime → Change runtime type → T4 GPU**.
3. *(Optional)* Toggle `ENABLE_DRIVE_CACHE` in the **Google Drive Persistent Cache** cell to save verified model files across sessions.
4. Run all cells in order and wait for **Load CineVoice AI Model** to finish.
5. Tap the generated `https://....gradio.live` link to open the studio in a standalone browser tab — paste short or long 10–15 min scripts directly!

---

## 💾 Optional: One-Click Google Drive Cache, Voice Presets & Auto-Save

The Colab notebook includes a built-in toggleable **Google Drive Persistent Cache** cell that downloads weights to fast local SSD at full speed, validates checkpoints, and syncs clean files to `/content/drive/MyDrive/CineVoice_AI_cache/model_files`, saved voice presets (`voice_presets`), and named `.wav` / `.mp3` / `.srt` outputs (`/content/drive/MyDrive/CineVoice_AI_outputs`) without Drive FUSE corruption.

---

## 👤 Author
- Created & maintained by **[Shriram Nag](https://github.com/shriramnag)**
