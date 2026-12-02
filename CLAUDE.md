# informatizaDS — raiz

- **`ds-3.0/`** — Design System em Angular 21 + PrimeNG 21. Guia completo em [`ds-3.0/CLAUDE.md`](ds-3.0/CLAUDE.md). Rode comandos npm/ng **dentro de `ds-3.0/`**.
- O DS 3.1 (HTML/CSS Inspinia) foi removido em 02/12/2026: o foco é terminar o 3.0. O 3.1 será um projeto novo depois.

Deploy: push na `main` → `.github/workflows/deploy.yml` publica `/3.0/` no GitHub Pages. Commit/push só quando o usuário pedir.

Guias para agentes de IA (qualquer ferramenta): `AGENTS.md` (raiz), `ds-3.0/AGENTS.md` (índice) + camadas em `ds-3.0/references/`, tokens em `ds-3.0/tokens.json`, índice web em `.github/pages/llms.txt` (publicado em `/llms.txt`; `llms-full.txt` é gerado no deploy). **Ao mudar regras, componentes ou tokens, atualize esses arquivos.**
