# Grãos da Serra — site

Nova versão do site da cafeteria Grãos da Serra (Vila Carmosina, São Paulo).

Site estático: basta abrir o `index.html` no navegador ou publicar a pasta em qualquer hospedagem estática (Vercel, Netlify, Cloudflare Pages).

## Estrutura

- `index.html` — página completa (HTML, CSS e JavaScript no mesmo arquivo)
- `assets/` — logo, fotos e vídeos do site
- `assets/graos/` — grãos de café recortados usados na animação da hero
- `assets/cardapio/` — páginas do cardápio em PNG (livro 3D) e o PDF original

## Destaques

- Hero com 2 abas automáticas (cafeteria + Café Especial 84+), troca ao passar o mouse para o lado
- Vapor, grãos caindo e luzes animados na cena do café especial
- Animações de rolagem com GSAP + ScrollTrigger (carregados do cdnjs)
- Cardápio com sacola de pedido enviada pelo WhatsApp
- Livro 3D do cardápio com folhas viradas pela rolagem
