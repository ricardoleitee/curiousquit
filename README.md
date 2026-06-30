# CuriousQuit — PWA

## Como instalar no telemóvel

### Android (Chrome)

1. Descompacta o ZIP numa pasta
2. Faz upload da pasta para um servidor (ver opções abaixo) ou abre o `index.html` diretamente
3. No Chrome, aparece automaticamente um banner "Adicionar ao ecrã inicial"
4. Se não aparecer: menu ⋮ → "Adicionar ao ecrã inicial" ou "Instalar app"
5. Pronto — a app fica com ícone e abre em fullscreen

### iPhone (Safari)

1. Abre o `index.html` no Safari (não funciona no Chrome do iOS)
2. Toca no botão de partilha (quadrado com seta para cima)
3. "Adicionar ao ecrã inicial"
4. Pronto — fica com ícone e abre sem barra do browser

## Onde alojar (grátis)

Para a PWA funcionar com instalação automática, precisa de HTTPS. Opções grátis:

- **GitHub Pages** — faz push dos ficheiros para um repo e ativa Pages nas settings
- **Netlify** — arrasta a pasta para netlify.com/drop
- **Vercel** — `npx vercel` na pasta
- **Cloudflare Pages** — liga ao GitHub ou faz upload direto

## Estrutura

```
curiousquit-pwa/
├── index.html      ← app completa (HTML + CSS + JS)
├── manifest.json   ← metadados da PWA (nome, ícones, cores)
├── sw.js           ← service worker (cache offline)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## Funcionalidades offline

Após a primeira visita, a app funciona totalmente offline. Os dados ficam guardados no localStorage do browser.
