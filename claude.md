# Oficina Rooftop Website - Development Guidelines

## Projeto

Criar um website premium para o bar **Oficina Rooftop**.

O objetivo é desenvolver uma experiência digital comparável aos melhores websites internacionais de restaurantes, bares e marcas premium.

O site não deve parecer apenas uma página institucional. Deve transmitir uma experiência sensorial:

- Bar industrial em container
- Drinks internacionais
- Gastronomia artesanal
- Ambiente noturno sofisticado
- Exclusividade
- Design cinematográfico

A identidade visual deve seguir:

## Direção visual

Paleta:

- Preto carvão: #111111
- Cinza metálico: #242424
- Cinza aço: #3A3A3A
- Vermelho carmesim: #8B0000
- Vermelho neon: #B11226
- Amarelo dourado da marca: #E8B923


Elementos visuais:

- Texturas metálicas
- Container industrial
- Luzes neon
- Sombras profundas
- Vidro
- Reflexos
- Madeira rústica
- Fotografia gastronômica premium


---

# Stack obrigatória

## Framework

Utilizar:

- Next.js (App Router)
- React
- TypeScript


Motivos:

- Melhor SEO
- Performance superior
- Renderização otimizada
- Estrutura escalável


---

# Estilização

## Tailwind CSS

Utilizar para:

- Sistema de design
- Responsividade
- Componentização rápida
- Controle visual preciso


Criar tokens personalizados:

- Cores da marca
- Espaçamentos
- Sombras
- Gradientes
- Tipografia


---

# Animações

## GSAP

Biblioteca principal de animações.

Utilizar para:

- Scroll animations
- Timeline de entrada
- Parallax
- Texto animado
- Transformações complexas
- Sequências cinematográficas


Plugins:

GSAP ScrollTrigger:

Funções:

- Animar elementos conforme o scroll
- Criar efeitos de pin
- Controlar timeline baseado na posição da página
- Criar storytelling visual


GSAP SplitText:

Usar para:

- Animação individual de palavras
- Entrada cinematográfica de títulos
- Efeitos premium em textos


---

## Framer Motion

Utilizar para:

- Microinterações
- Estados de componentes
- Hover animations
- Transições de página
- Menus animados


Exemplos:

- Botões reagindo ao mouse
- Cards de drinks
- Modal de menu
- Navegação


---

# Smooth Scroll

## Lenis

Implementar:

- Scroll suave
- Sensação premium
- Integração com GSAP ScrollTrigger


Objetivo:

O movimento da página deve parecer semelhante aos websites premiados de design.


---

# Imagens

## Next/Image

Obrigatório para:

- Otimização automática
- Lazy loading
- Melhor performance


Aplicar:

- Imagens WebP
- Loading blur
- Responsive sizes


---

# Vídeos

A hero section deve suportar:

- Vídeo fullscreen
- Autoplay
- Loop
- Muted
- Loading otimizado


Implementar:

- Overlay escuro
- Gradiente vermelho
- Controle de performance


---

# Componentes necessários


## Loading Screen

Criar:

Tela inicial antes do carregamento:

Elementos:

- Logo Oficina Rooftop
- Animação de entrada
- Efeito neon
- Transição para homepage


Funções:

- Preload dos assets principais
- Controle de carregamento
- Transição suave


---

# Hero Section


Criar:

Vídeo fullscreen com:

- Background dinâmico
- Texto sobreposto
- CTA principal
- Animações de entrada


CTA:

Exemplos:

"Conheça nosso cardápio"

"Reserve sua mesa"


---

# Seção Drinks


Criar uma experiência premium.


Funcionalidades:

- Cards interativos
- Hover 3D
- Fotos grandes
- Informações do drink
- Ingredientes
- Origem


Implementar:

- Tilt effect
- Parallax
- Transições suaves


---

# Seção Gastronomia


Criar apresentação dos lanches artesanais.


Elementos:

- Fotos grandes
- Descrição dos pratos
- Ingredientes
- Destaques


Criar sensação de:

Menu de restaurante Michelin.


---

# Seção Ambiente


Explorar:

- Container
- Arquitetura
- Rooftop
- Atmosfera noturna


Utilizar:

- Fotos em fullscreen
- Parallax
- Scroll storytelling


---

# Instagram Integration


Criar área:

"Experiência Oficina"


Possibilidades:

- Feed Instagram
- Vídeos verticais
- Galeria dinâmica


---

# Navegação


Criar:

Navbar premium:


Desktop:

- Logo
- Menu
- CTA


Mobile:

- Menu fullscreen
- Animação de abertura
- Navegação fluida


---

# Biblioteca de ícones

Utilizar:

Lucide React


Para:

- Ícones minimalistas
- Botões
- Redes sociais
- Navegação


---

# Tipografia


Utilizar:

Google Fonts


Combinação recomendada:

Título:

- Serif premium ou fonte editorial


Texto:

- Sans moderna


Objetivo:

Misturar:

Luxo + Industrial.


---

# Recursos avançados


Implementar:


## Cursor personalizado

Criar cursor customizado:

Estados:

- Normal
- Hover
- Links
- Imagens


---

## Efeitos visuais


Adicionar:

- Grain/noise overlay
- Glow
- Blur
- Gradientes
- Glassmorphism


Sem exagerar.


---

# Performance


Obrigatório:

- Lighthouse acima de 90
- Lazy loading
- Componentes reutilizáveis
- Código limpo
- SEO otimizado


Implementar:

Metadata:

- Title
- Description
- Open Graph
- Twitter Cards


---

# SEO


Criar:

Schema.org:

Restaurant


Informações:

- Nome
- Localização
- Horário
- Cardápio
- Redes sociais


---

# Estrutura de arquivos


Seguir:


src/

├── app/

├── components/

│   ├── animations/

│   ├── sections/

│   ├── ui/

│

├── hooks/

├── utils/

├── assets/


---

# Padrão de qualidade


O resultado final deve parecer um website criado por uma agência premium.

Evitar:

- Layout genérico
- Cards simples
- Animações básicas
- Templates comuns


Priorizar:

- Storytelling
- Imersão
- Movimento
- Identidade visual
- Experiência do usuário


O usuário deve sentir que está entrando no universo do Oficina Rooftop. Todos os CTAs devem possuir destaque visual em relação aos demais elementos da interface.

Cada CTA deve comunicar claramente a ação que será executada e, quando apropriado, direcionar o usuário para uma página externa ou outra rota do site.

CTAs principais:
- Fazer Reserva (link externo)
- Ver Cardápio (/cardapio)
- Como Chegar (Google Maps)
- Chamar no WhatsApp