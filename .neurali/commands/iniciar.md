# /iniciar

Analise ou funde o projeto antes de qualquer implementacao.

## Objetivo
Transformar o diretorio em um projeto entendido, governado, documentado e, quando houver interface, visualmente alinhado, sem confundir a instalacao do Neurali com um projeto real do usuario.

## Etapa 0 — Detectar o cenario
Classificar o workspace usando sinais fortes de projeto real e ignorando artefatos do proprio Neurali.

### Artefatos do Neurali que NAO contam como projeto existente
- `.neurali/`
- `docs/.neurali/`
- `docs/_memory/`
- `prompts/`, `commands/`, `core/`, `templates/` do proprio pacote
- `README.md` do proprio pacote Neurali
- `version.json`, `git-mode.json`, `model-routing.json` e demais arquivos markdown/json do framework
- placeholders de discovery/foundation/baseline ainda nao preenchidos

### Sinais fortes de projeto existente
So classificar como `existing-project` se houver pelo menos um sinal forte, por exemplo:
- `package.json` com scripts/dependencies reais de app
- lockfiles de runtime reais
- `src/`, `app/`, `pages/`, `components/`, `server/`, `api/`, `backend/`, `frontend/`
- `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`, `.csproj`
- configs de framework, build, lint, testes ou docker do produto
- modulos, codigo-fonte, testes, endpoints, migrations ou schemas de produto

### Cenarios validos
- `blank-project`: so existe o Neurali ou estrutura administrativa sem codigo real do produto
- `framework-workspace`: o diretorio atual e o proprio repositorio/pacote do Neurali
- `existing-project`: ha evidencias fortes de um projeto real do usuario

### Checkpoint obrigatorio de classificacao
Pergunta fechada com opcoes numeradas:
1. blank-project
2. framework-workspace
3. existing-project
4. outra classificacao/manual

## Etapa 1 — Politica de versionamento do Neurali
Antes de registrar docs oficiais, confirmar como os arquivos do Neurali entram no Git.

### Modos suportados
- `tracked`: versiona tudo do Neurali
- `ignored`: ignora tudo do Neurali no Git
- `hybrid`: versiona apenas parte governada/essencial

### Checkpoint obrigatorio de git_mode
1. tracked
2. ignored
3. hybrid
4. outra politica/manual

## Etapa 2 — Politica de modelo
Confirmar a politica de modelo da sessao antes de qualquer descoberta/fundacao detalhada.

### Modos suportados
- `manual-model-checkpoint`
- `fixed-model`
- `host-native-routing`

### Regras
- o padrao desta versao e `manual-model-checkpoint`
- o Neurali nao troca o modelo sozinho
- o Neurali apenas classifica a etapa, sugere o modelo mais adequado, abre checkpoint obrigatorio e aguarda a resposta do usuario
- a troca do modelo, quando desejada, e feita manualmente pelo usuario no host/IDE
- o sistema nao pode mentir dizendo que houve troca real automatica

### Checkpoint obrigatorio de model_policy
1. manual-model-checkpoint
2. fixed-model
3. host-native-routing
4. outra politica/manual

## Etapa 3 — Checkpoint inicial de host/IDE
Registrar o ambiente operacional principal da sessao.

### Hosts comuns
1. Claude Code
2. Cursor
3. VS Code
4. OpenCode
5. Antigravity
6. Trae
7. outro/manual

## Etapa 4 — Classificacao da etapa inicial e checkpoint de modelo
Antes de iniciar descoberta ou fundacao:
- classificar a etapa inicial
- resolver o perfil de modelo sugerido
- justificar a sugestao
- parar obrigatoriamente em checkpoint
- pedir ao usuario para trocar manualmente o modelo antes de seguir
- registrar a decisao do usuario

### Estrutura obrigatoria
- task_tier
- suggested_model_profile
- suggested_model_label
- reason_for_suggestion
- premium_required
- economy_viable
- observacao de honestidade: `o Neurali nao troca o modelo sozinho; a troca e manual e depende do usuario`

### Pergunta obrigatoria
1. ja troquei manualmente para o modelo sugerido, pode continuar
2. vou manter o modelo atual, pode continuar assim mesmo
3. quero outra sugestao de modelo para esta etapa
4. quero mudar o modo de roteamento desta sessao

## Etapa 5 — Fluxo por cenario
### existing-project
- usar descoberta factual primeiro
- priorizar perfil `economy-fast` quando a etapa for leitura, inventario, tokens, checklist ou varredura de configuracao
- escalar apenas quando houver sintese relevante, risco tecnico ou arquitetura

### blank-project
- coletar identidade do projeto
- abrir checkpoints obrigatorios de stack, arquitetura, codigo e fundacao visual
- usar `balanced-general` para sintese guiada e `premium-reasoning` apenas quando a fundacao exigir trade-offs tecnicos mais profundos

### framework-workspace
- reconhecer explicitamente que o workspace atual e o proprio framework Neurali
- evitar interpretar os artefatos do framework como projeto do usuario
- aplicar a mesma politica de modelo com checkpoint manual antes de etapas relevantes

## Regra
Nenhuma descoberta aprofundada, fundacao, planejamento ou execucao pode seguir sem a confirmacao da politica de modelo e sem o checkpoint inicial de modelo quando ele for obrigatorio.
