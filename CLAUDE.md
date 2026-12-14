# conversor-yt

Aplicação Flask local que usa yt-dlp para baixar áudio (MP3) ou vídeo (MP4)
de links do YouTube, X/Twitter e dos demais sites suportados pelo yt-dlp.

## Design

O design da interface segue @DESIGN.md — tokens de cor, tipografia, espaçamento
e raios saem de lá, expostos como CSS custom properties no `:root` de
`templates/index.html`.

## Front-end

- Página única em `templates/index.html`: HTML, CSS e JS puros.
- Sem frameworks, sem CDN e sem fontes externas (system font stack).
- Todo texto vindo do servidor é escapado antes de entrar no DOM.
- Sem logo, wordmark ou ícones de marcas de terceiros.
