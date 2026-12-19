> 🌐 **Idioma / Language:** **Español** | [English](./Requerimientos_Minimos_Android.en.md) | [Português](./Requerimientos_Minimos_Android.pt.md)

# Requerimientos Mínimos y Recomendados — AIEC (Android)

**Aplicación:** AIEC — Análisis e Inspección de Estructuras de Concreto  
**Versión de referencia:** `v1.0.0` (Capacitor 8 + TensorFlow.js 4.22 + WebGL2/Web Worker)  
**Autor:** Ing. Tellys José Villavicencio Rodríguez  

---

## 1. Tabla Resumen de Hardware y Software

| Componente | Mínimo Funcional | Recomendado para Campo |
| :--- | :--- | :--- |
| **Sistema Operativo** | **Android 7.0 (Nougat / API 24)** *(con Android System WebView actualizado)* | **Android 10 (API 29)** o superior *(soporte probado hasta Android 16 / API 36)* |
| **Motor WebView** | Android System WebView / Chrome **v95+** con **WebGL 2** | Android System WebView actualizado desde Play Store |
| **Arquitectura / CPU** | Procesador **64 bits (`arm64-v8a`)**, Octa-core gama de entrada/media *(ej. Snapdragon 660/680, Helio G80 o equivalente)* | Gama media / media-alta *(ej. Snapdragon 695 / 778G / 7+ Gen 2, Dimensity 700+ o equivalente)* |
| **GPU** | Compatible con **OpenGL ES 3.0 / WebGL 2** *(aceleración de IA offline)* | Adreno 618+ / Mali-G57+ *(inferencia de Acero en 1–3 s)* |
| **Memoria RAM** | **4 GB de RAM** *(ver nota abajo sobre equipos de 3 GB)* | **6 GB – 8 GB de RAM** o superior |
| **Almacenamiento Libre** | **250 MB libres** *(APK ~64 MB + caché temporal)* | **1 GB libre o más** *(para proyectos con abundantes fotografías, PDFs y respaldos `.aiec.json`)* |
| **Cámara Trasera** | **8 MP con Enfoque Automático (Autofocus)** | **12 MP o superior** con buen enfoque cercano (10–15 cm) para medición de fisuras en mm |
| **Sensores** | Ninguno obligatorio *(todos los modos tienen respaldo manual)* | **Acelerómetro / Giroscopio** (Plomada Digital) + **GPS** (coordenadas de obra) |
| **Conexión a Internet** | **No requerida** *(100% offline)* | Opcional solo para compartir reportes `.pdf` o expedientes `.aiec.json` |

---

## 2. Desglose Técnico Real por Módulo

AIEC carga **un solo modelo de Inteligencia Artificial en memoria a la vez** y libera los tensores automáticamente tras cada evaluación en un hilo secundario (*Web Worker*), evitando congelamientos de pantalla:

| Módulo / Motor | Peso en APK | Exigencia de Cómputo y RAM |
| :--- | :---: | :--- |
| **Gestión de Reparaciones y Asistente Offline** | ~0.05 MB | **Muy baja** — Funciona con fluidez incluso en equipos básicos (3–4 GB RAM). |
| **IA Concreto** (`MobileNetV2`, 224×224) | 8.81 MB | **Media** — Rápido en WebGL2; usable en CPU si la GPU es antigua. |
| **IA Mampostería V2** (`MobileNetV2`, 224×224) | 8.82 MB | **Media** — Mismo perfil ligero que Concreto. |
| **IA Acero — Corrosión** (`EfficientNetB0`, 128×128) | 16.31 MB | **Media-Alta** — Evalúa hasta 12 parches por lotes de 4 dentro de la zona marcada. |
| **IA Acero — Pernos** (`EfficientNetB1`, 240×240) | 26.03 MB | **Alta (pico máximo)** — Evalúa cada celda de la cuadrícula (`Cols × Filas`); se recomienda ≥ 4 GB RAM y WebGL2. |
| **Medición de Fisuras (FWHM)** | Canvas nativo | **Baja-Media** — Procesamiento en resolución natural (hasta `2000 px`). Requiere foto enfocada y regla/tarjeta de referencia. |
| **Exportación PDF Real (`pdfmake`)** | ~1.8 MB *(carga diferida)* | **Media** — Solo se carga en memoria al pulsar *Exportar PDF*; comprime las fotos a JPEG antes de armar el archivo. |

---

## 3. Notas y Advertencias Importantes de Compatibilidad

1. **Equipos con 3 GB de RAM o menos:**
   - El módulo de **Reparaciones**, el registro fotográfico manual, la **Plomada** y la sincronización `.aiec.json` pueden operar, pero el sistema operativo Android puede cerrar la aplicación por falta de memoria al ejecutar **IA de Acero (Pernos)** o al generar reportes **PDF** con más de 20–30 fotografías. Por ello el mínimo oficial recomendado es **4 GB de RAM**.
2. **Android 7.0 a 9.0 (equipos antiguos):**
   - Aunque el APK permite instalación desde **Android 7.0 (API 24)**, es indispensable tener actualizado el componente **Android System WebView** (desde Google Play) para garantizar soporte de `WebGL 2`, `OffscreenCanvas` y `crypto.randomUUID()`. Si el dispositivo no soporta WebGL 2 en segundo plano, AIEC cambia automáticamente a modo CPU (funcional, pero el análisis de IA tardará varios segundos adicionales).
3. **Sensores opcionales:**
   - Si el teléfono **no cuenta con giroscopio**, el módulo de **Plomada** sigue siendo 100% utilizable mediante la pestaña de **Medición Manual** (`cm`, `mm`, `mm/m` o `°`).
   - Si el teléfono **no tiene GPS activo** o está en interiores sin señal, la dirección se puede escribir manualmente sin bloquear el guardado.
4. **Almacenamiento de fotografías:**
   - Las capturas se almacenan localmente en la base de datos interna del dispositivo (*IndexedDB*). Para proyectos extensos (decenas de pisos o múltiples visitas), se recomienda exportar respaldos periódicos `.aiec.json` y mantener al menos **1 GB libre**.

---

## 4. Dispositivo de Referencia Validado en Pruebas

- **Xiaomi Poco F5** (Snapdragon 7+ Gen 2, Adreno 725, 8–12 GB RAM, Android 13/14+): ejecución fluida sin congelamientos en todos los módulos (Concreto, Mampostería V2, Acero, FWHM, PDF y sincronización).
