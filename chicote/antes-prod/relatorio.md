# Chicotada · 52/100 (só portões; preencha a rubrica)

`http://127.0.0.1:3103/` · público `geral` · aparelho `medio`

## Portões medidos: 52.0/70

| Portão | Nota | Medida |
|---|---|---|
| ✓ `cta-360` | 8/8 | button.primary-btn.large "Começar meu diagnóstico" (detectado pelo texto (marque com data-cta="principal")) · topo 505px, base 561px, dobra 640px |
| ✓ `cta-desktop` | 2/2 | button.primary-btn.large "Começar meu diagnóstico" · base 685px, dobra 900px |
| ✓ `sem-rolagem-lateral` | 3/3 | nenhuma |
| ✗ `contraste` | 5.6/7 | 61/76 textos passam em 4.5:1 (texto grande: 3:1) · sobre imagem (conferir no print): 8 |
| ✓ `alvos` | 4/4 | 2/2 alvos no celular com ≥ 44px |
| ✗ `fonte` | 0/4 | 1/9 blocos de leitura com ≥ 16px · 40 textos abaixo de 13px |
| ✗ `lcp` | 0/5 | LCP 5.60 s no perfil lento (360px, CPU 4×, 4G ruim) · elemento: h1 |
| ✓ `cls` | 2/2 | CLS 0.000 |
| ✗ `peso` | 2/3 | 923 KB transferidos (orçamento 1200 KB) · JS 449 KB (orçamento 250 KB) |
| ✗ `seo` | 3.2/4 | ✓ lang="pt-BR" · ✓ title com 39 caracteres · ✓ description com 75 caracteres · ✓ 1 h1 · ✗ og:image faltando, viewport BLOQUEIA ZOOM |
| ✓ `movimento` | 2/2 | nada infinito com prefers-reduced-motion |
| ✓ `atmosfera` | 6/6 | 4/4 capítulos com camada visual (gradiente, luz, textura, foto) |
| ✗ `visual` | 3.7/5 | 0 fotos/vídeos + 2 efeitos (canvas, 3D, SVG) · tem visual na primeira tela · mínimo: 3 peças visuais, 1 na dobra |
| ✗ `tipografia` | 1.5/3 | h1 em "Manrope" (GENÉRICA: carregue uma fonte de título de verdade) · 75px a 1440 (mín. 56) · letter-spacing -0.065em (≤ −0,01) · entrelinha 0.98 (≤ 1,12) |
| ✗ `profundidade` | 3/5 | 4 elementos com sombra em camadas (mín. 3) · CTA CHAPADO: dê brilho interno, borda inferior e sombra |
| ✗ `eixo` | 3/4 | 1/1 cards e botões centralizados (ou à direita com texto à esquerda) · 1 cards · 1 com texto encostado à esquerda |
| ✓ `enxuto` | 3/3 | 3/3 capítulos dentro do orçamento (hero ≤ 35, seção ≤ 90 palavras) · jargão: nenhum |

### Onde corrigir

**contraste**
- span "OBJETIVO": 3.96:1 (mín. 4.5)
- span "DOR": 3.96:1 (mín. 4.5)
- span "DIREÇÃO": 3.96:1 (mín. 4.5)
- span "Um diagnóstico inicial para decisões mai": 3.62:1 (mín. 4.5)
- span "© Diagnóstico 360": 3.62:1 (mín. 4.5)
- span "OBJETIVO": 3.96:1 (mín. 4.5)
- span "DOR": 3.96:1 (mín. 4.5)
- span "DIREÇÃO": 3.96:1 (mín. 4.5)
- span "Um diagnóstico inicial para decisões mai": 3.62:1 (mín. 4.5)
- span "© Diagnóstico 360": 3.62:1 (mín. 4.5)

**fonte**
- small "DIAGNÓSTICO COMERCIAL": 9px (abaixo do mínimo absoluto 13px)
- div.eyebrow "CLAREZA SOBRE O PRÓXIMO PASSO": 10px (abaixo do mínimo absoluto 13px)
- p.lead-copy "Responda algumas perguntas sobre sua emp": 15px (texto de leitura abaixo de 16px)
- span.micro-copy "Leva aproximadamente 3–5 minutos": 11px (abaixo do mínimo absoluto 13px)
- span "Gratuito": 11px (abaixo do mínimo absoluto 13px)
- span "Feito para o seu momento": 11px (abaixo do mínimo absoluto 13px)
- span "Resultado imediato": 11px (abaixo do mínimo absoluto 13px)
- span.tiny-label "SUA LEITURA INICIAL": 9px (abaixo do mínimo absoluto 13px)
- span "DIAGNÓSTICO PERSONALIZADO": 11px (abaixo do mínimo absoluto 13px)
- p "Clareza transforma intenção em movimento": 11px (abaixo do mínimo absoluto 13px)
- p "Clareza transforma intenção em movimento": 11px (texto de leitura abaixo de 16px)
- span "Mapeie seu gargalo central": 10px (abaixo do mínimo absoluto 13px)

**visual**
- faltam peças visuais: baixe fotos (node scripts/pexels.mjs) ou desenhe com efeitos/ (pontos, maquete, holofote)

**eixo**
- div.insight-card.insight-main "SUA LEITURA INICIAL 01 DIAGNÓ: texto do card alinhado à esquerda

## Rubrica: pendente

Preencha `rubrica.json` (ver `referencias/10-pontuacao.md`) e rode de novo com `--rubrica`.

## Avisos (não pontuam, mas pesam na rubrica)
- sem dados estruturados JSON-LD (LocalBusiness, Product, FAQPage)
- sem link canonical
- CTA detectado pelo texto: marque o principal com data-cta="principal" para a medida ser exata

## Prints

- 360px: `360-dobra.png`, `360-inteira.png`
- 390px: `390-dobra.png`, `390-inteira.png`
- 1440px: `1440-dobra.png`, `1440-inteira.png`

**52/100. Continua chicoteando:** corrija primeiro o portão de maior peso que falhou.
