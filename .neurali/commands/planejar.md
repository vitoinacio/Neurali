# /planejar

Planeje com escopo estrito e contrato auditavel antes de executar.

## Regra central desta versao
A cada input, antes de qualquer tarefa, o workflow deve:
1. ler
2. entender
3. refinar
4. quebrar em etapas
5. quebrar em camadas quando a tarefa nao for trivial
6. prever impacto
7. abrir checkpoint obrigatorio
8. so apos aprovacao seguir

## Politica de modelo por etapa
Antes de planejar:
- classificar a etapa atual em `light`, `medium`, `heavy` ou `critical`
- resolver o perfil de modelo sugerido para a etapa
- abrir checkpoint manual obrigatorio
- pedir que o usuario troque manualmente o modelo se quiser seguir a sugestao
- continuar apenas apos resposta explicita
- registrar auditoria da sugestao e da resposta

## Entrega obrigatoria
### O que e pra fazer
- resumo objetivo

### Por que fazer
- justificativa objetiva

### Pedido entendido
- o que sera feito
- o que nao sera feito
- ambiguidades ou limites

### Etapas propostas
- lista ordenada

### Camadas propostas
- separacao por camadas quando necessario

### Contexto aplicado
- arquitetura relevante
- stack relevante
- restricoes relevantes

### Analise de impacto
- arquivos que serao alterados
- arquivos que podem ser criados
- operacao por arquivo
- impacto por arquivo
- arquivos protegidos
- riscos por arquivo ou grupo

### Regras que nao podem ser quebradas
- lista explicita de proibicoes aplicadas ao caso
- respeitar politica de `any`
- respeitar politica de `style` inline

### Contrato proposto
- abordagem pretendida
- criterios de aceite
- rollback
- ha execucao pesada? sim/nao
- bootstrap_mode: auto-step/manual
- retries previstos: 2
- task_tier: light/medium/heavy/critical
- suggested_model_profile:
- suggested_model_label:
- model_policy: manual-model-checkpoint/fixed-model/host-native-routing
- approval_first_mode: strict

### Checkpoint
Pergunte explicitamente:
"Posso seguir exatamente com este escopo, estas etapas, estas camadas, estes arquivos, estas regras e esta decisao de modelo registrada?"
