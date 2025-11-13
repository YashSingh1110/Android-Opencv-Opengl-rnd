cat > README.md << 'EOF'
# 🔍 Edge Detector — Android + OpenCV (C++) + OpenGL ES + TypeScript

A real-time edge detection system built using **Android Camera2 API**, **OpenCV (C++)**, **JNI**, **OpenGL ES 2.0**, and a **TypeScript web viewer**.  
This project showcases native image processing, GPU rendering, and cross-platform integration as part of an R&D-focused assignment.

## 🚀 Features Implemented

### 📱 Android Application
- Real-time camera feed using **Camera2 API**
- Native image processing in **C++ (OpenCV)**
- **Canny Edge Detection** with Gaussian blur
- Hardware-accelerated rendering using **OpenGL ES 2.0**
- Toggle between **raw feed ↔ edge-detected output**
- Real-time **FPS counter**
- Optimized **YUV420** image pipeline

### 🌐 TypeScript Web Viewer
- HTML5 Canvas-based frame rendering
- Accepts **base64** images from Android output
- Supports file uploads (PNG/JPG)
- Displays resolution, FPS & processing stats
- Clean, modular TypeScript project structure

## 🧠 System Architecture
Camera2 → JNI → C++ (OpenCV) → OpenGL ES (GPU Render) → Android Screen → Web Viewer (Base64)

## 🔧 Processing Pipeline
1. Capture YUV420 frame  
2. Pass Y-channel to C++ via JNI  
3. OpenCV: Gaussian + Canny  
4. Return grayscale edges  
5. Render via OpenGL ES  
6. Export optional base64 frame  

## 📂 Project Structure
project/app/java → Camera2 + JNI + GLRenderer  
project/app/cpp → OpenCV C++ edge processor  
project/web → TypeScript web viewer  

## ⚙️ Setup Instructions

### Android
- Install Android Studio + NDK  
- Download OpenCV Android SDK and extract as `opencv-sdk/`  
- Open in Android Studio and build  

### Web Viewer
cd web  
npm install  
npm run build  
npm run serve  

## 📊 Performance
- 15–30 FPS  
- 20–50ms per frame  

## 👤 Author
Yashwardhan Singh  
R&D Intern Assignment
EOF
