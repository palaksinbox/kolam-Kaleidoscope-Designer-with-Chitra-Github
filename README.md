# 🎨 Kolam & Kaleidoscope Designer with Chitra

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Framework-Streamlit-red)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-OpenCV-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Status](https://img.shields.io/badge/Status-Active-success)

An **AI-assisted generative art tool** that allows users to create **traditional Kolam patterns and kaleidoscope-style designs** using drawing tools, symmetry algorithms, and voice commands through a virtual assistant named **Chitra**.

This project blends **Indian cultural art with modern computational design**, enabling users to explore **algorithmic symmetry, generative geometry, and interactive pattern creation**.

---

# 📑 Table of Contents

* Overview
* Features
* Drawing Modes
* Technology Stack
* System Architecture
* Installation
* Running the Application
* Project Structure
* Example Workflow
* Applications
* Future Improvements
* Contributing
* License
* Author

---

# 📌 Overview

**Kolam** is a traditional South Indian geometric art form made using dots and curved lines. These patterns follow strong mathematical principles such as **symmetry, repetition, and graph traversal**.

This project digitizes Kolam creation by combining:

* **Generative algorithms**
* **Computer vision**
* **Voice interaction**
* **Interactive drawing canvas**

The application allows users to **design, analyze, and generate Kolam patterns dynamically**.

Additionally, the system includes **kaleidoscope pattern generation**, enabling the creation of complex symmetrical designs from simple strokes.

---

# ✨ Features

## 🎤 Voice Assistant – Chitra

The application includes a voice assistant named **Chitra** that helps users interact with the system using natural language.

Capabilities:

* Voice-based drawing commands
* Interactive instructions
* Pattern transformations
* Navigation across drawing modes

Example commands:

```
Draw a circle
Add a square in the center
Change background to blue
Increase dot size
Generate new design
```

Speech recognition uses **SpeechRecognition**, while responses are generated using **Google Text-to-Speech (gTTS)**.

---

# 🖌 Drawing Modes

The system supports multiple creative modes.

## 1️⃣ Predefined Kolam Mode

Start with traditional Kolam templates.

Available designs:

* Simple Kolam
* Lotus Kolam
* Star Kolam

Users can apply:

* Rotation
* Scaling
* Color adjustments
* Mirroring

---

## 2️⃣ Freehand Drawing Mode

Users can manually draw Kolam patterns.

Features:

* Interactive drawing canvas
* Adjustable dot sizes
* Grid overlay
* Shape transformations

---

## 3️⃣ Kaleidoscope Mode

Creates **symmetrical patterns automatically** by mirroring strokes across multiple axes.

Applications:

* Mandala art
* Decorative symmetry patterns
* Generative geometric designs

---

## 4️⃣ Conversational Drawing Mode

Users can **describe shapes using natural language**, and the assistant draws them automatically.

Examples:

```
Draw a circle
Add a square in the top left
Draw a horizontal line
```

Supported shapes:

* Circle
* Square
* Line

---

## 5️⃣ Generative Kolam Designer

The system can automatically generate new Kolam patterns using symmetry algorithms.

Generation process:

1. Extract base pattern points
2. Apply rotational symmetry
3. Introduce stylistic transformations
4. Generate variations

Supported styles:

* Loopy
* Spiky
* Floral

User controls:

* Symmetry order
* Pattern complexity
* Design style
* Variation level

---

# 🔍 Kolam Pattern Analysis

The application can analyze Kolam images to detect their structural properties.

Computer vision techniques used:

* Image thresholding
* Skeleton extraction
* Pattern point detection
* Symmetry analysis

This helps reveal the **mathematical structure behind Kolam art**.

---

# 🧰 Technology Stack

## Programming Language

Python

## Frontend

Streamlit

## Computer Vision

* OpenCV
* scikit-image
* NumPy

## Mathematics & Algorithms

* SciPy
* NetworkX

## Graphics & Drawing

* Matplotlib
* Streamlit Drawable Canvas
* SVGWrite

## Voice Interaction

* SpeechRecognition
* gTTS
* Playsound
* Streamlit Mic Recorder

## Image Processing

* Pillow

---

# 🏗 System Architecture

```
User Interface (Streamlit)
        │
        ▼
Voice Interaction Layer (SpeechRecognition + gTTS)
        │
        ▼
Command Processing Engine
        │
        ▼
Pattern Generation Engine
   ├─ Kolam Generator
   ├─ Kaleidoscope Symmetry
   └─ Conversational Drawing
        │
        ▼
Image Processing Module
   ├─ Skeleton Extraction
   ├─ Pattern Analysis
   └─ Feature Detection
```

---

# ⚙ Installation

Clone the repository:

```bash
git clone https://github.com/PushpakAg10/Kolam-and-Kaleidoscope-Designer-with-Chitra.git
cd Kolam-and-Kaleidoscope-Designer-with-Chitra
```

Install dependencies:

```bash
pip install streamlit
pip install opencv-python
pip install scikit-image
pip install scipy
pip install networkx
pip install speechrecognition
pip install gtts
pip install playsound==1.2.2
pip install svgwrite
pip install matplotlib
pip install streamlit-drawable-canvas
pip install pillow
pip install streamlit-mic-recorder
```

---

# ▶ Running the Application

Run the Streamlit application:

```bash
streamlit run "kolam (2).py"
```

Open the URL displayed in the terminal.

---

# 📂 Project Structure

```
Kolam-and-Kaleidoscope-Designer-with-Chitra
│
├── kolam (2).py
├── README.md
│
├── images
│   ├── simple_kolam.png
│   ├── lotus_kolam.png
│   └── star_kolam.png
```

---

# 🔄 Example Workflow

1. Launch the application
2. Activate **Chitra voice assistant**
3. Choose a drawing mode
4. Create or upload a Kolam pattern
5. Apply symmetry or generative transformations
6. Export the final design

---

# 🌍 Applications

This system can be used in multiple domains:

* Cultural heritage preservation
* Educational tools for geometry
* Algorithmic art generation
* Interactive design platforms
* AI-assisted creative tools

---

# 🚀 Future Improvements

Potential enhancements:

* Deep learning-based Kolam generation
* Kolam pattern recognition model
* AR-based Kolam projection
* Mobile application
* Collaborative drawing environment
* Dataset-driven Kolam recommendation

---

# 🤝 Contributing

Contributions are welcome.

Steps to contribute:

1. Fork the repository
2. Create a new branch

```
git checkout -b feature-name
```

3. Commit changes

```
git commit -m "Add new feature"
```

4. Push to GitHub

```
git push origin feature-name
```

5. Create a Pull Request

---

# 📜 License

This project is released under the **MIT License**.

---

# 👨‍💻 Author

**Pushpak Agarwal**

GitHub
https://github.com/PushpakAg10

---

⭐ If you like this project, consider **starring the repository**.