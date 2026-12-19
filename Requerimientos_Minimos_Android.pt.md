> 🌐 **Idioma / Language:** [Español](./Requerimientos_Minimos_Android.md) | [English](./Requerimientos_Minimos_Android.en.md) | **Português**

# Requisitos Mínimos e Recomendados — AIEC (Android)

**Aplicativo:** AIEC — Análise e Inspeção de Estruturas de Concreto  
**Versão de referência:** `v1.0.0` (Capacitor 8 + TensorFlow.js 4.22 + WebGL2/Web Worker)  
**Autor:** Eng. Tellys José Villavicencio Rodríguez  

---

## 1. Tabela Resumo de Hardware e Software

| Componente | Mínimo Funcional | Recomendado para Campo |
| :--- | :--- | :--- |
| **Sistema Operacional** | **Android 7.0 (Nougat / API 24)** *(com Android System WebView atualizado)* | **Android 10 (API 29)** ou superior *(testado até Android 16 / API 36)* |
| **Motor WebView** | Android System WebView / Chrome **v95+** com **WebGL 2** | Android System WebView atualizado via Play Store |
| **Arquitetura / CPU** | Processador **64 bits (`arm64-v8a`)**, Octa-core entrada/intermediário *(ex.: Snapdragon 660/680, Helio G80 ou equivalente)* | Intermediário / intermediário-avançado *(ex.: Snapdragon 695 / 778G / 7+ Gen 2, Dimensity 700+ ou equivalente)* |
| **GPU** | Compatível com **OpenGL ES 3.0 / WebGL 2** *(aceleração de IA offline)* | Adreno 618+ / Mali-G57+ *(inferência de Aço em 1–3 s)* |
| **Memória RAM** | **4 GB de RAM** *(veja nota abaixo sobre aparelhos de 3 GB)* | **6 GB – 8 GB de RAM** ou superior |
| **Armazenamento Livre** | **250 MB livres** *(APK ~64 MB + cache temporário)* | **1 GB livre ou mais** *(para projetos com muitas fotografias, PDFs e backups `.aiec.json`)* |
| **Câmera Traseira** | **8 MP com Foco Automático (Autofocus)** | **12 MP ou superior** com bom foco próximo (10–15 cm) para medição de fissuras em mm |
| **Sensores** | Nenhum obrigatório *(todos os modos possuem alternativa manual)* | **Acelerômetro / Giroscópio** (Prumo Digital) + **GPS** (coordenadas da obra) |
| **Conexão com Internet** | **Não necessária** *(100% offline)* | Opcional apenas para compartilhar relatórios `.pdf` ou arquivos `.aiec.json` |

---

## 2. Detalhamento Técnico Real por Módulo

O AIEC mantém **apenas um modelo de Inteligência Artificial carregado em memória por vez** e libera os tensores automaticamente após cada avaliação em uma thread secundária (*Web Worker*), evitando travamentos de tela:

| Módulo / Motor | Peso no APK | Exigência de Processamento e RAM |
| :--- | :---: | :--- |
| **Gestão de Reparos e Assistente Offline** | ~0.05 MB | **Muito baixa** — Roda com fluidez até em aparelhos básicos (3–4 GB RAM). |
| **IA Concreto** (`MobileNetV2`, 224×224) | 8.81 MB | **Média** — Rápido em WebGL2; utilizável em CPU se a GPU for antiga. |
| **IA Alvenaria V2** (`MobileNetV2`, 224×224) | 8.82 MB | **Média** — Mesmo perfil leve do modelo de Concreto. |
| **IA Aço — Corrosão** (`EfficientNetB0`, 128×128) | 16.31 MB | **Média-Alta** — Avalia até 12 recortes em lotes de 4 dentro da zona marcada. |
| **IA Aço — Parafusos** (`EfficientNetB1`, 240×240) | 26.03 MB | **Alta (pico máximo)** — Avalia cada célula da grade (`Cols × Linhas`); recomenda-se ≥ 4 GB RAM e WebGL2. |
| **Medição de Fissuras (FWHM)** | Canvas nativo | **Baixa-Média** — Processamento em resolução natural (até `2000 px`). Requer foto focada e régua/cartão de referência. |
| **Exportação PDF Real (`pdfmake`)** | ~1.8 MB *(carga sob demanda)* | **Média** — Só carrega em memória ao tocar em *Exportar PDF*; comprime as fotos para JPEG antes de montar o arquivo. |

---

## 3. Notas e Recomendações Importantes de Compatibilidade

1. **Aparelhos com 3 GB de RAM ou menos:**
   - O módulo de **Reparos**, o registro fotográfico manual, o **Prumo** e a sincronização `.aiec.json` podem funcionar, mas o Android pode encerrar o app por falta de memória ao executar **IA de Aço (Parafusos)** ou gerar **PDFs** com mais de 20–30 fotos. Por isso o mínimo oficial recomendado é **4 GB de RAM**.
2. **Android 7.0 a 9.0 (aparelhos antigos):**
   - Embora o APK permita instalação a partir do **Android 7.0 (API 24)**, é indispensável atualizar o **Android System WebView** pela Play Store para garantir suporte a `WebGL 2`, `OffscreenCanvas` e `crypto.randomUUID()`. Sem WebGL 2 em segundo plano, o AIEC alterna automaticamente para modo CPU (funcional, porém mais lento).
3. **Sensores opcionais:**
   - Sem **giroscópio**, o módulo de **Prumo** continua 100% utilizável pela aba **Medição Manual** (`cm`, `mm`, `mm/m` ou `°`).
   - Sem **GPS ativo** ou em ambientes fechados, o endereço pode ser digitado manualmente sem impedir o salvamento.
4. **Armazenamento de fotografias:**
   - As capturas ficam salvas localmente no banco de dados interno do aparelho (*IndexedDB*). Para obras extensas (vários pavimentos ou visitas), recomenda-se exportar backups periódicos `.aiec.json` e manter ao menos **1 GB livre**.

---

## 4. Dispositivo de Referência Validado em Testes

- **Xiaomi Poco F5** (Snapdragon 7+ Gen 2, Adreno 725, 8–12 GB RAM, Android 13/14+): operação fluida sem travamentos em todos os módulos (Concreto, Alvenaria V2, Aço, FWHM, PDF e sincronização em equipe).
