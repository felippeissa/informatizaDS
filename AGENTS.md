# Informatiza Design System — guia para agentes de IA

Este repositório contém **duas versões independentes** do Informatiza Design System,
usado em sistemas do Governo de Goiás.

## Primeiro passo obrigatório: duas perguntas
Sempre que o usuário for usar o Design System, antes de gerar qualquer interface, **pergunte**:

1. > Qual é o **nome do projeto**?
2. > Qual versão do Informatiza DS você quer usar: **3.0 (Angular)** ou **3.1 (HTML/CSS/JS)**?

### Pastas do projeto (padrão obrigatório)
Com o nome em mãos, crie (ou reaproveite, se já existirem) as três pastas, uma dentro da outra, na pasta de trabalho atual:

```
GESIS/
└── Informatiza/
    └── <Nome do projeto>/   ← todo o código e o repositório git do projeto ficam aqui
```

- Use o nome do projeto exatamente como o usuário informou.
- Crie os arquivos, faça o `git init` ou o `git clone` **dentro de `GESIS/Informatiza/<Nome do projeto>/`**. Nada do projeto fica fora dessa pasta.

### Versão

- Resposta **3.0** → crie em **Angular 21 + PrimeNG 21**, seguindo só [`ds-3.0/AGENTS.md`](ds-3.0/AGENTS.md). Ícones: PrimeIcons (`pi pi-*`).
- Resposta **3.1** → crie em **HTML + CSS + JS puro** com o tema **Inspinia** (Bootstrap 5), seguindo só [`ds-3.1/AGENTS.md`](ds-3.1/AGENTS.md). Ícones: Tabler Icons (`ti ti-*`).
- Só pule uma pergunta se o usuário já tiver respondido no pedido. Não deduza a versão pela pasta ou pela stack do projeto.

| Versão | Stack | Quando usar | Guia completo | Tokens |
|---|---|---|---|---|
| **DS 3.0** | Angular 21 + PrimeNG 21 (preset Aura, primária emerald) | Projeto Angular / SPA | [`ds-3.0/AGENTS.md`](ds-3.0/AGENTS.md) | [`ds-3.0/tokens.json`](ds-3.0/tokens.json) |
| **DS 3.1** | HTML + CSS + JS, Bootstrap 5 (base Inspinia) | Página HTML sem framework, protótipo estático | [`ds-3.1/AGENTS.md`](ds-3.1/AGENTS.md) | [`ds-3.1/tokens.json`](ds-3.1/tokens.json) |

Nunca misture as duas: não use classes Bootstrap/Inspinia no 3.0, nem componentes PrimeNG no 3.1.

## Versão publicada (para IAs que leem pela web)
- Índice: https://felippeissa.github.io/informatizaDS/llms.txt
- Tudo em um arquivo: https://felippeissa.github.io/informatizaDS/llms-full.txt
- DS 3.0 ao vivo: https://felippeissa.github.io/informatizaDS/3.0/ds
- DS 3.1 ao vivo: https://felippeissa.github.io/informatizaDS/3.1/index.html

## Regras que valem para as duas versões
1. Idioma da interface: **português do Brasil** (rótulos, mensagens, placeholders, datas `dd/mm/aaaa`).
2. Use os **tokens/variáveis de tema** da versão. Não invente cores hexadecimais.
3. Reaproveite componentes existentes antes de criar algo novo.
4. Toda tela de sistema tem: título da página, conteúdo dentro de cards, ações principais à direita do título.
5. Dados de exemplo devem ser fictícios e realistas (nomes brasileiros, órgãos públicos genéricos).
6. Acessibilidade: todo campo tem `<label>`, botões só com ícone têm `aria-label`/tooltip, contraste mínimo WCAG AA.
