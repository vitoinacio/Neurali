# Model Routing Policy

## Principio central da versao 1.0.5v
O Neurali nao troca o modelo sozinho.

O Neurali:
- classifica a etapa
- sugere o perfil de modelo mais eficaz e mais economico para aquela etapa
- abre checkpoint obrigatorio
- pede ao usuario para trocar manualmente o modelo quando necessario
- so continua apos a resposta do usuario
- registra auditoria clara da sugestao e da decisao tomada

O Neurali nao:
- executa troca programatica real por host
- valida tecnicamente que o host aplicou a troca
- promete economia real sem evidencia externa
- confunde sugestao com automacao

## Modos oficiais
### manual-model-checkpoint
- modo padrao da versao 1.0.5v
- classificar cada etapa em `light`, `medium`, `heavy` ou `critical`
- resolver o perfil sugerido com base na natureza da etapa
- abrir checkpoint obrigatorio antes de seguir
- pedir ao usuario para trocar manualmente o modelo no host/IDE quando apropriado
- aguardar resposta explicita do usuario
- registrar auditoria antes da continuidade

### fixed-model
- manter o modelo escolhido pelo usuario
- continuar classificando a etapa normalmente
- alertar quando a etapa exceder a capacidade esperada do modelo fixo
- abrir checkpoint obrigatorio para sugerir troca manual ou confirmacao de manutencao do modelo atual
- registrar a decisao do usuario e seguir sem fingir que houve otimizacao automatica

### host-native-routing
- o host pode oferecer seletor nativo ou roteamento automatico proprio
- o Neurali nao controla esse roteamento nativo
- o Neurali apenas classifica a etapa, sugere um perfil/modelo e pergunta se o usuario quer manter o comportamento nativo ou trocar manualmente
- a auditoria deve deixar claro que qualquer auto-routing pertence ao host, nao ao Neurali

## Classificacao de tarefa por etapa
### light
- inventario
- classificacao
- varredura factual
- checklist
- leitura de configuracoes
- docs simples

### medium
- planejamento
- sintese operacional
- revisao moderada multi-arquivo
- refactor moderado

### heavy
- arquitetura
- migracao
- debug complexo
- scaffold significativo
- execucao pesada

### critical
- auth
- seguranca
- pagamentos
- multi-tenant
- compliance
- upgrades sensiveis

## Perfis sugeridos
### economy-fast
Usar para etapas factuais, discovery, inventario e classificacao.

### balanced-general
Usar para planejamento, sintese moderada e revisao operacional sem exigir premium real.

### premium-reasoning
Usar para arquitetura, debug estrutural, migracao e decisoes com trade-off tecnico complexo.

### premium-maximum-governance
Usar para etapas criticas, com risco tecnico, financeiro ou regulatorio elevado.

## Regra obrigatoria de checkpoint
Antes de continuar qualquer etapa, o agente deve declarar:
- nivel da tarefa atual
- perfil de modelo sugerido
- rotulo do modelo sugerido
- motivo da sugestao
- se premium realmente e necessario
- se existe alternativa economica viavel
- que o Neurali nao trocara o modelo sozinho
- que a troca e manual e depende do usuario

## Regra de honestidade
A politica de modelo nunca substitui a politica de aprovacao.

A sugestao de modelo nunca pode ser descrita como troca real, economia real garantida ou roteamento automatico do Neurali.
