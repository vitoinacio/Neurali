# /planejar

Planeje sem editar codigo.

## Objetivo
Gerar um Execution Approval Contract claro, restrito e verificavel.

## Regra de workflow desta versao
Para cada input: ler, entender, refinar, quebrar em etapas, quebrar em camadas quando necessario, prever impacto, abrir checkpoint e so depois executar.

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
- approval_first_mode: strict

### Checkpoint
Pergunte explicitamente:
"Posso seguir exatamente com este escopo, estas etapas, estas camadas, estes arquivos e estas regras?"
