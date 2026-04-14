:# MoveWise — AI-Powered Health & Fitness Tracker
# Final Project Documentation & Repository Overview

[1. PROJECT OVERVIEW]
MoveWise is a production-grade Android application that combines real-time AI coaching, computer-vision workout tracking, and intelligent nutrition analysis into a single experience[cite: 1]. The system utilizes a Material 3 interface and an "offline-first" architecture, ensuring data is saved locally and synced to the cloud whenever an internet connection is available[cite: 1, 42, 43].

[2. TEAM MEMBERS & CONTRIBUTIONS]
* Longay: Lead for Final Documentation, Project Planning, and UI/UX Design Implementation.
* Gramonte: Co-lead for System Documentation, Architectural Planning, and Quality Assurance Testing.
* Vidal: Lead Developer responsible for Kotlin programming, AI/ML integration (Gemini & ML Kit), and Firebase backend architecture.

[3. CORE FEATURES]
* AI Coach Chatbot: A conversational coach powered by Gemini 2.5 Flash with customizable personas (name, tone, and focus area)[cite: 2, 3, 218].
* AI Workout Camera: Real-time pose detection (ML Kit Accurate mode) that auto-classifies 9 exercises and counts reps using angle thresholds[cite: 4, 5, 78].
* Nutrition Scanner: Dual-mode logging using on-device TFLite classification for food and barcode scanning for packaged products via the Open Food Facts API[cite: 6, 7].
* Smart Dashboard: Real-time tracking of daily steps, calories, active minutes, and streaks with visualized 7-day history charts[cite: 8, 75].
* Progress Analytics: Weight trend tracking and workout distribution pie charts[cite: 9, 98, 99].
* Gamification: Achievement system with unlockable badges and daily streaks to maintain user engagement[cite: 10, 11].

[4. TECHNICAL STACK]
* Language: Kotlin [cite: 15]
* UI Framework: Material 3 using a Fragment-based single-Activity architecture [cite: 16]
* AI/ML: Google Gemini 2.5 Flash (REST), ML Kit Pose Detection (Accurate), and TensorFlow Lite [cite: 17]
* External Data: Open Food Facts API [cite: 18]
* Backend & Storage: Firebase Authentication and Firebase Realtime Database [cite: 19]
* Networking: OkHttp 4.11 and Kotlin Coroutines [cite: 20]
* Data Serialization: Gson 2.10.1 [cite: 20]
* Hardware: AndroidX CameraX and hardware Step Counter sensors [cite: 21, 34]

[5. PROJECT STRUCTURE]
* app/src/main/java/com/example/movewise/
    ├── controller/      # UI Layer (Fragments & Adapters for all screens) [cite: 28, 29]
    ├── model/           # Data Layer (Repositories, API Clients, and Data Classes) [cite: 30, 31]
    └── util/            # Utility Layer (Pose Graphics, Image Classifier, Markdown Renderer) [cite: 32]

[6. SETUP & PREREQUISITES]
* Software: Android Studio Iguana (2023.2) or newer [cite: 22]
* JDK: Version 17 [cite: 22]
* API Keys: Requires a Gemini API Key from Google AI Studio [cite: 22, 23]
* Firebase: Requires a 'google-services.json' file in the app directory [cite: 24, 25]
* Device: Best performance on a physical device (API 24+) due to camera and hardware sensor requirements [cite: 26, 27]
