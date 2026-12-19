> 🌐 **Language / Idioma:** [Español](./Requerimientos_Minimos_Android.md) | **English** | [Português](./Requerimientos_Minimos_Android.pt.md)

# Minimum & Recommended Requirements — AIEC (Android)

**Application:** AIEC — Structural Concrete Analysis & Inspection  
**Reference version:** `v1.0.0` (Capacitor 8 + TensorFlow.js 4.22 + WebGL2/Web Worker)  
**Author:** Ing. Tellys José Villavicencio Rodríguez  

---

## 1. Hardware & Software Summary Table

| Component | Functional Minimum | Recommended for Field Work |
| :--- | :--- | :--- |
| **Operating System** | **Android 7.0 (Nougat / API 24)** *(with updated Android System WebView)* | **Android 10 (API 29)** or higher *(tested up to Android 16 / API 36)* |
| **WebView Engine** | Android System WebView / Chrome **v95+** with **WebGL 2** | Latest Android System WebView from Google Play |
| **Architecture / CPU** | **64-bit (`arm64-v8a`)**, entry/mid octa-core *(e.g., Snapdragon 660/680, Helio G80 or equivalent)* | Mid / upper-mid *(e.g., Snapdragon 695 / 778G / 7+ Gen 2, Dimensity 700+ or equivalent)* |
| **GPU** | **OpenGL ES 3.0 / WebGL 2** compatible *(offline AI acceleration)* | Adreno 618+ / Mali-G57+ *(Steel AI inference in 1–3 s)* |
| **RAM** | **4 GB RAM** *(see note below for 3 GB devices)* | **6 GB – 8 GB RAM** or higher |
| **Free Storage** | **250 MB free** *(~64 MB APK + temporary cache)* | **1 GB free or more** *(for large photo logs, PDFs, and `.aiec.json` backups)* |
| **Rear Camera** | **8 MP with Autofocus** | **12 MP or higher** with crisp close focus (10–15 cm) for mm crack measurement |
| **Sensors** | None mandatory *(all modes have manual fallback)* | **Accelerometer / Gyroscope** (Digital Plumb Bob) + **GPS** (site coordinates) |
| **Internet Connection** | **Not required** *(100% offline)* | Optional only for sharing `.pdf` reports or `.aiec.json` bundles |

---

## 2. Actual Per-Module Technical Breakdown

AIEC keeps **only one AI model loaded in memory at a time** and releases tensors automatically after each evaluation inside a background thread (*Web Worker*), preventing UI freezes:

| Module / Engine | Size in APK | Compute & RAM Demand |
| :--- | :---: | :--- |
| **Repair Management & Offline Assistant** | ~0.05 MB | **Very low** — Runs smoothly even on basic devices (3–4 GB RAM). |
| **Concrete AI** (`MobileNetV2`, 224×224) | 8.81 MB | **Moderate** — Fast on WebGL2; usable on CPU on older GPUs. |
| **Masonry V2 AI** (`MobileNetV2`, 224×224) | 8.82 MB | **Moderate** — Same lightweight profile as Concrete. |
| **Steel AI — Corrosion** (`EfficientNetB0`, 128×128) | 16.31 MB | **Moderate-High** — Evaluates up to 12 patches in batches of 4 inside the marked zone. |
| **Steel AI — Bolts** (`EfficientNetB1`, 240×240) | 26.03 MB | **High (peak demand)** — Evaluates each grid cell (`Cols × Rows`); ≥ 4 GB RAM and WebGL2 recommended. |
| **Crack Width Measurement (FWHM)** | Native Canvas | **Low-Moderate** — Processes at natural photo resolution (up to `2000 px`). Requires sharp photo and ruler/reference card. |
| **Native PDF Export (`pdfmake`)** | ~1.8 MB *(lazy-loaded)* | **Moderate** — Loaded into memory only when tapping *Export PDF*; compresses photos to JPEG before building the PDF. |

---

## 3. Important Compatibility Notes & Caveats

1. **Devices with 3 GB RAM or less:**
   - **Repairs**, manual photo logging, **Plumb Bob**, and `.aiec.json` sync can operate, but Android may terminate the app due to memory pressure when running **Steel Bolts AI** or exporting **PDF** reports containing 20–30+ photos. Therefore, the official recommended minimum is **4 GB RAM**.
2. **Android 7.0 to 9.0 (older devices):**
   - Although the APK installs on **Android 7.0 (API 24)** and up, updating **Android System WebView** from Google Play is essential for `WebGL 2`, `OffscreenCanvas`, and `crypto.randomUUID()`. If a device does not support WebGL 2 in Web Workers, AIEC automatically switches to CPU mode (functional, though AI inference takes several extra seconds).
3. **Optional hardware sensors:**
   - Without a **gyroscope**, the **Plumb Bob** tool remains 100% usable via its **Manual Measurement** tab (`cm`, `mm`, `mm/m`, or `°`).
   - Without **GPS** (or indoors with no satellite fix), the address can be typed manually without blocking saving.
4. **Photo storage:**
   - All photos are stored locally in the device's internal database (*IndexedDB*). For large buildings (many floors or visits), periodically export `.aiec.json` backups and keep at least **1 GB free**.

---

## 4. Validated Reference Device

- **Xiaomi Poco F5** (Snapdragon 7+ Gen 2, Adreno 725, 8–12 GB RAM, Android 13/14+): smooth, freeze-free operation across all modules (Concrete, Masonry V2, Steel, FWHM, PDF export, and team sync).
