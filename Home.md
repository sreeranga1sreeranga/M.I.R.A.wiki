# ✦ Welcome to the M.I.R.A. Wiki

**M.I.R.A. (Minimalist Instant Radial Assistant)** is a 100% offline, OS-adaptive radial file converter and batch utility daemon for **macOS** and **Windows**.

Instead of opening heavy desktop applications or uploading sensitive personal documents to third-party cloud converters, M.I.R.A. runs silently in your background and materializes directly at your mouse pointer when you trigger **`Cmd + E`** (macOS) or **`Ctrl + E`** (Windows).

---

## 🌟 Core Highlights

| Feature | Description |
| :--- | :--- |
| **Silent Background Daemon** | Runs with `apple.awt.UIElement=true` on macOS and as a System Tray utility on Windows—zero Dock icons, taskbar clutter, or permanent windows. |
| **Chameleon Frosted Glass UI** | Captures the live desktop region behind your cursor (`Robot` + `BoxBlur`) and dynamically matches your OS Dark/Light mode and system accent color. |
| **60-FPS Thinking Orb** | Dual counter-rotating energy arcs inside the center medallion provide real-time visual feedback during heavy background file operations. |
| **Multi-File Batch & Merge** | Highlight multiple PDFs, images, or documents in Finder/Explorer to unlock `MERGE PDFS`, `COMBINE PDF`, `BATCH WEBP/PNG/JPG`, and `ZIP ARCHIVE`. |
| **Spacebar Power Tools** | Tap `Spacebar` or click the center hub to switch from standard format conversion to smart contextual utilities (`SORT A-Z`, `DEDUPE`, `SUMMARY`, `BEAUTIFY`, `ADD BG`). |
| **100% Offline Privacy** | Powered locally by Apache PDFBox, Apache POI, TwelveMonkeys ImageIO, and native macOS `sips` / `textutil` bridges. Zero cloud dependencies. |

---

## 📚 Documentation Sections

1. **[[Installation & OS Permissions|Installation-and-Setup]]** — How to install packages, configure macOS Accessibility, and build from source.
2. **[[Supported Formats & Power Tools|Supported-Formats-and-Tools]]** — Complete conversion matrix, batch actions, and `Spacebar` tool actions.
3. **[[Themes & Keyboard Shortcuts|Keyboard-Shortcuts-and-Themes]]** — Hotkeys (`1`–`7`, `Spacebar`, `Tab`, `Alt+Click`) and the 4 luxury themes.
4. **[[Architecture & Offline Engine|Architecture-and-Offline-Engine]]** — Deep-dive into threading, rendering pipeline, and headless CLI architecture.
