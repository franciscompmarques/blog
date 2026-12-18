---
title: "Olá, mundo!"
date: 2026-12-18T20:00:00+00:00
draft: false
tags: ["blogue", "começar"]
summary: "O primeiro artigo: como este blogue funciona e como escrever o próximo."
---

Este é o primeiro artigo do blogue. Serve de exemplo, por isso podes apagá-lo quando já tiveres os teus próprios textos.

## Como escrever um artigo novo

Cada artigo vive na sua própria pasta dentro de `content/posts/`. Para criar um novo, cria uma pasta e, lá dentro, um ficheiro `index.pt.md` (português) e, se quiseres, um `index.en.md` (inglês):

```
content/posts/o-meu-artigo/
├── index.pt.md
└── index.en.md
```

No topo de cada ficheiro vai o cabeçalho com os dados do artigo:

```yaml
---
title: "O título do artigo"
date: 2026-12-20
draft: false
tags: ["viagens", "fotografia"]
---
```

Depois do cabeçalho, escreve o texto em **Markdown**. Algumas regras úteis:

- `## Título` cria um título de secção
- `**texto**` fica em **negrito** e `*texto*` em *itálico*
- `[texto](https://endereco.pt)` cria uma ligação
- `![descrição](foto.jpg)` insere uma imagem (coloca o ficheiro na mesma pasta do artigo)

## Rascunhos

Enquanto estiveres a escrever, põe `draft: true`. O artigo não aparece no site até mudares para `draft: false`.

## Português e inglês

Os dois ficheiros do mesmo artigo ficam ligados automaticamente: no topo de cada um aparece uma ligação para a outra versão. Se um artigo só existir numa língua, simplesmente só aparece nessa.
