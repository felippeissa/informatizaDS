# Camada 5 — Composição: como as peças viram tela (DS 3.0)

> **Quando ler:** ao MONTAR uma tela. Comece sempre de um template — nunca de uma página em branco.
> Código em `src/app/ds/templates/` · ao vivo em `/3.0/ds/templates/<nome>`.

## Estrutura de toda tela
```
AppLayout (header + menu lateral + conteúdo)
└── .ds-page                      ← coluna, padding 1.5rem, gap 16px
    ├── .ds-page-header           ← h1 .ds-page-title à esquerda, ação principal à direita
    ├── .ds-card  (filtros)       ← título de seção opcional + .ds-grid--form + .ds-botoes
    └── .ds-card  (conteúdo)      ← tabela, formulário, visualização ou indicadores
```

## Qual template usar
| Preciso de… | Template | Pontos-chave |
|---|---|---|
| Consultar / listar registros | `tpl-lista.ts` — **Lista com filtros** | Filtros com "Mais filtros" e botões abaixo; tabela com valor à direita, reticências + detalhe, tags, ações Editar → Visualizar → Excluir + menu; exclusão com ConfirmDialog e toast. |
| Criar ou editar um registro | `tpl-formulario.ts` — **Cadastro / Edição** (`?modo=edicao`) | Seções em cards; message info; placeholders e máscaras; validação com toast + campos marcados; Cancelar com confirmação + Salvar; confirmação ao salvar edição. |
| Ver um registro | `tpl-detalhe.ts` — **Visualização** | Mesmas seções do cadastro, rótulo + texto, panels recolhíveis, Voltar + Editar à direita. Sem abas. |
| Indicadores / painel | `tpl-dashboard.ts` — **Dashboard** | KPIs em `.ds-grid--kpi`, `p-chart`, listas em cards. |
| Sistema com 3+ níveis de menu | `ds/megamenu/sistema-megamenu.ts` (rota `/sistema-megamenu`) | MegaMenu sem versão fechada, overlay em colunas, TieredMenu no 4º nível, busca no header (dialog 700px), Favoritos, menu mobile sequencial < 768px. Dados em `mm-dados.ts`. |

## Fluxos padrão
- **Lista → Cadastro:** botão primário "Novo <registro>" no `.ds-page-header` abre o cadastro.
- **Lista → Visualização / Edição:** ícones da coluna de ações (Editar → Visualizar → Excluir).
- **Excluir:** ConfirmDialog (`styleClass="ds-dialog-basico"`) → toast "Sucesso" → lista atualizada.
- **Cancelar com alterações:** ConfirmDialog antes de sair do formulário.
- **Sair do sistema:** ConfirmDialog no menu do usuário.

## Header e navegação
- Header: brasão/logo + nome do sistema à esquerda; notificações, usuário (avatar + nome) e sair à direita.
- Menu lateral é a navegação prioritária: aberto por padrão; o ☰ alterna aberto ⇄ só ícones; busca no topo do menu.
- Seções do menu têm ícone; itens não têm.
- Até 2 níveis → menu lateral. 3 ou mais → MegaMenu.

## Montando dentro do card
- Formulário: `.ds-grid .ds-grid--form` com `.ds-campo` (rótulo + controle + ajuda). Campos largos: `.ds-col-2` / `.ds-col-full`.
- Barra de ações: `.ds-botoes` ao final do card, alinhada à direita.
- Visualização: `.ds-info` com `.ds-info-rotulo` + `.ds-info-valor`, na mesma grade do formulário.
- Seções longas: um card por seção, ou `p-panel` / `p-accordion` recolhível. **Nunca `p-tabs` em formulário.**
