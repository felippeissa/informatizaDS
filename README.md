# Informatiza Design System

| Pasta | Versão | Stack | Publicado em |
|---|---|---|---|
| [`ds-3.0/`](ds-3.0/) | **DS 3.0** | Angular 21 + PrimeNG 21 (base sakai-ng) | https://felippeissa.github.io/informatizaDS/3.0/ |

## Rodar localmente

```bash
cd ds-3.0
npm install
npm start        # http://localhost:4200
```

## Deploy

Push na `main` dispara `.github/workflows/deploy.yml`, que builda o 3.0 e publica no GitHub Pages (`/3.0/`),
com uma página inicial na raiz (`.github/pages/index.html`). Links antigos sem `/3.0/` são redirecionados automaticamente.

## Para agentes de IA

Guias legíveis por qualquer IA (Cursor, Copilot, ChatGPT, Claude, Antigravity etc.):

- [`AGENTS.md`](AGENTS.md) — primeiro passo (nome do projeto e pastas) e regras gerais
- [`ds-3.0/AGENTS.md`](ds-3.0/AGENTS.md) (índice) + camadas em [`ds-3.0/references/`](ds-3.0/references/) + [`ds-3.0/tokens.json`](ds-3.0/tokens.json)
- Pela web: https://felippeissa.github.io/informatizaDS/llms.txt (índice) e https://felippeissa.github.io/informatizaDS/llms-full.txt (tudo em um arquivo)
