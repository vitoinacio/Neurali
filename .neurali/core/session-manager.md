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

## Regras
- nunca executar automaticamente ao abrir session
- `/session` e leitura e navegacao
- `context.md`, `approval.md`, `state.json` e `handoff.md` tem prioridade na retomada
- para projeto inteiro, usar `project-context.md` e os baselines oficiais
- se `reapproval_required = true`, bloquear qualquer execucao ate nova aprovacao

## Ordem oficial de retomada
1. ler `context.md`
2. ler `approval.md`
3. ler `state.json`
4. ler `handoff.md`
5. ler `plan.md`
6. so depois propor proxima acao
