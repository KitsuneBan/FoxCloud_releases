<div align="center">

# 🦊 FoxCloud Releases

**Seu disco no Telegram.** No Windows (disco virtual `T:\`) e no Android (app para o mesmo canal).

Este repositório guarda os **instaladores** e o manifesto de atualização (`version.json`).
O código-fonte fica em [KitsuneBan/FoxCloud_code](https://github.com/KitsuneBan/FoxCloud_code).

[![Última versão](https://img.shields.io/github/v/release/KitsuneBan/FoxCloud_releases?label=vers%C3%A3o&color=ff7a1a&style=for-the-badge)](https://github.com/KitsuneBan/FoxCloud_releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/KitsuneBan/FoxCloud_releases/total?color=ff5e6c&style=for-the-badge)](https://github.com/KitsuneBan/FoxCloud_releases/releases)
![Windows](https://img.shields.io/badge/Windows-10%2F11-FF7A1A?style=for-the-badge&logo=windows&logoColor=white)
![Android](https://img.shields.io/badge/Android-7%2B-FF5E6C?style=for-the-badge&logo=android&logoColor=white)

[![Baixar para Windows](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Baixar-FoxCloud.exe-FF7A1A?style=for-the-badge)](https://github.com/KitsuneBan/FoxCloud_releases/releases/latest/download/FoxCloud.exe)
[![Baixar APK Android](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_Baixar-FoxCloud.apk-FF5E6C?style=for-the-badge)](https://github.com/KitsuneBan/FoxCloud_releases/releases/latest/download/FoxCloud.apk)
[![Ver release](https://img.shields.io/badge/%F0%9F%93%8B_Ver-release-1D1D1F?style=for-the-badge)](https://github.com/KitsuneBan/FoxCloud_releases/releases/latest)

</div>

---

## ⬇️ Download

| Plataforma | Arquivo | Como instalar |
| :--- | :--- | :--- |
| 🪟 **Windows 10/11** | [`FoxCloud.exe`](https://github.com/KitsuneBan/FoxCloud_releases/releases/latest/download/FoxCloud.exe) | Baixe, execute e conecte sua conta do Telegram. O instalador do WinFsp vai embutido: nada a mais para instalar. |
| 📱 **Android 7+** | [`FoxCloud.apk`](https://github.com/KitsuneBan/FoxCloud_releases/releases/latest/download/FoxCloud.apk) | Baixe no celular, abra o arquivo e permita a instalação de fontes desconhecidas. |

> 🔁 O app do Windows verifica sozinho o [manifesto de atualização](https://github.com/KitsuneBan/FoxCloud_releases/releases/latest/download/version.json). Quando há versão nova, ele baixa, confere o SHA-256 e atualiza.

---

## ✨ O que tem em cada versão

| | Recurso | O que faz |
| :---: | :--- | :--- |
| 💾 | **Disco virtual `T:\`** | Monta uma unidade no Windows. Aparece em "Este PC". |
| 🔒 | **Criptografia opcional** | Ative em Ajustes com uma senha. Os novos envios são cifrados com AES-256 antes de ir para o Telegram; a senha nunca sai do aparelho. |
| 🧹 | **Limite do cache** | O cache local tem teto (padrão 5 GB no Windows e 2 GB no Android) e apaga sozinho os arquivos usados há mais tempo. |
| 📱 | **App Android** | Lista, envia e baixa os mesmos arquivos do canal no celular. |
| ⏯️ | **Transferências controladas** | Pausar, retomar e cancelar qualquer envio ou download em andamento. |
| 🗑️ | **Lixeira compartilhada** | Arquivos e pastas excluídos vão para a lixeira do canal por 30 dias. Restaure ou apague para sempre, no PC ou no Android. |
| 📂 | **Mover e selecionar** | No Android, mova arquivos e pastas para outra pasta, inclusive uma pasta nova criada na hora. Selecione vários itens e mova ou exclua todos juntos. |
| ☁️ | **Backup automático de fotos** | No Android, envia fotos e vídeos novos para uma pasta do canal, por álbum, como o Google Fotos. Pode exigir Wi‑Fi e roda em segundo plano. |
| 🔗 | **Atalho na área de trabalho** | No Windows, o atalho **FoxCloud** é criado e atualizado sozinho e sempre abre a versão instalada do app. |
| 🔀 | **Conflito ao mover** | Se já existe item com o mesmo nome no destino, escolha **Manter os dois** (`nome (2)`) ou **Substituir** (o antigo vai para a Lixeira). |
| 🔎 | **Busca e ordenação** | Busca sem acento com destaque e contagem, e ordenação por nome, data ou tamanho no Windows e no Android. |
| 🧭 | **Barra lateral no Windows** | Menu recolhível com **Arquivos**, **Galeria**, **Transferências**, **Lixeira**, **Favoritos/Recentes** e **Ajustes**, item ativo em laranja e selo de contagem. |
| 🖼️ | **Galeria e visualizador** | Miniaturas de fotos e vídeos com filtros (Tudo, Fotos, Vídeos, Áudios) e busca na Galeria do Windows, por pasta ou em todo o canal. Abre imagem (com zoom e prévia rápida), vídeo, áudio, PDF, texto, Word, Excel e PowerPoint no próprio app. |
| ▶️ | **Player completo** | No Windows (LibVLC) e no Android: play/pause, barra de progresso, volume, mudo, tela cheia, velocidade de 0,75x a 2x, legendas `.srt`/`.vtt` (no Windows, desenhadas pelo próprio player sobre o vídeo), retomada da posição e fila com faixa anterior e próxima. No Windows, atalhos `Espaço`, setas, `F`, `M` e `Esc`. |
| ⚡ | **Envio em paralelo** | Até 16 conexões ao mesmo tempo. Arquivos grandes vão em pedaços de 512 MB. |
| 🗂️ | **Pastas e índice** | Pastas, busca, renomear, detalhes e reconstrução do índice pelo canal do Telegram. |
| 🌗 | **Tema claro e escuro** | Cartões de 20 px, botões pílula e as cores laranja `#FF7A1A` → coral `#FF5E6C`. |
| 🔄 | **Atualização automática** | Manifesto JSON com verificação de SHA-256 e rollback. |
| 🎬 | **Editor de texto** | No Android, arquivos `.txt` podem ser editados no app; ao salvar, a versão anterior vai para a Lixeira. |
| 📤 | **Envio em segundo plano** | No Android, envios, downloads e backup continuam com o app minimizado, com um único aviso silencioso de progresso e um aviso de conclusão. |
| ✅ | **Puxar para atualizar e desfazer** | No Android, arraste a lista para baixo para atualizar e use **Desfazer** depois de mover, renomear ou excluir. Também há modo grade, lixeira em lote, duplicar, favoritos e recentes. |
| 🖱️ | **Arrastar e soltar no Windows** | Arraste itens para uma pasta, use miniaturas, `F2` para renomear e `Delete` para a Lixeira. |

A lista completa das novidades de cada versão está na página de [**Releases**](https://github.com/KitsuneBan/FoxCloud_releases/releases).

---

## 🚢 Versões recentes

| Versão | Destaques |
| :--- | :--- |
| **v0.13.0** | Limite do cache local com limpeza automática dos mais antigos. Criptografia opcional AES-256 dos novos envios com senha. Android mais leve, aviso único de progresso com barra, aviso de conclusão só em segundo plano e melhorias no player e no visualizador de imagens. |
| **v0.12.1** | Corrige as legendas do player no Windows, que agora aparecem sobre o vídeo, o zoom e a rotação de fotos, que ficam centralizados, e a tecla Espaço, que pausa o player sem reabrir a mídia. |
| **v0.12.0** | Barra lateral com seções e selos no Windows. Galeria em grade com miniaturas, filtros, busca e prévia no Windows. Player completo no Windows (LibVLC) e no Android: fila, volume, mudo, tela cheia, velocidade e legendas. Visualizador de fotos com zoom e rotação no Windows. |
| **v0.11.0** | Player com posição, velocidade e legendas e editor de texto no Android. Envio em segundo plano com notificação, puxar para atualizar, desfazer, modo grade, lixeira em lote, duplicar, favoritos e recentes. No Windows: arrastar e soltar, miniaturas e atalhos F2/Delete. |
| **v0.10.0** | Backup automático de fotos no Android. Atalho na área de trabalho do Windows. Seleção múltipla, ordenação, busca sem acento com destaque, conflito ao mover e seletor de pasta com busca nos dois apps. |
| **v0.9.1** | Corrige a busca no Android, que agora mostra pastas, e o aviso cortado no seletor de destino. |
| **v0.9.0** | Mover arquivos e pastas no Android, com seleção múltipla e criação de pasta no destino. Busca em todo o canal no Windows. Nova interface com logos e ícones redondos e cores por tipo de arquivo. |
| **v0.8.0** | Pausar, retomar e cancelar transferências. Lixeira compartilhada entre PC e Android. Arquivos vazios voltam a aparecer. |
| **v0.7.0** | Galeria, visualizador interno (imagem, vídeo, áudio, PDF, Office), explorador com busca e aba Ajustes no Android. |
| **v0.6.0** | Primeiro app Android (`FoxCloud.apk`), com login por QR code, lista, envio, download e nova pasta. |
| **v0.5.0** | Ajustes finais do app do Windows antes do Android. |

---

## 📦 O que cada release entrega

| Arquivo | Para que serve |
| :--- | :--- |
| `FoxCloud.exe` | App do Windows em arquivo único, com o WinFsp embutido. |
| `FoxCloud.apk` | App do Android assinado, para ARM 32/64 bits e x64. |
| `version.json` | Manifesto lido pelo app do Windows: `version`, `url`, `notes` e `sha256`. |

---

## 📋 Requisitos

| Plataforma | Requisitos |
| :--- | :--- |
| Windows | Windows 10/11 (64 bits). Conexão com a internet. Conta no Telegram. |
| Android | Android 7 ou mais novo. Conexão com a internet. Conta no Telegram. |
| Telegram | Um canal chamado `FoxCloud` na sua conta. O app cria o canal se ele não existir. |

---

## 📱 FoxCloud no Android

O que você envia no PC aparece no celular, e o que você envia no celular aparece no PC.

> ⚠️ **No Android não existe disco montado.** O `T:\` depende do WinFsp, que é só do Windows. No celular, o app lista os arquivos do canal e usa o seletor de arquivos do sistema para enviar e salvar.

---

## ⚠️ Avisos

- O Telegram não oferece garantia para uso como disco. Não use como única cópia de dados importantes.
- Contas sem acesso por cerca de 18 meses podem ser apagadas pelo Telegram.
- Enviar milhares de arquivos pequenos pode gerar bloqueios temporários (*flood wait*). O app controla o ritmo.
- A criptografia ponta a ponta fica para uma fase futura.

---

<div align="center">

Feito com 🧡 por [KitsuneBan](https://github.com/KitsuneBan)

</div>
