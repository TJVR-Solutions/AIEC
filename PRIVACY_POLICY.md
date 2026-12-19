> 🌐 **Idioma / Language:** [Español](#español) | [English](#english-summary) | [Português](#português-resumo)

# Política de Privacidad — AIEC

**Última actualización:** 15 de diciembre de 2026  
**Aplicación:** AIEC — Análisis e Inspección de Estructuras de Concreto (`com.aiec.app`)  
**Desarrollador:** Ing. Tellys José Villavicencio Rodríguez  
**Contacto:** `tellysjv@hotmail.com`

---

## Español

### 1. Principio fundamental: 100 % local y sin servidores
**AIEC no recopila, transmite, almacena ni vende datos personales ni técnicos en servidores externos.**  
Toda la información que registres en la aplicación —proyectos, fotografías, mediciones de fisuras, lecturas de plomada, notas, coordenadas GPS y reportes— permanece **exclusivamente en el almacenamiento local de tu dispositivo Android** (*IndexedDB* / caché local) y nunca sale del teléfono salvo cuando tú decides compartir explícitamente un archivo `.pdf`, `.html` o `.aiec.json`.

### 2. Inteligencia Artificial sin conexión
Todos los modelos de visión artificial (Concreto, Mampostería, Acero-Pernos y Acero-Corrosión) están empaquetados dentro de la propia aplicación y se ejecutan localmente mediante TensorFlow.js. Ninguna fotografía es enviada a la nube ni a APIs de terceros para su análisis.

### 3. Permisos del dispositivo y finalidad exclusiva
AIEC solicita permisos únicamente cuando el usuario activa la función correspondiente:

- **Cámara (`CAMERA`) y Galería / Almacenamiento de medios:** únicamente para capturar o seleccionar fotografías de los elementos estructurales, fachada, entorno, cierre y avances de reparación.
- **Ubicación precisa / aproximada (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`):** únicamente cuando pulsas el botón de pin GPS en la ficha del proyecto para autocompletar las coordenadas de la obra. No existe rastreo en segundo plano.
- **Sensores de orientación / giroscopio:** únicamente cuando abres el modal de Plomada Digital para leer el ángulo de inclinación del dispositivo.
- **Almacenamiento temporal y menú Compartir de Android:** únicamente para escribir el archivo `.pdf`, `.html` o `.aiec.json` en caché local y pasarlo a la aplicación que tú elijas (WhatsApp, correo electrónico, Google Drive, gestor de archivos, etc.).

### 4. Sin analítica, sin publicidad y sin rastreadores
AIEC **no** incluye SDKs de publicidad, **no** integra servicios de analítica o telemetría (como Firebase Analytics o similares), **no** requiere creación de cuenta ni inicio de sesión y **no** comparte datos con terceros.

### 5. Control y eliminación de tus datos
Dado que todos los datos viven únicamente en tu dispositivo:
- Puedes eliminar cualquier fotografía, inspección o proyecto completo directamente dentro de la app.
- Desinstalar AIEC o borrar los datos de la aplicación desde los Ajustes de Android elimina de forma permanente toda la base de datos local.
- Los archivos `.pdf`, `.html` o `.aiec.json` que hayas exportado y compartido externamente quedan bajo tu propio control y el de las aplicaciones que hayas usado para enviarlos.

### 6. Privacidad de menores
AIEC es una herramienta profesional dirigida a ingenieros civiles, estructurales y técnicos de obra, y no está diseñada ni dirigida a menores de 13 años. No recopila datos de ningún usuario.

### 7. Cambios a esta política y contacto
Si una futura versión de AIEC incorporara sincronización en la nube o cualquier función que transmita datos fuera del dispositivo, esta política se actualizará previamente de forma visible en el repositorio y en las notas de la versión.  
Para consultas sobre privacidad, escribe a: `tellysjv@hotmail.com`.

---

## English (Summary)

**AIEC (`com.aiec.app`) operates 100% offline and collects zero personal or project data.**

- **Local-only storage:** All projects, photos, AI diagnoses, crack measurements, plumb readings, GPS coordinates, and reports are stored exclusively on your Android device. Nothing is uploaded to external servers.
- **On-device AI:** All TensorFlow.js models run locally inside the app; photos are never sent to cloud APIs.
- **Permissions used strictly on user action:**
  - *Camera & Gallery:* only to capture or attach structural inspection photos.
  - *Location (GPS):* only when you tap the GPS button to fill in the site coordinates (no background tracking).
  - *Orientation sensors:* only while using the Digital Plumb Bob tool.
  - *Cache & Share:* only to export and share `.pdf`, `.html`, or `.aiec.json` files through apps you choose.
- **No ads, no analytics, no accounts, no third-party trackers.**
- **Data deletion:** Delete projects inside the app or clear app storage / uninstall AIEC to permanently erase all local data.
- **Contact:** Ing. Tellys José Villavicencio Rodríguez — `tellysjv@hotmail.com`.

---

## Português (Resumo)

**O AIEC (`com.aiec.app`) funciona 100% offline e não coleta nenhum dado pessoal ou de projeto.**

- **Armazenamento exclusivamente local:** Todos os projetos, fotos, diagnósticos de IA, medições de fissuras, leituras de prumo, coordenadas GPS e relatórios permanecem apenas no seu dispositivo Android. Nenhum dado é enviado a servidores externos.
- **IA local no aparelho:** Todos os modelos TensorFlow.js rodam localmente; nenhuma fotografia é enviada à nuvem.
- **Permissões usadas apenas por ação do usuário:**
  - *Câmera e Galeria:* apenas para registrar ou anexar fotos da inspeção/obra.
  - *Localização (GPS):* apenas ao tocar no botão de GPS para preencher as coordenadas da obra (sem rastreamento em segundo plano).
  - *Sensores de orientação:* apenas durante o uso do Prumo Digital.
  - *Cache e Compartilhamento:* apenas para exportar e compartilhar arquivos `.pdf`, `.html` ou `.aiec.json` pelo aplicativo escolhido por você.
- **Sem anúncios, sem telemetria, sem contas e sem rastreadores de terceiros.**
- **Exclusão de dados:** Exclua projetos dentro do app ou desinstale/limpe os dados do aplicativo nas configurações do Android para apagar tudo permanentemente.
- **Contato:** Ing. Tellys José Villavicencio Rodríguez — `tellysjv@hotmail.com`.
