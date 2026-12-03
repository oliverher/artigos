# CLAUDE.md

Site de artigos de Carlos Hernane de Oliveira, publicado com GitHub Pages a partir de `docs/`.

## Como gerar
`python build/build.py && python build/home.py` regenera o site em `docs/`.
- Fontes dos artigos em `src/`; cada artigo costuma ter a sua branch (ex.: `artigo-09-ciencia-comportamental`).

## Cuidados
- O repositório é público. Rascunhos, manuscritos, questionários e planilhas de pesquisa ficam fora do Git.
  Eles são guardados no Google Drive, pasta "Projetos - Documentos / site-artigos - Pesquisa IA Servidores":
  https://drive.google.com/drive/folders/16Gnv9rzcp-g4A1VCO-x81oHQDm5vaqir
  Ao criar ou alterar um desses documentos, envie a nova versão para essa pasta (conector do Google Drive).
- Arquivos temporários do Word (`~$*`) não vão para o Git.

## Sincronização casa ⇄ trabalho

Este projeto é usado em dois computadores. O GitHub é a fonte da verdade.
- Ao começar: `git pull` antes de qualquer alteração.
- Ao terminar: commit e `git push`, para o outro computador receber.
- Se o `pull` trouxer conflito, resolva antes de continuar; nunca sobrescreva o trabalho do outro computador.
