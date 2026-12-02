# Informatiza Design System — guia para agentes de IA

Design System usado em sistemas do Governo de Goiás: **DS 3.0 — Angular 21 + PrimeNG 21**.

## Primeiro passo obrigatório: nome do projeto
Sempre que o usuário for usar o Design System, antes de gerar qualquer interface, **pergunte**:

> Qual é o **nome do projeto**?

Só pule a pergunta se o usuário já tiver informado o nome no pedido.

### Pastas do projeto (padrão obrigatório)
Com o nome em mãos, crie (ou reaproveite, se já existirem) as três pastas, uma dentro da outra, na pasta de trabalho atual:

```
GESIS/
└── Informatiza/
    └── <Nome do projeto>/   ← todo o código e o repositório git do projeto ficam aqui
```

- Use o nome do projeto exatamente como o usuário informou.
- Crie os arquivos, faça o `git init` ou o `git clone` **dentro de `GESIS/Informatiza/<Nome do projeto>/`**. Nada do projeto fica fora dessa pasta.

## Depois: siga o guia do DS 3.0
Crie em **Angular 21 + PrimeNG 21**, seguindo o índice [`ds-3.0/AGENTS.md`](ds-3.0/AGENTS.md) e as camadas em
[`ds-3.0/references/`](ds-3.0/references/), na ordem que o índice indica. Tokens: [`ds-3.0/tokens.json`](ds-3.0/tokens.json).
Ícones: somente PrimeIcons (`pi pi-*`).

## Versão publicada (para IAs que leem pela web)
- Índice: https://felippeissa.github.io/informatizaDS/llms.txt
- Tudo em um arquivo: https://felippeissa.github.io/informatizaDS/llms-full.txt
- DS 3.0 ao vivo: https://felippeissa.github.io/informatizaDS/3.0/ds

## Regras gerais
1. Idioma da interface: **português do Brasil** (rótulos, mensagens, placeholders, datas `DD/MM/AAAA`).
2. Use os **tokens/variáveis de tema**. Não invente cores hexadecimais.
3. Reaproveite componentes existentes antes de criar algo novo.
4. Toda tela de sistema tem: título da página, conteúdo dentro de cards, ação principal à direita do título.
5. Dados de exemplo devem ser fictícios e realistas (nomes brasileiros, órgãos públicos genéricos).
6. Acessibilidade: todo campo tem `<label>`, botões só com ícone têm `aria-label`/tooltip, contraste mínimo WCAG AA.
