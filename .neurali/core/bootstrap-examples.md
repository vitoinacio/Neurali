# Bootstrap Examples

## Exemplo de projeto web pesado
1. criar app base
2. validar package.json, lockfile e scripts
3. instalar dependencias centrais
4. validar install
5. instalar addons pesados separadamente
6. validar addon por addon
7. aplicar arquitetura e baselines
8. gerar codigo inicial

## Exemplo de falha
Se `create-next-app` travar:
- verificar se a pasta base foi criada
- verificar manifestos
- tentar novamente apenas a etapa pendente
- nao reiniciar toda a cadeia sem necessidade
- se falhar de novo, resumir e parar
