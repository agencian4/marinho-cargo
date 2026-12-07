# Marinho Cargo · Site institucional

Site estático (HTML, CSS e JS puros), sem etapa de build.

## Estrutura
- `index.html` — página única com navegação por rotas (`#/`, `#/cargas`, `#/rotas`, `#/sobre`, `#/agregado`, `#/cotacao`)
- `assets/img/` — imagens (as fotos de banco estão marcadas no site com a etiqueta "trocar")
- `assets/js/` — GSAP, ScrollTrigger e Lenis

## Publicar na Vercel
1. Suba esta pasta para um repositório no GitHub.
2. Na Vercel: **Add New → Project → Import** o repositório.
3. Framework Preset: **Other**. Build Command: vazio. Output Directory: `./`.
4. Deploy.

## Antes de ir ao ar

- Trocar fotos de banco pelas fotos reais da frota e da família Marinho.
- Incluir RNTRC e endereço completo no rodapé, se desejado.
- Formulários enviam para comercial@marinhocargo.com via FormSubmit. No primeiro envio, chega um e-mail de ativação nessa caixa: clique em "Activate Form" uma única vez.
