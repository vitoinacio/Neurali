# Model Audit Protocol

## Objetivo
Registrar, por etapa, a sugestao de modelo apresentada pelo Neurali e a decisao tomada pelo usuario.

## Campos minimos por entrada
- stage_name
- task_tier
- suggested_model_profile
- suggested_model_label
- reason_for_suggestion
- premium_required
- economy_viable
- checkpoint_presented
- user_response
- user_confirmed_model_change
- user_kept_current_model
- operator_action_required
- notes
- recorded_at

## Regras
- toda etapa classificada deve gerar auditoria quando houver checkpoint de modelo
- a auditoria deve separar claramente `sugestao do Neurali` de `decisao do usuario`
- a auditoria nunca pode afirmar que houve troca real automatica
- em `host-native-routing`, registrar explicitamente quando a decisao foi manter o roteamento nativo do host
- em `fixed-model`, registrar explicitamente quando o usuario escolheu manter o modelo apesar da advertencia

## Regra critica
Sem checkpoint apresentado e sem resposta do usuario, nao registrar a etapa como liberada para continuidade.
