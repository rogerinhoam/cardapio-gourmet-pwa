# Cardápio Gourmet PWA — Estúdio Gold Pro V8

Aplicação web progressiva (**PWA**) para criação e personalização visual de cardápios gourmet (stories `1080x1920`), com editor *drag-and-drop*, temas e fontes sofisticadas, adesivos promocionais, persistência local e exportação em alta resolução (PNG) ou JSON.

🔗 **Demonstração online:** https://rogerinhoam.github.io/cardapio-gourmet-pwa/

## 📸 Prévia

![Prévia da interface](./docs/preview.png)

---

## ✨ Funcionalidades

- **Editor visual interativo**: arraste livremente logotipo, cabeçalho, lista/grade de sabores, rodapé com chave Pix e adesivos dentro da prancheta `1080x1920`.
- **Gestão completa de sabores**: adicione itens com preço, foto personalizada, destaque de "Novo" e ativação/desativação instantânea.
- **Design & Tipografia**: escolha paleta de cores, fontes editoriais (Playfair Display, Cormorant Garamond, Cinzel, Bodoni Moda, Dancing Script, Montserrat), texturas e imagem de fundo com controle de opacidade.
- **Presets e modos de exibição**: alterne entre Lista e Grade (2 colunas) e aplique presets **Premium** ou **Casual** com um clique.
- **Exportação & Backup**: baixe a arte pronta em **PNG** (via `html2canvas`) e exporte/importe toda a configuração em **JSON**.
- **Suporte PWA offline**: `manifest.json`, ícones dedicados em `./icons/` e `sw.js` registrado com caminhos relativos compatíveis com GitHub Pages.

---

## 🚀 Como usar localmente

1. Clone ou baixe este repositório.
2. Sirva a pasta com um servidor HTTP estático (necessário para o Service Worker):
   ```bash
   npx serve .
   ```
3. Acesse no navegador e instale como aplicativo (PWA) pelo menu do navegador, se desejar.

---

## 📁 Estrutura do Projeto

```text
cardapio-gourmet-pwa/
├── index.html          # Interface, editor visual e registro do Service Worker
├── manifest.json       # Manifesto PWA com caminhos relativos (./)
├── sw.js               # Service Worker para cache offline de ativos locais
├── icons/
│   ├── icon.svg
│   ├── icon-192x192.png
│   └── icon-512x512.png
├── README.md
├── LICENSE
├── .gitignore
└── .nojekyll
```

---

## 📄 Licença

Este projeto está licenciado sob a licença **MIT** — veja o arquivo [LICENSE](./LICENSE) para mais detalhes.
