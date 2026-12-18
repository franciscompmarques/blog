# Instruções para agentes de IA (Codex, etc.)

Este é um blogue pessoal feito com **Hugo** (versão extended) e o tema **Congo**, bilingue: **português (língua principal)** e **inglês**. É publicado de graça no GitHub Pages. O dono do blogue é iniciante: explica o que fizeste em linguagem simples e evita jargão.

## Regras importantes

- **Não edites `themes/congo/`.** Personalizações vão para `config/`, `layouts/`, `assets/` ou `static/`.
- **Bilingue por defeito.** Cada página ou artigo tem um ficheiro `index.pt.md` e outro `index.en.md` na mesma pasta. Quando criares ou alterares conteúdo numa língua, faz o mesmo na outra, ou pergunta antes se só queres uma das versões.
- **Não inventes dados pessoais** (nome, email, redes sociais, factos sobre a pessoa). Pergunta ao dono ou deixa o texto de exemplo.
- **Nunca faças `git push`, nem alteres definições do GitHub, sem pedir confirmação.**
- Escreve em português europeu (pt-PT) nos ficheiros `.pt.md`.

## Estrutura

```
config/_default/
  hugo.toml                  configuração geral
  languages.pt.toml / .en.toml   título do blogue, nome do autor, ligações sociais
  menus.pt.toml / .en.toml       menu do cabeçalho
  params.toml                cores e opções visuais (colorScheme, layout da página inicial)
content/
  posts/<nome-do-artigo>/index.pt.md e index.en.md
  about/index.pt.md e index.en.md      página "Sobre"
assets/css/custom.css        ajustes visuais (opcional)
static/                      ficheiros copiados tal e qual (favicon.svg, etc.)
.github/workflows/publicar.yml   publicação automática (não mexer sem necessidade)
```

## Criar um artigo novo

1. Cria `content/posts/<slug>/` (slug em minúsculas, sem acentos, com hífenes).
2. Cria `index.pt.md` e `index.en.md` com este cabeçalho:

```yaml
---
title: "Título do artigo"
date: AAAA-MM-DD
draft: false
tags: ["etiqueta1", "etiqueta2"]
summary: "Uma frase que aparece na lista de artigos."
---
```

3. Escreve o texto em Markdown, com títulos `##`. Imagens ficam na mesma pasta do artigo e usam-se com `![descrição](ficheiro.jpg)`.
4. Usa `draft: true` para rascunhos (não aparecem no site).
5. Usa as mesmas etiquetas, traduzidas, nas duas versões.

## Verificar o trabalho

- Pré-visualizar: `hugo server` (abre em http://localhost:1313).
- Confirmar que compila sem erros nem avisos: `hugo --gc --minify` (a pasta `public/` é gerada e não vai para o git).
- Depois de alterações, confirma que as duas línguas compilam: PT em `/` e EN em `/en/`.

## Publicar

Quando o dono pedir, faz commit e push para o ramo `main`. O GitHub Actions compila e publica o site sozinho (cerca de um minuto). Mensagens de commit curtas e em português.
