# ⚡ Convertly — Conversor Universal de Arquivos

<p align="center">
  <strong>Versão Oficial v1.0.1 · Windows 10 & Windows 11 (x64) · Powered by Tauri v2</strong>
</p>

<p align="center">
  <a href="https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases/download/v1.0.1/Convertly_1.0.1_x64-setup.exe">
    <img src="https://img.shields.io/github/v/release/JefersonPc/Convertly-Conversor-Universal-de-Arquivos?label=Download%20Windows%20.EXE&color=f43f5e&style=for-the-badge" alt="Download Última Versão" />
  </a>
  <a href="https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases/download/v1.0.1/Convertly_1.0.1_x64-setup.exe">
    <img src="https://img.shields.io/github/downloads/JefersonPc/Convertly-Conversor-Universal-de-Arquivos/total?label=Downloads&color=10b981&style=for-the-badge" alt="Total de Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Plataforma-Windows%2010%20%2F%2011%20x64-0ea5e9?style=for-the-badge" alt="Windows 10 e 11" />
</p>

---

## 📌 Sobre o Convertly

O **Convertly** é um aplicativo moderno para Windows e Web desenvolvido para converter arquivos de **áudio, vídeo, imagem e documentos** em alta fidelidade e baixar **músicas, vídeos (até 4K) e playlists reais do YouTube em tempo real**, direto para a pasta escolhida no seu computador.

Construído em **Tauri v2 (Rust + React + TypeScript)**, o Convertly entrega um aplicativo leve, rápido e com visual inspirado no Windows 11, já vindo com os motores oficiais **yt-dlp** e **FFmpeg** embutidos no instalador.

---

## 📥 Como Baixar e Instalar no Windows (.EXE)

### Passo 1 — Acesse a página oficial de Releases
Clique no link abaixo para abrir a versão mais recente publicada automaticamente no GitHub:

👉 **[Baixar Convertly Desktop para Windows (.EXE) — Última Versão (v1.0.1)](https://github.com/JefersonPc/Convertly-Conversor-Universal-de-Arquivos-Downloads/releases/download/v1.0.1/Convertly_1.0.1_x64-setup.exe)**

### Passo 2 — Baixe o instalador oficial
Na seção **Assets** da página da release, clique no arquivo instalador:
- `Convertly_1.0.1_x64-setup.exe`

### Passo 3 — Instale no seu PC
1. Dê um duplo clique no arquivo `Convertly_1.0.1_x64-setup.exe`.
2. Caso o **Windows SmartScreen** exiba um aviso por ser um aplicativo independente ainda sem certificado pago, clique em **"Mais informações"** e depois em **"Executar assim mesmo"**.
3. Siga o assistente de instalação em português (PT-BR) — a instalação leva poucos segundos e não exige privilégios de administrador.
4. Pronto! O **Convertly** já estará pronto no Menu Iniciar e na Área de Trabalho, com **yt-dlp** e **FFmpeg** integrados.

---

## ✨ Principais Recursos

- **🎵 YouTube Studio em Tempo Real (Música, Vídeo e Playlists)**
  - Baixe músicas reais em **MP3 (até 320 kbps)**, **M4A**, **WAV**, **FLAC**, **OPUS** e **OGG** com capa oficial e tags ID3 embutidas.
  - Baixe vídeos reais em **MP4 (H.264/AAC)**, **MKV**, **WEBM** e **MOV** em **720p, 1080p Full HD ou 4K**.
  - Baixe **playlists completas** organizadas automaticamente em uma pasta no seu PC, com velocidade, tempo restante (ETA) e progresso ao vivo faixa por faixa.
- **🔄 Conversor Universal (+200 Formatos)**
  - **Áudio:** MP3, WAV, FLAC, M4A, AAC, OGG, OPUS, WMA, AIFF e mais.
  - **Vídeo:** MP4, MKV, WEBM, MOV, AVI, WMV, GIF e extração de áudio.
  - **Imagens:** PNG, JPG, WEBP, ICO (múltiplas resoluções), BMP, AVIF e mais.
  - **Documentos:** PDF, TXT, CSV, JSON, HTML, Markdown e mais.
- **📦 Modo em Lote (Batch Mode)**
  - Converta ou baixe vários arquivos e faixas de uma só vez em fila automatizada.
- **🔔 Notificações Nativas do Windows**
  - Receba alertas diretamente na Central de Notificações do Windows e aviso sonoro opcional sempre que uma conversão ou download terminar.
- **📁 Pasta de Destino Personalizável**
  - Escolha qualquer pasta do computador para salvar seus arquivos automaticamente, com atalho para abrir o arquivo ou a pasta direto no Explorador de Arquivos do Windows.
- **🎨 Tema Claro e Escuro**
  - Interface moderna com alternância instantânea entre Modo Claro e Modo Escuro.

---

## 💻 Requisitos do Sistema (Windows)

| Requisito | Mínimo Recomendado |
| :--- | :--- |
| **Sistema Operacional** | Windows 10 (64-bit) ou Windows 11 (64-bit) |
| **Runtime** | Microsoft Edge WebView2 (já incluso no Windows 10/11) |
| **Espaço em Disco** | ~200 MB livres (incluindo FFmpeg e yt-dlp embutidos) |
| **Conexão** | Necessária apenas para downloads do YouTube e verificação de atualizações |

---

## 🌐 Versão Web vs. Aplicativo Desktop (Windows)

| Recurso | Versão Web | Convertly Desktop (.EXE) |
| :--- | :---: | :---: |
| Conversão de Imagens, Documentos e Áudios locais | ✅ | ✅ |
| Modo em Lote (Batch) e Histórico | ✅ | ✅ |
| Download real do YouTube (MP3 / MP4 / 4K / Playlists) | — | ✅ |
| Gravação automática na pasta escolhida do Windows | — | ✅ |
| Notificações nativas na Central do Windows | — | ✅ |
| Abrir pasta / reproduzir arquivo direto pelo Windows | — | ✅ |

---

## 🛠️ Compilação Local (Desenvolvedores)

Para rodar ou compilar o projeto localmente na sua máquina:

### Pré-requisitos
- [Node.js 20+](https://nodejs.org/)
- [Rust Stable (rustup)](https://rustup.rs/)
- Visual Studio C++ Build Tools (no Windows)

O instalador `.exe` gerado ficará disponível em:
```text
src-tauri/target/release/bundle/nsis/Convertly_1.0.1_x64-setup.exe
```

> **Build Automático via GitHub Actions:** Todo push na branch principal (`main`/`master`) ou criação de tag `v*` compila automaticamente o instalador `.exe` com `yt-dlp.exe` e `ffmpeg.exe` embutidos e publica o download em **Releases**.

---

## 📄 Autor

Desenvolvido por **JefersonPc** — [Repositório Oficial no GitHub](https://github.com/JefersonPc/oque-que-tu-quer-aqui-em-safado)
