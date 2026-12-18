# O meu blogue

Blogue pessoal feito com [Hugo](https://gohugo.io) e o tema [Congo](https://github.com/jpanther/congo), em **português** (língua principal) e **inglês**.

---

## 1. Personalizar (5 minutos)

Os ficheiros de configuração estão na pasta `config/_default/`:

| Ficheiro | Para quê |
|---|---|
| `languages.pt.toml` / `languages.en.toml` | título do blogue, o teu nome, a frase da página inicial, ligações a redes sociais |
| `menus.pt.toml` / `menus.en.toml` | os itens do menu no cimo da página |
| `params.toml` | cores e opções visuais |
| `hugo.toml` | configuração geral (normalmente não precisas de mexer) |

Procura por **EDITAR** nos ficheiros `languages.*.toml` e muda o título e o teu nome.

Depois edita a página **Sobre** em `content/about/index.pt.md` e `content/about/index.en.md`.

**Mudar as cores:** em `params.toml`, altera `colorScheme = "slate"` para `"ocean"`, `"sage"`, `"avocado"`, `"cherry"`, `"fire"`, etc.

**Foto na página inicial:** põe a imagem em `assets/img/author.jpg` e tira o `#` da linha `image` em `languages.pt.toml` e `languages.en.toml`.

## 2. Pré-visualizar no teu computador (opcional)

Instala o Hugo (versão *extended*):

- Windows: `winget install Hugo.Hugo.Extended`
- macOS: `brew install hugo`
- Linux: ver <https://gohugo.io/installation/>

Depois, dentro da pasta do projeto:

```
hugo server
```

Abre <http://localhost:1313>. A página atualiza sozinha quando guardas alterações.

## 3. Publicar de graça no GitHub Pages

1. Cria uma conta em <https://github.com> (se ainda não tens).
2. Cria um repositório novo e **público**.
   - Se lhe chamares `O-TEU-UTILIZADOR.github.io`, o site fica em `https://O-TEU-UTILIZADOR.github.io/`.
   - Com outro nome (por exemplo `blogue`), fica em `https://O-TEU-UTILIZADOR.github.io/blogue/`.
3. Envia esta pasta para o repositório. Com o `git` instalado, dentro da pasta do projeto:

   ```
   git init
   git add .
   git commit -m "Primeira versão"
   git branch -M main
   git remote add origin https://github.com/O-TEU-UTILIZADOR/NOME-DO-REPOSITORIO.git
   git push -u origin main
   ```

4. No GitHub, vai a **Settings → Pages** e em **Source** escolhe **GitHub Actions**.
5. Espera cerca de um minuto (vês o progresso no separador **Actions**). O endereço do site aparece em Settings → Pages.

A partir daqui, **sempre que enviares alterações, o site atualiza sozinho.**

## 4. Escrever um artigo novo

Cria uma pasta em `content/posts/` com os ficheiros:

```
content/posts/o-meu-artigo/
├── index.pt.md     ← versão em português
└── index.en.md     ← versão em inglês (opcional)
```

Podes copiar o artigo `ola-mundo` como ponto de partida. O artigo de exemplo explica o formato com mais detalhe.

- `draft: true` = rascunho (não aparece no site)
- `draft: false` = publicado
- Se só escreveres numa das línguas, o artigo aparece apenas nessa.

Para publicar: `git add .`, `git commit -m "Novo artigo"`, `git push`.

## 5. Estrutura do projeto

```
config/_default/     configuração do site, menus e textos (PT e EN)
content/
  posts/             os teus artigos
  about/             página "Sobre"
assets/css/custom.css  ajustes visuais teus (opcional)
static/              ficheiros copiados tal e qual (ex.: favicon.svg)
themes/congo/        o tema (não mexer)
layouts/             pequenas personalizações do tema (não mexer)
.github/workflows/   publicação automática (não mexer)
```

## Domínio próprio (mais tarde, se quiseres)

O endereço gratuito funciona para sempre. Se um dia quiseres algo como `oteunome.pt`, compra o domínio num registo e liga-o em **Settings → Pages → Custom domain**.
