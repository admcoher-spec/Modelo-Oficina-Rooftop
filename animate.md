# 🎬 animations.md | Oficina Rooftop
> **Conceito:** "The Industrial Cocktail Experience"
> **Vibe:** Cinematográfico, Industrial, Premium, Mecânico, Sofisticado.
> **Referência Visual:** Ferrari + Container Industrial + Cocktail Bar Europeu.

---

## 1. 🛠️ Stack de Animações e Ferramentas

Para atingir a fluidez e o peso visual necessários, utilizaremos a seguinte combinação:

*   **Orquestração de Scroll & Timelines:** `GSAP` + `ScrollTrigger` (Para pinning, parallax e sequências complexas).
*   **Animações de Componentes & Micro-interações:** `Framer Motion` (Para mounts, hovers, transições de estado no React).
*   **Smooth Scroll (Inércia):** `Lenis` (Antigo @studio-freight/lenis) para dar a sensação de "peso" e fluidez premium.
*   **3D e Tilt (Cards de Drinks):** `React Three Fiber` (ou `vanilla-tilt.js` / `framer-motion 3D` para soluções mais leves).
*   **Otimização de Mídia:** `next/image` (WebP/AVIF), `HTML5 Video` (Cloudflare Stream/Vimeo) com `preload="metadata"`.

---

## 2. 🎯 Diretrizes Globais

### 2.1. Custom Cursor (O "Olho" da Oficina)
O cursor padrão do sistema será ocultado (`cursor: none`).
*   **Estado Padrão:** Um círculo minimalista (`○`) com o texto "OFICINA" em fonte sans-serif minúscula ao lado ou dentro.
*   **Estado Hover (Botões/Links):** O círculo expande, o texto muda para "ABRIR MENU" ou "EXPLORAR", e o fundo do cursor usa `mix-blend-mode: difference` para inverter as cores do fundo (garantindo contraste no metal escuro e no neon).
*   **Transição:** Usar `Framer Motion` com `layoutId` ou `spring` physics para o cursor deslizar suavemente entre os estados, sem ser linear.

### 2.2. Lenis Smooth Scroll
*   **Configuração:** `lerp: 0.08`, `duration: 1.2`.
*   **Sensação:** O scroll não deve ser "elástico" demais. Deve ter a inércia pesada de uma porta de cofre ou maquinaria industrial.

### 2.3. Paleta de Cores nas Animações
*   **Glows/Neons:** Usar `#B11226` (Vermelho Neon) com `box-shadow` e `filter: blur()` para efeitos de luz pulsando.
*   **Destaques:** `#E8B923` (Amarelo Oficina) usado apenas em micro-interações (ex: underline de links, bordas de cards no hover).

---

## 3. 🎞️ Breakdown de Seções e Timelines

### 🟢 01. Preloader (A Ignição)
*O site não "carrega", ele "liga".*
*   **Visual:** Tela `#111111` (Preto Carvão).
*   **Ação (GSAP Timeline):**
    1.  Logo "Oficina Rooftop" surge no centro com efeito de *flicker* (piscar) de neon, simulando uma placa antiga ligando.
    2.  *SFX (Opcional):* Som de gás, faísca ou líquido sendo misturado.
    3.  Fumaça sutil (CSS/Canvas) sobe atrás da logo.
    4.  **A Revelação:** A logo dá um leve *scale up* (1.0 -> 1.1), o `blur` vai de 10px para 0px, e a tela "rasga" ou "abre" (clip-path ou scale Y) revelando a Hero Section.

### 🟢 02. Hero Section (A Linha de Montagem)
*   **Background:** Vídeo em loop (muted, playsInline) com drinks, fogo e gelo.
*   **Overlay:** Gradiente fixo `linear-gradient(rgba(120,0,20,.55), rgba(0,0,0,.8))`.
*   **Animação de Texto (Framer Motion + GSAP):**
    *   "OFICINA ROOFTOP" não apenas aparece. As letras sobem de baixo para cima usando `overflow: hidden` nos wrappers (Mask Reveal).
    *   Stagger (atraso sequencial) de `0.05s` entre as letras.
    *   O botão "Conheça o cardápio" pulsa sutilmente com uma borda `#E8B923` (Amarelo).

### 🟢 03. Nossa Oficina (O Processo)
*   **Conceito:** A câmera "entra" em um container.
*   **ScrollTrigger (Pin):** A seção é fixada na tela.
*   **Ação:** Conforme o usuário rola o mouse, as portas do container se abrem (CSS 3D transform ou SVG morph).
*   **Elementos:** Ferramentas, garrafas de destilados e copos de cristal voam para suas posições na tela (como se estivessem sendo organizados em uma bancada) usando `GSAP.fromTo` com `ease: "power3.out"`.

### 🟢 04. Drinks Internacionais (O Laboratório)
*   **Layout:** Horizontal Scroll simulado via `GSAP ScrollTrigger` (o usuário rola para baixo, mas a tela desliza para o lado).
*   **Cards 3D:**
    *   **Estado Normal:** Foto macro e escura do drink (ex: Negroni).
    *   **Hover (Framer Motion):** O card faz um *Tilt 3D* (acompanha o mouse). A imagem escurece e dá um *fade* para a tipografia: "NEGRONI", ingredientes e origem.
    *   **Detalhe:** Uma linha fina `#8B0000` (Carmesim) contorna o card no hover.

### 🟢 05. Lanches Artesanais (O Combustível)
*   **Conceito:** Foco total na textura e apetite.
*   **Animação de Zoom (Parallax):**
    *   A foto do "Oficia Burger" ocupa 80% da tela.
    *   Ao scrollar, a imagem não apenas sobe; ela sofre um `scale` de `1.0` até `1.3`, criando a sensação de que a câmera está dando um zoom macro na comida.
    *   O texto descritivo ("Blend artesanal...") fica fixo ao lado, com as palavras aparecendo uma a uma (Word-by-word reveal).

### 🟢 06. O Container (A Arquitetura)
*   **Background:** Textura de metal + Noise + Gradiente vermelho.
*   **Parallax Multi-camada:**
    *   Camada 1 (Textura Metal): Move a 0.5x da velocidade do scroll.
    *   Camada 2 (Luzes/Neon): Move a 0.2x.
    *   Camada 3 (Conteúdo/Texto): Move a 1.0x (velocidade normal).
*   Isso cria uma profundidade absurda, fazendo o usuário sentir que está olhando para dentro de um túnel de container.

### 🟢 07. Instagram Experience & Footer
*   **Instagram:** Carrossel vertical estilo TikTok/Reels. *Snap scroll* (CSS `scroll-snap-type: y mandatory`) para que cada vídeo pare exatamente no centro.
*   **Footer:**
    *   Fade-in suave.
    *   A logo amarela (`#E8B923`) brilha no fundo preto (`#111111`).
    *   Links de contato com underline que cresce da esquerda para a direita no hover.

---

## 4. ⚠️ Regras de Performance e Acessibilidade

1.  **`prefers-reduced-motion`:**
    *   **Obrigatório.** Se o usuário tiver essa configuração no SO, *todas* as animações de scroll, parallax e 3D devem ser desativadas. O site deve entregar uma experiência estática, mas ainda assim visualmente linda.
    *   *Implementação:* Usar o hook `useReducedMotion()` do Framer Motion e condicionar os `ScrollTrigger` do GSAP.
2.  **Otimização de Vídeo:**
    *   Vídeos da Hero e Instagram devem ser entregues via Cloudflare Stream ou Vimeo (para adaptive bitrate).
    *   Se forem vídeos locais (curtos), usar formato `.mp4` (H.265/HEVC) e `.webm`, sempre com `preload="metadata"` e `poster` (imagem WebP) para a primeira frame.
3.  **GPU Acceleration:**
    *   Forçar aceleração de hardware em elementos animados usando `will-change: transform, opacity` (remover após a animação terminar para não comer memória).
    *   Usar apenas `transform` e `opacity` nas animações do GSAP/Framer. Evitar animar `width`, `height`, `top`, `left`.
4.  **Imagens:**
    *   Usar estritamente o componente `<Image />` do Next.js.
    *   Configurar `placeholder="blur"` com um blurhash de cor escura (ex: `#242424`) para evitar o "flash" branco durante o carregamento.

---

## 5. 💡 Notas para o Dev / Design Handoff

*   **Tipografia nas Animações:** A fonte principal (ex: uma Sans-serif geométrica ou Industrial) deve ter *kerning* (espaçamento entre letras) animado. No hover dos menus, o `letter-spacing` pode abrir levemente.
*   **Som (Opcional mas recomendado):** Adicionar um *audio context* que toca um som metálico sutil (tipo uma porta de container fechando ou gelo no copo) quando o preloader termina e a Hero é revelada. (Lembrar de só ativar após o primeiro clique do usuário devido às políticas de autoplay dos browsers).
*   **Mobile First nas Animações:** O 3D Tilt e o Horizontal Scroll complexo devem ter *fallbacks* para mobile. No celular, o horizontal scroll vira um carrossel de swipe nativo, e o 3D tilt vira apenas um leve fade/scale para não drenar a bateria e travar o Safari.