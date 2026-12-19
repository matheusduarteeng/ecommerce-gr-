# GR Sports — Loja de malhões

Site estático (HTML + imagens). Não precisa de build.

- `index.html` — página da loja (catálogo, carrinho e pedido via WhatsApp)
- `img/` — fotos dos malhões (m01.jpg … m84.jpg)

## Publicar no GitHub Pages
1. Suba esta pasta para um repositório.
2. Settings → Pages → Source: branch `main`, pasta `/ (root)`.
3. O site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Editar produtos
No `index.html`, procure `const P=[` — cada item tem `n` (nome), `c` (`est` ou `basic`), `s` (tamanhos) e `img`.
Preço: `PRECO=60`. WhatsApp: `WHATSAPP='5598989186785'`.
