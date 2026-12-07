<!-- readme-refresh 2026-11 -->
<div align="center">

# 😄 MoodMate

**Facial emotion detection from a webcam or an image**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" /> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" /> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />

</div>

## Problem statement

Apps that react to a user's mood need to read emotion from a face, quickly and from an ordinary webcam.

## Solution

MoodMate takes a webcam frame or an uploaded photo, finds faces with OpenCV and cvlib, labels each face and
shows the result with an emoji in a Streamlit app.

## ✨ Highlights

- Webcam and image upload
- Emotion shown with an emoji
- Streamlit UI

<!-- body -->
**MoodMate** is an AI-based facial emotion detection app using webcam or image uploads. It uses OpenCV and CVlib for face detection and streams results via a clean Streamlit UI.

## Features

- 📷 Webcam and image upload
- 😀 Real-time emoji-based emotion recognition
- 📩 Collects name and email (for logs)
- 🌐 Deployable on platforms like Render or Replit

## Run Locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Runtime

Uses Python 3.10.13

## Architecture

```
Streamlit (webcam / upload) -> OpenCV image -> cvlib face detection -> label per face
  -> box + label drawn on the image -> emoji result
```

## Tech stack

Python, Streamlit, OpenCV, cvlib, TensorFlow, NumPy, Pillow.

## Results

Face detection and labelling run on webcam frames and uploaded images in the browser.

## Limitations and future work

- The emotion label is currently a placeholder: `utils/detect_emotion.py` maps cvlib's gender prediction to
  "Happy" or "Surprised". A real emotion model (for example a CNN trained on FER-2013) is the next step.


---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer -->
