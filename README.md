# ⚡ Convertly — Conversor Universal de Arquivos

<p align="center">
  <strong>Versão Oficial v1.0.3 · Desktop & Web · Powered by Tauri v2 (Rust + React + TypeScript)</strong>
</p>

<p align="center">
  <a href="https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases/download/v1.0.3/Convertly_1.0.3_x64_pt-BR.msi">
    <img src="https://img.shields.io/github/v/release/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads?label=Download%20.MSI%20(Recomendado)&color=6366f1&style=for-the-badge" alt="Download MSI Oficial" />
  </a>
  <a href="https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases/download/v1.0.3/Convertly_1.0.3_x64-setup.exe">
    <img src="https://img.shields.io/github/v/release/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads?label=Download%20.EXE&color=f43f5e&style=for-the-badge" alt="Download EXE Oficial" />
  </a>
  <a href="https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases">
    <img src="https://img.shields.io/github/downloads/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/total?label=Downloads&color=10b981&style=for-the-badge" alt="Total de Downloads" />
  </a>
</p>

---

## 📌 Sobre o Convertly

O **Convertly** é uma plataforma moderna para Desktop e Web criada para converter arquivos de **áudio, vídeo, imagens e documentos** em alta fidelidade (mais de 200 formatos), **extrair áudio MP3 real diretamente de vídeos MP4** e baixar **músicas, vídeos (até 4K) e playlists completas do YouTube em tempo real**, salvando tudo automaticamente na pasta escolhida no seu computador.

Desenvolvido em **Tauri v2 (Rust + React + TypeScript)**, o Convertly entrega uma interface elegante em **vidro cristalino translúcido com botões 3D táteis, brilho especular contínuo, visualizador de ondas acústicas, efeitos festivos elegantes e animações fluidas**, com os motores nativos **FFmpeg**, **FFprobe**, **yt-dlp** e **Deno** integrados diretamente no instalador.

---

## 🚀 Novidades Completas da Versão v1.0.3

Tudo o que foi criado, adicionado, atualizado e corrigido na **v1.0.3** (além de todos os recursos consolidados da plataforma):

### 🎬 1. Novo Conversor & Extrator Real de Vídeo MP4 → MP3 no Estúdio de Áudio
- **Cartão e botão dedicado `Vídeo MP4 → MP3`** diretamente no **Estúdio de Áudio & Masterização**:
  - Permite selecionar vídeos **`.MP4`, `.MOV`, `.MKV`, `.WEBM`, `.AVI` e `.M4V`** além de todos os formatos de áudio (`.MP3`, `.M4A`, `.WAV`, `.FLAC`, `.AAC`, `.OGG`, `.OPUS`, `.WMA`).
  - Ao escolher um vídeo no Estúdio de Áudio, o formato de saída já vem pré-configurado para **MP3 320 kbps · 44.1 kHz · Estéreo**.
- **Motor Real de Extração (Desktop FFmpeg + Codificador MP3 Real no Navegador)**:
  - **No Convertly Desktop**: extração nativa em Rust via **FFmpeg** (`libmp3lame`, `flac`, `aac`, `libvorbis`, `libopus`, `pcm_s16le`) com preservação de tags ID3 e altíssima velocidade.
  - **Na Versão Web**: decodificação acústica + reamostragem precisa + codificador real **MPEG-1 Layer III (`.mp3`)**, gerando arquivos `.mp3` genuínos e reproduzíveis em qualquer player.
- **Alternância Inteligente no Painel de Conversão**: alterne com 1 clique entre **Extrair Áudio (MP3 / WAV / FLAC / M4A / AAC / OGG / OPUS)** e **Converter Vídeo**, com controles dedicados de bitrate, sample rate e canais.

### 🌊 2. Visualizador Acústico com Efeito de Ondas ao Vivo
- O espectro do **Estúdio de Áudio & Masterização** ganhou **animação contínua de ondas sonoras em tempo real**:
  - 16 barras harmônicas em movimento fluido com aceleração por GPU, duas ondas senoidais translúcidas em movimento contrário e aura luminosa dinâmica.
  - Adaptação automática às **8 Cores de Destaque** e modos **Claro / Escuro**, respeitando preferências de movimento reduzido.

### ❄️ 3. Novos Efeitos de Natal Elegantes e Profissionais (Edição Festiva)
- **Neve cristalina multi-camada (60 FPS)**: flocos suaves em 3 planos de profundidade com brilho sutil, paleta calibrada para contraste limpo no **Modo Claro** e brilho perolado/champanhe no **Modo Escuro**.
- **Micro-luzes champanhe discretas no topo**: guirlanda minimalista translúcida com pontos luminosos suaves que não bloqueiam cliques nem atrapalham a leitura.
- **Controle instantâneo em 1 clique**: novo botão 3D de floco de neve na barra superior e interruptor em **Aparência → Efeitos Visuais Elegantes** (com pausa automática quando o app está em segundo plano).

### 🪟 4. Correção Definitiva da Abertura em Tela Cheia no Windows (Zero Tela Bugada)
- **Resolvido o bug de laterais pretas e quadrado branco no centro ao abrir o app**:
  - A janela principal agora inicia oculta com cor de fundo sincronizada ao tema salvo (`#f4f6fb` no Claro / `#0a0c12` no Escuro) e só é exibida e maximizada automaticamente após o primeiro quadro da interface estar 100% renderizado.
  - Abertura limpa, profissional e instantânea ocupando toda a tela de trabalho sem flashes ou saltos de redimensionamento.

### 🎨 5. Central de Aparência, Botões 3D, Brilho Automático e Animações
- **8 Temas Completos**, **8 Cores de Destaque Globais**, **4 Materiais Translúcidos** (**Vidro Cristalino 0%–100%**), **4 Atmosferas de Fundo** (**Malha Fluida**), cantos fluidos, densidade e escala tipográfica.
- **Padrão Oficial Pré-configurado**: Modo Claro · Destaque **Índigo** · **Vidro Cristalino 100%** · **Malha Fluida** · Cantos Fluidos · Ritmo Ágil (130 ms) · Transição **Foco Óptico** · Volume de notificações em **50%**.
- **Botões 3D táteis com brilho especular diagonal contínuo automático** (sem precisar passar o mouse), 5 transições reais de tela e botão 3D direto na barra superior para alternar o **Menu Lateral Compacto (Somente Ícones)** em 1 clique.

### 🎛️ 6. Cinco Estúdios Especializados, Tela de Confirmação e Proteção Nativa
- **5 Estúdios dedicados**: Conversor Geral (+200 formatos), Estúdio de Áudio & MP4→MP3, Suíte de Vídeo, Laboratório de Imagem (com gerador **.ICO multi-resolução 16×16 a 256×256**) e Mesa de Documentos.
- **Tela Moderna de Confirmação e Inspeção de Arquivos** exibindo metadados técnicos completos, capa/miniatura real, formatos compatíveis e pasta de destino antes de iniciar.
- **Janela "Sobre o Convertly & Motor PC 100% Ativo"** acessível pelo emblema da marca ou indicador do motor.
- **Interface 100% limpa e protegida**: zero barras de rolagem visíveis, zero contornos pretos ao clicar, zero caixinhas pretas no mouse (tooltips nativos removidos globalmente) e bloqueio de menu de contexto, seleção acidental e arraste de ícones.

### 🛡️ 7. Segurança, Remoção de Falsos Positivos de Antivírus e Integridade
- **Instalador Oficial `.MSI` (Microsoft Windows Installer)** além do `.EXE` (NSIS), reduzindo drasticamente avisos heurísticos de antivírus ao utilizar o instalador nativo `msiexec.exe`.
- **Atualizador seguro sem auto-execução silenciosa**: ao baixar uma atualização, o Convertly salva o instalador oficial na pasta **Downloads** e apenas o exibe no Explorador de Arquivos para execução explícita pelo usuário.
- **Bootstrapper WebView2 assinado pela Microsoft** embutido no pacote + **Varredura automática Microsoft Defender (`MpCmdRun.exe`)** + **Checksums SHA-256 (`SHA256SUMS.txt`)** + compatibilidade corrigida no GitHub Actions para repositórios privados e públicos.

---

## 📥 Como Baixar e Instalar no Windows

### Opção 1 — Instalador Nativo `.MSI` (Recomendado · Menor chance de aviso do Antivírus)
👉 **[Download Direto — Convertly_1.0.3_x64_pt-BR.msi](https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases/download/v1.0.3/Convertly_1.0.3_x64_pt-BR.msi)**

### Opção 2 — Instalador `.EXE` Clássico (NSIS)
👉 **[Download Direto — Convertly_1.0.3_x64-setup.exe](https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases/download/v1.0.3/Convertly_1.0.3_x64-setup.exe)**

📦 **[Ver Todas as Versões no GitHub Releases](https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases/latest)**

### Passos de Instalação
1. Baixe o arquivo `Convertly_1.0.3_x64_pt-BR.msi` (recomendado) ou `Convertly_1.0.3_x64-setup.exe`.
2. Dê um duplo clique no instalador e siga o assistente em Português (PT-BR).
3. Caso o **Windows SmartScreen** exiba o aviso de editor independente (comum em apps open-source sem certificado pago), clique em **"Mais informações"** e depois em **"Executar assim mesmo"**.
4. Pronto! O **Convertly v1.0.3** já estará pronto no Menu Iniciar e na Área de Trabalho com **FFmpeg**, **yt-dlp** e **Deno** integrados.

---

## 🛡️ Segurança e Verificação (Sem Vírus)

O Convertly é **100% open-source** e compilado de forma auditável no **GitHub Actions**:
- **Zero coleta de dados ou telemetria**: todas as conversões e extrações de áudio acontecem 100% localmente no seu PC.
- **Checksums SHA-256 (`SHA256SUMS.txt`)**: confira a integridade do instalador baixado no PowerShell:
  ```powershell
  Get-FileHash .\Convertly_1.0.3_x64_pt-BR.msi -Algorithm SHA256
  ```
- **Varredura Microsoft Defender**: cada build passa por escaneamento automático do Microsoft Defender no runner Windows antes de ser publicada.
- **Remoção definitiva do SmartScreen em 100% dos PCs**: configure os secrets `WINDOWS_CERTIFICATE_BASE64` e `WINDOWS_CERTIFICATE_PASSWORD` no repositório para assinar automaticamente `.exe` e `.msi` via Authenticode, ou envie o instalador publicado gratuitamente para análise oficial na [Microsoft Security Intelligence (WDSI)](https://www.microsoft.com/en-us/wdsi/filesubmission).

---

## 🏷️ Configuração da Release v1.0.3 no GitHub Releases

Para publicar ou atualizar a release manualmente em **Releases → Draft a new release** (ou automaticamente via aba **Actions → Build Convertly Desktop → Run workflow**):

| Campo do GitHub Releases | Valor Oficial v1.0.3 |
| :--- | :--- |
| **Choose a tag** | `v1.0.3` |
| **Select a previous tag to create generated release notes** | `v1.0.2` |
| **Release title** | `Convertly Desktop v1.0.3 — Extração MP4→MP3 Real, Efeitos de Natal, Ondas Acústicas e Abertura Limpa` |
| **Release notes** | Gerado automaticamente a partir de `CHANGELOG.md` + `.github/release.yml` + comparação `v1.0.2...v1.0.3` |
| **Assets anexados** | `Convertly_1.0.3_x64_pt-BR.msi`, `Convertly_1.0.3_x64-setup.exe`, `SHA256SUMS.txt`, `README.md`, `CHANGELOG.md` |

> Veja o histórico completo e detalhado de todas as versões em [`CHANGELOG.md`](./CHANGELOG.md).

---

## 💻 Requisitos do Sistema (Windows)

| Requisito | Mínimo Recomendado |
| :--- | :--- |
| **Sistema Operacional** | Windows 10 (64-bit) ou Windows 11 (64-bit) |
| **Runtime** | Microsoft Edge WebView2 (já incluso ou embutido oficialmente no instalador) |
| **Espaço em Disco** | ~200 MB livres (incluindo FFmpeg, yt-dlp e Deno integrados) |
| **Conexão** | Necessária apenas para downloads do YouTube e verificação de atualizações |

---

## 🌐 Versão Web vs. Aplicativo Desktop

| Recurso | Versão Web | Convertly Desktop (`.MSI` / `.EXE`) |
| :--- | :---: | :---: |
| 5 Estúdios Especializados + Tela de Inspeção de Arquivos | ✅ | ✅ |
| Extração Real de Vídeo MP4 → MP3 (até 320 kbps) | ✅ | ✅ (FFmpeg Nativo) |
| Visualizador de Ondas Acústicas & Efeitos de Natal Elegantes | ✅ | ✅ |
| Central de Aparência, Temas, Botões 3D e Animações | ✅ | ✅ |
| Batch Mode (Lote) e Histórico de Conversões | ✅ | ✅ |
| Download real do YouTube (MP3 / MP4 / 4K / Playlists) | — | ✅ |
| Gravação automática na pasta escolhida do computador | — | ✅ |
| Notificações nativas com sons personalizados | ✅ | ✅ |
| Abrir pasta / reproduzir arquivo direto pelo Explorador | — | ✅ |

---

## 🛠️ Compilação Local (Desenvolvedores)

### Pré-requisitos
- [Node.js 20+](https://nodejs.org/)
- [Rust Stable (rustup)](https://rustup.rs/)
- Visual Studio C++ Build Tools (no Windows)

### Comandos
```bash
# 1. Instalar dependências
npm install

# 2. Rodar versão Web em desenvolvimento (porta 3000)
npm run dev

# 3. Rodar aplicativo Desktop Tauri em desenvolvimento
npm run tauri:dev

# 4. Compilar instaladores oficiais Windows (.EXE + .MSI)
npm run build:win
```

Os instaladores gerados ficarão disponíveis em:
```text
src-tauri/target/release/bundle/msi/Convertly_1.0.3_x64_pt-BR.msi
src-tauri/target/release/bundle/nsis/Convertly_1.0.3_x64-setup.exe
```

---

## 📄 Autor

Desenvolvido por **JefersonPc** — [Downloads Oficiais no GitHub Releases](https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases)
