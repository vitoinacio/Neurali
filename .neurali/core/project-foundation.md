# Project Foundation Protocol

Use este protocolo quando `/iniciar` detectar um projeto vazio ou sem estrutura real.

## Objetivo
Fundar o projeto com base em checkpoints guiados, sem tratar a instalacao do Neurali como se fosse o projeto do usuario.

## Regras de deteccao
- se houver apenas a estrutura do Neurali e docs base, classificar como `blank-project`
- nao usar README do pacote, nome do framework ou placeholders como nome do projeto do usuario
- confirmar a politica de versionamento do Neurali antes de consolidar a fundacao

## Perguntas base
- nome do projeto
- desenvolvedores
- ideia inicial
- publico-alvo
- problema que resolve
- tipo do projeto
- MVP prioritario
- restricoes tecnicas
- prazo e escopo inicial
- integracoes previstas
- necessidade de autenticacao, banco, SEO, multi-tenant e painel admin
- stack desejada ou aberta a sugestao
- arquitetura desejada ou aberta a sugestao
- padrao de codigo
- guardrails
- observabilidade minima
- estrategia de testes
- deploy alvo
- versionamento
- idioma do projeto e do codigo
- regras de commit, pre-commit e pre-PR
- politica de README e documentacao viva
- politica de versionamento do Neurali no Git

## Checkpoint visual obrigatorio para projetos com UI
Perguntar e registrar:
- existe identidade visual, marca, manual, logo ou site existente?
- existe tipografia oficial? se sim, qual e como sera fornecida?
- existe paleta oficial? se sim, registrar codigos de cor
- qual estilo desejado: minimalista, moderno, premium, vintage, editorial, corporativo, playful ou outro?
- qual sensacao o produto deve transmitir?
- o projeto sera light, dark ou ambos?
- ha referencias positivas e negativas?
- ha regras de UX/UI que precisam ser respeitadas?

## Checkpoints obrigatorios separados
1. classificacao do workspace
2. git_mode
3. identidade e ideia do projeto
4. stack
5. arquitetura
6. padrao de codigo
7. direcao visual e UX/UI
8. guardrails
9. resumo final de fundacao

## Regras de sugestao
- para stack: apresentar opcoes com versoes estaveis, justificativa e opcao `outra`
- para arquitetura: apresentar opcoes como MVVM, MVC, clean modular, feature-based ou outra, com trade-offs
- para codigo: apresentar opcoes de componentizacao, tamanho de arquivos, separacao de responsabilidades e exportacao por arquivo
- para visual: apresentar uma fundacao objetiva contendo tipografia, paleta, superficies, espacamento, radius, sombras, estilo de componentes e regra de dark mode
- sempre permitir ajuste parcial da sugestao

## Resumo final obrigatorio antes de criar qualquer projeto
O agente deve emitir um resumo completo e auditavel com:
- identidade do projeto
- objetivo
- publico-alvo
- tipo
- stack aprovada
- arquitetura aprovada
- padroes de codigo aprovados
- fundacao visual aprovada
- guardrails aprovados
- README esperado
- itens explicitamente fora do escopo inicial
- limpeza de bootstrap obrigatoria

## Higiene obrigatoria de bootstrap
Quando o projeto for criado do zero:
- remover assets, SVGs, imagens, logos, textos demo e exemplos padrao que nao facam parte do produto aprovado
- remover componentes, paginas, seeds, mocks ou estilos placeholder desnecessarios
- nao manter conteudo de scaffold apenas porque veio do framework
- registrar explicitamente o que foi removido como limpeza de bootstrap

## Saida obrigatoria
Emitir um checkpoint de fundacao antes de gravar docs oficiais.
