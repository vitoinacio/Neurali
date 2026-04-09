# /planejar

Planeje sem editar codigo.

## Objetivo
Gerar um Execution Approval Contract claro, restrito e verificavel.

## Politica de modelo
- respeitar a politica definida no `/iniciar`
- classificar a etapa em `light`, `medium`, `heavy` ou `critical`
- resolver o perfil de modelo sugerido para a etapa atual
- abrir checkpoint manual de modelo antes de continuar quando exigido pela politica
- registrar auditoria da sugestao e da decisao do usuario
- se `fixed-model`, manter o modelo escolhido e apenas alertar quando ele ficar inadequado
- se `host-native-routing`, explicar que qualquer roteamento automatico pertence ao host

## Regras especiais para stacks e execucao pesada
Se o plano incluir criacao de projeto, scaffold, instalacoes grandes, addons pesados, migrations, geradores ou setup complexo:
- marcar explicitamente como `execucao pesada`
- planejar em `auto-step`
- dividir em camadas
- prever ate 2 tentativas automaticas
- prever fallback com resumo e proximo comando seguro

## Politica oficial de tecnologia
Antes de fechar stack, arquitetura dependente de framework, bibliotecas ou ferramentas:
- consultar fontes oficiais atuais
- em projeto novo, sugerir versoes estaveis/GA/LTS adequadas
- em projeto existente, respeitar a versao real do projeto e praticas compativeis
- upgrades so podem entrar como opcao separada

## Entrega obrigatoria
### Pedido entendido
- o que sera feito
- o que nao sera feito
- ambiguidades ou limites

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

### Contrato proposto
- abordagem pretendida
- criterios de aceite
- rollback
- ha execucao pesada? sim/nao
- bootstrap_mode: auto-step/manual
- retries previstos: 2
- task_tier: light/medium/heavy/critical
- model_policy: manual-model-checkpoint/fixed-model/host-native-routing
- suggested_model_profile: economy-fast/balanced-general/premium-reasoning/premium-maximum-governance
- approval_first_mode: strict

### Checkpoint
Pergunte explicitamente:
"Posso seguir exatamente com este escopo, estes arquivos, estas regras e esta politica de modelo para a etapa atual?"
