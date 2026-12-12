---
name: bernini-flow
description: >-
  Base de uso do Google Flow (imagens no Nano Banana, vídeos no Omni) pelo Chrome da própria pessoa, para qualquer projeto: sequência de etapas do pedido à entrega, robô que gera, espera, baixa e junta gastando poucos tokens, storyboard para aprovar, controle de créditos e proteções. Não traz estratégia de conteúdo, formato nem estilo: isso vem de cada projeto. Use sempre que for gerar imagem ou vídeo no Flow, Nano Banana, Omni ou Veo do Flow, montar storyboard, juntar clipes gerados ou ver créditos gastos. Mostra o custo e pede confirmação antes de gastar crédito.
compatibility: Claude Code no computador da pessoa, com Python 3.10+, Playwright e Google Chrome. Não funciona no claude.ai pelo navegador.
---

# Bernini Flow: a base para usar o Google Flow

Um robô (`scripts/flow.py`) controla o Chrome da pessoa, já logado na conta Google dela, e faz os cliques do Flow: projeto, formato, modelo, referências, gerar, esperar e baixar. O Claude dá uma ordem curta e recebe o arquivo pronto, sem operar a tela passo a passo, o que custa muito menos token.

**O que esta skill é:** só a estrutura. Ela diz em que ordem trabalhar, que comando usar e onde parar para pedir aprovação. **O que ela não é:** estratégia de conteúdo, formato de vídeo, estilo de prompt ou roteiro. Isso vem do projeto (o pedido da pessoa, a memória do cliente, outra skill de conteúdo). Os prompts chegam prontos e são usados exatamente como estão.

Como o Flow e o Omni se comportam (referências, fala, logo, texto na imagem): `referencias/dicas-flow-omni.md`.

---

## A sequência (sempre nesta ordem)

O princípio que organiza tudo: **imagem não gasta crédito, vídeo gasta.** Tudo o que puder ser decidido na imagem é decidido e aprovado antes de qualquer vídeo.

| # | Etapa | Gasta crédito? | Para e pede ok? |
|---|---|---|---|
| 0 | Preparar o ambiente | não | só na primeira vez |
| 1 | Entender o pedido | não | pergunta o que faltar |
| 2 | Juntar as referências | não | não |
| 3 | Escrever o `projeto.json` e abrir o storyboard | não | **sim** |
| 4 | Gerar personagem (se houver) | não | **sim** |
| 5 | Gerar as imagens das cenas e conferir | não | **sim** |
| 6 | Gerar os vídeos | **sim** | **sim, com o custo** |
| 7 | Conferir os vídeos | não | avisa o que saiu errado |
| 8 | Juntar e finalizar | não | não |
| 9 | Entregar e registrar | não | não |

### 0. Preparar o ambiente
- Primeira vez no computador: siga "Primeiro uso", mais abaixo.
- Todo comando `flow.py` roda de dentro da pasta `scripts/` da skill.
- **Um projeto do Flow por cliente ou frente:** antes de qualquer comando, defina `FLOW_PROJETO=<nome>` (ex.: `FLOW_PROJETO=cliente-x`). Sem isso, mídias de trabalhos diferentes caem no mesmo projeto e o robô pode baixar o arquivo errado.
- Modelos: `FLOW_OMNI=1.2` (o Omni 1.1 saiu do Flow em 5/12/2026) e, se quiser o Nano Banana mais novo, `FLOW_NANO="Nano Banana 3"`.
- Confira o saldo: `python flow.py saldo`.

### 1. Entender o pedido
Antes de escrever qualquer coisa, garanta que estas respostas existem (do pedido, do contexto do projeto ou perguntando):
- **O quê:** imagem solta, lote de imagens ou vídeo com cenas.
- **Formato e duração total** (se for vídeo). Se a duração não está dividida em clipes, rode `python flow.py opcoes <segundos>` e mostre as divisões com o custo de cada uma. A pessoa escolhe.
- **Prompts ou roteiro:** de onde vêm. Se não vieram, peça, ou crie junto na conversa antes de chamar o robô.
- **Referências:** tem foto de lugar, pessoa, produto ou logo? Onde estão?
- **Pasta do projeto:** onde os arquivos vão ficar.

Pergunte só o que falta. Não suponha que existe personagem.

### 2. Juntar as referências
- Tudo dentro da pasta do projeto, em `ref/`, com nomes que digam o que é (`fachada.jpg`, `logo.jpg`, `produto.jpg`).
- Fontes possíveis: arquivos que a pessoa mandou, prints ou downloads de redes sociais, frames de vídeos já existentes (`ffmpeg -ss 20 -i video.mp4 -frames:v 1 ref/frame.jpg`). Recorte o que interessa.
- O Flow devolve JPEG: use `.jpg`.

### 3. `projeto.json` e storyboard (aprovação)
- Escreva `<pasta>/projeto.json` no formato de `referencias/storyboard-modelo.md`: personagens, cenas, durações, falas, referências, prompts de imagem e de vídeo, transições. O conteúdo é o da pessoa, sem mudança.
- Antes de fechar, confira os erros técnicos comuns de `referencias/dicas-flow-omni.md` (fala longa demais para a duração, texto pedido na imagem, marca sem logo anexado, vídeo sem "No captions, no subtitles, no text overlays"). Achou algum: avise em uma linha e pergunte.
- `python flow.py storyboard <pasta>/projeto.json --itens imagens --abrir` gera e abre `storyboard.html`, com a linha do tempo, o custo e o saldo.
- Na conversa: tabela curta (cena, duração, créditos), total, saldo e a pergunta da etapa. **Espere o ok.** Mudança pedida: altere o `projeto.json` e gere o storyboard de novo.

### 4. Personagem (só se houver)
Se algo aparece em mais de uma cena e precisa ficar igual (pessoa, mascote, avatar), gere a referência dele antes das cenas:
`python flow.py storyboard <pasta>/projeto.json --itens personagens` e `python flow.py lote <pasta>/itens_personagens.json`.
Mostre e espere o ok. Sem referência aprovada, cada cena inventa uma aparência e o personagem muda ao longo do vídeo.

### 5. Imagens das cenas (aprovação)
- `python flow.py lote <pasta>/itens_imagens.json`. O lote pula o que já existe.
- **Abra e olhe cada imagem** antes de mostrar: mãos, rosto, objetos, texto e logo, e se é a imagem deste projeto. Gere o storyboard de novo para a página mostrar as imagens.
- Reprovada: mova para `descartadas/`, ajuste o prompt se precisar e rode o lote de novo. Refazer imagem é de graça.
- Só imagem aprovada vira vídeo.

### 6. Vídeos (custo e ok)
- `python flow.py storyboard <pasta>/projeto.json --itens videos`.
- Mostre de novo o custo só dos vídeos e o saldo que sobra. **Só depois do ok explícito:**
  `python flow.py lote <pasta>/itens_videos.json --confirmo --max <total aprovado>`.
- Depois: diga quanto gastou e quanto sobrou (`python flow.py gastos`, `python flow.py saldo`).

### 7. Conferir os vídeos
- Duração e áudio de cada clipe (`ffprobe`).
- Uma folha de quadros por clipe: `ffmpeg -i cena01.mp4 -vf "fps=1,scale=150:-1,tile=10x1" -frames:v 1 folha01.jpg`. Procure rosto que muda, marca trocada, lugar inventado, objeto que some.
- Problema localizado: use só o trecho bom no `juntar` (`cena01.mp4@0-6`) antes de pensar em gerar de novo. Gerar de novo gasta crédito: mostre o custo e peça ok.
- Diga com clareza o que não foi conferido (por exemplo, a fala não foi ouvida).

### 8. Juntar e finalizar
- `python flow.py juntar cena01.mp4 cena02.mp4 ... --saida final.mp4 --transicao <as do storyboard>`. Não gasta crédito.
- Acabamento (legenda, música, upscale, normalização de áudio) é do projeto, não desta skill. Se o projeto pedir, faça com ffmpeg na pasta do projeto, num script próprio dele.

### 9. Entregar e registrar
- A pasta do projeto fica com: `ref/`, `projeto.json` (todos os prompts, para refazer), `storyboard.html`, imagens e clipes numerados, o vídeo final.
- Informe o caminho completo do arquivo final e o tamanho. Se for passar de 30 MB e a pessoa for mandar por celular, ofereça uma cópia comprimida.
- Feche o navegador do robô: `python flow.py fechar` (o login continua salvo).
- Aprendeu algo sobre a ferramenta (botão mudou, preço mudou, um tipo de prompt que trava)? Anote em `referencias/dicas-flow-omni.md` do repositório.

**Cada projeto é isolado.** Use só o que a pessoa mandou para este projeto e os arquivos da pasta dele. Não reaproveite prompts, personagens nem imagens de outro projeto sem ela pedir.

---

## Pedido simples (uma imagem ou um vídeo)

Mesma lógica, sem `projeto.json`:
1. Prompt da pessoa, como está. Referências com `--ref` (imagem) ou `--imagem` (vídeo).
2. Mostre o custo, mesmo quando for 0, e o saldo.
3. Imagem: `python flow.py imagem --prompt-arquivo p.txt --saida img.jpg [--ref r.jpg] [--formato 9:16]`.
4. Vídeo, só depois do ok: `python flow.py video --prompt-arquivo p.txt --imagem img.jpg --saida clipe.mp4 --segundos 8 --confirmo`.
5. Olhe o resultado antes de entregar.

---

## Primeiro uso (uma vez por computador)

1. **Instalar:** `pip install playwright imageio-ffmpeg`. Usa o Chrome instalado; não precisa baixar navegador.
2. **Conferir:** `python flow.py verificar`.
3. **Conectar a conta:** `python flow.py login` abre o Chrome. **A pessoa entra na própria conta Google** nessa janela. O Claude nunca digita senha. O login fica em `~/.config/flow` (ou em `FLOW_HOME`). Avise antes: os termos do Google costumam proibir automação, com risco de bloqueio da conta; a decisão é da pessoa.
4. **Preferências:** `python flow.py preferencias`. Se estiver vazio, pergunte o formato mais usado (9:16, 16:9, 1:1, depende), a resolução de download (720p, recomendado, ou 1080p, que custa +5 créditos por vídeo) e se usa mais de uma conta (veja `referencias/varias-contas.md`, com o aviso de risco). Salve: `python flow.py preferencias --formato 9:16 --download 720p`.

---

## Comandos

| Para quê | Comando |
| --- | --- |
| Conferir a instalação | `python flow.py verificar` |
| Conectar a conta | `python flow.py login` |
| Saldo | `python flow.py saldo` |
| Preferências | `python flow.py preferencias [--formato …] [--download …]` |
| Imagem (0 crédito) | `python flow.py imagem --prompt-arquivo p.txt --saida img.jpg [--ref r.jpg] [--formato 9:16]` |
| Vídeo a partir de imagem | `python flow.py video --prompt-arquivo p.txt --imagem img.jpg --saida clipe.mp4 --segundos 8 --confirmo` |
| Vídeo só com texto | o mesmo, sem `--imagem` |
| Versão 1080p (+5 créditos) | acrescente `--baixar 1080p`, ou `python flow.py ampliar <link do vídeo no Flow> --saida c_1080p.mp4 --confirmo` |
| Lote | `python flow.py lote itens.json [--confirmo] [--max N]` |
| Storyboard e itens do lote | `python flow.py storyboard projeto.json [--itens personagens\|imagens\|videos] [--abrir]` |
| Divisões de duração e custo | `python flow.py opcoes 30 [--1080p]` |
| Juntar clipes (0 crédito) | `python flow.py juntar a.mp4 b.mp4 --saida final.mp4 [--transicao corte,suave] [--musica m.mp3]` |
| Gastos | `python flow.py gastos [--dias 7]` |
| Fechar o navegador do robô | `python flow.py fechar` |
| O Flow mudou a tela | `python flow.py mapear` |

- `--prompt-arquivo` para prompts longos (evita problema de aspas). `--ref` repete.
- Item de `lote`: `{"tipo": "imagem"|"video", "prompt": "...", "saida": "...", "referencias": [...], "imagem": "...", "segundos": 8, "formato": "9:16", "baixar": "1080p", "max": N}`. Caminhos relativos à pasta do JSON.
- Transições do `juntar` (0,4 s): `corte`, `suave`, `esmaecer-preto`, `esmaecer-branco`, `deslizar-esquerda`, `deslizar-direita`, `aproximar`, `afastar`. Uma para todas ou uma por junção.
- Trecho de clipe: `cena01.mp4@0-6`.
- Formatos: imagem 16:9, 4:3, 1:1, 3:4, 9:16. Vídeo 16:9 e 9:16.

## Créditos (o Google muda isso: confira com `saldo` e no menu do Flow)

Imagem: 0 crédito. Vídeo em 720p, 1 cópia, Omni 1.2 Flash:

| Clipe | 3 s | 6 s | 8 s | 9 s | 10 s | 11 s | 12 s | 13 s | 15 s |
|---|---|---|---|---|---|---|---|---|---|
| Créditos | 9 | 18 | 24 | 27 | 30 | 36 | 42 | 48 | 60 |

Download em 1080p: +5 por vídeo. Duração fora da tabela: o robô lê o preço no Flow e só gera dentro do `--max` aprovado.

## Proteções (não tire)

- Vídeo só gera com `--confirmo`, depois de a pessoa aprovar o custo mostrado.
- O robô confere o saldo e o "A geração vai usar N créditos" do Flow; se divergir do combinado ou passar do `--max`, para sem gastar.
- Nunca clicar em "Fazer upgrade" nem "Adicionar créditos". Nunca sugerir comprar créditos.
- Nunca digitar senha. "Direitos de uso desta imagem" na primeira vez: a pessoa aceita na janela.
- Tela do Flow sempre em português (`?hl=pt-BR`): os botões são achados pelo nome.
- Se a tela mudar: `mapear` e corrija **só os nomes de botões** em `SELETORES` no `flow.py`. Nunca mexa em `PROIBIDOS`, nas conferências de custo nem no `--confirmo`. Mostre a mudança antes de usar.

## Quando falhar

- O erro diz onde parou. Nada foi gasto se o erro vier antes de "Conta N, X créditos".
- **Gerou mas não baixou:** rode o mesmo comando de novo. O marcador `<saida>.gerado.json` faz o robô só baixar, sem gastar.
- **Duas mídias novas ao mesmo tempo:** o robô não adivinha. Mostre as candidatas, veja no Flow qual é a certa, escreva o nome no campo `nome` do marcador e rode de novo.
- **O Flow recusou o prompt** ("talvez viole nossas políticas… não houve cobrança"): nada foi gasto. Mostre o aviso e proponha um caminho antes de mudar. Depois de 2 recusas, pare e pergunte.
- **"Notamos uma atividade incomum":** o Google desconfiou de automação. Pare na hora, não tente contornar, explique o risco e ofereça gerar à mão ou esperar algumas horas.
- Urgente e o robô quebrado: `referencias/flow-navegador.md` (fazer pelo Chrome com o Claude, mais caro em tokens).
- 1080p: em 01/12/2026 o download ampliado falhou porque o texto do menu mudou. Até corrigir, gere em 720p.
