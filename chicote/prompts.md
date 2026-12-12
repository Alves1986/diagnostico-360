# Prompts de imagem: diagnostico-360

Estilo do ensaio: painel de leitura sobre navy (#0b1220), luz azul/ciano, sem texto na imagem.
Tratamento de cor: navy + azul #2563eb + ciano #06b6d4.

## Vaga 1: og:image em PNG 1200×630 (WhatsApp/Instagram não renderizam SVG de forma confiável)
- **Onde:** `client/public/og.png`, referenciado em `client/index.html` (hoje aponta para o SVG desenhado em código, `client/public/og.svg`, reserva).
- **Prompt (inglês):** "Dark navy business diagnostic dashboard, glowing blue and cyan radar rings with an orbiting polygon chart on the right side, three ascending signal bars, deep navy background #0b1220, premium product landing style, empty dark space on the left for text, no text, no letters, no people, 1200x630 composition"
- **Proporção:** 1200×630 (1.91:1)
- **Reserva na página:** `client/public/og.svg` desenhado em código, já neste PR.
- **Depois de gerar:** salvar como `client/public/og.png` e trocar `/og.svg` por `/og.png` nas metas og/twitter.
