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
- **Header editorial + KPIs + Pílulas de navegação:** no topo do canvas, inclua um card com eyebrow tag, título (`letter-spacing: -0.025em`), 3–5 mini KPIs (`font-variant-numeric: tabular-nums`) e botões de âncora (`jumpTo(id)`).
- **Fluxos com setas SVG e pílulas:** desenhe conexões entre blocos com `<svg>` sobreposto (`pointer-events: none`) e rótulos em pílulas arredondadas (`border-radius: 9999px`) sem sobrepor caixas ou linhas.
- **Mockups de App (quando aplicável):** proporção real de smartphone (`border-radius: 36px`, `min-height: 560px`, statusbar no topo, footer com campo de input e home indicator) para nenhuma mensagem ou botão cortar.

## 4. Canvas Interativo (Pan, Zoom, Fit & Jump)

Envolva todo o conteúdo em `<div class="canvas-stage" id="canvasStage">...</div>` e adicione a barra flutuante `.figma-bar` (`Fit`, `−`, `%`, `+`, `Reset`):

```css
.canvas-stage {
  transform-origin: top center;
  will-change: transform;
  cursor: grab;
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

### Script exato de Pan & Zoom (sensibilidade `0.0022`, sem arredondamento):

```js
let zoom = 1, panX = 0, panY = 0, isPanning = false, startX = 0, startY = 0, rafId = null;
const stage = document.getElementById("canvasStage");

function applyTransform() {
  if (rafId) cancelAnimationFrame(rafId);
  rafId = requestAnimationFrame(() => {
    stage.style.transform = `translate3d(${panX}px, ${panY}px, 0) scale(${zoom})`;
    document.getElementById("zoomLabel").textContent = `${Math.round(zoom * 100)}%`;
  });
}

function setZoom(next) {
  zoom = Math.min(2.5, Math.max(0.35, next));
  applyTransform();
}

function resetCanvas() {
  zoom = 1; panX = 0; panY = 0;
  applyTransform();
}

function fitScreen(canvasWidth = 1600) {
  const ratio = Math.min(1, (window.innerWidth - 40) / canvasWidth);
  zoom = Math.max(0.35, ratio); panX = 0; panY = 0;
  applyTransform();
}

function jumpTo(id) {
  const el = document.getElementById(id);
  if (!el) return;
  zoom = 1; panX = 0;
  panY = Math.min(0, -(el.offsetTop - 28));
  applyTransform();
}

window.addEventListener("mousedown", (e) => {
  if (e.target.closest("button, a, input")) return;
  isPanning = true;
  startX = e.clientX - panX;
  startY = e.clientY - panY;
  stage.classList.add("panning");
});

window.addEventListener("mousemove", (e) => {
  if (!isPanning) return;
  panX = e.clientX - startX;
  panY = e.clientY - startY;
  applyTransform();
});

window.addEventListener("mouseup", () => {
  isPanning = false;
  stage.classList.remove("panning");
});

window.addEventListener("wheel", (e) => {
  e.preventDefault();
  if (e.ctrlKey || e.metaKey) {
    const dy = e.deltaMode === 1 ? e.deltaY * 16 : e.deltaY;
    setZoom(zoom * Math.exp(-dy * 0.0022));
  } else {
    panX -= e.deltaX;
    panY -= e.deltaY;
    applyTransform();
  }
}, { passive: false });
```
