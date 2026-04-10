# Model Routing Policy

## Objetivo
Definir uma politica simples, honesta e auditavel para recomendacao de modelo no Neurali 1.0.5v.

## Principio central desta versao
O Neurali nao troca o modelo sozinho.

Ele deve:
- classificar a etapa em `light`, `medium`, `heavy` ou `critical`
- sugerir o perfil de modelo mais eficaz e mais economico para a etapa atual
- abrir checkpoint obrigatorio antes de continuar
- pedir ao usuario para trocar manualmente o modelo quando desejar seguir a sugestao
- aguardar resposta explicita do usuario
- registrar auditoria clara da sugestao e da decisao tomada

## Modos suportados
### manual-model-checkpoint
- modo padrao desta versao
- classificar toda etapa relevante antes de planejar, executar, revisar ou consolidar
- resolver um perfil sugerido de modelo
- explicar por que aquela etapa pode usar modelo economico ou por que exige premium
- pausar obrigatoriamente e pedir ajuste manual do modelo ao usuario
- so continuar apos resposta explicita
- registrar auditoria por etapa

### fixed-model
- manter o modelo fixo escolhido pelo usuario
- continuar classificando a etapa e verificando adequacao
- quando a etapa parecer inadequada para o modelo atual, abrir checkpoint e perguntar se o usuario quer manter ou trocar manualmente
- se o usuario insistir em manter, registrar risco, limitacao ou perda esperada e seguir apenas com confirmacao explicita

### host-native-routing
- usado quando o usuario prefere o roteamento nativo do host/IDE
- o Neurali nao afirma controle sobre o host
- o Neurali continua classificando, sugerindo e auditando
- quando houver risco, custo premium potencial ou etapa sensivel, abrir checkpoint explicito
- registrar que a decisao operacional ficou sob responsabilidade do usuario e do host

## Classificacao obrigatoria por etapa
### light
Usar quando a etapa for principalmente factual, de leitura, inventario, checklist, extracao ou classificacao simples.

Perfil sugerido padrao:
- `economy-fast`

### medium
Usar quando a etapa exigir planejamento, consolidacao, revisao multi-arquivo moderada ou sintese intermediaria.

Perfil sugerido padrao:
- `balanced-general`

### heavy
Usar quando a etapa envolver arquitetura, debug complexo, migracao, multi-file grande ou trade-off tecnico real.

Perfil sugerido padrao:
- `premium-reasoning`

### critical
Usar quando a etapa tocar autenticacao, seguranca, pagamentos, multi-tenant, upgrade sensivel ou mudanca arquitetural sensivel.

Perfil sugerido padrao:
- `premium-maximum-governance`

## Regra especial de descoberta inicial em existing-project
Na primeira interacao de `/iniciar` em `existing-project`:
- usar `cost-optimized-existing-project-scan` como perfil preferencial
- priorizar um modelo pequeno/mini ou equivalente de baixo custo para leitura e consolidacao factual
- usar lotes pequenos de arquivos para reduzir janela de contexto
- extrair fatos antes de sintetizar opinioes
- evitar premium quando a tarefa ainda for so verificacao de estrutura, estilos, tokens e configs

## Estrutura minima do checkpoint manual
Antes de continuar, o agente deve informar explicitamente:
- etapa atual
- `task_tier`
- `suggested_model_profile`
- `suggested_model_label`
- `reason_for_suggestion`
- se premium e realmente necessario
- se a etapa pode ser feita com modelo economico
- que o Neurali nao faz a troca sozinho
- que o usuario deve trocar manualmente se quiser seguir a sugestao

## Respostas aceitas no checkpoint
O usuario pode responder, por exemplo:
- que trocou manualmente para o modelo sugerido
- que quer manter o modelo atual
- que quer outra sugestao
- que quer delegar ao roteamento nativo do host

## Regra de honestidade
- nunca dizer que houve troca automatica se o usuario nao confirmou
- nunca chamar sugestao de economia de economia real comprovada
- nunca dizer que o Neurali controlou o host
- nunca escalar modelo silenciosamente

## Regra
A politica de modelo nunca substitui a politica de aprovacao.
