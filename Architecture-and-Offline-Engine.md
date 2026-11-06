# ⚙️ Architecture & Engine Deep-Dive

M.I.R.A. is built as a lightweight, low-footprint background daemon designed to stay responsive with minimal RAM usage.

---

## 🏗️ Architectural Topology

```text
┌────────────────────────────────────────────────────────┐
│                   Operating System                     │
│  macOS Finder (AppleScript) / Windows File Explorer    │
└───────────────────────────┬────────────────────────────┘
                            │ Cmd+E / Ctrl+E (JNativeHook)
┌───────────────────────────▼────────────────────────────┐
│                    M.I.R.A. Daemon                     │
│  ┌──────────────────────┐    ┌──────────────────────┐  │
│  │ Chameleon Glass UI   │    │ Thinking Orb         │  │
│  │ Robot Backdrop Blur  │    │ 60-FPS Energy Arcs   │  │
│  └──────────┬───────────┘    └──────────┬───────────┘  │
│             │                           │              │
│             └─────────────┬─────────────┘              │
│                           ▼                            │
│           CompletableFuture Async Task Pool            │
└───────────────────────────┬────────────────────────────┘
                            │
┌───────────────────────────▼────────────────────────────┐
│              100% Offline Engine Hub                   │
│  ┌──────────────────────┐    ┌──────────────────────┐  │
│  │ Apache PDFBox 3.x    │    │ Apache POI 5.2.5     │  │
│  │ PDF Merge, Burst, Text│   │ XLSX, DOCX, PPTX     │  │
│  ├──────────────────────┤    ├──────────────────────┤  │
│  │ TwelveMonkeys ImageIO│    │ Native OS Bridges    │  │
│  │ Lossless WebP & Core │    │ macOS sips, textutil │  │
│  └──────────────────────┘    └──────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

---

## 🔬 Core Components

### 1. Chameleon Live Frosted Backdrop
Before displaying the window, M.I.R.A. reads the mouse pointer via `MouseInfo.getPointerInfo()` and utilizes `javafx.scene.robot.Robot` to grab the exact 310×310 px bitmap under the window:
```java
Robot robot = new Robot();
blurredBackdropSnapshot = robot.getScreenCapture(null, new Rectangle2D(targetX, targetY, SIZE, SIZE));
```
The snapshot is mapped to an `ImageView` with a hardware-accelerated `BoxBlur(22, 22, 3)` and clipped to the exact outer and inner radius of the radial ring.

### 2. 60-FPS Thinking Orb Engine
During intensive conversions, an `AnimationTimer` renders dual concentric counter-rotating arcs inside the hub:
* **Outer Ring**: Rotates clockwise at `240 deg/sec` with linear gradient glow.
* **Inner Ring**: Rotates counter-clockwise at `380 deg/sec`.
* The thread safely transfers back to JavaFX UI thread via `Platform.runLater()` upon task completion.

### 3. File Interception Pipeline
* **macOS**: An AppleScript command requests `selection as alias list` from the frontmost Finder instance, returning POSIX paths delimited by `linefeed`.
* **Windows**: A PowerShell script inspects `Shell.Application` COM objects to capture selected items in the active File Explorer window.

### 4. Headless Sidecar Protocol
`Launcher.java` implements argument routing:
```java
if (args.length >= 2) {
    File targetFile = new File(args[0]);
    String action = args[1].toUpperCase();
    new RadialConverterApp().runHeadlessConversion(targetFile, action);
    System.exit(0);
}
```
This architecture allows Tauri v2, Electron, or terminal workflows to invoke M.I.R.A. as an ultra-fast offline microservice without opening JavaFX graphical stages.
