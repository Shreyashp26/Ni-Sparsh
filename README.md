# 🖱️🎙️ NI-SPARSH — Invisible Mouse & Voice-Controlled AI Assistant

> *Control your computer without touching it — using just your hand gestures and voice.*

[![Python](https://img.shields.io/badge/Python-3.8+-blue)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.3+-green)](https://opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Google-orange)](https://mediapipe.dev/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-API-yellow)](https://huggingface.co/)
[![University](https://img.shields.io/badge/VIVA%20Institute-BE%20Project-red)](https://www.viva-technology.org/)
[![Dissertation](https://img.shields.io/badge/📄%20Dissertation-View%20Report-blue)](https://drive.google.com/file/d/1qixV6X7M1hr2DqWzRN52R2tQIgWz4w3o/view?usp=sharing)
[![Research Paper](https://img.shields.io/badge/📰%20Research%20Paper-IJPREMS%202024-green)](https://www.researchgate.net/publication/379654145)

---

## 🖼️ Screenshots

| | |
|---|---|
| ![Screenshot 1](assets/Screenshot1.png) | ![Screenshot 2](assets/Screenshot2.png) |
| ![Screenshot 3](assets/Screenshot3.png) | ![Screenshot 4](assets/Screenshot4.png) |
| ![Screenshot 3](assets/Screenshot5.png) | ![Screenshot 4](assets/Screenshot6.png) |
| ![Screenshot 3](assets/Screenshot7.png) | ![Screenshot 4](assets/Screenshot8.png) |
| ![Screenshot 3](assets/Screenshot9.png) |

> *Add your screenshots to the `assets/` folder to display them here.*

---

## 🧠 What Is This?

NI-SPARSH is a hands-free computer control system that combines two powerful modules:

**1. Invisible Virtual Mouse** — Move, click, scroll, and right-click using only your hand in front of a webcam. No physical mouse needed. MediaPipe tracks your hand landmarks in real time, and finger gestures map to mouse actions.

**2. AI Voice Assistant** — Activate by saying *"Jarvis"* or pressing `Windows+J`. Ask questions, open apps, search YouTube, send WhatsApp messages, make video calls — all by voice. Questions are answered using the Hugging Face AI API and spoken back to you.

Together they make a fully touchless computing experience — designed especially for accessibility and hands-free productivity.

---

## ✨ Features

### 🖱️ Virtual Mouse Module
- Move cursor using index finger in front of webcam
- Left click, right click, and scroll using finger gestures
- Hand detection using MediaPipe with real-time landmark tracking
- No physical hardware required

### 🎙️ Voice Assistant Module
- Hotword activation — say *"Jarvis"* to wake it up
- Ask general knowledge questions (answered via Hugging Face API)
- Open applications, websites, YouTube videos
- Send WhatsApp messages and make voice/video calls
- Chat history stored and displayed in the UI
- Text-to-speech responses

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Hand tracking | MediaPipe Framework |
| Computer vision | OpenCV 3.4.3 |
| Speech recognition | Speech Recognition APIs |
| AI question answering | Hugging Face API |
| Language | Python 3.8+ |
| Platform | Windows / Linux / Mac / Android |

---

## ⚙️ How It Works

```
User speaks "Jarvis" or presses Windows+J
            ↓
    Hotword Detection Module
            ↓
    Speech Recognition Module
     (speech → text → command)
            ↓
    ┌───────────────────────┐
    │  Question? → Hugging  │
    │  Face API → Answer    │
    │  spoken + displayed   │
    │                       │
    │  Task? → Open app /   │
    │  search / WhatsApp /  │
    │  virtual mouse        │
    └───────────────────────┘
            ↓
    Returns to Hotword Detection
    (loop continues)
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install opencv-python mediapipe speechrecognition pyttsx3 requests pyautogui
```

### Run the Application

```bash
# Clone the repo
git clone https://github.com/Shrey26/ni-sparsh
cd ni-sparsh

# Run
python main.py
```

### Activate Virtual Mouse

```
Say: "Open virtual mouse"
→ Webcam opens
→ Show your hand
→ Move index finger to control cursor
→ Pinch to click
```

### Activate Voice Assistant

```
Say: "Jarvis" OR press Windows+J
→ Microphone activates
→ Speak your command
→ Answer spoken back + shown on screen
```

---

## 📁 Project Structure

```
ni-sparsh/
│
├── main.py                  ← Entry point
├── voice_assistant.py       ← Voice + AI module
├── virtual_mouse.py         ← Hand gesture + cursor control
├── hotword_detection.py     ← Wake word listener
├── whatsapp_automation.py   ← WhatsApp integration
│
├── assets/
│   └── screenshots/         ← Add your screenshots here
│
└── requirements.txt
```

---

## 👥 Team

| Name | Roll No |
|---|---|
| Sarfaraz Kanganolli | 57 |
| Jayesh Deore | 58 |
| Shreyash Patil | 59 |

**Guide:** Ms. Bhavika Thakur
**Co-Guide:** Ms. Krutika Vartak
**Institution:** Department of Computer Engineering, VIVA Institute of Technology, University of Mumbai
**Year:** 2023–2024

---

## 📄 Publication

This project was published in **IJPREMS 2024**.

📰 [Read the full paper on ResearchGate](https://www.researchgate.net/publication/379654145)
📄 [View the full dissertation report](https://drive.google.com/file/d/1qixV6X7M1hr2DqWzRN52R2tQIgWz4w3o/view?usp=sharing)

---

## 🌍 Why We Built This

Physical disabilities, repetitive strain injuries, and hygiene-conscious environments all create situations where touchless computing becomes not just convenient but necessary. NI-SPARSH was built to make computer interaction accessible to everyone — with nothing but a camera and a microphone.

---

## 📄 License

MIT — open to use, extend, and build upon.
