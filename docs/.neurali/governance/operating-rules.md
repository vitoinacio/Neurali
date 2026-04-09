# Operating Rules

## Classificacao do /iniciar
- nao tratar a instalacao do Neurali como se fosse um projeto do usuario
- ignorar README do pacote, placeholders e arquivos internos do Neurali como prova de projeto existente
- exigir sinais fortes de runtime, codigo ou tooling de produto para classificar como `existing-project`

## Versionamento do Neurali
- o usuario pode escolher `tracked`, `ignored` ou `hybrid`
- o padrao atual e `tracked`
- a escolha deve ser registrada em `.neurali/git-mode.json`
- se o usuario mudar de ideia, atualizar `.gitignore` e a politica registrada

## Politica de modelo da versao 1.0.5v
- o usuario pode escolher `manual-model-checkpoint`, `fixed-model` ou `host-native-routing`
- o padrao atual e `manual-model-checkpoint`
- o Neurali nao troca o modelo sozinho
- antes de cada etapa relevante, o Neurali deve classificar a etapa, sugerir o perfil de modelo, abrir checkpoint obrigatorio e registrar auditoria
- sem resposta explicita do usuario ao checkpoint de modelo, a etapa nao continua
