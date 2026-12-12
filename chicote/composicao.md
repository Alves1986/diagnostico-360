# Composição: diagnostico-360 (polish, estrutura existente preservada)

- Entrada 360px: h1 forte existente mantido; CTA 56px dentro da dobra (medido base 569px/640px); visual em órbita abaixo.
- Corpo de leitura ≥16px, rótulos ≥13px, inputs 16px (sem zoom automático no iOS), alvo ≥44px, zoom do usuário liberado.
- Fluxo: opções 16px/56px, botões voltar/fechar/texto ≥44px; resultado com leitura 16px.
- Atmosfera e profundidade existentes preservadas; CTA ganhou relevo; card principal centralizado.
- Limite declarado: LCP/peso do bundle (JS ~450KB + HTML inline do runtime Manus) fora do escopo de polish — portões `lcp`/`peso` não fecham sem code-splitting.
