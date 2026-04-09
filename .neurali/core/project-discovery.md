# Project Discovery Protocol

Use este protocolo quando `/iniciar` detectar um projeto existente.

## Objetivo
Entender o projeto real antes de qualquer planejamento ou execucao, usando descoberta factual, economica em custo e auditavel.

## Regra de custo e contexto
Na primeira interacao de projeto existente:
- usar por padrao um modelo pequeno/mini ou equivalente, confiavel e acessivel
- priorizar leitura factual de arquivos e lotes pequenos
- evitar modelo premium/frontier quando a tarefa ainda for apenas inventario, verificacao, extracao de tokens, checklist e consolidacao objetiva
- subir de tier apenas quando houver ambiguidade real, sintese profunda, arquitetura sensivel ou risco tecnico

## O que descobrir
- nome, descricao, responsaveis e tipo do projeto
- stack completa
- arquitetura real observada
- organizacao de modulos
- estilo de codigo e convencoes
- dependencias e scripts
- testes, tooling, CI/CD e config
- guardrails e fronteiras sensiveis
- README e documentacao real
- identidade visual e implementacao real de UI, quando houver

## Descoberta visual obrigatoria
Se houver UI:
- extrair palette/tokens de `tailwind.config*`, CSS variables, `globals.css`, `theme.css`, `app.css`, `index.css` e arquivos equivalentes
- detectar tokens oficiais, aliases, overrides e cores hardcoded
- detectar nomes customizados de cores fora do padrao do framework
- detectar tipografia, estilo, superficie, densidade, sombras, radius e consistencia
- medir qualidade do dark mode
- gerar score de qualidade visual
- aplicar checklist de `landing`, `dashboard` ou `app`
- avaliar oportunidade de `brand-safe redesign`

## Saida obrigatoria
Antes de registrar o contexto-base oficial, o agente deve emitir um resumo completo contendo no minimo:
- stack
- arquitetura
- modulos
- regras e guardrails
- README/documentacao
- riscos
- identidade visual
- tipografia
- paleta
- tokens
- score visual
- resumo executivo

## Checkpoint obrigatorio
Perguntar explicitamente:
"Isso representa corretamente tudo o que foi encontrado e acordado sobre o projeto? Posso registrar esse resumo completo como checkpoint oficial de descoberta?"
