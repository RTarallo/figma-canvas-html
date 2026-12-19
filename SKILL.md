---
name: figma-canvas-html
description: Gera artefatos HTML interativos no formato de canvas livre estilo Figma (mundo 2D com grid pontilhado, pan em todas as direções, zoom exponencial suave em direção ao cursor, painel de navegação fixo, diagramas SVG, fluxos contados em telas e protótipo navegável em qualquer dispositivo) com múltiplos Design Systems (light, dark e editoriais). Use quando o usuário pedir um artefato HTML visual, blueprint, diagrama, fluxo, mockup de telas, protótipo clicável ou canvas interativo.
---

# Figma Canvas HTML

Use este padrão sempre que criar um artefato HTML visual e interativo (arquiteturas, fluxos, blueprints, mapas de sistema ou mockups) em um único arquivo `.html` 100% offline/portável (`file://`).

**O canvas é um mundo 2D livre, não uma página.** Nada de coluna fixa centralizada com seções empilhadas: cada bloco (capa, telas, fluxos, diagramas, notas) é posicionado no espaço e o usuário navega por pan, zoom e um painel fixo de navegação.

> **Ponto de partida obrigatório:** copie `templates/canvas-base.html` (motor do mundo livre + frame de dispositivo + fluxos em tela + protótipo navegável + ícones inline), troque os tokens pelos do tema e substitua o conteúdo de exemplo.
>
> **Referências completas:** `examples/blueprint-produto-prototipo.html` (blueprint de produto e arquitetura com modal de protótipo), `examples/prototipo-navegavel.html` (protótipo navegável em device `browser` com seletor de dispositivo) e `examples/fluxo-simples.html` (fluxo enxuto).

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

Evite criar diagramas com cards genéricos iguais (`h3 + p`) ligados por `<svg>` soltos. Siga estas regras estruturais:

0. **Mundo 2D livre (`#canvasStage`):**
   - Filhos diretos do mundo são blocos absolutos com `left`/`top` em px. Distribua no espaço (capa no canto, jornada de telas, fluxos à direita, modelo/regras abaixo), sem largura fixa de página.
   - Blocos com `data-col="a|b|…"` empilham na mesma coluna pela altura real medida (a coluna começa no `top` do primeiro item). Use para listas de boards de altura variável.
   - `data-nav="Rótulo"` coloca o bloco no painel fixo `#canvasNav` (montado sozinho). `data-group="id1 id2"` faz o botão enquadrar um grupo.
   - Setas entre blocos distantes: desenhe numa função `drawLinks()` com `rectOf()` (coordenadas do mundo). O motor chama `drawLinks` depois do layout. Dentro de um bloco, continue usando `.conn` no grid (pilar 1).
   - Modo **Fixo** = leitura com rolagem nativa (100%, texto selecionável). Atalhos: `⌘/Ctrl+0` e `Shift+1` encaixam, clique do meio move.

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
5. **Protótipo navegável com estado vivo:** dois formatos, escolha um por artefato (ambos usam `#proto`, que o motor respeita via `protoOpen()`):
   - **Modal de etapas (`.proto`):** os `.hot` das telas e o botão `▶ Protótipo` abrem um player modal com `SCREENS`, estado real e barra `.proto-steps`. Bom para demonstrar um roteiro fixo (ver `examples/blueprint-produto-prototipo.html`).
   - **Aba navegável (`#proto` em tela cheia):** app clicável de verdade, com navegação livre e estado persistente. Ver seção 6.
6. **Nitidez vetorial em qualquer zoom (proibido borrar texto):**
   - Nunca use `will-change: transform` em `.canvas-stage`, `translate3d(...)` na função `renderTransform()` ou `backdrop-filter: blur(...)` em `.frame` / `.diagram-frame` dentro do canvas escalado (isso congela a camada em bitmap e embaça o texto ao dar zoom). Use sempre `translate(${panX}px, ${panY}px) scale(${zoom})` 2D e arredonde `panX`/`panY` com `Math.round` ao assentar a animação (`settled`).
7. **Blindagem de ícones e bolinhas numeradas (`.ico`, `.bp-step-num`):**
   - Nunca escreva seletores genéricos como `.bp-step-head span` ou `.flow-title span` dentro de containers que possuem `<span class="bp-step-num">` ou `<span class="ico">`: um seletor de tag sobrescreve `display: inline-flex` e `color` e joga o número/ícone para fora da bolinha. Use sempre seletores diretos (ex.: `.bp-step-head > div > span`, `.flow-title > div > span`) e mantenha `line-height: 1; flex-shrink: 0;` nos badges.

---

## 3. CSS Base dos Componentes

> O CSS do mundo livre (`.canvas-stage` absoluto, `.canvas-nav`, `.frame-label`, `.link-lbl`, modo Fixo) e o motor JS estão completos em `templates/canvas-base.html`. O bloco abaixo resume os componentes do documento.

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
/* Mundo livre: o stage é absoluto e cada filho direto também (left/top em px) */
.canvas-stage { position: absolute; left: 0; top: 0; transform-origin: 0 0; cursor: grab; user-select: none; }
.canvas-stage.panning { cursor: grabbing; }
.canvas-stage > * { position: absolute; }
body.fixed-mode { overflow: auto; height: auto; }
body.fixed-mode .canvas-stage { transform: none !important; left: 250px; top: 24px; cursor: default; user-select: text; }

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

## 4. Motor do canvas (copie do template)

Copie o bloco `/* ---------- Canvas livre 2D ---------- */` do `<script>` de `templates/canvas-base.html` sem alterar. Ele entrega:

| Função | O que faz |
|---|---|
| `fitScreen()` / `fitAll()` | Enquadra todo o mundo, descontando o painel de navegação |
| `jumpTo(id)` / `jumpToGroup([ids])` | Enquadra um bloco ou grupo nos dois eixos |
| `setZoom(z)` / `resetCanvas()` | Zoom pelo centro / volta a 100% |
| `toggleLayoutMode()` | Alterna Solto ↔ Fixo (botão `#modeBtn`) |
| `rectOf(el)` / `worldBounds()` | Coordenadas no mundo, independentes do zoom |
| `layoutWorld()` / `buildNav()` | Empilha `[data-col]` / monta o painel por `[data-nav]` |
| `goTo(z, x, y, snap)` | Câmera; `snap=true` sem animação |

Comportamento: amortecimento exponencial independente de FPS, zoom em direção ao cursor (`Ctrl/Cmd + scroll` ou pinça), scroll move, `Shift + scroll` move na horizontal, clique do meio move, `Esc` chama `closePrototype()` se existir. Inicialização no `load`: `buildNav → layoutWorld → drawLinks → fitScreen(true)`. Não re-enquadre no `resize`.

Ordem do `<script>`: ícones → helpers de frame → conteúdo (`renderJourney()`, `renderFlows()`) → protótipo → motor. O DOM dos blocos precisa existir antes do `load`.

---

## 5. Frame de dispositivo (`.device[data-device]`)

**Escolha o frame conforme o pedido do usuário**: app mobile → `phone`; app de tablet → `tablet`; site, SaaS, painel admin, backoffice → `browser`; app nativo de computador → `desktop`; relógio → `watch`; componente solto, e-mail, widget → `none`. Se não estiver claro, infira pelo produto descrito ou pergunte. Celular é só um caso, não o padrão.

| `data-device` | Tamanho no canvas | Cromo | Navegação | Camada (sheet/modal) |
|---|---|---|---|---|
| `phone` | 280 × 580 | statusbar + homebar | tabbar inferior | sheet de baixo |
| `tablet` | 560 × 720 | statusbar + homebar | tabbar inferior | sheet de baixo |
| `browser` | 880 × 540 | barra com semáforo + endereço | sidebar | modal central |
| `desktop` | 880 × 540 | barra de título | sidebar | modal central |
| `watch` | 200 × 236 | moldura redonda | nenhuma | — |
| `none` | 360 × livre | borda simples | nenhuma | — |

- Gere tudo com `frame(device, corpo, { nav: { items: [[rótulo, ícone], …], on, act? }, overlay, url, title, brand, size })` e `layer(device, corpo)` (sheet no mobile, modal no web). As medidas vêm de `DEVICES` e viram `--dw/--dh` no elemento; não fixe larguras no CSS dos passos.
- Telas de produto usam os tokens `--ui-*` (escuro por padrão), separadas visualmente do documento (pilar 3). `.phone` existe só como alias de compatibilidade.
- Escreva as telas como funções que recebem o device (`SCREEN.lista(dv, estado)`): o mesmo conteúdo serve para celular, tablet ou web.

---

## 6. Fluxos em tela (`.flowb`)

Prefira contar fluxos de produto como **tira de telas** em vez de caixas e setas: cada passo mostra o frame no estado real daquele momento.

- **Estrutura:** `.flowb` (board) → `.fh` (id + título + regra) → `.fg` (objetivo em 1 frase) → `.strip` com `.step` (número `.step-n`, frame, legenda `.cap` com título, explicação e `.rref`) intercalado por `.farrow` (seta com a ação em pílula).
- **Toque destacado:** marque o elemento acionado no passo com a classe `tap` (contorno azul `--tap`). Um toque por passo.
- **Dados:** `renderFlows(flows, anchorId)` com `{ id, col, left, top, nav, title, goal, rule?, device, steps: [{ s: (dv) => html, t, d, a?, r?, device? }] }`. O `device` é obrigatório no fluxo e pode ser sobrescrito por passo; a largura de cada passo e a altura da seta vêm do device.
- Fluxos longos (> 6 passos): quebre em dois boards. Coloque os fluxos numa coluna `data-col` para empilharem pela altura.
- Legenda explica a regra e o porquê, não descreve a tela ("o Salvar só liga com título", não "tela com botão verde").

---

## 7. Protótipo navegável (aba `▶ Protótipo`)

Use quando o usuário quiser **simular o produto** (clicar, preencher, ver o estado mudar), não só ver telas.

- **Estrutura:** abas fixas `.view-tabs` (Canvas | ▶ Protótipo) fora do mundo; overlay `#proto` com painel lateral `.proto-side` (controles de simulação: avançar dia, carregar exemplo, zerar, seletor de dispositivo, lista "o que testar") e o frame `#protoDevice`. `#prototipo` no hash abre direto; `Esc` ou a aba Canvas volta (`closePrototype()`).
- **Estado:** um objeto `st` único, salvo em `localStorage` dentro de `try/catch` (o arquivo pode rodar num iframe sem storage). Chave própria por artefato.
- **Render:** `render()` refaz o frame inteiro a partir do estado. Eventos por delegação em `[data-act]` (ações) e `[data-ctl]` (painel). Navegação via `nav.act` no `frame()`: tabbar no mobile, sidebar no web.
- **Digitação:** no evento `input`, atualize o estado e apenas o `#liveBtn` (botão que depende do campo). Não re-renderize enquanto o usuário digita, senão o foco se perde.
- **Feedback:** toast com "Desfazer" por 5 s para ações destrutivas ou de criação; botões desabilitados (`.off`) até o formulário ser válido.
- **Regras do domínio:** replique só o necessário em JS puro e avise no painel que o protótipo segue as regras propostas.
- **Dados:** sempre ilustrativos e fictícios. Nunca use dados pessoais, de saúde ou de clientes reais.

---

## 8. Ícones

- Use **Lucide inline** por padrão (ou o icon set do Design System escolhido, se houver): objeto `ICONS` com o conteúdo interno de cada SVG + `ic(nome, classes)` que gera `<svg … stroke="currentColor" aria-hidden="true">`. Sem CDN: o arquivo precisa funcionar offline. Inclua só os ícones usados e mantenha o comentário de licença (Lucide, ISC).
- Ícone sempre acompanha rótulo visível ou `aria-label`. Na navegação (tabbar e sidebar), ícone + texto, nunca só o ícone.
- Nada de emoji como ícone de UI.

---

## 9. Checklist antes de entregar

- [ ] Abre via `file://` sem rede; sem erros no console.
- [ ] `Fit` enquadra tudo; nenhum bloco sobreposto; textos não cortados.
- [ ] Nenhum `translate3d(`, `will-change:` ou `backdrop-filter` dentro do mundo escalado.
- [ ] Device de cada tela e fluxo condiz com o produto pedido.
- [ ] Protótipo: `#prototipo` abre direto, `Esc` volta, digitar não perde foco, recarregar mantém o estado.
- [ ] Dados ilustrativos rotulados; nenhum dado pessoal real.
