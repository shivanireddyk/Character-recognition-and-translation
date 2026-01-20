# Character Recognition App (Android)

An Android application that performs **real-time, offline character recognition** using **Google ML Kit**, with optimized support for **Devanagari script** and multilingual text extraction. The app is designed for **on-device inference**, ensuring low latency, privacy, and reliable performance without internet connectivity.

## Problem Statement
Many mobile OCR solutions rely on cloud-based APIs, leading to increased latency, privacy concerns, and limited usability in low-connectivity environments. This project addresses these challenges by implementing **fully offline, on-device OCR** for complex scripts.

## Solution Overview
The application captures images using the device camera, preprocesses them locally, and applies **ML Kit’s on-device text recognition pipeline**. All recognition and processing occur offline, enabling fast, private, and consistent results regardless of network availability.

## Key Features
- **Offline OCR:** Works without internet connectivity  
- **Real-Time Recognition:** Instant text extraction from images  
- **Multilingual Support:** Optimized for Devanagari and other scripts  
- **Low Latency:** On-device ML inference  
- **Privacy-Preserving:** No data sent to external servers  
- **User-Friendly UI:** Simple camera capture and text display  

## Tech Stack
- **Language:** Kotlin  
- **Platform:** Android  
- **Machine Learning:** Google ML Kit (On-Device Text Recognition)  
- **Build System:** Gradle  
- **IDE:** Android Studio  

## System Architecture
Camera Input
↓
Image Preprocessing
↓
Offline ML Kit Text Recognition
↓
Structured Text Output
↓
UI Display


## Performance & Reliability
- Fully offline execution improves reliability  
- On-device inference minimizes response time  
- Suitable for low-bandwidth or no-network environments  
- Efficient memory and lifecycle management  

## Setup & Execution
```bash
git clone https://github.com/shivanireddyk/textrecognizer.git
```
1. Open the project in Android Studio

2. Sync Gradle dependencies

3. Run on an emulator or physical Android device

## Use Cases
- Offline document digitization  
- Multilingual text extraction  
- Assistive and accessibility tools  
- Educational applications  

## Academic Context
Developed as part of an academic Android and machine learning initiative, demonstrating practical deployment of **offline, on-device ML models** in mobile applications.

## Author
**Shivani Reddy**  
M.S. Computer Science  
University of Central Florida  

## Disclaimer
This project is intended for **educational and demonstration purposes only** and is not designed for production-grade OCR systems.
