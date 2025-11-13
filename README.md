🔍 Edge Detector — Android + OpenCV (C++) + OpenGL ES + TypeScript

A real-time edge detection system demonstrating integration of the Android Camera2 API, OpenCV (C++), OpenGL ES 2.0, JNI, and a TypeScript web viewer.
Built as an R&D-focused project emphasizing native performance, image processing, and modular architecture.

🚀 Features Overview
📱 Android Application

Real-time camera feed using Camera2 API

Native C++ edge detection (Gaussian → Canny) via JNI

GPU-accelerated rendering using OpenGL ES 2.0

Toggle: Raw feed ↔ Edge-detected output

FPS counter (processing + rendering performance)

Optimized YUV420 pipeline

🌐 TypeScript Web Viewer

Displays frames via HTML5 Canvas

Accepts base64-encoded processed frames

File uploader + stats panel

Clean, modular TypeScript architecture

🧠 High-Level Architecture
Camera2 → JNI → C++ (OpenCV) → OpenGL ES (GPU Render) → Screen
                                              ↓
                                        Export Frame
                                              ↓
                                   TypeScript Web Viewer

🔧 Processing Pipeline

Camera2 captures YUV420 frame

JNI passes Y channel to C++

OpenCV performs:

Gaussian blur (5×5)

Canny edge detection (50,150)

Frame returned as grayscale buffer

OpenGL ES renders as texture

Optional: Export as base64 for Web Viewer

📁 Project Structure
project/
├── app/                   # Android app (Java/Kotlin + C++)
│   ├── java/com/...       # Camera2, GLRenderer, JNI interface
│   ├── cpp/               # OpenCV C++ edge processor
│   └── res/               # UI
├── web/                   # TypeScript web viewer
│   ├── src/               # Frame viewer + stats panel
│   └── index.html         # UI
└── README.md

⚙️ Setup Instructions
Android

Install Android Studio + NDK

Download OpenCV Android SDK

Place it as:

opencv-sdk/sdk/native/jni/


Open the project in Android Studio

Build native libs using CMake

Run on physical device (recommended)

Web Viewer
cd web
npm install
npm run build
npm run serve

📊 Performance

FPS: ~15–30 depending on device

Processing Time: ~20–50 ms/frame

Pipeline: Near zero-copy where possible

🎮 Usage
Android App

Launch → Grant Camera Permission

Real-time edges shown instantly

Use Toggle Mode to switch feed

FPS shown at runtime

Web Viewer

Click Load Sample Frame

Or Upload Image

Or paste base64 frame

🧪 Tech Summary (for reviewers)
Component	Technology
Camera Input	Android Camera2 API
Native Processing	OpenCV C++ (JNI)
Rendering	OpenGL ES 2.0 (Shaders)
Web Viewer	TypeScript + Canvas
Architecture	Modular (Android + Native + Web)
🚀 Future Enhancements

WebSocket real-time streaming

Adjustable Canny thresholds (UI sliders)

Video recording

GLSL shader filters (sobel, invert, motion blur)

👤 Author

R&D Intern Assignment — Yashwardhan Singh
