---
name: figma-canvas-html
description: Gera artefatos HTML interativos no formato de canvas estilo Figma (grid pontilhado, pan em todas as direções, zoom exponencial suave, navegação por seções e diagramas SVG) usando um Design System clean. Use quando o usuário pedir um artefato HTML visual, blueprint, diagrama, fluxo ou canvas interativo.
---

# Figma Canvas HTML

Use este padrão sempre que criar um artefato HTML visual e interativo (arquiteturas, fluxos, blueprints, mapas de sistema ou mockups) em um único arquivo `.html` 100% offline/portável.

## 1. Estrutura & CSS Base (Design System Clean)

- **Tipografia & Fundo estilo Figma:**
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Funnel+Display:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  ```
  ```css
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: "Funnel Display", system-ui, -apple-system, sans-serif;
    background-color: #FAF9F5;
    background-image: radial-gradient(#D5D0C5 1.2px, transparent 1.2px);
    background-size: 20px 20px;
    color: #101828;
    overflow: hidden;
    height: 100vh;
    line-height: 1.45;
  }
  ```
- **Paleta Semântica:**
  - Primária (Laranja): `#FF5100` (tint `#FFF1E0`, texto `#C43E00`)
  - Secundária (Roxo): `#7F56D9` (tint `#F3E9FC`, escuro `#5A40B5`)
  - Informação (Azul): `#2E90FA` (tint `#EEF4FF`, texto `#175CD3`)
  - Sucesso: `#1FBA5D` (bg `#E3F6EF`, texto `#116D28`)
  - Aviso: `#F8A04D` (bg `#FEF8E9`, texto `#A2491A`)
  - Erro/Crise: `#FF4242` (bg `#FFEDE7`, escuro `#CE2329`)
  - Superfícies: `#FFFFFF`, auxiliar `#F8F9FB`, borda `#EAECF0`

## 2. Regras Visuais (Acabamento Editorial)

- **Cards limpos, sem fundos coloridos pesados:** prefira superfície `#FFFFFF`, `border: 1px solid #EAECF0`, `border-radius: 16px`, sombra suave (`0 1px 3px rgba(16, 24, 40, 0.04), 0 6px 18px rgba(16, 24, 40, 0.03)`) e apenas um **filete colorido** (`border-top: 3px solid ...` ou `border-left: 6px solid ...`) para indicar categoria.
- **Contorno de diagrama (`.diagram-frame`):** envolva o diagrama principal com borda `1.5px solid #D0D5DD`, `border-radius: 24px` e fundo translúcido (`rgba(255, 255, 255, 0.22)`) para o grid pontilhado aparecer por trás.
- **Ícones de software (nunca emojis):** use SVGs inline limpos (estilo Lucide, `stroke-width="2"`, `15px`) nas cores semânticas dos blocos em vez de emojis.
- **Header editorial + KPIs + Pílulas de navegação:** no topo do canvas, inclua um card branco com eyebrow tag, título (`letter-spacing: -0.025em`), 3–5 mini KPIs (`font-variant-numeric: tabular-nums`) e botões de âncora (`jumpTo(id)`).
- **Fluxos com setas SVG e pílulas:** desenhe as conexões entre blocos com `<svg>` sobreposto (`pointer-events: none`) e rótulos em pílulas arredondadas (`border-radius: 9999px`) sem sobrepor caixas ou linhas.
- **Mockups de App (quando aplicável):** proporção real de smartphone (`border-radius: 36px`, `min-height: 560px`, statusbar no topo, footer com campo de input e home indicator) para nenhuma mensagem ou botão cortar.

## 3. Canvas Interativo (Pan, Zoom, Fit & Jump)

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
  background: rgba(16, 24, 40, 0.92);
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
