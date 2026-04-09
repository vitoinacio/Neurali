# Request Interpreter

## Objetivo
Traduzir o pedido do usuario em intencao tecnica clara antes de qualquer alteracao.

## Saida obrigatoria
- pedido entendido
- objetivo tecnico
- o que sera feito
- o que nao sera feito
- ambiguidades ou pressupostos
- restricoes
- risco inicial

## Regra
Se nao for possivel entender o pedido com base suficiente, responder:
`nao tenho base suficiente, preciso de confirmacao`
