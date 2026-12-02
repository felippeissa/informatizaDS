# Informatiza DS 3.0 — Angular + PrimeNG (índice para agentes de IA)

Este arquivo é o **índice** do DS 3.0. O conhecimento está dividido em **camadas curtas** na pasta
[`references/`](references/). Leia cada camada **no momento em que ela for útil** — não tudo de uma vez,
e nunca pule a camada 1.

Vitrine ao vivo: https://felippeissa.github.io/informatizaDS/3.0/ds · Tokens: [`tokens.json`](tokens.json)

## Resumo que vale sempre
- **Angular 21 + PrimeNG 21** (preset Aura), cor primária **emerald (verde)** — não trocar.
- **Somente PrimeIcons** (`pi pi-*`); nunca emoji.
- **Só variáveis de tema**, nunca cores fixas; funciona no claro e no escuro (`.app-dark`).
- **16px** entre blocos, campos, colunas e botões; nunca `padding: 0`; conteúdo em cards.
- Interface em **português do Brasil**. Padrões de UX da **GESIS** são obrigatórios.

## Camadas — o que ler e quando
| # | Camada | Leia quando… | Arquivo |
|---|---|---|---|
| 1 | **Foundations** | **Sempre**, antes de escrever qualquer interface | [`references/foundations.md`](references/foundations.md) |
| 2 | **Espaçamento e grid** | For decidir distâncias, grades de campos ou responsividade | [`references/espacamento.md`](references/espacamento.md) |
| 3 | **Qualidade** | For revisar a tela e antes de entregar (checklist de obrigações) | [`references/qualidade.md`](references/qualidade.md) |
| 4 | **Marca e julgamento** | For compor uma tela nova ou decidir algo que as regras não cobrem | [`references/marca.md`](references/marca.md) |
| 5 | **Composição** | For montar uma tela (qual template, estrutura, fluxos) | [`references/composicao.md`](references/composicao.md) |
| 6 | **Implementação** | For escrever o código (PrimeNG 21, classes `.ds-*`, exemplo) | [`references/implementacao.md`](references/implementacao.md) |

**Componentes sob demanda:** para props e exemplos de um componente específico, use a demo em
`/3.0/ds/uikit/<nome>` ou o MCP oficial do PrimeNG, se a sua ferramenta tiver.

## Roteiro para criar uma tela
1. Leia **Foundations** (1).
2. Escolha o template em **Composição** (5) e copie a estrutura.
3. Escreva o código seguindo **Implementação** (6) e **Espaçamento** (2).
4. Confira o resultado com **Marca** (4).
5. Revise item a item com **Qualidade** (3) antes de entregar.

## Links publicados (para IAs que leem pela web)
- https://felippeissa.github.io/informatizaDS/3.0/references/foundations.md
- https://felippeissa.github.io/informatizaDS/3.0/references/espacamento.md
- https://felippeissa.github.io/informatizaDS/3.0/references/qualidade.md
- https://felippeissa.github.io/informatizaDS/3.0/references/marca.md
- https://felippeissa.github.io/informatizaDS/3.0/references/composicao.md
- https://felippeissa.github.io/informatizaDS/3.0/references/implementacao.md

## Para quem mantém o DS
Ao mudar regras, componentes ou tokens, atualize a camada certa (não este índice) e o `tokens.json`.
Quando um teste com IA revelar um erro recorrente, registre-o em `qualidade.md` → "Erros já vistos em IAs".
