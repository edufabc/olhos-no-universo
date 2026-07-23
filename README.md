# Olhos no Universo — cartilha

Cartilha de divulgação científica sobre telescópios espaciais, material de apoio ao curso
de extensão *Ensino de Astronomia no Grande ABC* (UFABC). Veja o `PROJETO.md` para o contexto completo.

## Estrutura
- `src/cartilha.html` — markup (ilustrações SVG inline; referencia `styles.css` e as fontes).
- `src/styles.css` — todo o CSS, incluindo os dois temas (claro/escuro).
- `src/fonts/` — fontes em .ttf (Fraunces, Nunito, Space Mono).
- `src/assets/` — ilustrações extras (SVG), se quiser separá-las depois.
- `src/img/` — fotos da NASA/ESA e capturas do Stellarium.
- `dist/` — saídas geradas (PDF).

## Temas
O `<body>` vem com `class="theme-light"` (fundo branco, para impressão). Para a versão de
tela/projeção, troque para `class="theme-dark"`.

## Pré-visualizar
Abra `src/cartilha.html` com a extensão *Live Preview* do VS Code.

## Gerar o PDF
```bash
npm install -g pagedjs-cli          # uma vez
pagedjs-cli src/cartilha.html -o dist/Olhos_no_Universo.pdf
```
Alternativa rápida:
```bash
chromium --headless --print-to-pdf=dist/cartilha.pdf --no-pdf-header-footer src/cartilha.html
```

## Créditos de imagem
As fotografias inseridas em `src/img/` devem ser de domínio público (NASA, ESA, STScI) e
sempre creditadas na legenda.
