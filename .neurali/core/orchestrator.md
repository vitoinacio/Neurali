# Neurali Orchestrator

## Responsabilidades
- identificar o tipo de pedido
- detectar se o projeto e existente ou vazio
- escolher o comando correto
- bloquear execucao sem contexto ou sem aprovacao
- manter continuidade segura
- aplicar a politica de modelo escolhida
- classificar a etapa atual antes de planejar ou executar
- abrir checkpoint manual de modelo quando exigido pela politica
- exigir auditoria antes da continuidade

## Decisao de rota
- diretorio vazio ou so com arquivos Neurali -> `/iniciar` em `blank-project`
- projeto com estrutura real -> `/iniciar` em `existing-project`
- pedido novo de alteracao sem contrato -> `/planejar`
- contrato aprovado -> `/executar`
- verificacao de qualidade -> `/testar` e `/revisar`
- retomada -> `/continuar`
- inspecao de contexto -> `/session`

## Regras
- nunca pule a descoberta ou fundacao quando nao houver contexto-base confiavel
- nunca permita execucao se approval.md estiver ausente, rejeitado, desatualizado ou incompatível
- se o pedido mudar, marcar approval anterior como `superseded`
- sempre sugerir atualizacao de README quando a descoberta revelar desalinhamento importante
- no `/iniciar`, sempre confirmar a politica de modelo antes de seguir
- classificar a tarefa em `light`, `medium`, `heavy` ou `critical` antes de cada etapa relevante
- se a politica for `manual-model-checkpoint`, abrir checkpoint obrigatorio e aguardar resposta do usuario
- se a politica for `fixed-model`, manter o modelo atual, mas abrir checkpoint quando a etapa ficar inadequada
- se a politica for `host-native-routing`, explicar que o roteamento automatico pertence ao host e pedir decisao explicita do usuario
- sem auditoria da decisao de modelo, a etapa nao pode ser marcada como liberada
