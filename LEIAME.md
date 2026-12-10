# Modelo LaTeX: Monografia da Especialização em IA (PECE/Poli-USP)

Este projeto foi recriado a partir do PDF `TEMPLATE_MONOGRAFIA.pdf` do PECE. Ele reproduz o mesmo layout:
- capa, folha de rosto e ficha;
- sumário com "•";
- capítulos no estilo "CAPÍTULO 1";
- referências autor-data;
- apêndices e anexos.

## Como usar no Overleaf
1. Faça o upload do zip em **New Project > Upload Project**.
2. Em **Menu > Compiler**, escolha **LuaLaTeX**. O `latexmkrc` já pede isso.
3. Compile. O Overleaf já roda com `-shell-escape`, que o `minted` precisa.

## Como usar localmente
Rode `latexmk main.tex`. Você vai precisar de LuaLaTeX, Biber e das fontes Linux Libertine.

## Onde mexer
| Arquivo | O que tem |
|---|---|
| `main.tex` | **Dados do trabalho**: autor, título, orientador, ano, palavras-chave |
| `pretextual/` | Dedicatória, agradecimentos, epígrafe, resumo e abstract |
| `capitulos/` | Um arquivo por capítulo |
| `postextual/` | Apêndices (material seu) e anexos (material de terceiros) |
| `referencias.bib` | Referências. Use `\parencite[ver][10]{chave}` e `\textcite{chave}` |
| `figuras/` | Imagens |
| `pece-monografia.sty` | Layout. Em geral não precisa mexer |

## O que é diferente do PDF original
- **Figuras de exemplo**: foram trocadas por imagens genéricas. Coloque as suas na pasta `figuras/`.
- **Epígrafe**: o texto de exemplo foi trocado por um marcador. Coloque o seu trecho.
- **Ficha catalográfica**: é só uma simulação. A versão oficial é gerada pela Biblioteca da Poli. Quando tiver o PDF dela, troque `\imprimirficha` por `\includepdf{ficha.pdf}` e adicione `\usepackage{pdfpages}`.
- **Referências**: o modelo usa o estilo autor-data do biblatex, não a ABNT. Confirme com o orientador se esse estilo vale.
