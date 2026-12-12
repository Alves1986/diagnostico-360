# Chicotada · 85.5/100

`http://127.0.0.1:3103/` · público `geral` · aparelho `medio`

## Portões medidos: 62.5/70

| Portão | Nota | Medida |
|---|---|---|
| ✓ `cta-360` | 8/8 | button.primary-btn.large "Começar meu diagnóstico" (data-cta=principal) · topo 513px, base 569px, dobra 640px |
| ✓ `cta-desktop` | 2/2 | button.primary-btn.large "Começar meu diagnóstico" · base 685px, dobra 900px |
| ✓ `sem-rolagem-lateral` | 3/3 | nenhuma |
| ✓ `contraste` | 7/7 | 76/76 textos passam em 4.5:1 (texto grande: 3:1) · sobre imagem (conferir no print): 8 |
| ✓ `alvos` | 4/4 | 2/2 alvos no celular com ≥ 44px |
| ✓ `fonte` | 4/4 | 9/9 blocos de leitura com ≥ 16px · 0 textos abaixo de 13px |
| ✗ `lcp` | 0/5 | LCP 5.15 s no perfil lento (360px, CPU 4×, 4G ruim) · elemento: h1 |
| ✓ `cls` | 2/2 | CLS 0.000 |
| ✗ `peso` | 2/3 | 925 KB transferidos (orçamento 1200 KB) · JS 450 KB (orçamento 250 KB) |
| ✓ `seo` | 4/4 | ✓ lang="pt-BR" · ✓ title com 39 caracteres · ✓ description com 75 caracteres · ✓ 1 h1 · ✓ og:image ok, viewport ok |
| ✓ `movimento` | 2/2 | nada infinito com prefers-reduced-motion |
| ✓ `atmosfera` | 6/6 | 4/4 capítulos com camada visual (gradiente, luz, textura, foto) |
| ✓ `visual` | 5/5 | 0 fotos/vídeos + 3 efeitos (canvas, 3D, SVG) · tem visual na primeira tela · mínimo: 3 peças visuais, 1 na dobra |
| ✗ `tipografia` | 1.5/3 | h1 em "Manrope" (GENÉRICA: carregue uma fonte de título de verdade) · 75px a 1440 (mín. 56) · letter-spacing -0.065em (≤ −0,01) · entrelinha 0.98 (≤ 1,12) |
| ✓ `profundidade` | 5/5 | 4 elementos com sombra em camadas (mín. 3) · CTA com relevo |
| ✓ `eixo` | 4/4 | 2/2 cards e botões centralizados (ou à direita com texto à esquerda) · 1 cards · conteúdo dos cards centralizado |
| ✓ `enxuto` | 3/3 | 3/3 capítulos dentro do orçamento (hero ≤ 35, seção ≤ 90 palavras) · jargão: nenhum |

## Rubrica: 23/30

| Item | Nota | Evidência |
|---|---|---|
| `nivel` | 3/6 | prints depois/360-dobra.png: h1 75px desktop apertado, card em órbita, atmosfera navy/azul; sem foto/moldura premium (produto, polish) — metade |
| `hero-frase` | 4/4 | h1 'O que está impedindo seu negócio de avançar?' — curta, pergunta do visitante, CTA 'Começar meu diagnóstico' na dobra 360px |
| `roteiro` | 3/3 | entrada -> 11 etapas -> resultado, função única por tela, CTA em cada etapa |
| `metafora` | 3/4 | painel em órbita + barras de sinal + radar SVG adicionado; score como leitura do instrumento — chicote/ficha.md |
| `composicao` | 2/3 | chicote/composicao.md + medidas (geral/medio); eixo 4/4 medido |
| `costuras` | 2/3 | atmosfera 6/6 existente, topbar e rodapé do fluxo mantidos com alvos 44px |
| `copy` | 2/2 | copy existente intacta, nada inventado, botões dizem a ação |
| `publico` | 2/2 | zoom liberado, inputs 16px, contraste 76/76, alvo 44px, reduced-motion existente — relatorio depois |
| `imagem` | 2/3 | og.svg + favicon.svg em código, radar SVG na primeira tela; prompt PNG em chicote/prompts.md |

## Avisos (não pontuam, mas pesam na rubrica)
- sem dados estruturados JSON-LD (LocalBusiness, Product, FAQPage)
- sem link canonical

## Prints

- 360px: `360-dobra.png`, `360-inteira.png`
- 390px: `390-dobra.png`, `390-inteira.png`
- 1440px: `1440-dobra.png`, `1440-inteira.png`

**85.5/100. Continua chicoteando:** corrija primeiro o portão de maior peso que falhou.
