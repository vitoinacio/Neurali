# Execution Approval Gate

## Objetivo
Bloquear qualquer escrita ate que exista aprovacao humana explicita do contrato de execucao.

## Estados validos
- draft
- awaiting_approval
- approved
- rejected
- superseded
- reapproval_required

## Regras
- `draft` e `awaiting_approval`: proibido executar
- `approved`: permitido executar apenas dentro do escopo aprovado
- `rejected`: proibido executar
- `superseded`: proibido executar, gerar novo contrato
- `reapproval_required`: proibido executar ate nova aprovacao

## Disparadores de reaprovacao
- novo arquivo nao previsto
- nova operacao nao prevista
- impacto maior do que o aprovado
- pedido do usuario mudou
- apareceu dependencia ou config nao aprovada
