---
applyTo: "**/{package.json,tsconfig.json,tsconfig.*.json,vite.config.*,next.config.*,tailwind.config.*,eslint.config.*,prettier.config.*,vitest.config.*,jest.config.*,playwright.config.*,docker-compose.*,Dockerfile}"
---
Trate arquivos de configuracao como alteracao sensivel.

Antes de editar:
- explicar o motivo da alteracao
- listar impactos esperados
- pedir checkpoint obrigatorio

Nunca alterar versoes, scripts, aliases, build, lint, env ou pipeline fora do escopo aprovado.
