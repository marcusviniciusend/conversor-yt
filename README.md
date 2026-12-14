# conversor-yt

Aplicação web local, em Python + Flask, que recebe links de vídeo e devolve os arquivos
em **MP3** (áudio) ou **MP4** (vídeo), usando a biblioteca [yt-dlp](https://github.com/yt-dlp/yt-dlp)
e o **ffmpeg** para conversão e mesclagem.

Funciona com **YouTube**, **X/Twitter** e os demais sites suportados pelo yt-dlp.

A página roda apenas na sua máquina, em `http://127.0.0.1:5000`. Você cola vários links
(um por linha), escolhe o formato e acompanha a fila: item atual, percentual, sucessos,
falhas e itens pulados.

Os arquivos são salvos em `~/Music/conversor-yt` (no Windows, `C:\Users\<você>\Music\conversor-yt`),
com o título do vídeo como nome do arquivo.

## Pré-requisitos

- **Python 3.10+**
- **ffmpeg** no PATH — faz a extração do MP3 e a mesclagem do MP4
- **Deno** no PATH — o yt-dlp usa para resolver os desafios de JavaScript do YouTube

No Windows, com winget:

```powershell
winget install Python.Python.3.11
winget install Gyan.FFmpeg
winget install DenoLand.Deno
```

Depois de instalar, abra um terminal novo e confirme:

```powershell
python --version
ffmpeg -version
deno --version
```

## Instalação

```powershell
git clone https://github.com/marcusviniciusend/conversor-yt.git
cd conversor-yt

python -m venv venv
.\venv\Scripts\Activate.ps1          # Linux/macOS: source venv/bin/activate

pip install -r requirements.txt
```

## Como rodar

```powershell
python app.py
```

Abra `http://127.0.0.1:5000` no navegador. Cole os links, escolha MP3 ou MP4 e clique
em **Baixar**. Para encerrar o servidor, use `Ctrl + C` no terminal.

## Interface

Tema escuro por padrão, com tema claro automático via `prefers-color-scheme` e motion
reduzido via `prefers-reduced-motion`. Layout em coluna única, de 360 px a 1440 px, sem
scroll horizontal.

| | |
|---|---|
| ![Desktop em 1440 px](docs/screenshots/desktop-1440.png) | ![Mobile em 390 px](docs/screenshots/mobile-390.png) |
| **Desktop — 1440 px** | **Mobile — 390 px** |

**Fila em andamento**, com uma linha por link: na fila, baixando (barra e percentual),
concluído ou erro com a mensagem do yt-dlp.

![Fila em andamento](docs/screenshots/progresso.png)

| | |
|---|---|
| ![Erro de entrada vazia](docs/screenshots/erro-vazio.png) | ![Foco de teclado no botão](docs/screenshots/foco.png) |
| **Erro de entrada vazia**, ligado ao campo por `aria-describedby` | **Foco de teclado** no botão principal |

### Detalhes da interface

- **Contador de links** ao lado do rótulo, atualizado enquanto você cola.
- **MP3 / MP4** em um *segmented control* com radios reais — navegável por teclado.
- **Ctrl + Enter** envia a fila sem tirar a mão do teclado.
- O formato escolhido (MP3 ou MP4) fica **lembrado** para a próxima vez.
- **Parar a fila** interrompe o download em curso e marca o resto como parado.
- **Tentar de novo os que falharam** reenvia só os links que deram erro.
- **Abrir a pasta** chama o explorador de arquivos do sistema em `~/Music/conversor-yt`.
- Links repetidos na mesma fila são removidos e contados como *repetidos*.
- O título da aba mostra o progresso, útil quando a janela fica em segundo plano.

### Design

Os tokens de cor, tipografia, espaçamento e raios vivem em [`DESIGN.md`](DESIGN.md) e são
expostos como CSS custom properties no `:root` de `templates/index.html`. Sem frameworks,
sem CDN e sem fontes externas: HTML, CSS e JS puros sobre a *system font stack*.

O `DESIGN.md` foi derivado da referência `linear.app` da coleção
[awesome-design-md](https://github.com/VoltAgent/awesome-design-md), de
[VoltAgent](https://github.com/VoltAgent) (licença MIT) — usado como referência de
**tokens**, com o nome da marca e as referências de logo removidas. O acento foi deslocado
de lavanda para azul; o motivo está anotado no topo do arquivo.

## Observações

- **noplaylist**: links de Mix ou de playlist baixam **somente o vídeo indicado** na URL,
  nunca a lista inteira.
- **download_archive**: cada vídeo concluído é registrado em `~/Music/conversor-yt/baixados.txt`.
  Links já baixados antes aparecem como *pulados* em vez de baixar de novo. Apague esse
  arquivo (ou a linha correspondente) se quiser baixar algo outra vez.
- **MP3**: melhor faixa de áudio disponível, convertida para MP3 na qualidade máxima
  (`preferredquality: 0`). **MP4**: melhor vídeo mp4 + melhor áudio m4a, mesclados em mp4.
- Os downloads rodam em uma thread de background; o front-end consulta `/status/<job_id>`
  a cada 800 ms. Um link com erro não interrompe os demais da fila.
- Rotas disponíveis: `POST /baixar`, `GET /status/<job_id>`, `POST /cancelar/<job_id>`
  e `POST /abrir-pasta`.
- **Quando o site de origem quebrar** (erros de formato indisponível, assinatura ou
  `nsig extraction failed`), o conserto quase sempre é atualizar o yt-dlp:

  ```powershell
  pip install -U yt-dlp
  ```

  Se o erro continuar, confirme que o Deno está no PATH e tente de novo.

## Uso responsável

Este projeto foi feito para **estudo** — aprender Flask, threads, polling e a API do yt-dlp.

Baixe apenas conteúdo **seu**, em **domínio público** ou com **licença que permita** a cópia
(Creative Commons, por exemplo). Baixar material protegido por direitos autorais sem
autorização pode violar a lei de direitos autorais e os Termos de Serviço do site de origem
— vale para o YouTube, para o X e para qualquer outro. A responsabilidade pelo uso é de
quem roda a aplicação.
