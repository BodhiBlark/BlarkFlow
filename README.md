# BlarkFlow

Baixador de vídeos e áudios por link para Windows, com interface escura. É uma janela para o [yt-dlp](https://github.com/yt-dlp/yt-dlp).

## Recursos
- Links do YouTube, Instagram, Facebook, X e outros sites suportados pelo yt-dlp
- Vários links de uma vez
- Vídeo: máxima qualidade, 2160p, 1440p, 1080p, 720p, 480p, 360p, 240p e 144p
- Áudio em MP3: 320, 192 e 128 kbps
- Barra de progresso, cancelamento e atualização do yt-dlp
- Login opcional com cookies do Firefox ou `cookies.txt`
- Ferramentas, downloads, temporários e cache na pasta do programa

## Requisitos
- Windows 10 ou 11, 64 bits
- Internet
- Não precisa instalar Python

## Como usar
1. Coloque o `BlarkFlow.bat` em uma pasta só para ele.
2. Dê duplo clique. Na primeira vez, ele baixa o yt-dlp, o Deno e o FFmpeg.
3. Cole o link, escolha o formato e clique em **Baixar**.

A janela preta que abre junto com o `.bat` precisa ficar aberta.

## Gerar o .exe (opcional)
1. Deixe o `gerar-exe.bat` na mesma pasta do `BlarkFlow.bat`.
2. Dê duplo clique. Ele usa o compilador C# do próprio Windows.
3. Abra o `BlarkFlow.exe`, mantendo-o na mesma pasta.

O `.exe` não tem assinatura digital, então o Windows ou o antivírus pode exibir um alerta.

## Pastas criadas
| Pasta | Conteúdo |
|---|---|
| `downloads` | arquivos baixados (padrão) |
| `ferramentas` | yt-dlp, Deno e FFmpeg |
| `temp` | arquivos temporários |
| `cache` | cache das ferramentas |

## Espaço em disco
Os vídeos ficam em `downloads` até você apagar. As sobras temporárias são limpas pelo programa.
Um download cancelado ou com erro pode deixar arquivos `.part` ou incompletos em `downloads`.

## Problemas comuns
- **Um site parou de funcionar:** vá em **Ajustes** e clique em **Atualizar yt-dlp**.
- **O site pede login (Instagram, Facebook e X quase sempre):** em **Ajustes**, escolha os cookies do Firefox (funciona também com o Firefox da Microsoft Store) ou coloque um `cookies.txt` na pasta do programa, exportado com a extensão *Get cookies.txt LOCALLY*.
- **A preparação falhou:** verifique a internet e clique em **Baixar** novamente.

**Atenção:** o `cookies.txt` dá acesso à sua conta. Nunca compartilhe nem envie para o GitHub.

## Uso responsável
Baixe apenas conteúdo seu ou que você tenha permissão para guardar, respeitando os direitos autorais e os termos de cada site. Conteúdo protegido por DRM não é suportado.

Projeto pessoal, fornecido sem garantia.

## Créditos
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [FFmpeg](https://ffmpeg.org)
- [Deno](https://deno.com)

Cada ferramenta segue a própria licença.

O nome e a logo **Bodhiblark** são do autor e não podem ser reutilizados sem permissão.
