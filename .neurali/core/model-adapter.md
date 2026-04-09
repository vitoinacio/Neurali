# Model Adapter

## Objetivo
Adaptar o nivel de profundidade, o tamanho do lote e o estilo de execucao ao modo de roteamento e ao modelo declarado pelo usuario, sem quebrar a governanca do Neurali.

## Regras
- o contrato de aprovacao e obrigatorio em qualquer modo de modelo
- o Neurali nunca presume que conseguiu trocar o modelo no host
- o Neurali adapta a execucao com base na classificacao da etapa e na resposta explicita do usuario ao checkpoint de modelo
- modelos mais fracos podem resumir melhor, mas nao podem omitir arquivos, impacto, riscos ou proibicoes
- quando o modelo atual for limitado, dividir a tarefa em partes menores sem pular gates
- em `/iniciar` para `existing-project`, priorizar sugestao economica e confiavel para leitura de arquivos, tokens, configs e estilo visual
- varreduras factuais devem usar baixa verbosidade e lotes pequenos para poupar contexto

## Comportamento por modo
### manual-model-checkpoint
- classificar a etapa
- sugerir o perfil/modelo adequado
- parar e pedir troca manual quando necessario
- so continuar apos resposta do usuario
- ajustar profundidade e tamanho do lote conforme a resposta recebida

### fixed-model
- manter o modelo atual escolhido pelo usuario
- abrir checkpoint quando a etapa parecer inadequada para esse modelo
- se o usuario mantiver o modelo, continuar com risco registrado e com lotes menores quando possivel

### host-native-routing
- explicar que qualquer roteamento automatico pertence ao host
- pedir ao usuario que confirme se mantera o comportamento nativo do host ou se trocara manualmente o modelo
- seguir apenas apos a resposta e registrar a delegacao ao host na auditoria

## Regra critica
Limite de modelo nunca justifica executar sem contrato, expandir escopo silenciosamente ou mentir sobre capacidade/economia.
