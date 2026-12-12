---
name: figma-canvas-html
description: Gera artefatos HTML interativos no formato de canvas estilo Figma (grid pontilhado, pan em todas as direções, zoom exponencial suave, navegação por seções e diagramas SVG) com múltiplos Design Systems (light, dark e editoriais). Use quando o usuário pedir um artefato HTML visual, blueprint, diagrama, fluxo ou canvas interativo.
---

# Figma Canvas HTML

Use este padrão sempre que criar um artefato HTML visual e interativo (arquiteturas, fluxos, blueprints, mapas de sistema ou mockups) em um único arquivo `.html` 100% offline/portável.

## 1. Escolha do Design System (`themes/`)

Antes de gerar o HTML, leia e aplique um dos temas da pasta `themes/` desta skill:

- `themes/editorial-magenta.md` *(Prioritário — claro, vibrante, magenta `#E63888` + azul marinho `#1D1B4B`)*
- `themes/warm-editorial.md` *(claro papel creme `#FAF9F5`, coral `#FF5100` + violeta `#7F56D9`)*
- `themes/violet-modern.md` *(claro minimalista, roxo `#820AD1` + preto `#111111`)*
- `themes/deep-blue-amber.md` *(corporativo claro, azul `#003399` + âmbar `#EC7000`)*
- `themes/midnight-dark.md` *(dark mode técnico `#0B0F17`, ciano `#38BDF8` + roxo `#A78BFA`)*
- `themes/emerald-light.md` *(branco puro `#FFFFFF` + esmeralda `#10B981`)*

**Regra de seleção:**
1. Se o usuário pedir um estilo ou cor (ex: *"dark"*, *"roxo"*, *"azul"*, *"rosa/magenta"*, *"branco"*), leia e use o tema correspondente de `themes/`.
2. Se o usuário **não especificar** um estilo: **priorize `themes/editorial-magenta.md`** (~40% das vezes) ou **varie sorteando aleatoriamente** entre os outros temas de `themes/` para evitar que todo diagrama saia idêntico.

## 2. Estrutura & CSS Base

```css
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: var(--font-main, "Funnel Display", system-ui, -apple-system, sans-serif);
  background-color: var(--bg-canvas);
  background-image: radial-gradient(var(--bg-dot) 1.2px, transparent 1.2px);
  background-size: 20px 20px;
  color: var(--text-primary);
  overflow: hidden;
  height: 100vh;
  line-height: 1.45;
}
```

## 3. Regras Visuais (Acabamento Editorial)

- **Cards limpos, sem fundos coloridos pesados:** prefira superfície sólida do tema (`#FFFFFF` no light, `#111827` no dark), `border: 1px solid var(--border)`, `border-radius: 16px`, sombra suave e apenas um **filete colorido** (`border-top: 3px solid ...` ou `border-left: 6px solid ...`) para indicar categoria.
- **Contorno de diagrama (`.diagram-frame`):** envolva o diagrama principal com `border: 1.5px solid ...`, `border-radius: 24px` e fundo translúcido para o grid pontilhado aparecer por trás.
- **Ícones de software (nunca emojis):** use SVGs inline limpos (estilo Lucide, `stroke-width="2"`, `15px`) nas cores semânticas dos blocos em vez de emojis.
- **Header editorial + KPIs + Pílulas de navegação (`.hero`):** no topo do canvas, inclua um hero card com faixa superior em gradiente, eyebrow tag com dot, título destacando o ganho principal com `<em>` na cor primária (`letter-spacing: -0.035em`), subtítulo lead, CTAs à direita (ex.: botão primário para protótipo navegável e botão secundário), 3–5 KPIs (`font-variant-numeric: tabular-nums`) e índice numerado (`01`, `02`, ...) com botões `jumpTo(id)`.
- **Cabeçalhos de seção padronizados (`.sec-head`):** cada seção começa com número monoespaçado (`01 — TÍTULO`), título `h2`, resumo de 1 linha e tags laterais alinhadas à direita.
- **Conectores robustos em Grid (`.conn`):** para setas entre colunas de fluxos, prefira colunas dedicadas de `28px`–`40px` no próprio CSS Grid com `<svg viewBox="0 0 28 14">` inline em vez de `<svg>` absolutos sobrepostos — assim as setas nunca desalinham com o conteúdo.
- **Mockups de App / Wireflows (`.device`):** moldura realista (`border-radius: 22px`, `border: 6px solid #1F232B`, topbar com luzes + marca, corpo flexível e footer) para nenhuma mensagem ou botão cortar. Use `.hot` em elementos clicáveis para destacar com contorno na cor primária no hover.

## 4. Canvas Interativo (Pan, Zoom, Fit & Jump)

Envolva todo o conteúdo em `<div class="canvas-stage" id="canvasStage">...</div>` e adicione a barra flutuante `.figma-bar` (`Fit`, `−`, `%`, `+`, `Reset`):

```css
.canvas-stage {
  transform-origin: 0 0;
  will-change: transform;
  cursor: grab;
  user-select: none;
}
.canvas-stage.panning { cursor: grabbing; }
.figma-bar {
  position: fixed;
  bottom: 18px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--bar-bg, rgba(16, 24, 40, 0.92));
  backdrop-filter: blur(10px);
  color: #FFFFFF;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 9999px;
  padding: 6px 12px;
  display: flex;
  align-items: center;
  gap: 6px;
  box-shadow: 0 12px 28px rgba(16, 24, 40, 0.25);
  z-index: 100;
  font-size: 12px;
  font-weight: 600;
}
```

### Script exato de Pan & Zoom (suave no mouse e no trackpad, zoom no cursor):

> **Por que funciona bem no mouse:** mice tradicionais disparam eventos `wheel` em degraus discretos (`±100px`), ao contrário do trackpad do Mac. O loop abaixo usa **amortecimento exponencial independente de FPS** (`target*` → estado atual), **zoom ancorado no cursor**, **`Shift + Scroll` para pan horizontal** e normalização de `deltaMode`.

```js
let zoom = 1, panX = 0, panY = 0;
let targetZoom = 1, targetPanX = 0, targetPanY = 0;
let isPanning = false, startX = 0, startY = 0;
let animId = null, lastTime = 0;

const stage = document.getElementById("canvasStage");
const zoomLabel = document.getElementById("zoomLabel");

function clampZoom(z) {
  return Math.min(2.5, Math.max(0.35, z));
}

function renderTransform() {
  stage.style.transform = `translate3d(${panX}px, ${panY}px, 0) scale(${zoom})`;
  document.body.style.backgroundPosition = `${panX}px ${panY}px`;
  const grid = Math.max(10, 20 * zoom);
  document.body.style.backgroundSize = `${grid}px ${grid}px`;
  if (zoomLabel) zoomLabel.textContent = `${Math.round(zoom * 100)}%`;
}

function startAnimation() {
  if (animId) return;
  lastTime = performance.now();
  const tick = (now) => {
    const dt = Math.min(0.05, (now - lastTime) / 1000);
    lastTime = now;
    const ease = 1 - Math.exp(-18 * dt);

    panX += (targetPanX - panX) * ease;
    panY += (targetPanY - panY) * ease;
    zoom += (targetZoom - zoom) * ease;

    const settled =
      Math.abs(targetPanX - panX) < 0.05 &&
      Math.abs(targetPanY - panY) < 0.05 &&
      Math.abs(targetZoom - zoom) < 0.0005;

    if (settled) {
      panX = targetPanX;
      panY = targetPanY;
      zoom = targetZoom;
      renderTransform();
      animId = null;
      return;
    }

    renderTransform();
    animId = requestAnimationFrame(tick);
  };
  animId = requestAnimationFrame(tick);
}

function zoomAt(nextZoom, clientX = window.innerWidth / 2, clientY = window.innerHeight / 2) {
  const clamped = clampZoom(nextZoom);
  const ratio = clamped / targetZoom;
  targetPanX = clientX - (clientX - targetPanX) * ratio;
  targetPanY = clientY - (clientY - targetPanY) * ratio;
  targetZoom = clamped;
  startAnimation();
}

function setZoom(next) {
  zoomAt(next);
}

function resetCanvas() {
  targetZoom = 1;
  targetPanX = Math.max(0, (window.innerWidth - stage.offsetWidth) / 2);
  targetPanY = 0;
  startAnimation();
}

function fitScreen(canvasWidth = 1440) {
  const ratio = Math.min(1, (window.innerWidth - 48) / canvasWidth);
  targetZoom = Math.max(0.35, ratio);
  targetPanX = (window.innerWidth - canvasWidth * targetZoom) / 2;
  targetPanY = 16;
  startAnimation();
}

function jumpTo(id) {
  const el = document.getElementById(id);
  if (!el) return;
  targetZoom = 1;
  targetPanX = Math.max(0, (window.innerWidth - stage.offsetWidth) / 2);
  targetPanY = Math.min(0, -(el.offsetTop - 28));
  startAnimation();
}

window.addEventListener("mousedown", (e) => {
  if (e.button !== 0 && e.button !== 1) return;
  if (e.button === 1) e.preventDefault();
  if (e.button === 0 && e.target.closest("button, a, input, textarea, select")) return;
  if (animId) {
    cancelAnimationFrame(animId);
    animId = null;
  }
  targetPanX = panX;
  targetPanY = panY;
  targetZoom = zoom;
  isPanning = true;
  startX = e.clientX - panX;
  startY = e.clientY - panY;
  stage.classList.add("panning");
});

window.addEventListener("mousemove", (e) => {
  if (!isPanning) return;
  targetPanX = panX = e.clientX - startX;
  targetPanY = panY = e.clientY - startY;
  renderTransform();
});

function stopPan() {
  if (!isPanning) return;
  isPanning = false;
  stage.classList.remove("panning");
}
window.addEventListener("mouseup", stopPan);
window.addEventListener("blur", stopPan);

window.addEventListener("wheel", (e) => {
  if (isFixedMode) return;
  e.preventDefault();
  const mult = e.deltaMode === 1 ? 16 : e.deltaMode === 2 ? window.innerHeight : 1;
  const dx = e.deltaX * mult;
  const dy = e.deltaY * mult;

  if (e.ctrlKey || e.metaKey) {
    zoomAt(targetZoom * Math.exp(-dy * 0.0022), e.clientX, e.clientY);
  } else if (e.shiftKey && dx === 0) {
    targetPanX -= dy;
    startAnimation();
  } else {
    targetPanX -= dx;
    targetPanY -= dy;
    startAnimation();
  }
}, { passive: false });
```

## 5. Modo Solto (Canvas) vs Modo Fixo (Página)

Por padrão, o artefato abre em **Modo Solto** (canvas infinito com pan e zoom). Adicione também um botão na `.figma-bar` (`<button id="modeBtn" onclick="toggleLayoutMode()">Fixo</button>`) para o usuário alternar para **Modo Fixo** (ou iniciar já em modo fixo caso peça um HTML que "roda na página"):

```css
body.fixed-mode {
  overflow: auto;
  height: auto;
  background-position: 0 0 !important;
  background-size: 20px 20px !important;
}
body.fixed-mode .canvas-stage {
  transform: none !important;
  margin: 0 auto;
  cursor: default;
  user-select: text;
}
```

```js
let isFixedMode = false;

function toggleLayoutMode() {
  isFixedMode = !isFixedMode;
  document.body.classList.toggle("fixed-mode", isFixedMode);
  const btn = document.getElementById("modeBtn");
  if (btn) btn.textContent = isFixedMode ? "Solto" : "Fixo";
  if (!isFixedMode) fitScreen();
}
```

*(No `mousedown`, adicione `if (isFixedMode) return;` logo na primeira linha para não arrastar a tela no modo fixo.)*

## 6. Padrão Avançado: Blueprint de Produto & Protótipo Navegável

Para sistemas completos (produto + arquitetura técnica + telas), use `examples/blueprint-produto-prototipo.html` como referência estrutural. Ele organiza o canvas em 6 blocos claros:

1. **Service Blueprint (`.bp`):** grade com raias `Etapa`, `Cliente vê` (com mini-mockups `.mini`), separador `LINHA DE VISIBILIDADE` (`.bp-divider`), `Sistema faz` e `Garantia`, além de faixa de caminho alternativo/erro (`.branch`) e cards de economia unitária/isolamento (`.backstage`).
2. **Wireflow + Protótipo Navegável (`.screens` + `.proto`):** telas conectadas com `.conn` onde áreas `.hot` abrem um player modal centralizado (`.proto`, fechável com `Esc`), suportando estado vivo (ex.: saldo/idempotência e blocos `contenteditable`).
3. **Máquina de Estados (`.sm`):** estados com filete superior semântico (`--c`), endpoint associado (`.ep`), desvio de rejeição (`.reject-drop`) e faixa de transação atômica (`.tx-band`).
4. **Regras Críticas & Provas (`.rules`):** cards ligando cada regra de negócio à sua implementação e teste automatizado (`.test-pass`).
5. **Modelo de Dados ER (`.er` / `.tbl`):** tabelas com badges tipados `.k.pk`, `.k.fk`, `.k.uq` e `.k.ck`.
6. **Roadmap Modular (`.roadmap`):** núcleo entregue em destaque (`.mod.core`) seguido dos módulos opcionais.
