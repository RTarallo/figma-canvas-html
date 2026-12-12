---
name: figma-canvas-html
description: Gera artefatos HTML interativos no formato de canvas estilo Figma (grid pontilhado, pan em todas as direções, zoom exponencial suave, navegação por seções e diagramas SVG) com múltiplos Design Systems (light, dark e editoriais). Use quando o usuário pedir um artefato HTML visual, blueprint, diagrama, fluxo ou canvas interativo.
---

# Figma Canvas HTML

Use este padrão sempre que criar um artefato HTML visual e interativo (arquiteturas, fluxos, blueprints, mapas de sistema ou mockups) em um único arquivo `.html` 100% offline/portável (`file://`).

> **Template de referência completo:** consulte `examples/blueprint-produto-prototipo.html` sempre que precisar ver a implementação integral deste modelo em ação.

---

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

---

## 2. Os 5 Pilares Estruturais (Padrão Obrigatório)

Evite criar diagramas com cards genéricos iguais (`h3 + p`) ligados por `<svg>` soltos. Siga estas 5 regras estruturais:

1. **Setas dentro do próprio CSS Grid (`.conn`) — PROIBIDO `<svg position: absolute>` com coordenadas fixas:**
   - Em vez de sobrepor um `<svg>` gigante com `x1/y1` fixos que desalinha quando o texto quebra linha, intercale os blocos com colunas conectoras dedicadas (`grid-template-columns: 1fr 36px 1fr 36px 1fr...`) contendo `.conn` com `<svg viewBox="0 0 36 14">` centralizado via Flexbox.
2. **Matriz única de Service Blueprint (`.bp`) em vez de caixas soltas:**
   - Estruture jornadas de negócio/produto como uma matriz alinhada horizontal e verticalmente com 4 raias separadas por `.bp-divider` (**`LINHA DE VISIBILIDADE`**):
     - `Etapa` (cabeçalho numerado `1`, `2`, `3`...)
     - `Cliente vê` (mini-mockups `.mini` da interface real)
     - `Sistema faz` (regra técnica nos bastidores com `.bp-sys`)
     - `Garantia` (qual risco de negócio/segurança aquela etapa elimina com `.bp-guard`)
   - Complemente com faixa de desvio/erro (`.branch`) e cards de economia/isolamento (`.backstage`).
3. **Contraste claro entre Documento (tema do canvas) e Produto (`--ui-*`):**
   - O canvas e os diagramas seguem os tokens do tema escolhido em `themes/`.
   - Tudo o que representa uma **tela real do software** (`.mini`, `.device`, `.proto-device`) usa tokens próprios de UI (`--ui-bg`, `--ui-elev`, `--ui-surf`, `--ui-green`) dentro de moldura física (`border: 6px solid #1F232B`), separando instantaneamente arquitetura de interface.
4. **Anatomia visual específica para cada domínio:**
   - **Hero editorial (`.hero`):** filete superior em gradiente (`::before`), eyebrow com dot, `h1` (`40px`, `letter-spacing: -0.035em`) com tese de valor em 1 frase destacando a palavra-chave em `<em>`, CTAs à direita (`.btn-cta` + `.btn-link`), 3–5 KPIs (`tabular-nums`) e índice numerado (`01`, `02`, ...) com `jumpTo(id)`.
   - **Cabeçalho de seção padronizado (`.sec-head`):** número monoespaçado (`01 — TÍTULO`), título `h2`, 1 frase explicativa e tags laterais alinhadas à direita (`.sec-aside`).
   - **Wireflow de aparelhos (`.device` + `.hot`):** topbar com semáforo + marca, corpo flexível, rodapé e hotspots clicáveis `.hot` que acendem contorno na cor primária no hover (`::after`).
   - **Máquina de estados (`.sm` + `.state`):** filete superior colorido (`--c`), nome monoespaçado (`.state-name`), pílula de endpoint na base (`.ep`), queda vertical tracejada para estado de rejeição/erro (`.reject-drop`) e faixa pontilhada de transação atômica (`.tx-band`).
   - **Regras críticas & provas (`.rules` + `.rule-kv` + `.test-pass`):** o que exige + implementação concreta + selo do teste que comprova.
   - **Diagrama ER de banco de dados (`.er` + `.tbl`):** cabeçalho `.tbl-h` e linhas `.tbl-r` monoespaçadas com badges tipados `.k.pk`, `.k.fk`, `.k.uq`, `.k.ck`.
   - **Roadmap modular (`.roadmap` + `.mod`):** card escuro sólido `.mod.core` destacando o núcleo entregue contra os cards claros dos módulos opcionais.
5. **Protótipo navegável com estado vivo (`.proto`):**
   - Os elementos `.hot` das telas no canvas e o botão `▶ Protótipo` da `.figma-bar` abrem um player modal centralizado (`.proto`, fechável com `Esc` ou clique fora) com funções de tela (`SCREENS`), variáveis reais de estado (ex.: saldo, idempotência, `contenteditable="true"`) e barra de etapas (`.proto-steps`).
6. **Nitidez vetorial em qualquer zoom (proibido borrar texto):**
   - Nunca use `will-change: transform` em `.canvas-stage`, `translate3d(...)` na função `renderTransform()` ou `backdrop-filter: blur(...)` em `.frame` / `.diagram-frame` dentro do canvas escalado (isso congela a camada em bitmap e embaça o texto ao dar zoom). Use sempre `translate(${panX}px, ${panY}px) scale(${zoom})` 2D e arredonde `panX`/`panY` com `Math.round` ao assentar a animação (`settled`).
7. **Blindagem de ícones e bolinhas numeradas (`.ico`, `.bp-step-num`):**
   - Nunca escreva seletores genéricos como `.bp-step-head span` ou `.flow-title span` dentro de containers que possuem `<span class="bp-step-num">` ou `<span class="ico">`: um seletor de tag sobrescreve `display: inline-flex` e `color` e joga o número/ícone para fora da bolinha. Use sempre seletores diretos (ex.: `.bp-step-head > div > span`, `.flow-title > div > span`) e mantenha `line-height: 1; flex-shrink: 0;` nos badges.

---

## 3. CSS Base dos Componentes

Aplique os tokens do tema escolhido em `:root` e utilize esta estrutura base para o canvas e os blocos:

```css
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: var(--font);
  background-color: var(--bg);
  background-image: radial-gradient(var(--dot) 1.2px, transparent 1.2px);
  background-size: 20px 20px;
  color: var(--ink);
  overflow: hidden;
  height: 100vh;
  line-height: 1.45;
  -webkit-font-smoothing: antialiased;
}
body.fixed-mode { overflow: auto; height: auto; background-position: 0 0 !important; background-size: 20px 20px !important; }
body.fixed-mode .canvas-stage { transform: none !important; margin: 0 auto; cursor: default; user-select: text; }

.canvas-stage {
  position: relative;
  width: 1440px;
  padding: 40px 48px 140px;
  transform-origin: 0 0;
  cursor: grab;
  user-select: none;
}
.canvas-stage.panning { cursor: grabbing; }

/* Hero, Cabeçalho de Seção, Frame e Conectores */
.hero { background: var(--surface); border: 1px solid var(--line); border-radius: 24px; padding: 36px 40px 32px; box-shadow: var(--shadow-md); position: relative; overflow: hidden; }
.hero::before { content: ""; position: absolute; inset: 0 0 auto 0; height: 4px; background: linear-gradient(90deg, var(--pink) 0%, var(--indigo) 55%, var(--green) 100%); }
.btn-cta .play { width: 22px; height: 22px; border-radius: 50%; background: var(--pink); display: inline-flex; align-items: center; justify-content: center; line-height: 1; flex-shrink: 0; }
.btn-cta .play svg { display: block; flex-shrink: 0; }
.toc button b { width: 22px; height: 22px; border-radius: 50%; background: var(--aux); color: var(--ink); display: inline-flex; align-items: center; justify-content: center; font-size: 10.5px; line-height: 1; flex-shrink: 0; }
.section { margin-top: 64px; }
.sec-head { display: flex; align-items: flex-end; justify-content: space-between; gap: 24px; margin-bottom: 20px; }
.sec-num { font: 800 13px var(--mono); color: var(--pink); letter-spacing: 0.04em; }
.frame { background: rgba(255, 255, 255, 0.92); border: 1.5px solid var(--line-strong); border-radius: 24px; padding: 28px; }
.card { background: var(--surface); border: 1px solid var(--line); border-radius: 16px; padding: 18px; box-shadow: var(--shadow-sm); }
.ico { width: 34px; height: 34px; border-radius: 10px; flex-shrink: 0; display: inline-flex; align-items: center; justify-content: center; line-height: 1; }
.ico svg { width: 17px; height: 17px; display: block; flex-shrink: 0; }
.conn { display: flex; align-items: center; justify-content: center; color: var(--line-strong); }
.conn svg { width: 100%; height: 14px; overflow: visible; }
.conn.pink { color: var(--pink); }
.conn.green { color: var(--green); }

/* Service Blueprint (.bp) */
.bp { display: grid; grid-template-columns: 148px 1fr 28px 1fr 28px 1fr 28px 1fr; }
.bp-step-head { display: flex; align-items: center; gap: 10px; padding-bottom: 6px; }
.bp-step-num { width: 28px; height: 28px; border-radius: 50%; flex-shrink: 0; background: var(--ink); color: #fff; font: 800 12px var(--mono); display: inline-flex; align-items: center; justify-content: center; line-height: 1; }
.bp-step-head > div > span { display: block; font-size: 12px; color: var(--muted); }
.bp-divider { grid-column: 1 / -1; height: 0; margin: 4px 0; border-top: 1.5px dashed var(--line-strong); position: relative; }
.bp-divider span { position: absolute; right: 0; top: -10px; background: var(--bg); padding: 0 8px; font: 700 10px var(--mono); letter-spacing: 0.08em; color: var(--muted); }
.mini { background: var(--ui-bg); color: var(--ui-ink); border-radius: 14px; padding: 12px; font-size: 12px; box-shadow: 0 10px 24px rgba(13, 15, 18, 0.18); min-height: 112px; display: flex; flex-direction: column; gap: 8px; }

/* Wireflow (.device + .hot) */
.screens { display: grid; grid-template-columns: 1fr 36px 1fr 36px 1fr 36px 1fr; align-items: start; }
.device { background: var(--ui-bg); color: var(--ui-ink); border-radius: 22px; overflow: hidden; border: 6px solid #1F232B; box-shadow: 0 20px 44px rgba(13, 15, 18, 0.22); height: 470px; display: flex; flex-direction: column; }
.hot { cursor: pointer; transition: transform .12s ease, filter .12s ease; position: relative; }
.hot:hover { transform: translateY(-1px); filter: brightness(1.12); }
.hot::after { content: ""; position: absolute; inset: -3px; border-radius: inherit; border: 1.5px solid rgba(230, 56, 136, 0); transition: border-color .15s; pointer-events: none; }
.hot:hover::after { border-color: rgba(230, 56, 136, .85); }

/* Máquina de Estados (.sm), Regras (.rules), Dados (.er/.tbl) e Roadmap (.roadmap) */
.sm, .sm-under { display: grid; grid-template-columns: 1fr 40px 1fr 40px 1fr 40px 1fr 40px 1fr; align-items: stretch; }
.state { background: var(--surface); border: 1px solid var(--line); border-radius: 16px; padding: 16px; position: relative; display: flex; flex-direction: column; gap: 8px; }
.state::before { content: ""; position: absolute; left: 16px; right: 16px; top: -1px; height: 3px; border-radius: 0 0 3px 3px; background: var(--c, var(--ink)); }
.rules { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; }
.test-pass i { width: 16px; height: 16px; border-radius: 50%; background: var(--green); color: #fff; display: inline-flex; align-items: center; justify-content: center; font-style: normal; font-size: 10px; line-height: 1; flex-shrink: 0; }
.er { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
.tbl { background: var(--surface); border: 1px solid var(--line); border-radius: 14px; overflow: hidden; }
.roadmap { display: grid; grid-template-columns: 1.25fr repeat(5, 1fr); gap: 14px; align-items: stretch; }
.mod.core { background: var(--ink); color: #fff; border-color: var(--ink); }

/* Barra Flutuante & Modal Protótipo */
.figma-bar {
  position: fixed; bottom: 18px; left: 50%; transform: translateX(-50%);
  background: var(--bar-bg, rgba(29, 27, 75, 0.94)); backdrop-filter: blur(10px);
  color: #fff; border: 1px solid rgba(255,255,255,.12); border-radius: 999px;
  padding: 6px 8px; display: flex; align-items: center; gap: 4px;
  box-shadow: 0 12px 28px rgba(29, 27, 75, .3); z-index: 100; font-size: 12px; font-weight: 600;
}
.proto { position: fixed; inset: 0; z-index: 300; display: none; align-items: center; justify-content: center; padding: 24px; background: rgba(17, 16, 46, .62); backdrop-filter: blur(10px); }
.proto.open { display: flex; }
```

*(Para o CSS completo de ícones, animações de voz `@keyframes pulse/wave`, badges `PK/FK/UQ/CHECK` e tabelas `.tbl-r`, copie diretamente de `examples/blueprint-produto-prototipo.html`.)*

---

## 4. Script Completo: Pan, Zoom, Modo Fixo/Solto e Protótipo Navegável

Use exatamente este loop com amortecimento exponencial independente de FPS (otimizado para mouse e trackpad), trava do canvas enquanto o modal `.proto` estiver aberto e `jumpTo()` proporcional ao `targetZoom`:

```js
let zoom = 1, panX = 0, panY = 0;
let targetZoom = 1, targetPanX = 0, targetPanY = 0;
let isPanning = false, startX = 0, startY = 0;
let animId = null, lastTime = 0;
let isFixedMode = false;

const stage = document.getElementById("canvasStage");
const zoomLabel = document.getElementById("zoomLabel");
const protoEl = document.getElementById("proto");

function clampZoom(z) { return Math.min(2.5, Math.max(0.35, z)); }

function renderTransform() {
  stage.style.transform = `translate(${panX}px, ${panY}px) scale(${zoom})`;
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
      panX = targetPanX = Math.round(targetPanX);
      panY = targetPanY = Math.round(targetPanY);
      zoom = targetZoom;
      renderTransform(); animId = null; return;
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
function setZoom(next) { zoomAt(next); }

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
  if (isFixedMode) { el.scrollIntoView({ behavior: "smooth", block: "start" }); return; }
  const z = targetZoom;
  targetPanX = (window.innerWidth - stage.offsetWidth * z) / 2;
  targetPanY = -(el.offsetTop - 24) * z;
  startAnimation();
}

function toggleLayoutMode() {
  isFixedMode = !isFixedMode;
  document.body.classList.toggle("fixed-mode", isFixedMode);
  const btn = document.getElementById("modeBtn");
  if (btn) btn.textContent = isFixedMode ? "Solto" : "Fixo";
  if (!isFixedMode) fitScreen();
}

window.addEventListener("mousedown", (e) => {
  if (isFixedMode || (protoEl && protoEl.classList.contains("open"))) return;
  if (e.button !== 0 && e.button !== 1) return;
  if (e.button === 1) e.preventDefault();
  if (e.button === 0 && e.target.closest("button, a, input, textarea, select, .hot")) return;
  if (animId) { cancelAnimationFrame(animId); animId = null; }
  targetPanX = panX; targetPanY = panY; targetZoom = zoom;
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
function stopPan() { if (!isPanning) return; isPanning = false; stage.classList.remove("panning"); }
window.addEventListener("mouseup", stopPan);
window.addEventListener("blur", stopPan);

window.addEventListener("wheel", (e) => {
  if (isFixedMode || (protoEl && protoEl.classList.contains("open"))) return;
  e.preventDefault();
  const mult = e.deltaMode === 1 ? 16 : e.deltaMode === 2 ? window.innerHeight : 1;
  const dx = e.deltaX * mult;
  const dy = e.deltaY * mult;
  if (e.ctrlKey || e.metaKey) {
    zoomAt(targetZoom * Math.exp(-dy * 0.0022), e.clientX, e.clientY);
  } else if (e.shiftKey && dx === 0) {
    targetPanX -= dy; startAnimation();
  } else {
    targetPanX -= dx; targetPanY -= dy; startAnimation();
  }
}, { passive: false });

// Protótipo Navegável (SCREENS com estado vivo + Esc)
function openPrototype(step) {
  if (!protoEl) return;
  protoEl.classList.add("open");
  document.getElementById("protoCaption").textContent = CAPTIONS[step] || "";
  document.querySelectorAll(".proto-steps button").forEach((b) => {
    b.classList.toggle("active", b.dataset.p === String(step));
  });
  const body = document.getElementById("protoBody");
  body.innerHTML = SCREENS[step]();
  body.classList.remove("proto-fade");
  void body.offsetWidth;
  body.classList.add("proto-fade");
}
function closePrototype() { if (protoEl) protoEl.classList.remove("open"); }
window.addEventListener("keydown", (e) => { if (e.key === "Escape") closePrototype(); });

fitScreen();
```
