> 🌐 **Idioma / Language:** **Español** | [English](./README.en.md) | [Português](./README.pt.md)

# AIEC — Análisis e Inspección de Estructuras de Concreto

**Herramienta móvil 100% offline para inspección patológica estructural, medición de fisuras, plomada digital y seguimiento de reparaciones/reforzamientos.**

- **Versión:** `v1.0.0` (Android)
- **Plataforma:** Android (Capacitor + React + TensorFlow.js en Web Worker)
- **Idiomas:** Español (`ES`) · Inglés (`EN`) · Portugués (`PT`)
- **Conectividad:** **100% offline en campo** (sin servidores externos ni suscripciones)
- **Autor:** Ing. Tellys José Villavicencio Rodríguez *(desarrollada con asistencia de IA)*

---

## 1. ¿Qué hace AIEC?

AIEC está dividida en dos módulos integrados sobre una base de datos local compartida (*IndexedDB*):

### A. Módulo de Inspección de Patologías
1. **Ficha del proyecto:** datos generales, fotografía de portada/fachada y captura de coordenadas GPS.
2. **Entorno y terreno:** estado de suelos/fundaciones, construcciones vecinas y galería fotográfica.
3. **Estructura y patologías (por pisos/niveles):**
   - **Concreto:** Columnas, vigas (con selector de cara **Lateral** vs. **Inferior**), muros, losas, nudos, escaleras y techos.
   - **Mampostería:** Paredes de ladrillo o bloque con modelo **Mampostería V2** (sin sesgo cromático).
   - **Acero:** Conexiones apernadas (**Pernos** con cuadrícula guiada `Cols × Filas`) y **Corrosión** (`Área` para vigas rectas o `Pincel` para perfiles inclinados/cerchas + filtro cromático ferroso).
   - **Medición de fisuras en mm (FWHM):** calibración con regla/tarjeta de referencia y medición subpíxel por línea perpendicular cruzando la grieta (o ingreso directo de fisurómetro manual).
   - **Plomada y desplome:** medición automática por giroscopio (con puesta a cero) o ingreso manual (`cm`, `mm`, `mm/m`, `°`) para elementos verticales.
4. **Cierre y dictamen:** servicios/instalaciones, grado de intervención semáforo (Verde / Amarillo / Rojo), porcentaje estimado, observaciones y fotos misceláneas.

### B. Módulo de Gestión de Reparaciones y Reforzamientos
- Filtra automáticamente solo los elementos dañados y los reforzamientos (oculta elementos sanos).
- Crea automáticamente un **Avance de Reparación** al editar por primera vez, conservando intacta la Inspección Patológica inicial.
- Estados por elemento: *Por reparar / Proyectado*, *En Proceso* y *Terminado / Resuelto*, con notas técnicas, fotos de avance/post-reparación y adición de elementos de **Reforzamiento**.
- Permite añadir nuevas inspecciones de Patología a mitad de obra sin perder avances ni fotos de reparación previas.
- Contadores unificados de avance (Reparaciones resueltas, Refuerzos ejecutados y % total).

### C. Reportes, Sincronización y Ayuda Offline
- **Exportación real a PDF (`.pdf`)** con portada, fachada, entorno, tabla fotográfica (antes/después, IA, plomadas, fisuras en `mm`), dictamen y bloque de firmas, más copia opcional en `.html`.
- **Intercambio y fusión entre dispositivos (`.aiec.json`):** migración entre teléfonos y trabajo en equipo el mismo día.
- **Asistente offline de ayuda por palabras clave** (12 temas paso a paso en ES/EN/PT).

---

## 2. Requerimientos Mínimos y Recomendados (Android)

> Consulta el desglose técnico completo por módulo en [Requerimientos_Minimos_Android.md](./Requerimientos_Minimos_Android.md).

| Componente | Mínimo Funcional | Recomendado para Campo |
| :--- | :--- | :--- |
| **Sistema Operativo** | **Android 7.0 (API 24)** *(con WebView actualizado)* | **Android 10 (API 29)** o superior *(probado hasta Android 16 / API 36)* |
| **Motor WebView** | Android System WebView / Chrome **v95+** con **WebGL 2** | Android System WebView actualizado desde Play Store |
| **Procesador / GPU** | **64 bits (`arm64-v8a`)**, Octa-core gama entrada/media *(ej. Snapdragon 660/680, Helio G80)* + **OpenGL ES 3.0 / WebGL 2** | Gama media / media-alta *(ej. Snapdragon 695 / 778G / 7+ Gen 2, Dimensity 700+)* |
| **Memoria RAM** | **4 GB de RAM** *(ver nota sobre equipos de 3 GB)* | **6 GB – 8 GB de RAM** o superior |
| **Almacenamiento Libre** | **250 MB libres** *(APK ~64 MB + caché temporal)* | **≥ 1 GB libre** *(proyectos con fotos, PDFs y archivos `.aiec.json`)* |
| **Cámara Trasera** | **8 MP con Enfoque Automático (Autofocus)** | **≥ 12 MP** con buen enfoque cercano (10–15 cm) para fisuras en mm |
| **Sensores** | Ninguno obligatorio *(todos cuentan con respaldo manual)* | **Acelerómetro / Giroscopio** (Plomada Digital) + **GPS** |
| **Conexión a Internet** | **No requerida** *(100% offline)* | Opcional solo para compartir `.pdf` o `.aiec.json` |

### Notas importantes de compatibilidad
- **Equipos de 3 GB de RAM o menos:** Reparaciones, plomada, registro fotográfico y sincronización pueden funcionar, pero Android podría cerrar la app por falta de memoria al ejecutar **IA de Acero (Pernos, `26 MB`)** o exportar **PDFs** con muchas fotografías. Por ello el mínimo oficial es **4 GB de RAM**.
- **Android 7.0 a 9.0:** Es indispensable actualizar **Android System WebView** desde Google Play para habilitar `WebGL 2` y `OffscreenCanvas`. Sin `WebGL 2`, AIEC cambia automáticamente a modo CPU (funcional, pero más lento en inferencia IA).
- **Sin giroscopio o sin GPS:** La Plomada opera al 100% en modo manual (`cm`, `mm`, `mm/m`, `°`) y la ubicación se puede ingresar manualmente como texto.
- **Dispositivo de referencia validado:** Xiaomi Poco F5 (Snapdragon 7+ Gen 2, 8–12 GB RAM).

---

## 3. Manual Rápido de Uso en Campo

> **Tip de campo rápido (sol fuerte o zonas inseguras):** No necesitas ejecutar la IA ni medir fisuras en el instante. Toma la fotografía y pulsa **Guardar** directamente; quedará guardada como foto original limpia en el elemento. Más tarde, en la sombra o en oficina, toca el botón **Analizar** sobre esa foto para aplicar **uno o varios análisis distintos** (por ejemplo: Pernos y luego Corrosión en Acero, o IA y múltiples mediciones de fisuras en Concreto/Mampostería) sin duplicar la imagen original.

### 3.1. Inspección de Concreto y Vigas
1. En **Inspección**, crea un proyecto o abre uno existente y ve a la pestaña **3. Estructura**.
2. Pulsa **+ Elemento**, selecciona **Concreto**, el tipo de elemento y asigna un identificador claro (ej. `C-1`, `V-3`, `Losa 2`).
3. Toca el ícono de **Cámara**:
   - Toma una foto perpendicular, nítida y sin sombras duras.
   - Si el elemento es una **Viga**, selecciona la **Cara fotografiada** (**Lateral** o **Inferior**) para ajustar el criterio direccional de fisuras.
   - Usa **Área** o **Pincel** si hay ruido de fondo (muebles, cielo, paredes vecinas) y pulsa **Ejecutar Análisis Inteligente**.
   - Puedes editar el diagnóstico generado antes de guardar.

### 3.2. Medición de Fisuras en Milímetros (`mm`)
1. Coloca una regla, cinta métrica o tarjeta de tamaño conocido junto a la grieta y toma la foto de cerca (**10–15 cm**, perpendicular).
2. Entra a la pestaña **Medir Fisuras**:
   - **Paso 1 — `Calibrar (1)`:** traza una línea azul sobre un tramo exacto de la regla (ej. `5 cm`) e ingresa la longitud real.
   - **Paso 2 — `Medir (2)`:** traza una línea corta **perpendicular** cruzando la grieta (con superficie sana a ambos extremos). Verás marcas verdes/amarillas sobre los bordes medidos y el ancho calculado en `mm`.
   - También puedes escribir directamente el valor leído con un fisurómetro físico.

### 3.3. Mampostería (Paredes de Bloque o Ladrillo)
1. Agrega el elemento con material **Mampostería** (`Pared`).
2. Captura una foto frontal, enmarca con **Área** el paño agrietado evitando ventanas o marcos, y ejecuta el análisis IA.
3. Si existe desprendimiento de friso/revestimiento, marca la casilla **Pérdida de Revestimiento** en la pestaña *Medir Fisuras*.

### 3.4. Acero (Pernos y Corrosión)
- **Pestaña Pernos (Conexión):**
  1. Encierra el grupo de pernos con **Marcar Área de Pernos** (elimina el fondo).
  2. Ajusta la cuadrícula **`Cols × Filas`** (`1..4 × 1..3`) hasta que las líneas amarillas encierren cada perno por separado.
  3. Pulsa **Evaluar Pernos**. Cualquier celda con certeza `< 55%` se etiqueta como **Dudoso** para verificación visual del ingeniero.
- **Pestaña Corrosión:**
  1. Marca **solo el metal** para descartar cielo, paredes o suelo: usa **Área** en vigas/placas rectas, o **Pincel** en perfiles inclinados, cerchas y tensores.
  2. Pulsa **Evaluar Corrosión en Zona Marcada**.

### 3.5. Exportar Reportes PDF y HTML
1. Pulsa **PDF** en la cabecera del proyecto (disponible en Inspección y en Reparación).
2. Selecciona el alcance (*Inspección seleccionada / Dossier*, *Actualización / Avance Parcial* solo con elementos modificados en esa visita, o *Cronología Completa*).
3. En la **Vista Previa**, pulsa **Exportar PDF** para generar y compartir un archivo `.pdf` real, o **HTML** para obtener una copia web imprimible en PC.

---

## 4. Trabajo en Equipo y Sincronización entre Dispositivos (`.aiec.json`)

> **Regla de oro:** Para continuar una inspección en otro teléfono o dividir una obra entre varios ingenieros, **todos deben partir del mismo archivo base** creado en un solo dispositivo.

### Flujo recomendado paso a paso
1. **Crear el Archivo Base antes de ir a obra:**
   - Un solo coordinador entra a **Inspección** y pulsa **Crear Archivo Base para Equipo (`.aiec.json`)**.
   - Escribe el nombre del proyecto, datos generales opcionales y los **pisos iniciales** (ej. `Planta Baja, Nivel 1, Nivel 2, Azotea`).
   - Pulsa **Crear y Compartir Archivo Base** y envíalo por WhatsApp, correo o Drive al equipo.
2. **Importar en los demás dispositivos:**
   - Cada ingeniero pulsa **Importar** en el menú principal, carga el `.aiec.json` y confirma el **código corto del expediente (`#XXXXXX`)** visible en la tarjeta.
3. **Trabajar en paralelo (incluso divididos el mismo día):**
   - Por ejemplo: Ing. A inspecciona Concreto, Ing. B inspecciona Mampostería/Acero e Ing. C documenta Entorno y Cierre.
4. **Unir avances sin duplicados:**
   - Cada integrante exporta su avance con el botón **Compartir** de la tarjeta del proyecto.
   - El coordinador importa cada archivo y elige **Fusionar avances (Recomendado)**: AIEC empareja el expediente base, combina visitas del mismo día, pisos, elementos, fotos y avances de reparación sin borrar ni duplicar información.

---

## 5. Instalación en Android (APK)

1. Descarga el archivo `.apk` más reciente desde la sección **Releases** de este repositorio.
2. Abre el archivo desde el gestor de archivos o descargas de tu teléfono Android.
3. Si Android solicita permiso para instalar aplicaciones de fuentes desconocidas (*"Instalar apps desconocidas"*), habilítalo temporalmente para tu navegador o gestor de archivos.
4. Una vez instalada, **AIEC funciona 100% sin conexión a internet** desde el primer inicio.

*(Nota sobre privacidad: AIEC no envía fotografías, ubicaciones ni proyectos a ningún servidor externo; toda la información permanece almacenada exclusivamente en el dispositivo del usuario hasta que decida compartir un `.pdf` o `.aiec.json`. Consulta la [Política de Privacidad](./PRIVACY_POLICY.md) completa).*

---

## 6. Aviso Técnico y Descargo de Responsabilidad

AIEC es una **herramienta de apoyo digital** para documentación de campo y detección preliminar asistida por visión artificial.  
Los diagnósticos de Inteligencia Artificial, mediciones fotogramétricas de fisuras y lecturas del sensor de plomada **no sustituyen el criterio profesional de un ingeniero civil/estructural colegiado**, ni reemplazan ensayos destructivos o no destructivos normativos (esclerometría, ultrasonido, extracción de núcleos, auscultación de armaduras, análisis estructural, etc.). Toda decisión de seguridad, apuntalamiento, evacuación o diseño de refuerzo es responsabilidad exclusiva del profesional a cargo.

---

## 7. Referencias Académicas y Licencias de Datasets

Agradecimiento a los investigadores e instituciones que publicaron de forma abierta los conjuntos de datos utilizados en el entrenamiento de los modelos de IA:

- **Multi-class Concrete Crack Dataset** — Nizar Faisal Alkayem & Ali Mahmoud Mayya *(Scaling, Spalling y grietas en concreto)*.
- **Dataset for Crack Detection in Images of Bricks and Masonry** — Zenodo (CERN) · *Open Access*.
- **Brick Masonry Crack Dataset (Battledore of Darbhanga Fort)** — Saurabh Kumar Singh & Damodar Maity, IIT Kharagpur · Mendeley Data · **CC BY 4.0** · DOI: `10.17632/x6y6f9mmht.1`.
- **SDNET 2025 — Defective Bolts and Nuts Steel Dataset** — Faezeh Jafari & Sattar Dorafshan · Mendeley Data · **CC BY 4.0**.
- **Steel Corrosion Dataset** — Bennett Jackson · GitHub · **MIT License**.

---

## 8. Autoría, Contacto y Apoyo al Proyecto

- **Autor:** Ing. Tellys José Villavicencio Rodríguez
- **Contacto:** `tellysjv@hotmail.com`
- **Apoyo al desarrollo (opcional):**  
  AIEC es de uso gratuito. Si te resulta útil en campo y deseas apoyar su mantenimiento y futuras mejoras, puedes hacerlo de forma voluntaria mediante **USDT** en las siguientes redes *(verifica siempre la red exacta antes de enviar y respeta mayúsculas/minúsculas en Solana)*:
  - **BNB Smart Chain (`BEP20`):** `0x07b0fcdadba43ef00227ff94af29e56a2d55e729`
  - **Tron (`TRC20`):** `TLgxyXCNfHjJrbo8RGaQjTjqPxSu4GkNp7`
  - **Ethereum (`ERC20`):** `0x07b0fcdadba43ef00227ff94af29e56a2d55e729`
  - **Solana (`SOL`):** `5cqkeysnFp7DJiaGaVgpmgB9imY2FEZ6KMEoBAiNtjKM`
- **Otros medios de apoyo (PayPal, transferencias bancarias) o contacto profesional:** escribe a `tellysjv@hotmail.com` para recibir los detalles.

---

> **Derechos de autor y uso:** © 2026 Ing. Tellys José Villavicencio Rodríguez. **Todos los derechos reservados.** AIEC es de descarga y uso gratuito (tanto personal como en campo profesional por el usuario final); queda prohibida su reventa, sublicenciamiento, redistribución comercial o ingeniería inversa sin autorización escrita del autor.
