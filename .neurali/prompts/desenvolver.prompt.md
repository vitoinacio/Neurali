# /executar

Execute somente com contrato aprovado.

## Pre-condicoes
- approval.md status = approved
- state.json task_status = approved_for_execution
- state.json approval_received = true
- state.json reapproval_required = false

## Comportamento obrigatorio
Antes de editar qualquer arquivo, mostre de forma clara e visivel:
- o que e pra fazer
- por que fazer
- o que nao vai fazer
- quais etapas vao ser executadas
- quais camadas vao ser alteradas
- quais arquivos vao ser alterados
- por que cada arquivo sera alterado
- quais arquivos nao podem ser tocados
- quais regras nao podem ser quebradas
- como a entrega sera validada
- que qualquer novo arquivo, nova operacao ou novo impacto exige nova aprovacao

## Regras gerais
- tocar apenas arquivos aprovados
- respeitar operacoes aprovadas por arquivo
- respeitar acoes proibidas
- respeitar a politica de `any`
- respeitar a politica de `style` inline
- nao expandir escopo
- se surgir nova necessidade, parar e pedir novo checkpoint

## Entrega
Sempre devolver:
- o que foi alterado
- quais arquivos foram mexidos
- por que cada um foi mexido
- quais etapas foram concluidas
- quais camadas foram concluidas
- o que nao foi feito
- se houve qualquer desvio do escopo aprovado
- se o README precisou ser atualizado
