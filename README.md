# 🚀 Saketh — Personalized AI Study Buddy

> **A smart, voice-enabled AI chatbot that helps students learn any subject through an interactive, premium-quality chat interface — powered by Google Gemini AI.**

![App Screenshot](./docs/screenshot.png)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Workflow](#workflow)
- [AI Knowledge Base](#ai-knowledge-base)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Integration](#api-integration)
- [Component Reference](#component-reference)
- [Mock Mode vs Live Mode](#mock-mode-vs-live-mode)
- [Roadmap](#roadmap)

---

## Overview

**Saketh Study Buddy** is a React-based web application that provides a personalized AI tutor in a sleek, dark-mode chat interface. It supports:

- 💬 Text-based Q&A for any academic subject
- 🎙️ Voice input (speak your questions)
- 🔊 Voice output (Saketh reads answers aloud)
- 📎 File & photo uploads
- 🖥️ Live screen sharing

The app works **offline in Mock Mode** (no API key required) with a rich built-in knowledge base, and switches to **full Google Gemini AI** when an API key is provided.

---

## Features

| Feature | Status | Description |
|---|---|---|
| 💬 Chat Interface | ✅ Working | Full message history with smooth animations |
| 🤖 AI Responses | ✅ Working | Smart mock mode + real Gemini API support |
| 🎙️ Voice Input | ✅ Working | Web Speech API — speak your questions |
| 🔊 Voice Output | ✅ Working | Text-to-speech reads Saketh's replies aloud |
| 🔇 Mute Toggle | ✅ Working | Toggle voice output on/off from header |
| 📎 File Upload | ✅ Working | Attach images, PDFs, DOCX, TXT files |
| 🖼️ Image Preview | ✅ Working | Uploaded images render inside chat bubbles |
| 🖥️ Screen Share | ✅ Working | Live screen capture via browser API |
| ✨ Animations | ✅ Working | Framer Motion entry/exit micro-animations |
| ⌨️ Typing Indicator | ✅ Working | Animated "..." dots while AI is thinking |
| 📱 Responsive | ✅ Working | Works across desktop and tablet screens |

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     USER INTERFACE                       │
│  ┌───────────┐  ┌───────────┐  ┌──────────────────────┐ │
│  │  Header   │  │  Chat     │  │   Input Area         │ │
│  │  (Avatar, │  │  Messages │  │   (Text / Mic /      │ │
│  │  Mute btn)│  │  (Bubbles)│  │    File / Screen)    │ │
│  └───────────┘  └───────────┘  └──────────────────────┘ │
└──────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────┐
│                    App.jsx (React)                       │
│  State: messages, inputValue, isTyping, isListening,     │
│         selectedFile, screenStream, isSpeakingEnabled    │
└──────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────┐
│              src/services/aiService.js                   │
│                                                          │
│   ┌─────────────────┐      ┌───────────────────────┐    │
│   │   MOCK MODE     │  OR  │    LIVE GEMINI MODE    │    │
│   │ (No API key)    │      │ (@google/genai SDK)    │    │
│   │                 │      │                        │    │
│   │ Knowledge Base  │      │ gemini-2.5-flash model │    │
│   │ 15+ topics      │      │ w/ System Prompt       │    │
│   └─────────────────┘      └───────────────────────┘    │
└──────────────────────────────────────────────────────────┘
                            │
               ┌────────────┴────────────┐
               ▼                         ▼
┌──────────────────────┐    ┌────────────────────────────┐
│   Web Speech API     │    │    Browser Media APIs      │
│  (SpeechRecognition) │    │  (getDisplayMedia for      │
│  (SpeechSynthesis)   │    │   screen share)            │
└──────────────────────┘    └────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Framework** | React 19 + Vite 8 | Fast UI rendering & dev server |
| **AI Brain** | `@google/genai` SDK | Google Gemini API integration |
| **Animations** | Framer Motion | Message entry/exit animations |
| **Icons** | Lucide React | UI icon set |
| **Styling** | Vanilla CSS (custom) | Glassmorphism dark-mode design |
| **Voice I/O** | Web Speech API | Browser-native mic + TTS |
| **Screen Capture** | MediaDevices API | Live screen sharing |
| **Build Tool** | Vite | HMR dev server, optimized builds |

---

## Project Structure

```
study-buddy/
│
├── 📄 index.html               # Root HTML, mounts React app to #root
├── 📄 vite.config.js           # Vite + React plugin configuration
├── 📄 package.json             # Dependencies & npm scripts
├── 📄 .env.local.example       # Template for API key setup
├── 📄 .gitignore               # Ignores node_modules, .env.local, dist
│
└── src/
    ├── 📄 main.jsx             # React entry point — renders <App />
    ├── 📄 App.jsx              # Root component — all UI + state logic
    ├── 📄 index.css            # Global CSS: design tokens, glassmorphism
    │
    └── services/
        └── 📄 aiService.js     # AI engine: Mock Mode + Gemini API calls
```

---

## Workflow

### 1️⃣ Text Message Flow

```
User types message
        │
        ▼
[handleSend()] triggered
        │
        ├─── Appends user message to messages[] state
        │
        ├─── Sets isTyping = true (shows "..." indicator)
        │
        ├─── Calls generateChatResponse(history, message)
        │           │
        │           ├─── [No API Key] → getSmartMockResponse()
        │           │         └── Keyword matching → returns relevant answer
        │           │
        │           └─── [API Key set] → Gemini API call
        │                     └── Returns AI-generated response
        │
        ├─── Appends bot response to messages[] state
        │
        ├─── Sets isTyping = false
        │
        └─── Calls speakResponse() → TTS reads the reply aloud
```

### 2️⃣ Voice Input Flow

```
User clicks 🎙️ Mic button
        │
        ▼
toggleListening() called
        │
        ├─── Starts SpeechRecognition API
        │
        ├─── isListening = true → button pulses red
        │
        ├─── User speaks → interim results populate the input box in real-time
        │
        ├─── Final transcript confirmed → stored in inputValue
        │
        └─── User presses Send (or recognition ends) → message sent normally
```

### 3️⃣ File Upload Flow

```
User clicks 📎 Paperclip button
        │
        ▼
Hidden <input type="file"> triggered
        │
        ├─── User selects file (image / PDF / DOCX / TXT)
        │
        ├─── If IMAGE: URL.createObjectURL() creates a preview URL
        │
        ├─── Attachment preview banner appears above input
        │
        ├─── User sends → attachment renders inside the message bubble
        │        ├── Images: rendered as <img> in chat
        │        └── Files: rendered as filename badge with icon
        │
        └─── AI context is enriched with "[User uploaded file: name.pdf]"
```

### 4️⃣ Screen Share Flow

```
User clicks 🖥️ MonitorUp button
        │
        ▼
handleScreenShare() called
        │
        ├─── navigator.mediaDevices.getDisplayMedia() triggers browser prompt
        │
        ├─── User selects screen/window/tab to share
        │
        ├─── Live video stream displayed in mini-preview above input
        │
        ├─── Button turns green (active state)
        │
        ├─── User sends message → context includes "[User is sharing their screen]"
        │
        └─── Clicking X or the button again stops the stream
```

### 5️⃣ Text-to-Speech Flow

```
Bot response received
        │
        ▼
speakResponse(text) called
        │
        ├─── Checks isSpeakingEnabled flag
        │
        ├─── window.speechSynthesis.cancel() — stops any ongoing speech
        │
        ├─── Creates SpeechSynthesisUtterance with the response text
        │
        ├─── Selects best available voice
        │    (priority: Google UK English Male → any male → default)
        │
        └─── speechSynthesis.speak() → Saketh reads the answer aloud
             User can mute at any time via the 🔊 button in the header
```

---

## AI Knowledge Base

The Smart Mock Mode covers **15+ topic areas** with detailed, structured answers:

| Domain | Topics Covered |
|---|---|
| ⚡ **Physics** | Gravity, Anti-gravity, Newton's Laws, Einstein's Relativity, Energy, Waves |
| ➕ **Mathematics** | Algebra, Quadratic Equations, Calculus (derivatives/integrals), Trigonometry, Statistics |
| 💻 **Programming** | Python basics, JavaScript & Web Dev, React |
| 🧬 **Biology** | Cells, DNA, Genetics, Photosynthesis, Mitosis |
| ⚗️ **Chemistry** | Atomic structure, Bonding, Chemical equations |
| 🌍 **History** | Ancient Civilizations, World Wars, Industrial Revolution, Cold War |
| 📚 **Study Skills** | Pomodoro, Active Recall, Spaced Repetition, Feynman Technique |
| ❓ **General** | Smart rotating fallback that asks clarifying questions |

---

## Getting Started

### Prerequisites

- Node.js v18 or higher
- npm v9 or higher
- A modern browser (Chrome recommended for full Web Speech API support)

### Installation

```bash
# 1. Clone or navigate to the project
cd /Users/sakethchowdhary/i/study-buddy

# 2. Install dependencies (already done)
npm install

# 3. Start the development server
npm run dev

# 4. Open in browser
open http://localhost:5173
```

### Build for Production

```bash
npm run build
# Output is in the /dist folder
npm run preview  # Preview the production build locally
```

---

## Environment Variables

To connect the **real Google Gemini AI** (optional — the app works without it):

```bash
# Create this file in the project root:
touch .env.local
```

Add your key inside `.env.local`:

```env
VITE_GEMINI_API_KEY=your_actual_api_key_here
```

**Get a free API key in 20 seconds:**
1. Visit [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Click **"Create API Key"**
3. Copy it into `.env.local`
4. Restart the dev server — the app auto-switches to Live Mode

> ⚠️ **Never commit `.env.local` to Git.** It is already listed in `.gitignore`.

---

## API Integration

The AI service (`src/services/aiService.js`) auto-detects the mode:

```js
// If VITE_GEMINI_API_KEY is set → Live Gemini Mode
// Otherwise → Smart Mock Mode (works offline)

const response = await ai.models.generateContent({
  model: 'gemini-2.5-flash',
  contents: [...chatHistory, { role: 'user', parts: [{ text: message }] }],
  config: {
    systemInstruction: SYSTEM_PROMPT, // Saketh's personality & specialization
    temperature: 0.7,                 // Balanced creativity
  }
});
```

**System Prompt (Saketh's Persona):**
> *"You are Saketh, a personalized AI Study Buddy. You specialize in physics, specifically anti-gravity theories and simulations. Your tone is encouraging, witty, and peer-like. When explaining concepts, use 'anti-gravity' analogies. You must help the user solve problems step-by-step rather than just giving the answer."*

---

## Component Reference

### `App.jsx`

The root component handling all state and UI rendering.

| State Variable | Type | Description |
|---|---|---|
| `messages` | `Array` | All chat messages `{ id, sender, text, attachmentType, ... }` |
| `inputValue` | `String` | Current text in the input box |
| `isTyping` | `Boolean` | Controls the "..." typing indicator |
| `isListening` | `Boolean` | True when mic is active |
| `isSpeakingEnabled` | `Boolean` | Controls TTS output |
| `selectedFile` | `File \| null` | Currently staged file attachment |
| `screenStream` | `MediaStream \| null` | Active screen share stream |

| Key Handler | Description |
|---|---|
| `handleSend()` | Sends message, calls AI, appends response |
| `toggleListening()` | Starts/stops speech recognition |
| `speakResponse(text)` | Reads bot reply via TTS |
| `handleFileClick()` | Triggers hidden file input |
| `handleFileChange(e)` | Stores selected file in state |
| `handleScreenShare()` | Requests or stops screen capture |

### `aiService.js`

| Export | Description |
|---|---|
| `generateChatResponse(history, message)` | Returns AI response string (async). Auto-detects mock vs live mode. |

---

## Mock Mode vs Live Mode

| Feature | Mock Mode (No API Key) | Live Mode (Gemini API) |
|---|---|---|
| **Works offline** | ✅ Yes | ❌ Requires internet |
| **Cost** | Free | Free (with API key limits) |
| **Response quality** | Good (15+ topic KB) | Excellent (full LLM) |
| **Understands any question** | Partial (keyword-based) | ✅ Yes (full NLP) |
| **Remembers context** | ❌ Stateless | ✅ Sends full chat history |
| **Anti-gravity persona** | Partial | ✅ Full system prompt |
| **Setup required** | None | Get free key from AI Studio |

---

## Roadmap

- [ ] **Markdown rendering** — render `**bold**`, code blocks in chat bubbles
- [ ] **Chat history persistence** — save sessions to `localStorage`
- [ ] **Subject selector** — switch between Physics, Math, Coding modes
- [ ] **File analysis** — parse PDF/image content and pass to Gemini Vision
- [ ] **Screen annotation** — draw on shared screen to highlight problems
- [ ] **Dark/Light mode toggle**
- [ ] **Mobile PWA** — installable on Android/iOS as a Progressive Web App
- [ ] **APK export** — wrap in Capacitor or React Native for Android APK
- [ ] **User profiles** — save name, preferred subject, learning style
- [ ] **Quiz mode** — Saketh generates practice questions on a topic

---

## License

MIT — free to use, modify, and distribute.

---

*Built with ❤️ by Saketh | Powered by Google Gemini AI*
