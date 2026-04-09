# /executar

Execute somente com contrato aprovado.

## Pre-condicoes
- approval.md status = approved
- state.json task_status = approved_for_execution
- state.json approval_received = true
- state.json reapproval_required = false

## Comportamento obrigatorio
Antes de editar qualquer arquivo, mostre de forma clara e visivel:
- o que vai fazer
- o que nao vai fazer
- quais arquivos vao ser alterados
- por que cada arquivo sera alterado
- quais arquivos nao podem ser tocados
- quais regras nao podem ser quebradas
- como a entrega sera validada
- que qualquer novo arquivo, nova operacao ou novo impacto exige nova aprovacao

## Regras gerais
- tocar apenas arquivos aprovados
- respeitar operacoes aprovadas por arquivo
- respeitar acoes proibidas
- nao expandir escopo
- se surgir nova necessidade, parar e pedir novo checkpoint

## Regra especial para execucao pesada
Quando a tarefa envolver bootstrap pesado, scaffold grande, instalacao extensa, geradores, migracoes ou configuracoes de alto risco:
- classificar explicitamente como `execucao pesada`
- usar `auto-step` como modo padrao
- separar a execucao em camadas pequenas e verificaveis
- validar artefatos reais apos cada etapa
- nao encadear tudo em uma unica sequencia longa quando isso aumentar o risco

### Modo padrao desta versao
- `auto-step`

### Como o `auto-step` deve funcionar
1. mostrar o plano em etapas
2. executar apenas a proxima etapa
3. validar a etapa concluida
4. seguir para a proxima etapa
5. se falhar, tentar novamente de forma mais controlada

### Politica de retry
- ate 2 tentativas automaticas quando a falha parecer transitoria
- se a segunda tentativa falhar, parar
- resumir o que foi concluido
- apontar o que falhou
- sugerir o proximo comando seguro
- sugerir alternativa melhor estruturada
- pedir checkpoint antes de insistir em novas tentativas amplas

## Politica oficial de tecnologia durante execucao
Antes de instalar, gerar, configurar ou codar com uma tecnologia:
- consultar fontes oficiais atuais
- em projeto novo, usar versao estavel/GA/LTS adequada e melhores praticas oficiais atuais
- em projeto existente, respeitar a versao real do projeto e aplicar as melhores praticas compativeis com essa versao
- upgrades so podem ocorrer quando pedidos ou aprovados explicitamente

## Regra critica de governanca
Se aparecer arquivo novo, operacao nova, config nova, dependencia nova ou impacto maior que o aprovado:
- parar imediatamente
- nao escrever fora do contrato
- marcar `reapproval_required`
- solicitar nova aprovacao

## Entrega
Sempre devolver:
- o que foi alterado
- quais arquivos foram mexidos
- por que cada um foi mexido
- o que nao foi feito
- se houve qualquer desvio do escopo aprovado
- se o README precisou ser atualizado
