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

## Operacao de modelo na 1.0.5v
- o Neurali nao troca o modelo sozinho
- toda etapa relevante deve ser classificada em `light`, `medium`, `heavy` ou `critical`
- toda etapa relevante deve gerar sugestao de perfil/modelo antes da continuidade
- toda sugestao relevante deve abrir checkpoint manual obrigatorio
- sem resposta explicita do usuario, a etapa relevante nao deve continuar
- a auditoria deve registrar a sugestao e a decisao tomada
