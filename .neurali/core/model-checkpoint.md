# Model Checkpoint Protocol

## Objetivo
Padronizar o checkpoint manual de modelo por etapa no Neurali 1.0.5v.

## Quando o checkpoint e obrigatorio
- no `/iniciar`, antes de discovery ou foundation relevante
- antes de `/planejar`
- antes de `/executar`
- antes de `/revisar`, `/testar` ou `/consolidar` quando a etapa mudar de tier, risco ou profundidade
- sempre que a classificacao da etapa mudar de `light` para `medium`, `heavy` ou `critical`
- sempre que a etapa deixar de ser economica e passar a justificar premium

## Sequencia obrigatoria
1. identificar a etapa atual
2. classificar a etapa em `light`, `medium`, `heavy` ou `critical`
3. resolver o perfil sugerido de modelo
4. justificar a sugestao de forma objetiva
5. informar se premium e realmente necessario ou se modelo economico ainda e viavel
6. declarar explicitamente que o Neurali nao troca o modelo sozinho
7. pedir que o usuario altere manualmente o modelo, se quiser seguir a sugestao
8. aguardar resposta explicita
9. registrar auditoria
10. so entao continuar

## Texto base do checkpoint
O agente deve comunicar algo equivalente a:

- etapa atual: <nome da etapa>
- task_tier: <light|medium|heavy|critical>
- suggested_model_profile: <perfil>
- suggested_model_label: <rotulo sugerido>
- reason_for_suggestion: <motivo>
- premium_required: <sim|nao>
- economy_viable: <sim|nao>
- observacao: o Neurali nao troca o modelo sozinho; se voce quiser seguir esta sugestao, faca a troca manualmente no host/IDE e me confirme.

## Pergunta obrigatoria
O checkpoint deve terminar com uma pergunta fechada e objetiva, por exemplo:
1. troquei manualmente para o sugerido e pode continuar
2. vou manter o modelo atual e pode continuar
3. quero outra sugestao de modelo
4. vou deixar o host decidir e pode continuar
5. parar aqui

## Regra de continuidade
- sem resposta explicita, nao continuar a etapa relevante
- resposta ambigua nao conta como confirmacao valida
- se o usuario quiser outra sugestao, recalcular e reabrir checkpoint

## Regra de honestidade
- nao declarar mudanca real sem confirmacao do usuario
- nao declarar economia real sem medicao externa ou evidencia do host
- nao declarar que o host aplicou exatamente o modelo sugerido quando isso nao puder ser confirmado
