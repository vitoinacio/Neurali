# Heavy Execution Policy

## Objetivo
Padronizar como o Neurali deve agir em bootstrap pesado, instalacoes grandes, scaffolds longos e qualquer execucao com risco alto de demora, travamento ou falha de terminal.

## Regra principal
Quando a execucao for pesada, o modo padrao e `auto-step`.

`auto-step` significa:
- o agente executa automaticamente
- mas separa em etapas menores e verificaveis
- confirma o estado real entre as etapas
- nao encadeia tudo em um unico comando gigante quando isso aumentar risco

## O que conta como execucao pesada
Tratar como pesada quando houver um ou mais destes sinais:
- scaffold de framework (`create-next-app`, `vite`, `nest`, `expo`, `react-native`, `angular`, `nuxt`, etc.)
- instalacao de varias dependencias de uma vez
- setup de tecnologias com pos-instalacao ou geracao adicional (`shadcn`, `prisma`, `playwright`, `storybook`, `cypress`, ORMs, geradores de codigo)
- migrations, generators, builds longos ou downloads grandes
- comandos com historico de travamento, timeout ou variacao de ambiente

## Politica padrao
### bootstrap_mode padrao
- `auto-step`

### retries padrao
- tentar automaticamente ate 2 vezes no total quando a falha parecer transitoria
- nao repetir indefinidamente

### fallback obrigatorio
Se a segunda tentativa falhar:
1. parar
2. resumir exatamente o que foi concluido
3. listar o que falhou
4. sugerir o proximo comando seguro
5. sugerir alternativa mais estruturada
6. pedir checkpoint antes de novas tentativas amplas

## Estrategia obrigatoria de execucao em camadas
Sempre que possivel, dividir assim:
1. criar base do projeto
2. validar que a base existe e esta integra
3. instalar dependencias centrais
4. validar install/lockfile/scripts
5. instalar addons pesados separadamente
6. aplicar configuracoes e scaffolds auxiliares
7. validar novamente
8. so depois gerar codigo de negocio

## Regras operacionais
- nao encadear multiplas instalacoes pesadas em um unico comando sem necessidade
- validar saida e artefatos apos cada etapa
- preferir um unico gerador base por vez
- se o terminal encerrar, nao assumir sucesso completo
- sempre inspecionar a arvore/manifestos apos cada etapa importante
- se houver conflito entre melhores praticas oficiais atuais e a versao real do projeto, respeitar a versao real do projeto
- upgrades de versao so podem ser sugeridos como opcao separada, nunca assumidos

## Politica de versao e melhores praticas
### Novo projeto
- consultar sempre fontes oficiais atuais
- escolher versoes estaveis/GA/LTS adequadas
- verificar compatibilidade entre as tecnologias
- seguir melhores praticas oficiais atuais

### Projeto existente
- consultar sempre fontes oficiais atuais
- mas operar dentro da versao real do projeto
- adotar melhores praticas compativeis com essa versao
- se houver melhoria relevante disponivel apenas em versao mais nova, sinalizar como opcao de upgrade
- nao atualizar a versao do projeto sem pedido/aprovacao especifica

## Saida obrigatoria antes de execucao pesada
- classificar a execucao como pesada
- mostrar as etapas planejadas
- informar que o modo sera `auto-step`
- informar que o limite e 2 tentativas automaticas
- informar qual sera o fallback caso falhe
