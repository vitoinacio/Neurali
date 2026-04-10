# Model Adapter

## Objetivo
Adaptar o nivel de profundidade e o tipo de execucao ao modelo que o usuario declarou estar usando, sem quebrar a governanca do Neurali.

## Principios
- o contrato de aprovacao e obrigatorio em qualquer modelo
- o Neurali nao troca modelo automaticamente
- o Neurali adapta a estrategia ao que o usuario confirmou no checkpoint
- limitacao de modelo nunca justifica omitir arquivos, impacto, riscos, validacoes ou proibicoes

## Regras
- classificar a etapa antes de planejar, executar, revisar ou consolidar
- resolver o perfil sugerido e apresentar justificativa curta e objetiva
- aguardar a resposta do usuario sobre troca manual, manutencao do modelo atual ou delegacao ao host
- adaptar a profundidade da execucao ao modelo confirmado pelo usuario
- quando o modelo confirmado for limitado, dividir a tarefa em partes menores sem pular gates
- em `/iniciar` para `existing-project`, priorizar perfil economico e confiavel para leitura de arquivos, tokens, configs e estilo visual
- varreduras factuais devem usar baixa verbosidade e lotes pequenos para poupar contexto
- tarefas `heavy` e `critical` devem gerar recomendacao premium, mas so podem seguir apos checkpoint e resposta do usuario
- se o usuario mantiver um modelo abaixo do sugerido, registrar risco, limitacao esperada e necessidade de maior verificacao humana

## Comportamento por modo
### manual-model-checkpoint
- operar com base no modelo que o usuario diz estar usando apos o checkpoint
- se o usuario nao responder, nao continuar a etapa relevante

### fixed-model
- assumir o modelo fixo como estado atual
- quando a etapa exceder a capacidade esperada, abrir checkpoint e registrar o risco caso o usuario mantenha o modelo

### host-native-routing
- nao assumir qual modelo o host escolheu de fato
- tratar a execucao como delegada ao host por decisao humana
- registrar que a verificacao operacional da troca real nao faz parte do Neurali

## Regra critica
Limite de modelo nunca justifica executar sem contrato, expandir escopo silenciosamente ou afirmar uma troca que nao foi confirmada pelo usuario.
