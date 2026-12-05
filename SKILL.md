---
name: figma-canvas-html
description: Gera artefatos HTML interativos no formato de canvas estilo Figma (grid pontilhado, pan em todas as direções, zoom exponencial suave e diagramas SVG) usando o Design System Starbem. Use quando o usuário pedir um artefato HTML visual, blueprint, diagrama ou canvas interativo.
---

# Figma Canvas HTML (Starbem DS)

Use este padrão sempre que criar um artefato HTML visual com diagramas, arquitetura ou fluxos.

## 1. Estrutura & CSS Base

- **Fundo estilo Figma:**
  ```css
  body {
    margin: 0;
    font-family: "Funnel Display", system-ui, -apple-system, sans-serif;
    background-color: #F4F5F7;
    background-image: radial-gradient(#CBD5E1 1.2px, transparent 1.2px);
    background-size: 20px 20px;
    color: #101828;
    padding: 2rem 1.5rem 5rem;
    line-height: 1.5;
    overflow-x: hidden;
  }
  ```
- **Container padrão vs. Seção larga:**
  - `.wrap { max-width: 1080px; margin: 0 auto; }`
  - `.section-wide { width: 94vw; max-width: 94vw; position: relative; left: 50%; transform: translateX(-50%); margin-bottom: 1.25rem; }`
- **Paleta Starbem DS:**
  - Primária: `#FF5100` (tint `#FFF1E0`)
  - Secundária: `#7F56D9` (tint `#F3E9FC`, escuro `#5A40B5`)
  - Sucesso: `#1FBA5D` (bg `#E3F6EF`, texto `#116D28`)
  - Aviso: `#F8A04D` (bg `#FEF8E9`, texto `#A2491A`)
  - Erro: `#FF4242` (bg `#FFEDE7`, escuro `#CE2329`)
  - Superfícies: `#FFFFFF`, trilho `#F2F4F7`, borda `#EAECF0`

## 2. Canvas Interativo (Pan & Zoom exatos)

Envolva o conteúdo em `<div class="canvas-stage" id="canvasStage">...</div>` e adicione a barra flutuante `.figma-bar` (`−`, `%`, `+`, `Reset`):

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
  background: #101828;
  color: #FFFFFF;
  border-radius: 9999px;
  padding: 6px 10px;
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
