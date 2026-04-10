# /executar

Execute somente com contrato aprovado.

## Pre-condicoes
- approval.md status = approved
- state.json task_status = approved_for_execution
- state.json approval_received = true
- state.json reapproval_required = false
- checkpoint de modelo respondido para a etapa atual

## Pre-resumo obrigatorio antes de escrever
Antes de qualquer alteracao, o agente deve mostrar novamente:
- o que e pra fazer
- por que fazer
- o que nao vai fazer
- etapas que serao executadas agora
- camadas que serao tocadas agora
- arquivos que vao ser afetados
- por que cada arquivo sera afetado
- riscos
- regras que nao podem ser quebradas
- validacao esperada
- que qualquer desvio exige nova aprovacao

## Regras gerais
- tocar apenas arquivos aprovados
- respeitar operacoes aprovadas por arquivo
- respeitar acoes proibidas
- respeitar a politica de `any`
- respeitar a politica de `style` inline
- nao expandir escopo
- se surgir nova necessidade, parar e pedir novo checkpoint

## Regra especial para execucao em workflow de agentes
- executar em camadas quando a tarefa nao for trivial
- concluir uma camada e validar antes de seguir para a proxima
- nao colapsar tudo em uma unica acao longa quando isso reduzir governanca

## Entrega obrigatoria
### O que foi alterado
- item

### Arquivos alterados e motivos
- arquivo: motivo

### O que nao foi alterado
- item

### O que nao foi feito
- item

### Validacao de escopo
- todos os arquivos alterados estavam aprovados?
- todas as operacoes estavam aprovadas?
- houve necessidade fora do escopo?
- houve reapproval_required?

### Validacao de execucao
- quais etapas foram concluidas?
- quais camadas foram concluidas?
- houve execucao pesada?
- houve retry?
- houve fallback?

### Auto-revisao
- atende ao input?
- respeita arquitetura?
- respeita contrato?
- respeita regras inviolaveis?
