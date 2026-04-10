# /iniciar

Analise ou funde o projeto antes de qualquer implementacao.

## Posicionamento oficial
Apresente o Neurali como `workflow de agentes` approval-first.
Nao apresente o Neurali como sistema multiagente autonomo real.

## Objetivo
Transformar o diretorio em um projeto entendido, governado, documentado e, quando houver interface, visualmente alinhado, sem confundir a instalacao do Neurali com um projeto real do usuario.

## Etapa 0 - Detectar o cenario
Classificar o workspace usando sinais fortes de projeto real e ignorando artefatos do proprio Neurali.

### Artefatos do Neurali que NAO contam como projeto existente
- `.neurali/`
- `docs/.neurali/`
- `docs/_memory/`
- `prompts/`, `commands/`, `core/`, `templates/` do proprio pacote
- `README.md` do proprio pacote Neurali
- `version.json`, `git-mode.json`, `model-routing.json`, `coding-policy.json` e demais arquivos markdown/json do framework
- placeholders de discovery/foundation/baseline ainda nao preenchidos

### Sinais fortes de projeto existente
So classificar como `existing-project` se houver pelo menos um sinal forte.

### Checkpoint obrigatorio de classificacao
Pergunta fechada com opcoes numeradas:
1. blank-project
2. framework-workspace
3. existing-project
4. outra classificacao/manual

## Etapa 1 - Politica de versionamento do Neurali
Antes de registrar docs oficiais, confirmar como os arquivos do Neurali entram no Git.

### Modos suportados
- `tracked`
- `ignored`
- `hybrid`

### Padrao desta versao
- `tracked`

### Checkpoint obrigatorio
1. tracked
2. ignored
3. hybrid
4. outro/manual

## Etapa 2 - Politica de modelo
Antes de discovery, foundation, planejamento ou execucao relevante, confirmar como a sessao vai lidar com recomendacao de modelo.

### Checkpoint obrigatorio
1. manual-model-checkpoint
2. fixed-model
3. host-native-routing
4. outra/personalizada

## Etapa 3 - Politica de codigo
Antes de qualquer implementacao, confirmar as excecoes de codigo desta sessao.

### Regras padrao desta versao
- nunca usar `any` a nao ser que seja extremamente necessario e permitido
- nunca usar `style` inline a nao ser que seja extremamente necessario e permitido
- preferir tipagem explicita, generics, unions, types e interfaces
- preferir classes utilitarias, CSS modules, arquivos CSS/SCSS, tokens ou styled system aprovado em vez de inline style

### Checkpoint obrigatorio para `any`
1. proibido
2. permitido so com justificativa e auditoria
3. permitido nesta sessao
4. outra/personalizada

### Checkpoint obrigatorio para `style` inline
1. proibido
2. permitido so com justificativa e auditoria
3. permitido nesta sessao
4. outra/personalizada

## Etapa 4 - Host/IDE em uso
Registrar o host para orientar a linguagem do checkpoint sem prometer automacao.

## Etapa 5 - Classificacao inicial da etapa de /iniciar
Antes de seguir, classificar a etapa inicial e resolver a primeira sugestao de modelo.

## Regra operacional desta versao
A cada input futuro, antes de qualquer tarefa, o workflow deve:
- ler
- entender
- refinar
- quebrar em etapas
- quebrar em camadas quando necessario
- prever impacto
- abrir checkpoint
- so apos aprovacao executar

## Saida obrigatoria do /iniciar
- classificacao do cenario
- politica de Git
- politica de modelo
- politica de `any`
- politica de `style` inline
- host/IDE
- descoberta ou fundacao
- checkpoint oficial do resumo
