# CLAUDE.md

Site de artigos de Carlos Hernane de Oliveira, publicado com GitHub Pages a partir de `docs/`.

## Como gerar
`python build/build.py && python build/home.py` regenera o site em `docs/`.
- Fontes dos artigos em `src/`; cada artigo costuma ter a sua branch (ex.: `artigo-09-ciencia-comportamental`).

## Cuidados
- O repositório é público. Rascunhos, manuscritos, questionários e planilhas de pesquisa na raiz ficam fora do Git até a decisão de publicá-los.
- Arquivos temporários do Word (`~$*`) não vão para o Git.

## Sincronização casa ⇄ trabalho

Este projeto é usado em dois computadores. O GitHub é a fonte da verdade.
- Ao começar: `git pull` antes de qualquer alteração.
- Ao terminar: commit e `git push`, para o outro computador receber.
- Se o `pull` trouxer conflito, resolva antes de continuar; nunca sobrescreva o trabalho do outro computador.
