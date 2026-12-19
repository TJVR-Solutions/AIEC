> 🌐 **Idioma / Language:** [Español](./README.md) | [English](./README.en.md) | **Português**

# AIEC — Análise e Inspeção de Estruturas de Concreto

**Ferramenta móvel Android 100% offline para levantamento patológico estrutural em campo, medição de fissuras em milímetros, prumo digital e acompanhamento de reparos/reforços.**

- **Versão:** `v1.0.0` (Android)
- **Plataforma:** Android (Capacitor + React + TensorFlow.js em Web Worker)
- **Idiomas:** Espanhol (`ES`) · Inglês (`EN`) · Português (`PT`)
- **Conectividade:** **100% offline em campo** (sem servidores externos, contas ou assinaturas)
- **Autor:** Eng. Tellys José Villavicencio Rodríguez *(desenvolvido com assistência de IA)*

---

## 1. O que o AIEC faz?

O AIEC reúne dois módulos integrados sobre um banco de dados local compartilhado no dispositivo (*IndexedDB*):

### A. Módulo de Inspeção de Patologias
1. **Ficha do projeto:** dados gerais, fotografia da fachada/capa e captura de coordenadas GPS ao vivo.
2. **Entorno e terreno:** condições de solo/fundações, edificações vizinhas e galeria fotográfica do entorno.
3. **Estrutura e patologias (por pavimentos/níveis):**
   - **Concreto:** Pilares, vigas (com seletor de face **Lateral** vs. **Inferior**), paredes/muros, lajes, nós (viga-pilar), escadas e coberturas.
   - **Alvenaria:** Paredes de tijolo ou bloco com modelo **Alvenaria V2** (detecção de fissuras sem viés cromático).
   - **Aço:** Ligações parafusadas (**Parafusos** com grade guiada `Cols × Linhas`) e **Corrosão** (`Área` para vigas/chapas retas ou `Pincel` para perfis inclinados/treliças + filtro físico de óxido ferroso e alerta de perda de seção).
   - **Medição de fissuras em mm (FWHM):** calibração com régua/cartão de referência e medição subpixel por linha perpendicular cruzando a fissura (ou digitação direta de fissurômetro manual).
   - **Prumo e desaprumo digital:** leitura automática pelo giroscópio (com zeragem) ou registro manual (`cm`, `mm`, `mm/m`, `°`) para elementos verticais.
   - **Severidade (`Saudável` / `Leve` / `Médio` / `Crítico`):** elementos saudáveis são excluídos automaticamente da lista de reparos.
4. **Fechamento e parecer final:** serviços/instalações, grau de intervenção em semáforo (Verde / Amarelo / Vermelho), percentual estimado, observações gerais e fotos complementares.

### B. Módulo de Gestão de Reparos e Reforços Estruturais
- Filtra automaticamente apenas os elementos com danos e os reforços estruturais (oculta elementos saudáveis).
- Cria automaticamente um novo **Avanço de Reparo** na primeira edição, preservando intacta a Inspeção Patológica original.
- Status por elemento: *Avariado / A reparar*, *Projetado / Desenhado*, *Em Andamento* e *Concluído / Resolvido*, com notas técnicas, fotos de antes/depois e adição de **Reforços / Adições Estruturais**.
- Permite adicionar novas inspeções de Patologia no meio da obra sem perder avanços ou fotos de reparos anteriores.
- Contadores unificados de progresso (Reparos resolvidos, Reforços executados e % total).

### C. Relatórios, Sincronização em Equipe e Ajuda Offline
- **Exportação real para PDF (`.pdf`)** com capa, fachada, entorno, tabela fotográfica (antes/depois, diagnósticos de IA, prumos, aberturas de fissuras em `mm`), parecer final e bloco de assinaturas, além de cópia opcional em `.html`. Os nomes de arquivo e rótulos seguem o idioma ativo (`ES` / `EN` / `PT`).
- **Troca e mesclagem entre dispositivos (`.aiec.json`):** continue uma vistoria em outro aparelho ou divida a inspeção entre vários engenheiros no mesmo dia sem duplicar pavimentos nem fotos.
- **Assistente de ajuda offline por palavras-chave** (12 tópicos passo a passo em ES / EN / PT).

---

## 2. Requisitos Mínimos e Recomendados (Android)

> Veja o detalhamento técnico completo por módulo em [Requerimientos_Minimos_Android.pt.md](./Requerimientos_Minimos_Android.pt.md).

| Componente | Mínimo Funcional | Recomendado para Campo |
| :--- | :--- | :--- |
| **Sistema Operacional** | **Android 7.0 (API 24)** *(com WebView atualizado)* | **Android 10 (API 29)** ou superior *(testado até Android 16 / API 36)* |
| **Motor WebView** | Android System WebView / Chrome **v95+** com **WebGL 2** | Android System WebView atualizado via Play Store |
| **Processador / GPU** | **64 bits (`arm64-v8a`)**, Octa-core entrada/intermediário *(ex.: Snapdragon 660/680, Helio G80)* + **OpenGL ES 3.0 / WebGL 2** | Intermediário / intermediário-avançado *(ex.: Snapdragon 695 / 778G / 7+ Gen 2, Dimensity 700+)* |
| **Memória RAM** | **4 GB de RAM** *(veja nota abaixo sobre aparelhos de 3 GB)* | **6 GB – 8 GB de RAM** ou superior |
| **Armazenamento Livre** | **250 MB livres** *(APK ~64 MB + cache temporário)* | **≥ 1 GB livre** *(projetos com muitas fotos, PDFs e arquivos `.aiec.json`)* |
| **Câmera Traseira** | **8 MP com Foco Automático (Autofocus)** | **≥ 12 MP** com bom foco próximo (10–15 cm) para medição de fissuras em mm |
| **Sensores** | Nenhum obrigatório *(todos contam com modo manual)* | **Acelerômetro / Giroscópio** (Prumo Digital) + **GPS** |
| **Conexão com Internet** | **Não necessária** *(100% offline)* | Opcional apenas para compartilhar `.pdf` ou `.aiec.json` |

### Notas Importantes de Compatibilidade
- **Aparelhos com 3 GB de RAM ou menos:** Reparos, prumo, fotos manuais e sincronização podem funcionar, mas o Android pode fechar o aplicativo por falta de memória ao executar **IA de Aço (Parafusos, `26 MB`)** ou gerar **PDFs** com muitas fotos. Por isso o mínimo oficial é **4 GB de RAM**.
- **Android 7.0 a 9.0:** É indispensável atualizar o **Android System WebView** pela Play Store para habilitar `WebGL 2` e `OffscreenCanvas`. Sem `WebGL 2`, o AIEC muda automaticamente para o modo CPU (funcional, porém mais lento na inferência de IA).
- **Sem giroscópio ou sem GPS:** O Prumo funciona 100% em modo manual (`cm`, `mm`, `mm/m`, `°`) e o endereço pode ser digitado normalmente.
- **Dispositivo de referência validado:** Xiaomi Poco F5 (Snapdragon 7+ Gen 2, 8–12 GB RAM).

---

## 3. Manual Rápido de Uso em Campo

> **Dica de campo rápido (sol forte ou área insegura):** Você não precisa rodar a IA nem medir fissuras na hora. Tire a foto e toque diretamente em **Salvar**; ela ficará guardada como foto original limpa no elemento. Depois, na sombra ou no escritório, toque em **Analisar** nessa foto para rodar **uma ou várias análises diferentes** (ex.: Parafusos e depois Corrosão no Aço, ou IA + medições de fissuras em Concreto/Alvenaria) sem duplicar a foto original. Após analisada, a original permanece salva com `PDF` desmarcado por padrão para não poluir o relatório.

### 3.1. Inspeção de Concreto e Vigas
1. Em **Inspeção**, crie ou abra um projeto e acesse a aba **3. Estrutura**.
2. Toque em **+ Elemento**, selecione **Concreto**, escolha o tipo de elemento e informe um ID claro (ex.: `P-1`, `V-3`, `Laje 2`).
3. Toque no ícone da **Câmera**:
   - Tire uma foto perpendicular, nítida e sem sombras duras.
   - Se o elemento for uma **Viga**, selecione a **Face fotografada** (**Lateral** ou **Inferior**) para ajustar o critério direcional das fissuras.
   - Use **Área** ou **Pincel** para isolar o elemento do fundo e toque em **Executar Análise Inteligente**.
   - Você pode editar o diagnóstico gerado antes de salvar.

### 3.2. Medição de Fissuras em Milímetros (`mm`)
1. Posicione uma régua, trena ou cartão de medida conhecida junto à fissura e fotografe de perto (**10–15 cm**, perpendicular).
2. Abra a aba **Medir Fissuras**:
   - **Passo 1 — `Calibrar (1)`:** trace uma linha azul sobre um trecho exato da régua (ex.: `5 cm`) e digite o comprimento real.
   - **Passo 2 — `Medir (2)`:** trace uma linha curta **perpendicular** cruzando a fissura (com superfície sã em ambas as pontas). As marcas verdes/amarelas nas bordas e a abertura em `mm` aparecerão na imagem.
   - Também é possível digitar diretamente a leitura de um fissurômetro físico.

### 3.3. Alvenaria (Paredes de Tijolo ou Bloco)
1. Adicione um elemento com material **Alvenaria** (`Parede`).
2. Tire uma foto frontal, enquadre a área fissurada com **Área** (evitando janelas/portas) e execute a análise de IA.
3. Se houver destacamento de reboco/revestimento, marque **Perda de Revestimento / Reboco** na aba *Medir Fissuras*.

### 3.4. Aço (Parafusos e Corrosão)
- **Aba Parafusos (Ligações):**
  1. Envolva o grupo de parafusos com **Marcar Área de Parafusos** (elimina o ruído de fundo).
  2. Ajuste a grade **`Cols × Linhas`** (`1..4 × 1..3`) até que as células amarelas isolem cada parafuso.
  3. Toque em **Avaliar Parafusos**. Células com confiança `< 55%` recebem o aviso **Duvidoso** para conferência visual do engenheiro.
- **Aba Corrosão:**
  1. Marque **apenas o metal** para descartar céu, paredes ou solo: use **Área** em vigas/chapas retas ou **Pincel** em perfis inclinados, treliças e tirantes.
  2. Toque em **Avaliar Corrosão na Zona Marcada**.

### 3.5. Exportar Relatórios PDF e HTML
1. Toque em **PDF** no cabeçalho do projeto (disponível em Inspeção e em Reparos).
2. Escolha o escopo (*Inspeção Selecionada / Dossiê*, *Atualização / Avanço Parcial* apenas com elementos alterados nessa visita, ou *Cronologia Completa*).
3. Na **Pré-visualização**, toque em **Exportar PDF** para gerar e compartilhar um arquivo `.pdf` real, ou **HTML** para impressão em computador.

---

## 4. Trabalho em Equipe e Sincronização entre Dispositivos (`.aiec.json`)

> **Regra de ouro:** Para continuar uma vistoria em outro aparelho ou dividir a inspeção entre vários engenheiros, **todos devem partir do mesmo arquivo base** criado em um único dispositivo.

### Fluxo Recomendado Passo a Passo
1. **Criar o Arquivo Base antes de ir a campo:**
   - Um coordenador entra em **Inspeção** e toca em **Criar Arquivo Base p/ Equipe (`.aiec.json`)**.
   - Informe o nome do projeto, dados gerais opcionais e os **pavimentos iniciais** (ex.: `Térreo, Pavimento 1, Pavimento 2, Cobertura`).
   - Toque em **Criar e Compartilhar Arquivo Base** e envie à equipe por WhatsApp, e-mail ou Drive.
2. **Importar nos outros dispositivos:**
   - Cada engenheiro toca em **Importar** no menu principal, seleciona o `.aiec.json` e confere o **código curto do projeto (`#XXXXXX`)** no cartão.
3. **Trabalhar em paralelo (mesmo divididos no mesmo dia):**
   - Exemplo: Eng. A inspeciona Concreto, Eng. B inspeciona Alvenaria/Aço e Eng. C registra Entorno e Fechamento.
4. **Mesclar avanços sem duplicar dados:**
   - Cada integrante exporta seu avanço pelo botão **Compartilhar** do cartão do projeto.
   - O coordenador importa cada arquivo e escolhe **Mesclar avanços (Recomendado)**: o AIEC reconhece o mesmo projeto base e combina visitas do mesmo dia, pavimentos, elementos, fotos e avanços de reparo sem apagar nem duplicar informações.

---

## 5. Instalação no Android (APK)

1. Baixe o arquivo `.apk` mais recente na seção **Releases** deste repositório.
2. Abra o arquivo pelo gerenciador de arquivos ou pasta Downloads do Android.
3. Se o Android solicitar permissão para instalar aplicativos de fontes desconhecidas (*"Instalar apps desconhecidos"*), habilite temporariamente para o navegador ou gerenciador de arquivos.
4. Após instalado, o **AIEC funciona 100% offline** desde o primeiro uso.

*(Nota de privacidade: o AIEC não envia fotos, coordenadas GPS nem projetos a nenhum servidor externo; todos os dados permanecem exclusivamente no seu dispositivo até você decidir compartilhar um `.pdf` ou `.aiec.json`. Leia a [Política de Privacidade](./PRIVACY_POLICY.md#português-resumo) completa).*

---

## 6. Aviso Técnico e Isenção de Responsabilidade

O AIEC é uma **ferramenta digital de apoio** para documentação em campo e triagem preliminar assistida por visão computacional.  
Os diagnósticos de Inteligência Artificial, medições fotogramétricas de fissuras e leituras do prumo digital **não substituem o critério técnico de um engenheiro civil/estrutural habilitado**, nem substituem ensaios normativos destrutivos ou não destrutivos (esclerometria, ultrassom, extração de testemunhos, pacometria, análise estrutural, etc.). Toda decisão de segurança, escoramento, interdição ou projeto de reforço é de responsabilidade exclusiva do profissional responsável.

---

## 7. Referências Acadêmicas e Licenças de Datasets

Agradecimento aos pesquisadores e instituições que publicaram abertamente as bases de dados usadas no treinamento dos modelos de IA:

- **Multi-class Concrete Crack Dataset** — Nizar Faisal Alkayem & Ali Mahmoud Mayya *(Scaling, Spalling e fissuras em concreto)*.
- **Dataset for Crack Detection in Images of Bricks and Masonry** — Zenodo (CERN) · *Open Access*.
- **Brick Masonry Crack Dataset (Battledore of Darbhanga Fort)** — Saurabh Kumar Singh & Damodar Maity, IIT Kharagpur · Mendeley Data · **CC BY 4.0** · DOI: `10.17632/x6y6f9mmht.1`.
- **SDNET 2025 — Defective Bolts and Nuts Steel Dataset** — Faezeh Jafari & Sattar Dorafshan · Mendeley Data · **CC BY 4.0**.
- **Steel Corrosion Dataset** — Bennett Jackson · GitHub · **MIT License**.

---

## 8. Autoria, Contato e Apoio ao Projeto

- **Autor:** Eng. Tellys José Villavicencio Rodríguez *(Engenheiro Civil · Projeto Técnico, Patologia Estrutural e Integração de IA)*
- **Contato:** `tellysjv@hotmail.com`
- **Apoio ao projeto (opcional):**  
  O AIEC é gratuito. Se ele for útil em campo e você quiser apoiar sua manutenção e futuras melhorias, pode contribuir de forma voluntária via **USDT** nas seguintes redes *(confira sempre a rede exata antes de enviar e mantenha maiúsculas/minúsculas na rede Solana)*:
  - **BNB Smart Chain (`BEP20`):** `0x07b0fcdadba43ef00227ff94af29e56a2d55e729`
  - **Tron (`TRC20`):** `TLgxyXCNfHjJrbo8RGaQjTjqPxSu4GkNp7`
  - **Ethereum (`ERC20`):** `0x07b0fcdadba43ef00227ff94af29e56a2d55e729`
  - **Solana (`SOL`):** `5cqkeysnFp7DJiaGaVgpmgB9imY2FEZ6KMEoBAiNtjKM`
- **Outros meios de apoio (PayPal, transferências bancárias) ou contato profissional:** escreva para `tellysjv@hotmail.com` para receber os detalhes.

---

> **Direitos autorais e uso:** © 2026 Eng. Tellys José Villavicencio Rodríguez. **Todos os direitos reservados.** O AIEC é gratuito para download e uso (pessoal ou em campo pelo usuário final); é proibida sua revenda, sublicenciamento, redistribuição comercial ou engenharia reversa sem autorização escrita do autor.
