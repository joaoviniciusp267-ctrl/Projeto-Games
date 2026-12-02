# VaporPlay — Portal de Games (HTML e CSS Básicos)

Site estático desenvolvido com **HTML5** e **CSS3 básico**, inspirado em portais de distribuição digital de jogos como a Steam, sem uso de JavaScript, frameworks, Flexbox, Grid, Box Model (`margin`/`padding`/`box-sizing`), media queries ou formulários.

## Autor
- **Aluno:** João Vinícius

## Estrutura do Projeto
- `index.html` — Página inicial com destaques, banner, ranking e navegação cruzada.
- `catalogo.html` — Catálogo completo com tabela principal (6 linhas x 5 colunas), capas clicáveis e listas de gêneros.
- `lancamentos.html` — Calendário de lançamentos, tabela com `colspan` e `rowspan` e contagem regressiva (`reversed`).
- `comunidade.html` — Torneios, guias da comunidade, tabela de campeonatos com bordas separadas (`border-spacing`) e listas aninhadas.
- `sobre.html` — Sobre o portal, especificações técnicas, links externos oficiais e créditos.
- `estilos.css` — Folha de estilo principal (tema escuro inspirado na Steam).
- `estilos-alternativos.css` — Folha de estilo alternativa (tema claro editorial) compatível com o mesmo HTML.
- `imagens/` — 14 imagens próprias nos formatos `.jpg`, `.png`, `.webp`, `.svg` e `.ico` (incluindo `favicon.ico` e `marcador-play.png`).

## Como aplicar o tema alternativo
Para visualizar o tema alternativo sem alterar o HTML da página, troque no `<head>` de qualquer arquivo HTML:
```html
<link rel="stylesheet" href="estilos.css">
```
por:
```html
<link rel="stylesheet" href="estilos-alternativos.css">
```