# Model Checkpoint Protocol

## Objetivo
Padronizar o checkpoint manual de modelo por etapa na versao 1.0.5v.

## Sequencia obrigatoria
1. identificar a etapa atual
2. classificar a etapa em `light`, `medium`, `heavy` ou `critical`
3. resolver o perfil de modelo sugerido
4. justificar a sugestao com base em risco, volume e tipo de trabalho
5. declarar se premium e realmente necessario
6. declarar se existe alternativa economica viavel
7. pedir ao usuario para trocar manualmente o modelo ou confirmar a manutencao do atual
8. aguardar resposta explicita
9. registrar auditoria
10. so entao continuar

## Estrutura obrigatoria do checkpoint
### Checkpoint de modelo
- etapa atual
- task_tier
- suggested_model_profile
- suggested_model_label
- reason_for_suggestion
- premium_required
- economy_viable
- observacao de honestidade: `o Neurali nao troca o modelo sozinho; a troca e manual e depende do usuario`

### Pergunta obrigatoria
Usar pergunta fechada e objetiva, por exemplo:
1. ja troquei manualmente para o modelo sugerido, pode continuar
2. vou manter o modelo atual, pode continuar assim mesmo
3. quero outra sugestao de modelo para esta etapa
4. quero mudar o modo de roteamento desta sessao

## Regra de bloqueio
Sem resposta explicita do usuario, a etapa nao continua.

## Regra de fallback
Se o usuario mantiver o modelo atual:
- registrar `user_kept_current_model = true`
- reduzir lote/escopo operacional quando possivel
- explicitar limitacao e risco
- nao alegar economia ou adequacao que nao estejam comprovadas
