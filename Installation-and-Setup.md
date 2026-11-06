# 🚀 Installation & OS Setup Guide

M.I.R.A. can be installed via standalone native installers (bundled with embedded runtime) or built directly from source.

---

## 🍎 macOS Installation (`.dmg`)

1. Download **`MIRA-2.5.0.dmg`** from the [GitHub Releases](https://github.com/sreeranga1sreeranga/M.I.R.A/releases) page.
2. Double-click the `.dmg` and drag **MIRA.app** into your **Applications** folder.
3. Launch **MIRA.app**. It will appear silently in your top Menu Bar with a circular status glyph.
4. **Grant Accessibility Permission (Required for Global `Cmd + E` Shortcut):**
   * Open **System Settings** → **Privacy & Security** → **Accessibility**.
   * Toggle the switch next to **MIRA** to **ON** (or your Terminal/IDE if running from source).
5. **Grant Screen Recording / Automation (Optional for Backdrop Blur & Finder Sync):**
   * On your first `Cmd + E` press, macOS may request Automation permission for Finder. Click **Allow** so M.I.R.A. can read selected file paths.

---

## 🪟 Windows 10 / 11 Installation (`.exe`)

1. Download **`MIRA-2.5.0.exe`** from the [GitHub Releases](https://github.com/sreeranga1sreeranga/M.I.R.A/releases) page.
2. Run the installer. M.I.R.A. will launch silently into your **Windows System Tray** (bottom-right taskbar notification area).
3. Select any file in **Windows File Explorer** and press **`Ctrl + E`** (or **`Shift + E`**) to summon the wheel.

---

## 🛠️ Building from Source (Developers)

### Prerequisites
* **Java Development Kit (JDK) 21+**
* **Apache Maven 3.8+**

### 1. Clone & Run in Dev Mode
```bash
git clone https://github.com/sreeranga1sreeranga/M.I.R.A.git
cd M.I.R.A
mvn clean javafx:run
```

### 2. Build Standalone Shaded Jar
```bash
mvn clean package -DskipTests
```
The self-contained executable jar will be placed in `target/mira-1.0.0-shaded.jar`.

### 3. Headless CLI / Sidecar Mode
M.I.R.A. includes a high-speed headless engine that bypasses the graphical interface completely—ideal for scripts, CI pipelines, or desktop shells like Tauri and Electron:
```bash
java -jar target/mira-1.0.0-shaded.jar "/path/to/dataset.xlsx" "JSON"
java -jar target/mira-1.0.0-shaded.jar "/path/to/document.pdf" "TXT"
java -jar target/mira-1.0.0-shaded.jar "/path/to/photo.png" "WEBP"
```
