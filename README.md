# VaporPlay — Portal de Games e Ofertas Digitais

- **Aluno:** João Vinícius Pinheiro Do Nascimento
- **Curso:** Técnico em Desenvolvimento de Sistemas (IFPI — Campus Teresina Centro)
- **Disciplina:** Programação para a Web Front-End / Introdução às Aplicações Web (IAW)
- **Professor:** Ely Miranda
- **Site publicado (GitHub Pages):** https://seu-usuario.github.io/vaporplay-portal/

## Descrição do Projeto

Portal de distribuição digital de jogos para PC e consoles desenvolvido exclusivamente com HTML e CSS básicos, sem uso de JavaScript ou frameworks externos. O repositório inclui duas folhas de estilo externas (`estilos.css` como tema escuro principal ativo e `estilos-alternativos.css` como variação visual clara) aplicadas ao mesmo HTML.

## Páginas Desenvolvidas

1. `index.html`: Página inicial com apresentação do portal, banner clicável, ranking dos cinco jogos mais jogados da semana e links diretos para seções internas de outras páginas.

2. `catalogo.html`: Listagem completa de seis jogos com capas locais, notas da comunidade e preços, além de galeria indie com duas capas e lista aninhada de gêneros e subgêneros.

3. `lancamentos.html`: Calendário trimestral de estreias com tabela que usa `colspan` e `rowspan`, destaque do mês e contagem regressiva com lista ordenada invertida (`reversed`).

4. `comunidade.html`: Copa VaporPlay 2026 com tabela de etapas de bordas separadas (`border-spacing`), miniaturas clicáveis, guias de participação com numeração personalizada (`start`) e links cruzados.

5. `sobre.html`: Informações institucionais do projeto, especificações técnicas, referências externas com abertura em nova aba e explicação da folha de estilo alternativa.

## Utilização de Inteligência Artificial

- **Ferramenta utilizada:** Lovable.

- **Situações em que a IA auxiliou:**

  1. Planejamento da arquitetura das cinco páginas e distribuição dos requisitos técnicos do projeto entre catálogo, lançamentos, comunidade e sobre.

  2. Estruturação inicial do código HTML semântico e das duas folhas de estilo (`estilos.css` e `estilos-alternativos.css`) respeitando apenas CSS básico.

  3. Geração das ilustrações de capa e do banner promocional na pasta `imagens/`, e organização das tabelas comparativas com `colspan`, `rowspan` e listas aninhadas/invertidas.

- **Revisão e adaptação pelo aluno:** Ajuste dos caminhos relativos das imagens locais na pasta `imagens/`, conferência de todos os links cruzados entre páginas, verificação do tema alternativo e validação visual no navegador antes da publicação no GitHub Pages.

## Referências

- Material didático da disciplina de HTML e CSS — Prof. Ely Miranda (IFPI).
- MDN Web Docs (HTML e CSS).
- Fontes tipográficas *Orbitron* e *Source Sans 3* via Google Fonts no tema principal, e *Cinzel* e *Merriweather* no tema alternativo.

## Como aplicar o tema alternativo

Para visualizar o tema alternativo sem alterar o HTML da página, troque no `<head>` de qualquer arquivo HTML:

```html
<link rel="stylesheet" href="estilos.css">
```

por:

```html
<link rel="stylesheet" href="estilos-alternativos.css">
```
