> 🌐 **Language / Idioma:** [Español](./README.md) | **English** | [Português](./README.pt.md)

# AIEC — Structural Concrete Analysis & Inspection

**100% offline Android tool for structural pathology field inspections, crack width photogrammetry, digital plumb bob readings, and repair/retrofit progress tracking.**

- **Version:** `v1.0.0` (Android)
- **Platform:** Android (Capacitor + React + TensorFlow.js in Web Worker)
- **Languages:** Spanish (`ES`) · English (`EN`) · Portuguese (`PT`)
- **Connectivity:** **100% offline in the field** (no external servers, accounts, or subscriptions)
- **Author:** Ing. Tellys José Villavicencio Rodríguez *(developed with AI assistance)*

---

## 1. What Does AIEC Do?

AIEC combines two integrated modules sharing a single local on-device database (*IndexedDB*):

### A. Structural Pathology Inspection Module
1. **Project info:** general metadata, front facade cover photo, and live GPS coordinate capture.
2. **Site & soil evaluation:** soil/foundation conditions, adjacent buildings, and site photo log.
3. **Structure & pathologies (by floor/level):**
   - **Concrete:** Columns, beams (with **Lateral** vs. **Bottom/Soffit** face selector), walls, slabs, beam-column joints, staircases, and roofs.
   - **Masonry:** Brick or block walls powered by the **Masonry V2** model (bias-free crack detection).
   - **Steel:** Bolted connections (**Bolts** with guided `Cols × Rows` grid) and **Corrosion** (`Box` for straight beams/plates or `Brush` for inclined braces/trusses + ferrous color verification filter & section-loss alert).
   - **Crack width measurement in mm (FWHM):** scale calibration using a ruler/reference card and perpendicular sub-pixel edge detection across the crack (or manual crack-gauge entry).
   - **Digital plumb bob & lean:** automatic gyroscope measurement (with zero calibration) or manual entry (`cm`, `mm`, `mm/m`, `°`) for vertical elements.
   - **Severity levels (`Healthy` / `Mild` / `Moderate` / `Critical`):** healthy elements are automatically excluded from the repair queue.
4. **Closure & final verdict:** utilities/installations, traffic-light intervention grade (Green / Yellow / Red), estimated intervention percentage, general observations, and miscellaneous photos.

### B. Repair & Structural Retrofit Management Module
- Automatically filters only damaged elements and structural retrofits (hides healthy elements).
- Creates a new **Repair Advance** automatically upon first edit, keeping the original Pathology Inspection intact.
- Per-element tracking statuses: *Damaged / Pending*, *Projected / Designed*, *In Progress*, and *Completed / Resolved*, with work notes, before/after photos, and **Structural Retrofit / Addition** cards.
- Supports adding new mid-repair Pathology inspections without losing prior repair progress or retrofit designs.
- Unified progress counters (Resolved repairs, Executed retrofits, and overall % completion).

### C. Reports, Multi-Device Sync & Offline Help
- **Native PDF report export (`.pdf`)** with cover, facade, site evaluation, structured photo tables (before/after, AI diagnoses, plumb readings, crack widths in `mm`), final verdict, and signature block, plus optional `.html` export. Filenames and labels adapt to the active language (`ES` / `EN` / `PT`).
- **Multi-device exchange & smart merge (`.aiec.json`):** continue an inspection on another phone or split a building across multiple engineers on the same day without duplicating floors or photos.
- **Offline keyword help assistant** (12 step-by-step topics in ES / EN / PT).

---

## 2. Minimum & Recommended Requirements (Android)

> See the full per-module technical breakdown in [Requerimientos_Minimos_Android.en.md](./Requerimientos_Minimos_Android.en.md).

| Component | Functional Minimum | Recommended for Field Work |
| :--- | :--- | :--- |
| **Operating System** | **Android 7.0 (API 24)** *(with updated WebView)* | **Android 10 (API 29)** or higher *(tested up to Android 16 / API 36)* |
| **WebView Engine** | Android System WebView / Chrome **v95+** with **WebGL 2** | Latest Android System WebView from Google Play |
| **CPU / GPU** | **64-bit (`arm64-v8a`)**, entry/mid octa-core *(e.g., Snapdragon 660/680, Helio G80)* + **OpenGL ES 3.0 / WebGL 2** | Mid / upper-mid *(e.g., Snapdragon 695 / 778G / 7+ Gen 2, Dimensity 700+)* |
| **RAM** | **4 GB RAM** *(see note below for 3 GB devices)* | **6 GB – 8 GB RAM** or higher |
| **Free Storage** | **250 MB free** *(~64 MB APK + temporary cache)* | **≥ 1 GB free** *(projects with many photos, PDFs, and `.aiec.json` backups)* |
| **Rear Camera** | **8 MP with Autofocus** | **≥ 12 MP** with good close focus (10–15 cm) for mm crack measurement |
| **Sensors** | None mandatory *(all tools have manual fallback)* | **Accelerometer / Gyroscope** (Digital Plumb Bob) + **GPS** |
| **Internet Connection** | **Not required** *(100% offline)* | Optional only when sharing `.pdf` or `.aiec.json` files |

### Important Compatibility Notes
- **Devices with 3 GB RAM or less:** Repairs, plumb bob, photo capture, and `.aiec.json` sync may run, but Android could close the app due to low memory when running **Steel Bolts AI (`26 MB`)** or generating **PDFs** with many photos. The official minimum is therefore **4 GB RAM**.
- **Android 7.0 to 9.0:** Updating **Android System WebView** from Google Play is essential for `WebGL 2` and `OffscreenCanvas`. Without `WebGL 2`, AIEC automatically falls back to CPU mode (functional, though slower during AI inference).
- **No gyroscope or no GPS:** The Plumb Bob tool operates 100% in manual mode (`cm`, `mm`, `mm/m`, `°`), and site addresses can be typed manually.
- **Validated reference device:** Xiaomi Poco F5 (Snapdragon 7+ Gen 2, 8–12 GB RAM).

---

## 3. Quick Field User Guide

> **Fast field capture tip (harsh sunlight or unsafe areas):** You do not need to run AI or measure cracks on the spot. Take the photo and tap **Save** directly; it is stored as a clean original photo on the element. Later, in the shade or at the office, tap **Analyze** on that photo to run **one or multiple analyses** (e.g., Bolts then Corrosion in Steel, or AI plus multiple crack measurements in Concrete/Masonry) without duplicating the original image. Once analyzed, the original copy stays saved with `PDF` unchecked by default so it doesn't clutter your report.

### 3.1. Concrete & Beam Inspection
1. Open **Inspection**, create or open a project, and go to tab **3. Structure**.
2. Tap **+ Element**, pick **Concrete**, choose the element type, and enter a clear ID (e.g., `C-1`, `B-3`, `Slab 2`).
3. Tap the **Camera** icon:
   - Take a sharp, perpendicular photo avoiding harsh shadows.
   - For a **Beam**, pick the **Photographed face** (**Lateral** or **Bottom**) to adjust directional crack interpretation.
   - Use **Box** or **Brush** to focus on the element and exclude background clutter, then tap **Run Smart Analysis**.
   - You can edit the generated diagnosis before saving.

### 3.2. Measuring Cracks in Millimeters (`mm`)
1. Place a ruler, measuring tape, or known-size card next to the crack and take a close, perpendicular photo (**10–15 cm** framing).
2. Switch to the **Measure Cracks** tab:
   - **Step 1 — `Calibrate (1)`:** draw a blue line along an exact ruler segment (e.g., `5 cm`) and enter its true length.
   - **Step 2 — `Measure (2)`:** draw a short line **perpendicular** across the crack (with intact surface on both ends). Green/yellow edge ticks and the computed width in `mm` appear directly on the photo.
   - You can also enter a physical crack-gauge reading directly.

### 3.3. Masonry (Brick or Block Walls)
1. Add an element with material **Masonry** (`Wall`).
2. Take a frontal photo, frame the cracked wall area with **Box** (avoiding windows or doors), and run the AI analysis.
3. If plaster/render spalling is present, check **Plaster / Render Loss** in the *Measure Cracks* tab.

### 3.4. Steel (Bolts & Corrosion)
- **Bolts Tab (Connections):**
  1. Enclose the bolt group using **Mark Bolts Area** (removes background noise).
  2. Adjust the **`Cols × Rows`** grid (`1..4 × 1..3`) until the yellow cells frame each bolt individually.
  3. Tap **Evaluate Bolts**. Any cell below `55%` confidence is flagged as **Uncertain** for visual confirmation by the engineer.
- **Corrosion Tab:**
  1. Mark **only the metal surface** to exclude sky, walls, or ground: use **Box** for straight beams/plates, or **Brush** for diagonal braces, trusses, and tie rods.
  2. Tap **Evaluate Corrosion in Marked Area**.

### 3.5. Exporting PDF & HTML Reports
1. Tap **PDF** in the project header (available in both Inspection and Repair modules).
2. Choose the report scope (*Selected Inspection / Dossier*, *Update / Partial Advance* for only elements modified in that visit, or *Full Timeline*).
3. In **Preview**, tap **Export PDF** to generate and share a true `.pdf` binary, or **HTML** for a printable desktop copy.

---

## 4. Team Workflow & Multi-Device Sync (`.aiec.json`)

> **Golden rule:** To continue an inspection on another device or split work across multiple engineers, **everyone must start from the same base file** created on one device.

### Recommended Step-by-Step Flow
1. **Create the Base File before heading to site:**
   - One coordinator opens **Inspection** and taps **Create Team Base File (`.aiec.json`)**.
   - Enter the project name, optional general details, and initial **floors/levels** (e.g., `Ground Floor, Level 1, Level 2, Roof`).
   - Tap **Create & Share Base File** and send it to the team via WhatsApp, email, or Drive.
2. **Import on other devices:**
   - Each engineer taps **Import** in the main menu, selects the `.aiec.json` file, and verifies the **short project code (`#XXXXXX`)** shown on the card.
3. **Work in parallel (even split up on the same day):**
   - Example: Eng. A inspects Concrete, Eng. B inspects Masonry/Steel, and Eng. C documents Site & Closure.
4. **Merge updates without duplicates:**
   - Each team member exports their progress via the **Share** button on the project card.
   - The coordinator imports each file and selects **Merge updates (Recommended)**: AIEC matches the shared base project and merges same-day visits, floors, elements, photos, and repair progress without erasing or duplicating data.

---

## 5. Installing on Android (APK)

1. Download the latest `.apk` file from the **Releases** section of this repository.
2. Open the downloaded file from your Android file manager or browser downloads.
3. If Android asks for permission to install from unknown sources (*"Install unknown apps"*), allow it temporarily for your browser or file manager.
4. Once installed, **AIEC runs 100% offline** from first launch.

*(Privacy note: AIEC never sends photos, GPS coordinates, or projects to any external server; all data stays strictly on your device until you explicitly share a `.pdf` or `.aiec.json` file. Read the full [Privacy Policy](./PRIVACY_POLICY.md#english-summary)).*

---

## 6. Technical Notice & Disclaimer

AIEC is a **digital field documentation and preliminary AI-assisted screening tool**.  
AI diagnoses, photogrammetric crack width measurements, and digital plumb bob readings **do not replace the professional judgment of a licensed civil/structural engineer**, nor do they substitute normative destructive or non-destructive testing (rebound hammer, ultrasonic pulse velocity, core extraction, rebar scanning, structural analysis, etc.). All safety, shoring, evacuation, and retrofit design decisions remain the sole responsibility of the engineer in charge.

---

## 7. Academic Acknowledgments & Dataset Licenses

Thanks to the researchers and institutions that openly published the datasets used to train the AI models:

- **Multi-class Concrete Crack Dataset** — Nizar Faisal Alkayem & Ali Mahmoud Mayya *(Scaling, Spalling, and concrete cracks)*.
- **Dataset for Crack Detection in Images of Bricks and Masonry** — Zenodo (CERN) · *Open Access*.
- **Brick Masonry Crack Dataset (Battledore of Darbhanga Fort)** — Saurabh Kumar Singh & Damodar Maity, IIT Kharagpur · Mendeley Data · **CC BY 4.0** · DOI: `10.17632/x6y6f9mmht.1`.
- **SDNET 2025 — Defective Bolts and Nuts Steel Dataset** — Faezeh Jafari & Sattar Dorafshan · Mendeley Data · **CC BY 4.0**.
- **Steel Corrosion Dataset** — Bennett Jackson · GitHub · **MIT License**.

---

## 8. Authorship, Contact & Project Support

- **Author:** Ing. Tellys José Villavicencio Rodríguez *(Civil Engineer · Technical Design, Structural Pathology & AI Integration)*
- **Contact:** `tellysjv@hotmail.com`
- **Support the project (optional):**  
  AIEC is free to use. If you find it useful in the field and wish to support its maintenance and future updates, you can optionally contribute via **USDT** on the following networks *(always double-check the exact network before sending, and preserve exact capitalization for Solana)*:
  - **BNB Smart Chain (`BEP20`):** `0x07b0fcdadba43ef00227ff94af29e56a2d55e729`
  - **Tron (`TRC20`):** `TLgxyXCNfHjJrbo8RGaQjTjqPxSu4GkNp7`
  - **Ethereum (`ERC20`):** `0x07b0fcdadba43ef00227ff94af29e56a2d55e729`
  - **Solana (`SOL`):** `5cqkeysnFp7DJiaGaVgpmgB9imY2FEZ6KMEoBAiNtjKM`
- **Other payment methods (PayPal, bank transfers) or professional inquiries:** email `tellysjv@hotmail.com` for details.

---

> **Copyright & Terms of Use:** © 2026 Ing. Tellys José Villavicencio Rodríguez. **All rights reserved.** AIEC is free to download and use (for personal or end-user field engineering work); resale, sublicensing, commercial redistribution, or reverse engineering without the author's written permission is strictly prohibited.
