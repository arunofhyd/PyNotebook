<div align="center">
  <img src="assets/logo.png" alt="PyNotebook Logo" width="120" height="120">
  <h1>PyNotebook</h1>
  <p><strong>Serverless Python in your Browser</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Built%20With-React-61DAFB?style=flat-square&logo=react" alt="React">
    <img src="https://img.shields.io/badge/Style-Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css" alt="Tailwind CSS">
    <img src="https://img.shields.io/badge/Runtime-Pyodide-FFD43B?style=flat-square&logo=python" alt="Pyodide">
    <img src="https://img.shields.io/badge/Hosted-Firebase-FFCA28?style=flat-square&logo=firebase" alt="Firebase">
    <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
  </p>
</div>

---

**PyNotebook** is a lightweight, single-file Jupyter-like notebook environment that runs Python code entirely in your web browser using [Pyodide](https://pyodide.org/).

Unlike traditional notebooks that require a backend server, PyNotebook executes code on your device via WebAssembly. This makes it **private**, **fast**, and **offline-capable**.

## 🚀 Why PyNotebook?

| Feature | PyNotebook | Google Colab |
| :--- | :--- | :--- |
| **Privacy** | 🔒 **High** (Code stays on device) | ☁️ **Low** (Uploaded to Google) |
| **Offline Use** | ✅ **Yes** (Works without internet) | ❌ **No** (Constant connection required) |
| **Mobile Experience** | 📱 **Native-like** (PWA optimized) | 💻 **Desktop-first** (Hard to use on mobile) |
| **Latency** | ⚡ **Instant** (Zero network lag) | 🐢 **Variable** (Depends on connection) |
| **Timeouts** | ♾️ **None** (Run as long as you want) | ⏱️ **Strict** (Disconnects when idle) |
| **Turtle Graphics** | 🐢 **Native** (Smooth, built-in) | 🚧 **Difficult** (Requires hacks/plugins) |
| **DataFrames** | 📊 **Interactive HTML** (Styled tables) | 📄 **Basic** (Standard output) |

## ✨ Key Features

*   **Client-Side Execution**: Powered by WebAssembly. Your data is yours.
*   **Rich Library Support**: Pre-loaded with `numpy`, `pandas`, and `matplotlib`.
*   **Turtle Graphics**: 🐢 Native support for Python Turtle graphics—perfect for education!
*   **Mobile PWA**: Installable as an app on iOS and Android.
*   **Persistent Storage**:
    *   **Auto-Save**: Never lose your work.
    *   **Cloud Sync**: Sign in with Google/Email to sync across devices.
    *   **Local Mode**: Guest mode uses LocalStorage.
*   **Smart Input**: Non-blocking `input()` calls allow for interactive scripts.
*   **Beautiful UI**:
    *   Dark/Light Mode with vibrant syntax highlighting.
    *   Collapsible Code & Output cells.
    *   Rich output rendering (DataFrames, Plots, HTML).

## 📦 Dependencies
This project uses the following libraries via CDN (no build step required):
*   **React 18** (UI Framework)
*   **Tailwind CSS** (Styling)
*   **Pyodide** (Python Runtime)
*   **CodeMirror 5** (Editor)
*   **FontAwesome** (Icons)

## 📄 License
MIT License. Free for personal and educational use.

---

<p align="center">
  Made with ❤️ by <a href="mailto:arunthomashyd@gmail.com">Arun Thomas</a>
</p>

