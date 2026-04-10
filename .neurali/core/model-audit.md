# Model Audit Protocol

## Objetivo
Garantir trilha clara, auditavel e honesta da recomendacao de modelo por etapa e da decisao tomada pelo usuario.

## Evento minimo por etapa
Cada etapa relevante deve gerar um registro com:
- `stage_name`
- `task_tier`
- `suggested_model_profile`
- `suggested_model_label`
- `reason_for_suggestion`
- `premium_required`
- `economy_viable`
- `checkpoint_presented`
- `user_response`
- `user_confirmed_model_change`
- `user_kept_current_model`
- `operator_action_required`
- `notes`
- `timestamp`

## Regras
- toda sugestao relevante de modelo deve ser auditada
- toda continuidade apos checkpoint deve ter resposta humana registrada
- se o usuario mantiver um modelo abaixo do sugerido, registrar limitacao e risco
- se o usuario delegar ao host, registrar que a decisao operacional ficou no host e no operador
- se a etapa for `critical`, registrar justificativa reforcada

## Regra de honestidade
- auditoria nao pode inventar confirmacao inexistente
- auditoria nao pode tratar sugestao como troca real
- auditoria nao pode tratar escolha manual do usuario como automacao do Neurali
