# Olhos no Universo — Contexto do Projeto

## Visão geral
Cartilha de **divulgação científica** sobre **telescópios espaciais**, criada como **material de apoio** ao curso de extensão *Ensino de Astronomia no Grande ABC* (UFABC), na disciplina **Projeto Dirigido** (Profa. Patrícia Maria Vanzella).

- **Público-alvo:** estudantes do Ensino Médio e comunidade da região do Grande ABC.
- **Tom:** acessível, leve e muito visual, sem infantilizar e sem perder rigor científico.
- **Título:** *Olhos no Universo*.

## O produto
- Cartilha em **formato A5** (148 × 210 mm), ~16 páginas.
- Saída em **PDF** (leitura digital e impressão) gerada a partir de **HTML/CSS**.
- Ilustrações **vetoriais próprias (SVG)**; espaços reservados para **fotos reais** de domínio público (NASA, ESA, STScI), sempre creditadas.
- Identidade visual: o **espectro eletromagnético** como fio condutor — cada telescópio recebe a cor da faixa de luz que observa, com um marcador sobre uma barra de espectro.
- Cada ficha de telescópio traz uma **etiqueta de ligação com a aula do curso** (ex.: Kepler/TESS → aula de Exoplanetas; Chandra → Objetos Compactos).
- Conteúdo atual: capa, sumário, "por que olhamos pro céu", "como um telescópio enxerga" (balde de luz), "por que ir pro espaço", "as cores invisíveis" (espectro), fichas (Hubble, James Webb, Chandra, Kepler & TESS, Roman), "para que serve", "o céu perto de você" (Grande ABC), glossário, contracapa/créditos.

## Dois temas obrigatórios
Manter **sempre os dois sincronizados**, alternados por uma classe no `<body>`:
- **`theme-dark`** (tela/projeção): fundo midnight `#0B1026`, texto `#F4F1E6`.
- **`theme-light`** (impressão, padrão para gráfica — economiza tinta): fundo `#FFFFFF`, texto `#15203A`, secundário `#5A6485`, painéis `#F2F4FA`/`#E8ECF7`, camada de estrelas com opacidade 0. Reavaliar o contraste das cores de acento sobre branco (escurecer quando necessário para atingir WCAG AA).

## Estrutura de pastas
```
cartilha/
  src/
    cartilha.html      # markup; referencia styles.css e fontes locais
    styles.css         # todo o CSS, incluindo :root dos dois temas
    assets/            # ilustrações SVG (editáveis no Inkscape)
    fonts/             # .ttf (Fraunces, Nunito, Space Mono)
    img/               # fotos NASA/ESA e capturas do Stellarium
  dist/                # saídas geradas (PDF e HTML standalone)
  PROJETO.md
  README.md
```

## Comandos
```bash
# Pré-visualizar: abrir src/cartilha.html com a extensão "Live Preview" do VS Code
# Gerar o PDF pronto para impressão:
pagedjs-cli src/cartilha.html -o dist/Olhos_no_Universo.pdf

# Alternativa rápida via Chromium:
chromium --headless --print-to-pdf=dist/cartilha.pdf --no-pdf-header-footer src/cartilha.html
```

## Ferramentas de apoio (no Ubuntu)
- **Inkscape** — criar/editar as ilustrações SVG em `src/assets/`.
- **Stellarium** — gerar mapas do céu e do que estará visível nas noites de observação do curso (capturas em `src/img/`).
- **GIMP/Krita** — recortar/ajustar fotos da NASA/ESA.

## Regras de qualidade (sempre seguir)
**Ciência**
- Todo dado/número deve vir de fonte confiável (NASA, ESA, STScI, periódicos). **Nunca inventar números, datas ou descobertas.** Em caso de dúvida, sinalizar com um comentário `<!-- VERIFICAR: ... -->` em vez de chutar.
- Simplificar a linguagem **sem distorcer** o conceito.

**Imagens**
- Usar apenas imagens de **domínio público / licença compatível**; **sempre creditar** (ex.: "NASA, ESA, STScI").
- Manter os espaços reservados (`.photo`) onde a foto real ainda não foi inserida.

**Visual & acessibilidade**
- Uma ideia por página; respeitar o espaço em branco; grade e tipografia consistentes.
- Contraste texto/fundo mira **WCAG AA**; corpo de texto confortável (~10–11 pt em A5); paleta segura para daltonismo.
- Não quebrar a identidade do espectro nem as etiquetas de aula.

## Convenções de trabalho
- **Diffs pequenos e focados**; explicar as mudanças em uma frase.
- Ao mexer em cor/tema, **atualizar os dois temas** (claro e escuro).
- Após mudanças visuais, **gerar o PDF e conferir** antes de concluir.
