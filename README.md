# GemBooth — AI Photo Booth

GemBooth is an interactive AI-powered photo booth that uses your webcam and Google's Gemini image generation capabilities to transform captured photos into creative visual experiences.

The application combines a real-time camera experience with AI-powered image effects, allowing users to capture a photo and experiment with different artistic transformations directly in the browser.

---

## ✨ Features

- 📸 **Webcam Photo Capture**
  - Accesses the user's camera directly from the browser.
  - Captures images for AI-powered transformation.

- 🤖 **Gemini AI Image Effects**
  - Uses Google's Gemini API for AI-powered image generation and transformation.
  - Turns ordinary camera captures into creative visual outputs.

- 🎨 **AI-Powered Creative Effects**
  - Experiment with different native image-model effects.
  - Designed as an interactive photo-booth experience rather than a conventional image editor.

- ⚡ **Fast React Interface**
  - Built with React and Vite for a responsive browser experience.
  - Modern component-based architecture.

- 🖥️ **Browser-Based Experience**
  - No desktop installation required.
  - Runs directly through a local Vite development server.

---

## 🧠 How It Works

```text
          User
           │
           ▼
     Webcam Access
           │
           ▼
      Capture Photo
           │
           ▼
     Gemini AI API
           │
           ▼
   AI Image Transformation
           │
           ▼
     Creative Output
```

💻 Run Locally

Prerequisites: Node.js

Install dependencies:

npm install


Authentication: Set your GEMINI_API_KEY in .env.local to your Gemini API key.

Launch: ```bash
npm run dev

🛠 Project Requirements & Dependencies

To handle the full suite of projects, ensure your environment has the following:

Category

Requirements

Web/AI

Node.js, clsx, lucide-react, zustand, Gemini API Key
