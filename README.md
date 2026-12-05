# figma-canvas-html

Uma **releitura aberta dos Artifacts em formato Canvas do Claude**, pensada para quem adora explorar arquiteturas, fluxos e blueprints visuais interativos — mas quer gerar esse mesmo formato em **qualquer modelo de linguagem** (Gemini, GPT/Codex, modelos locais via Ollama ou qualquer agente de código), sem depender do Claude para isso.

Tudo sai em um único arquivo `.html` autônomo, com grid pontilhado estilo Figma, pan livre com o mouse/trackpad, zoom exponencial suave, navegação rápida por seções, setas SVG e design system clean.

---

## O que esta skill entrega

- **Canvas interativo infinito:** arraste para qualquer direção, dê zoom suave (`Ctrl/Cmd + scroll` ou botões `−`/`+`/`Fit`/`Reset`) e navegue por âncoras entre seções.
- **Zero dependências de runtime:** HTML + CSS + JS puros — abre direto no navegador via `file://` sem build, npm ou servidor.
- **Visual editorial clean:** fundo `#FAF9F5` com grid pontilhado, cards brancos (`#FFFFFF`) com filetes semânticos, contornos translúcidos e ícones SVG de software (sem emojis).
- **Agnóstica de modelo:** funciona em qualquer CLI/IDE/agente compatível com Agent Skills (`SKILL.md`).

---

## Instalação

### Via `npx skills` (recomendado)

```bash
npx skills add RTarallo/figma-canvas-html
```

### Via `git clone` (manual)

```bash
git clone https://github.com/RTarallo/figma-canvas-html.git ~/.agents/skills/figma-canvas-html

# Opcional: disponibilizar também no Claude Code e Gemini/Antigravity
ln -sfn ~/.agents/skills/figma-canvas-html ~/.claude/skills/figma-canvas-html
ln -sfn ~/.agents/skills/figma-canvas-html ~/.gemini/config/skills/figma-canvas-html
```

---

## Como usar

Peça para o seu agente montar um diagrama, arquitetura ou fluxo visual invocando a skill:

```text
/figma-canvas-html Desenha a arquitetura do meu agente de atendimento com classificador, orquestrador, tools e exemplos de fluxo.
```

*(No Codex ou ferramentas que usam `$`: `$figma-canvas-html ...`)*

---

## Licença

MIT — veja [LICENSE](LICENSE).
