# Bernini Flow

Skill para o Claude Code usar o Google Flow (imagens no Nano Banana, vídeos no Omni) pelo seu próprio Chrome, em qualquer projeto.

Ela é só a base: a ordem de trabalho do pedido à entrega, o robô que gera, espera, baixa e junta, o storyboard para aprovar e o controle de créditos. Estratégia de conteúdo, formato e estilo ficam em cada projeto.

## A sequência

0. Preparar o ambiente (`FLOW_PROJETO`, modelo, saldo)
1. Entender o pedido
2. Juntar as referências em `ref/`
3. `projeto.json` e storyboard → aprovação
4. Personagem, se houver → aprovação
5. Imagens das cenas (0 crédito) → conferência e aprovação
6. Vídeos → custo e ok antes de gastar
7. Conferir os vídeos
8. Juntar
9. Entregar e registrar

Detalhes em [`plugins/bernini-flow/skills/bernini-flow/SKILL.md`](plugins/bernini-flow/skills/bernini-flow/SKILL.md).

## Instalar

Como plugin, no Claude Code:

```
/plugin marketplace add <seu-usuario>/bernini-flow
/plugin install bernini-flow@bernini-flow
```

Ou copiando a pasta `plugins/bernini-flow/skills/bernini-flow` para `~/.claude/skills/`.

Depois: `pip install playwright imageio-ffmpeg` e, dentro de `scripts/`, `python flow.py verificar` e `python flow.py login`.

## Avisos

- Os termos do Google costumam proibir automação. Há risco de bloqueio da conta. Use por sua conta.
- O robô nunca digita senha, nunca compra créditos e só gera vídeo depois de você aprovar o custo.
- Não afiliado ao Google.

## Créditos

Baseado no [claude-google-flow](https://github.com/WanessaCelys/claude-google-flow), de Wanessa Celys (licença MIT).
