# Cardápio Digital — Demonstração (versão leve para o GitHub)

Demonstração pública da Brasa Burger, com cardápio, fotos reais, fundo translúcido, visualizador 3D e adicionais em quantidade.

## Por que esta versão é leve?

A versão anterior juntava todas as fotos dentro de um único `index.html` de 5,6 MB, e o GitHub recusou o envio (erro 413).
Aqui as fotos e o 3D ficam em arquivos separados, na pasta `assets/`. O maior arquivo tem 846 KB e o total é cerca de 2,1 MB — nenhum arquivo sozinho passa do limite.

## Como subir no GitHub (pelo site, sem comando)

1. Abra https://github.com/lagossabrina24-a11y/cardapio-digital
2. Clique em **Add file → Upload files**.
3. Arraste `index.html`, `README.md` e a pasta `assets/` inteira (com os 9 arquivos dentro).
4. Clique em **Commit changes**.
5. Para ativar o site: **Settings → Pages → Branch: main → Save**.
6. O link do GitHub Pages aparece na mesma tela em alguns minutos.

## O que tem aqui

- `index.html` (44 KB) — a demonstração completa, mesma interface do original, abas corrigidas
- `assets/` — 8 fotos dos produtos + `three.min.js` (o 3D)
- `README.md` — este arquivo

Versão de demonstração: não salva pedidos e não tem dashboard.
