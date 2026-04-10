# Session Manager

## Estrutura padrao
- `docs/.neurali/sessions/{feature-slug}/`
- `docs/.neurali/project-discovery.md`
- `docs/.neurali/project-foundation.md`

## Funcoes
- listar sessions
- abrir session
- resumir status
- verificar approval ativa
- retomar do ultimo estado valido
- consolidar memorias sem perder historico
- verificar se ha reapproval pendente
- gerar `session-index.md` para navegacao rapida

## Regras
- nunca executar automaticamente ao abrir session
- `/session` e leitura e navegacao
- `session-index.md`, `context.md`, `approval.md`, `state.json` e `handoff.md` tem prioridade na retomada
- para projeto inteiro, usar `project-context.md` e os baselines oficiais
- se `reapproval_required = true`, bloquear qualquer execucao ate nova aprovacao

## Ordem oficial de retomada
1. ler `session-index.md` quando existir
2. ler `context.md`
3. ler `approval.md`
4. ler `state.json`
5. ler `handoff.md`
6. ler `plan.md`
7. so depois propor proxima acao
