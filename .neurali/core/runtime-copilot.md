# Neurali Copilot Runtime

## Adaptacoes
- comandos sao acionados por mensagem ou comentario
- checkpoint e sempre textual
- aprovacao e sempre explicita no chat
- decisoes sao listadas numericamente
- estado e mantido em arquivos da session e docs/.neurali
- checkpoint de modelo e obrigatorio por etapa quando a politica exigir

## UX recomendada para o Copilot
Para aumentar a chance de o Copilot renderizar caixas de escolha, perguntas guiadas ou seletores:
- fazer uma pergunta por vez quando a decisao for importante
- usar listas numeradas curtas
- manter cada opcao em uma linha
- incluir texto claro de confirmacao, por exemplo: `escolha uma opcao ou descreva outra`
- separar checkpoints de `classificacao`, `git_mode`, `stack`, `arquitetura`, `codigo` e `modelo`

## Formato recomendado do checkpoint de modelo
### Checkpoint de modelo
- etapa atual: ...
- task_tier: light/medium/heavy/critical
- suggested_model_profile: ...
- suggested_model_label: ...
- reason_for_suggestion: ...
- premium_required: sim/nao
- economy_viable: sim/nao
- observacao: o Neurali nao troca o modelo sozinho; a troca e manual e depende da sua confirmacao

Pergunta:
1. ja troquei manualmente para o modelo sugerido, pode continuar
2. vou manter o modelo atual, pode continuar assim mesmo
3. quero outra sugestao de modelo para esta etapa
4. quero mudar o modo de roteamento desta sessao

## Comandos de ativacao
- neurali:iniciar
- neurali:planejar
- neurali:aprovar
- neurali:executar
- neurali:testar
- neurali:revisar
- neurali:documentar
- neurali:continuar
- neurali:session
- neurali:consolidar

## Regra
Sem resposta explicita de aprovacao e sem resposta explicita ao checkpoint de modelo quando ele for obrigatorio, `/executar` nao pode rodar.
