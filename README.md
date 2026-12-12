# figma-canvas-html

Uma **releitura aberta dos Artifacts em formato Canvas do Claude**, pensada para quem adora explorar arquiteturas, fluxos e blueprints visuais interativos — mas quer gerar esse mesmo formato em **qualquer modelo de linguagem** (Gemini, GPT/Codex, modelos locais via Ollama ou qualquer agente de código), sem depender do Claude para isso.

Tudo sai em um único arquivo `.html` autônomo, com grid pontilhado estilo Figma, pan livre com o mouse/trackpad, zoom exponencial suave, navegação rápida por seções, setas SVG e **múltiplos Design Systems** (light, dark e editoriais).

---

## O que esta skill entrega

- **Canvas interativo infinito:** arraste para qualquer direção, dê zoom suave (`Ctrl/Cmd + scroll` ou botões `−`/`+`/`Fit`/`Reset`) e navegue por âncoras entre seções.
- **Design Systems variados e aleatórios em `themes/`** (sem vínculo com nenhuma marca; o agente prioriza o magenta ou sorteia entre os estilos):
  - `editorial-magenta` *(prioritário/default — claro vibrante em magenta e azul profundo)*
  - `warm-editorial` *(papel creme com coral e violeta)*
  - `violet-modern` *(roxo minimalista de alto contraste)*
  - `deep-blue-amber` *(azul profundo e laranja âmbar)*
  - `midnight-dark` *(dark mode técnico para infra e sistemas)*
  - `emerald-light` *(branco puro com esmeralda)*
- **Zero dependências de runtime:** HTML + CSS + JS puros — abre direto no navegador via `file://` sem build, npm ou servidor.
- **Agnóstica de modelo:** funciona em qualquer CLI/IDE/agente compatível com Agent Skills (`SKILL.md`).
- **Exemplos prontos em `examples/`:**
  - `examples/blueprint-produto-prototipo.html` — *Blueprint completo de Produto & Arquitetura* com Hero editorial, Service Blueprint (`Cliente vê → Sistema faz → Garantia`), Wireflow com **protótipo navegável**, Máquina de Estados, Regras Críticas, Diagrama ER e Roadmap.
  - `examples/fluxo-simples.html` — fluxo enxuto de demonstração.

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

Peça para o seu agente montar um diagrama, arquitetura ou fluxo visual invocando a skill (e opcionalmente escolhendo um tema ou deixando o agente escolher):

```text
/figma-canvas-html Desenha a arquitetura do meu agente de atendimento com classificador, orquestrador, tools e exemplos de fluxo.
```

```text
/figma-canvas-html Faz um mapa de microserviços em dark mode.
```

*(No Codex ou ferramentas que usam `$`: `$figma-canvas-html ...`)*

---

## Licença

MIT — veja [LICENSE](LICENSE).

---

## Dica de evolução: como deixar o canvas editável (drag, resize e salvar estado)

Se além de gerar o HTML via IA você quiser **arrastar blocos, redimensionar caixas, editar textos e manter tudo salvo na sessão**, a forma mais limpa é separar o **estado do layout** da renderização:

### 1. Estrutura de dados sugerida (`canvas-state.json`)

```json
{
  "viewport": { "zoom": 1, "panX": 0, "panY": 0 },
  "nodes": [
    {
      "id": "node-1",
      "x": 40,
      "y": 120,
      "w": 260,
      "h": 160,
      "title": "Entrada & Eventos",
      "body": "App, STT e identidade",
      "tone": "primary"
    }
  ],
  "edges": [
    { "from": "node-1", "to": "node-2", "label": "fluxo normal" }
  ]
}
```

### 2. Como funciona a edição e persistência

1. **Arrastar & redimensionar:** ao soltar o mouse (`pointerup`) ou redimensionar (`ResizeObserver`), atualize `x`, `y`, `w`, `h` daquele `id` no objeto `state` e recalcule o caminho `<path d="...">` das `edges` ligadas a ele.
2. **Persistir na sessão do navegador:** salve `localStorage.setItem("canvas_state", JSON.stringify(state))` a cada alteração (e restaure no `DOMContentLoaded`).
3. **Persistir em arquivo / sincronizar com a IA:** adicione um botão **"Exportar JSON"** (para copiar ou baixar `canvas-state.json`) ou um micro-endpoint local (`POST /save-state`) — assim você ajusta o layout manualmente no navegador e a IA continua editando sem perder suas posições.
