# Tink

Programa para Windows que converte músicas e vídeos, transforma DVD em MP4 e baixa mídias por link.

**[Baixar o instalador](https://github.com/naurofilho/tink-releases/releases/latest)** (Windows 64 bits)

![Tela Converter do Tink, com a área para arrastar arquivos e a escolha do formato](docs/imagens/converter.png)

## O que ele faz

- **Converte arquivos** para MP3, AAC, WAV, FLAC ou MP4. Arquivos existentes nunca são sobrescritos.
- **Transforma DVD em MP4**: junta a pasta `VIDEO_TS` em um único arquivo.
- **Baixa por link** em MP3, M4A ou MP4, com a opção de baixar a playlist inteira.
- **Gera MP4 para o carro**, em um formato compatível com centrais multimídia.
- **Mostra tudo em uma fila**, com o progresso de cada item.
- **Atualiza sozinho** quando sai uma versão nova.

## Telas

| Baixar por link | DVD para MP4 |
|---|---|
| ![Tela Baixar, com os campos de link, formato, qualidade e pasta](docs/imagens/baixar.png) | ![Tela DVD, com a escolha da pasta VIDEO_TS e o nome do arquivo](docs/imagens/dvd.png) |

## Como instalar

1. Abra a [versão mais recente](https://github.com/naurofilho/tink-releases/releases/latest) e baixe o arquivo `Tink-Setup`, que termina em `.exe`.
2. Execute o arquivo e siga os passos na tela.

O Tink ainda não tem assinatura digital, por isso o Windows pode mostrar um aviso antes de abrir. Baixe sempre por esta página.

## Tecnologias

Feito com [Electron](https://www.electronjs.org/). Os downloads usam o [yt-dlp](https://github.com/yt-dlp/yt-dlp) e as conversões usam o [FFmpeg](https://ffmpeg.org/).

Este repositório guarda só os instaladores. O código do programa não é público.

## Uso responsável

Baixe e converta apenas conteúdo seu, de uso livre ou que você tenha autorização para usar.
