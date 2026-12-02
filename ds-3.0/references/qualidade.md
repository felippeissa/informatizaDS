# Camada 3 — Qualidade: obrigações verificáveis (DS 3.0)

> **Quando ler:** ao REVISAR uma tela pronta e antes de entregar. Cada item é verificável: passou ou não passou.
> Fonte: GESIS, *Definições de padrões de design* (MGS 2.0.1). Ao vivo em `/3.0/ds/padroes/*`.
> Quando um teste de calibração revelar um erro recorrente da IA, ele vira uma linha aqui.

## Botões
- [ ] Primário (preenchido) e secundário (`[outlined]="true"`) **sem ícone**.
- [ ] Terciário (`[text]="true"`) **com ícone à esquerda**.
- [ ] Botões **à direita**, ordem terciário → secundário → primário, 16px entre eles (`.ds-botoes`).
- [ ] Nunca ícone dos dois lados; ícone à direita só quando indica direção.

## Campos
- [ ] Placeholders: `Digite` (input) · `Selecione` (select) · `Digite e selecione` (select com busca, multiselect com busca, autocomplete) · `DD/MM/AAAA` (data).
- [ ] Máscaras: CPF `000.000.000-00` · CEP `00000-000` · hora `00:00` · e-mail `email@goias.gov.br` · valor `R$ 0,00`.
- [ ] Valores numéricos e monetários **alinhados à direita** (`.ds-num`).
- [ ] Período = **um** DatePicker com `selectionMode="range"` (não dois campos).
- [ ] Todo campo tem `<label for>`; obrigatório marcado com `.ds-required`; erro com `.ds-erro`.

## Filtros
- [ ] Uma linha visível + "Mais filtros / Menos filtros" (terciário com ícone).
- [ ] Botões **abaixo** dos campos, à direita: Mais filtros · Limpar (secundário) · Filtrar (primário).
- [ ] Filtro obrigatório **nunca** escondido em "Mais filtros".
- [ ] Busca simples mostra resultados ao abrir; busca pesada exige filtro antes.

## Tabelas
- [ ] Até ~6 colunas, **sem rolagem horizontal**.
- [ ] Números à direita.
- [ ] Texto longo com reticências (`.ds-celula-longa`) + ícone de detalhe que abre dialog.
- [ ] Ações **à direita**, ordem Editar → Visualizar → Excluir, máx. 4; extras em menu `pi-bars` (`.ds-acoes-row`).
- [ ] Mensagem de vazio: "Nenhum registro encontrado."

## Tags de status
- [ ] Ativo = **sem `severity`** (cor primária) · Inativo = `secondary` · Alerta = `danger`.
- [ ] Máx. 2 palavras / 25 caracteres.

## Formulários e visualização
- [ ] Página única com seções em cards / panels / accordions — **nunca abas**.
- [ ] Cancelar (secundário) + Salvar (primário), sem ícones, à direita.
- [ ] Validação: muitos campos → toast de erro + campos marcados; poucos campos → Salvar desabilitado até preencher.
- [ ] Visualização usa **rótulo + texto** (`.ds-info`), **nunca campo desabilitado**; botão Voltar (secundário) à direita.

## Feedback e confirmações
- [ ] Confirmação **obrigatória** para editar, cancelar, excluir e sair (logout).
- [ ] Toast: 3000ms, 350px, títulos `Sucesso` / `Informação` / `Atenção` / `Erro` + descrição.
- [ ] Sucesso padrão: "<Registro> criado/atualizado/excluído com sucesso."
- [ ] Dialog: básico 350px (`.ds-dialog-basico`), conteúdo longo 700px (`.ds-dialog-longo`), altura até 90%.
- [ ] Aviso persistente = message estática `info`.

## Layout e menu
- [ ] Header: brasão + nome do sistema, usuário (avatar + nome), sair com confirmação.
- [ ] Itens de menu em sentence case, substantivos ("Consulta de usuários"), máx. 40 caracteres; filho herda o nome do pai.
- [ ] MegaMenu só com 3+ níveis, com busca no header e Favoritos.

## Técnica
- [ ] Nenhuma cor fixa; tela correta no modo claro **e** no escuro.
- [ ] Nenhum `padding: 0`.
- [ ] Só componentes PrimeNG 21 (nada recriado em HTML puro) e só PrimeIcons (nenhum emoji).
- [ ] Botões só com ícone têm `ariaLabel`.
- [ ] Sem rolagem horizontal da página em 390px.

## Erros já vistos em IAs (calibração)
- Ícone em botão primário "Salvar"/"Filtrar" → remover.
- Botão Filtrar ao lado do último campo → mover para a linha de botões abaixo.
- Campos desabilitados na tela de visualização → trocar por rótulo + texto.
- Abas para separar seções do formulário → trocar por cards/panels.
- Textos de exemplo em inglês ("New", "Save", "Search") → português.
