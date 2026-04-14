# Site público de documentação (GitHub Pages)

Esta pasta serve para publicar **só** os diagramas C4 (`doc.html`) num repositório **público** à parte, mantendo o monorepo **AppViagem** privado.

## Conteúdo a publicar

| Ficheiro      | Origem / notas |
|---------------|----------------|
| `index.html`  | Fica aqui; redireciona para `doc.html`. |
| `doc.html`    | **Não** está versionado neste repo (ver `.gitignore`). Gera-se com o comando abaixo a partir de `docs/doc.html`. |

## No monorepo privado (AppViagem)

Na raiz do projeto:

```bash
pnpm docs:export-public-site
```

Isto copia `docs/doc.html` → `docs-public-site/doc.html`.

## Criar o repositório público no GitHub

1. Cria um repositório novo, por exemplo **`appviagem-docs`**, **público**, sem README se quiseres evitar conflito no primeiro push.
2. Na tua máquina, **clona** esse repo noutra pasta (fora ou ao lado do AppViagem), por exemplo `~/code/appviagem-docs`.
3. Copia para a raiz desse clone:
   - `docs-public-site/index.html`
   - `docs-public-site/doc.html` (depois de correres `pnpm docs:export-public-site` no monorepo)
4. Opcional: copia também este `README.md` ou adapta um README mínimo para o site público.
5. Commit e push:

```bash
cd ~/code/appviagem-docs
git add index.html doc.html
git commit -m "docs: diagramas C4 AppViagem"
git push -u origin main
```

## Ativar GitHub Pages

No repositório **`appviagem-docs`**: **Settings** → **Pages** → **Source**: *Deploy from a branch* → branch **`main`**, pasta **`/ (root)`** → Save.

O site ficará em:

`https://<teu-utilizador>.github.io/appviagem-docs/`

(usa o nome real do repositório no URL.)

## Quando atualizares os diagramas

1. Editas `docs/doc.html` no monorepo privado.
2. Corres `pnpm docs:export-public-site`.
3. Copias o `doc.html` novo (e `index.html` se mudou) para o clone de `appviagem-docs`, commit e push.

---

**Nota:** o site publicado é **visível a toda a gente**; só o código do AppViagem continua no repo privado.
