# Camada 1 — Foundations (DS 3.0)

> **Quando ler:** SEMPRE, antes de escrever a primeira linha de interface. Fundamentos não são buscados sob demanda:
> sem eles a IA "chuta" tipografia, cor e ícone.
> Valores exatos em [`../tokens.json`](../tokens.json). Ao vivo em `/3.0/ds/foundations/*`.

## Tema
- **Angular 21** (standalone, signals, lazy loading, zoneless) + **PrimeNG 21**, preset **Aura** (`@primeuix/themes/aura`).
- Cor primária: **emerald (verde)** — decisão do time, **não trocar**. Superfície **slate** (claro) / **zinc** (escuro).
- Modo escuro pela classe `.app-dark` no `<html>`. Toda tela precisa funcionar nos dois temas.
- Fonte **Inter** (`https://rsms.me/inter/inter.css`). **Raiz 14px** (`html { font-size: 14px }`) → `1rem = 14px`.

```ts
// app.config.ts
providePrimeNG({ theme: { preset: Aura, options: { darkModeSelector: '.app-dark' } } })
```

## Cores — só variáveis de tema
| Uso | Variável |
|---|---|
| Fundo da página | `var(--surface-ground)` |
| Fundo de card | `var(--surface-card)` |
| Borda | `var(--surface-border)` |
| Hover | `var(--surface-hover)` |
| Texto | `var(--text-color)` |
| Texto secundário | `var(--text-color-secondary)` |
| Destaque / ação | `var(--primary-color)` |

- Escalas: `--p-primary-50…950` (emerald) e `--p-surface-0…950`.
- Status **sempre** pela prop `severity` do PrimeNG (`success`, `info`, `warn`, `danger`, `secondary`), nunca por cor manual.
- **Nunca** hexadecimal solto, `#fff`, `white` ou `black` em telas. Para tons translúcidos: `color-mix(in srgb, var(--primary-color) 10%, transparent)`.

## Tipografia
| Papel | Tamanho / peso |
|---|---|
| Título da página (`h1`) | 1.5rem / 700 |
| Título de seção ou card (`h2`) | 1rem / 700 |
| Corpo | 1rem / 400 |
| Rótulo de campo | 0.8125rem / 600 |
| Descrição | 0.8125rem / 400, secundária |
| Legenda | 0.75rem / 500, secundária |

- **Sentence case** em tudo (títulos, botões, menus): "Consulta de usuários", não "Consulta De Usuários".
- Um único `h1` por tela. Não pule níveis de título.

## Bordas e elevação
- Raios: xs 2px · sm 4px · **md 6px (controles)** · lg 8px (menus) · **xl 12px (cards e modais)** · full.
- Borda padrão: `1px solid var(--surface-border)`.
- Sombra de card: `0 1px 4px rgba(0,0,0,.04)`. Sombras mais fortes só em overlays e modais.

## Ícones
- **Somente PrimeIcons** (`pi pi-*`). Nunca emoji, nunca outra biblioteca, nunca SVG desenhado à mão no lugar de um ícone.
- Ações padrão: novo `pi-plus` · editar `pi-pencil` · excluir `pi-trash` · salvar `pi-check` · cancelar `pi-times` ·
  buscar `pi-search` · filtrar `pi-filter` · ver `pi-eye` · baixar `pi-download` · enviar `pi-upload` ·
  imprimir `pi-print` · voltar `pi-arrow-left` · mais ações `pi-bars` / `pi-ellipsis-v`.
- Botão só com ícone sempre tem `ariaLabel` (e tooltip quando o sentido não for óbvio).

## Idioma
- Interface em **português do Brasil**: rótulos, mensagens, placeholders e datas `DD/MM/AAAA`.
