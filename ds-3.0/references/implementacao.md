# Camada 6 — Implementação: código Angular + PrimeNG (DS 3.0)

> **Quando ler:** ao ESCREVER código.
> Para props e exemplos de um componente específico, consulte a demo em `/3.0/ds/uikit/<nome>`
> ou o MCP oficial do PrimeNG (`@primeng/mcp`), se a sua ferramenta tiver — ele é a fonte de verdade das APIs.

## Regras de código
1. **Sempre componentes PrimeNG 21.** Não recrie botão, select, tabela, dialog etc. com HTML puro.
2. Nomes do PrimeNG 21:
   `p-select` (não dropdown) · `p-datepicker` (não calendar) · `p-drawer` (não sidebar) · `p-toggleswitch` (não inputswitch) ·
   `p-popover` (não overlaypanel) · `p-tabs/p-tablist/p-tab/p-tabpanels/p-tabpanel` (não tabview).
   `p-autoComplete` usa `optionLabel` (não `field`).
3. Overlays (`p-select`, `p-autoComplete`, `p-datepicker`, `p-multiselect`) dentro de `p-dialog`/`p-drawer` usam `appendTo="body"`.
4. Botão secundário = `[outlined]="true"`; terciário = `[text]="true"` + `icon`; ícone sozinho = `[rounded]="true"` + `ariaLabel`.
5. Dialogs e ConfirmDialogs: `styleClass="ds-dialog-basico"` (350px) ou `"ds-dialog-longo"` (700px).
6. Toast: `life: 3000`. ConfirmDialog: `rejectButtonProps: { outlined: true }`.
7. Standalone components, signals, `@if`/`@for` (nova sintaxe de controle). Rotas com `loadComponent`.

## Classes do DS (`src/assets/ds/_ds.scss`)
| Classe | Uso |
|---|---|
| `.ds-page` | Raiz da tela: coluna, `padding: 1.5rem`, `gap: 1rem` |
| `.ds-page-header` | Linha título + ações (`space-between`) |
| `.ds-page-title` | `<h1>` da tela |
| `.ds-card` | Card padrão (surface-card, borda, raio 12px, padding 1.5rem, sombra leve) |
| `.ds-card-titulo` / `.ds-card-sub` | Título (`h2`, aceita `<i class="pi …">`) e subtítulo do card |
| `.ds-grid .ds-grid--form` | Grade de campos (220px, gap 16px, 6 colunas ≥ 1800px); filhos `.ds-col-2`, `.ds-col-full` |
| `.ds-grid .ds-grid--kpi` | Grade de KPIs |
| `.ds-campo` | `<label>` + controle + `<small>` de ajuda |
| `.ds-botoes` | Barra de botões à direita, 16px |
| `.ds-acoes-row` | Ações da tabela à direita |
| `.ds-num` | Número alinhado à direita (`th`, `td` ou `styleClass` do InputNumber) |
| `.ds-celula-longa` | Texto longo com reticências |
| `.ds-info` / `.ds-info-rotulo` / `.ds-info-valor` | Rótulo + texto na visualização |
| `.ds-dialog-basico` / `.ds-dialog-longo` | Larguras de dialog |
| `.ds-required` / `.ds-erro` | Asterisco de obrigatório / erro do campo |
| `.ds-table` | Ajustes extras em `p-table` |
| `.ds-warning-box` / `.ds-notice-box` / `.ds-danger-banner` | Avisos e banners |

## Exemplo mínimo (tela de consulta)
```ts
@Component({
  selector: 'app-usuarios',
  standalone: true,
  imports: [FormsModule, ButtonModule, InputTextModule, SelectModule, TableModule, TagModule],
  template: `
  <div class="ds-page">
    <div class="ds-page-header">
      <h1 class="ds-page-title">Consulta de usuários</h1>
      <p-button label="Novo usuário" />
    </div>

    <div class="ds-card">
      <div class="ds-grid ds-grid--form">
        <div class="ds-campo">
          <label for="f-nome">Nome</label>
          <input id="f-nome" pInputText [(ngModel)]="nome" placeholder="Digite" />
        </div>
        <div class="ds-campo">
          <label for="f-sit">Situação</label>
          <p-select inputId="f-sit" [options]="situacoes" [(ngModel)]="situacao" placeholder="Selecione" [showClear]="true" />
        </div>
      </div>
      <div class="ds-botoes" style="margin-top: 1rem">
        <p-button label="Limpar" [outlined]="true" />
        <p-button label="Filtrar" />
      </div>
    </div>

    <div class="ds-card">
      <p-table [value]="usuarios" [paginator]="true" [rows]="10" styleClass="p-datatable-sm">
        <ng-template #header><tr><th>Nome</th><th>Órgão</th><th>Situação</th><th style="text-align:right; width:10rem">Ações</th></tr></ng-template>
        <ng-template #body let-u>
          <tr>
            <td>{{ u.nome }}</td><td>{{ u.orgao }}</td>
            <td><p-tag [value]="u.situacao" [severity]="u.situacao === 'Inativo' ? 'secondary' : undefined" /></td>
            <td><div class="ds-acoes-row">
              <p-button icon="pi pi-pencil" [text]="true" [rounded]="true" ariaLabel="Editar" />
              <p-button icon="pi pi-eye" [text]="true" [rounded]="true" ariaLabel="Visualizar" />
              <p-button icon="pi pi-trash" [text]="true" [rounded]="true" severity="danger" ariaLabel="Excluir" />
            </div></td>
          </tr>
        </ng-template>
        <ng-template #emptymessage><tr><td colspan="4">Nenhum registro encontrado.</td></tr></ng-template>
      </p-table>
    </div>
  </div>`
})
export class Usuarios { /* ... */ }
```

## Componentes da vitrine
Átomos, moléculas e organismos do PrimeNG 21 com demo em `src/app/pages/uikit/` e rota `/ds/uikit/<nome>`
(ex.: `button`, `inputtext`, `select`, `datepicker`, `datatable`, `dialog`, `drawer`, `toast`, `chart`).
Consulte a demo antes de usar um componente, para seguir os mesmos props e variantes.

## Pegadinhas
- Assets estáticos em `public/assets/` (não `src/assets/`).
- Budget de CSS por componente: erro acima de **32 kB** no build de produção.
- Rode `npm`/`ng` dentro de `ds-3.0/`. Validar: `npx ng build --configuration development`.
