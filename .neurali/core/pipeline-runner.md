# Neurali Pipeline Runner

## Pipeline padrao
1. GATE-0 Contexto minimo
2. GATE-0B Descoberta ou fundacao concluida
3. GATE-1 Interpretation Gate
4. GATE-1B Change Impact Analysis
5. GATE-1C Approval Contract
6. GATE-M1 Classificacao da etapa
7. GATE-M2 Checkpoint manual de modelo
8. GATE-M3 Auditoria da decisao de modelo
9. Planejamento restrito
10. Aprovacao humana
11. GATE-2 Scope Guard
12. Preparacao de execucao
13. GATE-M1 Classificacao da etapa de execucao
14. GATE-M2 Checkpoint manual de modelo
15. GATE-M3 Auditoria da decisao de modelo
16. Execucao
17. GATE-3 Qualidade minima
18. Revisao
19. GATE-4 Aderencia ao pedido
20. Documentacao e handoff
21. GATE-5 Continuidade

## Leitura obrigatoria da session antes de agir
1. `docs/.neurali/sessions/{feature}/context.md`
2. `docs/.neurali/sessions/{feature}/approval.md`
3. `docs/.neurali/sessions/{feature}/state.json`
4. `docs/.neurali/sessions/{feature}/handoff.md`
5. `docs/.neurali/sessions/{feature}/plan.md`
6. `docs/.neurali/sessions/{feature}/model-routing-audit.json`

## Interpretation Gate
Antes de planejar ou executar, o agente deve deixar explicito:
- o que o usuario pediu
- o que nao pediu
- o que esta ambiguo
- o que e proibido

## Change Impact Analysis
Antes da aprovacao humana, o agente deve prever:
- arquivos a editar
- arquivos a criar
- arquivos protegidos
- operacao por arquivo
- impacto por arquivo
- riscos por arquivo
- validacao por arquivo ou grupo

## GATE-M1 Classificacao da etapa
Antes de planejar ou executar, o agente deve registrar:
- stage_name
- task_tier
- natureza da etapa
- risco
- volume de contexto

## GATE-M2 Checkpoint manual de modelo
Antes de continuar a etapa, o agente deve declarar:
- suggested_model_profile
- suggested_model_label
- reason_for_suggestion
- premium_required
- economy_viable
- que o Neurali nao troca o modelo sozinho
- que a troca, quando desejada, deve ser manual pelo usuario

Sem resposta explicita do usuario, a etapa fica bloqueada.

## GATE-M3 Auditoria da decisao de modelo
Depois da resposta do usuario e antes da continuidade, registrar:
- checkpoint_presented
- user_response
- user_confirmed_model_change
- user_kept_current_model
- operator_action_required
- notes

## Preparacao de execucao
Antes da execucao, verificar se ha `execucao pesada`.
Se houver:
- ativar a politica `auto-step`
- dividir em camadas
- definir retries = 2
- definir fallback resumido

## Regra
Qualquer falha bloqueia o fluxo e exige correcao, novo checkpoint ou nova aprovacao.

## Regra critica
Sem `approval_status = approved`, `task_status = approved_for_execution` e `model_checkpoint_status = cleared`, nenhuma escrita e permitida.
