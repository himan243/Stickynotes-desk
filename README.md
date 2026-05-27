# 📝 Glassmorphism Sticky Notes Widget

A lightweight, modern, and cross-platform sticky notes desktop widget built with **Tauri v2**, **Svelte 5**, and **Tailwind CSS 4**. It features real-time synchronization with **Firebase Firestore** and native system notifications for scheduled reminders.

![Windows 11 Widget](https://img.shields.io/badge/Platform-Windows%2011-blue?style=flat-square&logo=windows)
![Tauri](https://img.shields.io/badge/Tauri-v2-FFC131?style=flat-square&logo=tauri)
![Svelte](https://img.shields.io/badge/Svelte-v5-FF3E00?style=flat-square&logo=svelte)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?style=flat-square&logo=firebase)

## ✨ Features

- **🪟 Native Widget Experience**: Borderless, undecorated window with a beautiful glassmorphism aesthetic.
- **📌 Always on Top**: Toggle pinning to keep your notes visible even when you're working in other applications.
- **🔄 Real-time Cloud Sync**: Notes are synced instantly across sessions via Firebase Firestore.
- **⏰ Scheduled Reminders**: Set specific dates and times for notes to trigger native system notifications.
- **🖱️ Draggable Interface**: Move the widget anywhere on your desktop with ease.
- **📥 System Tray Support**: Keep the app running in the background with a minimal footprint.
- **🗑️ Easy Management**: Add or delete notes with a single click.

## 🚀 Getting Started

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install)
- [Node.js](https://nodejs.org/)
- [WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) (Included in Windows 10/11)
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022) (with "Desktop development with C++" workload)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/sticky-notes-widget.git
   cd sticky-notes-widget
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Firebase**:
   - Create a project in the [Firebase Console](https://console.firebase.google.com/).
   - Add a Web App and copy the configuration.
   - Copy `.env.example` to `.env`:
     ```bash
     cp .env.example .env
     ```
   - Fill in your Firebase credentials in the `.env` file.

4. **Run in Development**:
   ```bash
   npm run tauri dev
   ```

5. **Build for Production**:
   ```bash
   npm run tauri build
   ```

## 🛠️ Tech Stack

- **Frontend**: Svelte 5 (Runes API), TypeScript
- **Styling**: Tailwind CSS 4 (Glassmorphism & Backdrop Blurs)
- **Backend/Runtime**: Tauri v2 (Rust)
- **Database**: Firebase Firestore (Web SDK)
- **Notifications**: `@tauri-apps/plugin-notification`

## 🔒 Security

Sensitive information like Firebase API keys are stored in a `.env` file, which is excluded from version control via `.gitignore`. An `.env.example` is provided for reference.

---
Built with ❤️ by [Himan]
