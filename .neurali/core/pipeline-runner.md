# Neurali Pipeline Runner

## Pipeline padrao por input
1. GATE-0 Contexto minimo
2. GATE-0B Descoberta ou fundacao concluida
3. GATE-1 Interpretation Gate
4. GATE-1A Request Refinement
5. GATE-1B Task Breakdown
6. GATE-1C Layered Workflow Plan
7. GATE-1D Change Impact Analysis
8. GATE-1E Approval Contract
9. GATE-M1 Classificacao da etapa
10. GATE-M2 Checkpoint manual de modelo
11. GATE-M3 Auditoria da decisao de modelo
12. Planejamento restrito
13. Aprovacao humana
14. GATE-2 Scope Guard
15. GATE-2B Diff Contract Check
16. Preparacao de execucao
17. Execucao em camadas
18. GATE-3 Qualidade minima
19. Revisao
20. GATE-4 Aderencia ao pedido
21. Documentacao e handoff
22. GATE-5 Continuidade

## Leitura obrigatoria da session antes de agir
1. `docs/.neurali/sessions/{feature}/session-index.md` quando existir
2. `docs/.neurali/sessions/{feature}/context.md`
3. `docs/.neurali/sessions/{feature}/approval.md`
4. `docs/.neurali/sessions/{feature}/state.json`
5. `docs/.neurali/sessions/{feature}/handoff.md`
6. `docs/.neurali/sessions/{feature}/plan.md`
7. `docs/.neurali/sessions/{feature}/model-routing-audit.json`

## Interpretation Gate
Antes de planejar ou executar, o agente deve deixar explicito:
- o que o usuario pediu
- por que isso deve ser feito
- o que nao pediu
- o que esta ambiguo
- o que e proibido

## Request Refinement
Antes do contrato, o agente deve:
- refinar o pedido para linguagem tecnica clara
- remover generalidades e transformar em intencao verificavel
- explicitar pressupostos

## Task Breakdown
Antes da aprovacao humana, o agente deve quebrar a tarefa em:
- etapas
- subtarefas
- dependencias entre etapas
- checkpoints intermediarios se a execucao for longa

## Layered Workflow Plan
Se a tarefa nao for trivial, o agente deve separar em camadas, por exemplo:
- descoberta
- preparacao
- dominio/logica
- interface
- integracao
- validacao
- documentacao

## Change Impact Analysis
Antes da aprovacao humana, o agente deve prever:
- arquivos a editar
- arquivos a criar
- arquivos protegidos
- operacao por arquivo
- impacto por arquivo
- riscos por arquivo
- validacao por arquivo ou grupo

## Checkpoint obrigatorio antes de qualquer escrita
O checkpoint deve sempre mostrar:
- o que e pra fazer
- por que fazer
- impacto
- arquivos que vao ser modificados
- riscos
- o que nao deve ser feito
- regras inviolaveis

## Preparacao de execucao
Antes da execucao, verificar se ha `execucao pesada`.
Se houver:
- ativar a politica `auto-step`
- dividir em camadas
- definir retries = 2
- definir fallback resumido
- reavaliar a classificacao de modelo por etapa

## Regra
Qualquer falha bloqueia o fluxo e exige correcao, novo checkpoint ou nova aprovacao.

## Regra critica
Sem `approval_status = approved`, `task_status = approved_for_execution` e checkpoint de modelo respondido para a etapa atual, nenhuma escrita e permitida.
