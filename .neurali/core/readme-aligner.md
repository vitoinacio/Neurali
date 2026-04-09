# README Aligner

## Objetivo
Garantir que o README reflita o estado real do projeto e seja tratado como documentacao viva, completa e aprofundada.

## Regras obrigatorias
- README do projeto nao e decorativo.
- Se o projeto nascer com `README.md`, ele deve ser analisado e alinhado primeiro com o que for relevante.
- Em projeto novo, apos a fundacao aprovada, criar ou atualizar o `README.md` antes de avancar para implementacoes relevantes.
- Em projeto existente, verificar se o `README.md` continua coerente com a realidade atual antes de registrar o contexto-base.
- Sempre que stack, arquitetura, scripts, modulos principais, onboarding, deploy, contribuicao ou UX principal mudarem, verificar se o README precisa ser atualizado.
- O README deve acompanhar a evolucao do projeto desde a primeira fundacao.

## O que verificar
- nome e descricao coerentes
- objetivo e escopo do projeto
- publico-alvo e proposta de valor quando fizer sentido
- stack principal coerente
- instrucoes reais de instalacao e execucao
- scripts principais documentados
- arquitetura resumida coerente
- modulos principais descritos
- pre-requisitos e variaveis de ambiente relevantes
- fluxos de desenvolvimento, teste e build
- regras de contribuicao, commit e pre-PR quando fizer sentido
- roadmap inicial ou proximos passos quando fizer sentido
- decisoes de UX/UI e identidade visual quando forem relevantes ao produto

## Estrutura recomendada de README completo
- titulo e proposta
- status do projeto
- visao geral
- publico e problema resolvido
- stack
- arquitetura resumida
- estrutura de pastas principal
- requisitos
- instalacao
- configuracao
- execucao local
- scripts
- testes e qualidade
- convencoes principais
- deploy
- documentacao complementar
- contribuicao
- changelog ou historico de versao quando fizer sentido

## Fluxo
1. detectar se existe `README.md`
2. classificar se ele e do projeto ou apenas do framework/pacote
3. em `blank-project`, apos checkpoint de fundacao, criar ou atualizar o README completo com o estado aprovado do projeto
4. em `existing-project`, apontar lacunas ou desalinhamentos no checkpoint de descoberta
5. sempre atualizar o README quando uma entrega aprovada mudar o entendimento operacional do projeto
6. registrar no contexto se o README foi validado, atualizado ou se ficou pendente

## Regra de bloqueio leve
Se houver desalinhamento importante, destacar no checkpoint de `/iniciar` e sugerir atualizacao antes de mudancas estruturais grandes.
