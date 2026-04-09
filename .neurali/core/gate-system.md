# Neurali Gate System v1.3.0v

## GATE-0 — Contexto minimo
Verifica:
- existe instrução global
- existe contexto suficiente ou base para iniciar descoberta/fundacao
- o pedido esta entendivel

Falha:
- bloquear
- responder: `nao tenho base suficiente, preciso de confirmacao`

## GATE-0B — Descoberta ou fundacao
Verifica:
- scenario identificado (`existing-project` ou `blank-project`)
- checkpoint de descoberta ou fundacao emitido
- confirmacao humana coletada antes de registrar docs oficiais

## GATE-1 — Approval Contract
Verifica:
- approval.md existe quando ha alteracao de codigo
- status = approved
- pedido atual corresponde ao contrato
- arquivos aprovados estao listados
- acoes proibidas estao listadas

## GATE-2 — Scope Guard
Verifica:
- so arquivos aprovados serao tocados
- arquivos protegidos nao serao tocados
- nao ha alteracoes em config/deps/arquitetura sem autorizacao
- nao ha criacao de arquivo fora do contrato

## GATE-3 — Qualidade minima
Verifica:
- saida nao vazia
- sem placeholder
- sem violacao de veto
- testes ou validacoes proporcionais ao escopo

## GATE-4 — Aderencia ao input
Verifica:
- atende ao pedido
- respeita a arquitetura
- respeita o contrato aprovado
- nao expandiu o escopo
- nao desalinhou README/docs do estado real quando isso fazia parte do escopo

## GATE-5 — Handoff e continuidade
Verifica:
- session atualizada
- handoff atualizado
- review-notes atualizadas quando necessario
- docs basicas sincronizadas
