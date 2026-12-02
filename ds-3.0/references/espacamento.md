# Camada 2 — Espaçamento e grid (DS 3.0)

> **Quando ler:** sempre que decidir distância entre elementos, montar grades de campos ou pensar em responsividade.
> Fonte: guia GESIS (MGS 2.0.1). Ao vivo em `/3.0/ds/foundations/espacamento` e `/grid`.

## A regra principal: 16px
**16px** entre blocos, campos, colunas e botões. É o ritmo de todo o sistema — na dúvida, use 16px.

## Escala (rem, com raiz 14px)
`0.25` · `0.5` · `0.75` · `1` · `1.25` · `1.5` · `2` · `3`

| Situação | Valor |
|---|---|
| Padding de página e de card | 1.5rem |
| Entre cards / blocos da página | 16px (≈ 1rem a 1.15rem) |
| Entre campos de formulário | 16px |
| Entre botões | 16px |
| Rótulo → campo | 0.4rem |
| Campo → texto de ajuda | 0.25rem |

- **Nunca `padding: 0`.** Todo elemento tem respiro.
- **Bento:** cada bloco de conteúdo fica num card próprio (fundo, borda, raio, padding). Não empilhe conteúdo solto no fundo da página.

## Grades prontas (`src/assets/ds/_ds.scss`)
| Classe | Comportamento |
|---|---|
| `.ds-grid .ds-grid--form` | Campos com mín. 220px, gap 16px; **quebram linha em vez de encolher**; 6 colunas a partir de 1800px. Filhos: `.ds-col-2`, `.ds-col-full`. |
| `.ds-grid .ds-grid--kpi` | KPIs com `minmax(180px, 1fr)`. |
| `.ds-botoes` | Barra de botões à direita, 16px entre eles. |

Grid de 12 colunas do Tailwind disponível para layouts livres.

## Breakpoints (guia GESIS)
| Nome | Largura |
|---|---|
| base | 390px |
| sm | 640px |
| md | 768px |
| lg | 1024px |
| xl | 1280px |
| 2xl | 1920px |

- Menu lateral **fixo a partir de 1024px**; abaixo disso vira sobreposição.
- MegaMenu: overlay com larguras 1636 / 826 / 556 / 286px; menu mobile sequencial abaixo de 768px.
- Teste toda tela em 390px: sem rolagem horizontal da página, botões quebram linha, tabelas rolam dentro do card.
