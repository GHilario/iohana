# Site — Iohana Linhares (Psicóloga · ABA · Psicopedagoga)

Landing page estática (HTML/CSS/JS puro), pronta para deploy no Cloudflare Pages.

## Antes de publicar — placeholders para substituir

Já configurados: WhatsApp (`5562996206884`), Instagram (`@psicologaiohana`) e as fotos (`img/i1.png`, `img/i2.png`).

Ainda falta:

1. **E-mail** — troque `contato@iohanalinhares.com.br` pelo e-mail real (link `mailto:` e texto do card, linha ~255 do [index.html](index.html)). Se não houver e-mail, dá para remover o card de e-mail da seção de contato.

## Rodar localmente

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Deploy no Cloudflare Pages

**Opção A — via dashboard (mais simples):**
1. Acesse [pages.cloudflare.com](https://pages.cloudflare.com) → *Create a project* → *Direct Upload*.
2. Arraste a pasta do projeto (ou um .zip com `index.html`, `styles.css`, `script.js`).

**Opção B — via Git:**
1. Suba o projeto para um repositório no GitHub.
2. No Cloudflare Pages, conecte o repositório.
3. Build settings: deixe *Build command* vazio e *Output directory* = `/` (site estático, sem build).

**Opção C — via CLI (wrangler):**
```bash
npx wrangler pages deploy . --project-name iohana
```

Depois, em *Custom domains*, aponte o domínio próprio (ex.: `iohanalinhares.com.br`) se houver.
