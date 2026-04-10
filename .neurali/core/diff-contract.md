# Diff Contract

## Objetivo
Comparar o diff real com o contrato aprovado antes, durante e depois da execucao.

## Verificacoes obrigatorias
- todos os arquivos alterados estavam aprovados
- todas as operacoes estavam aprovadas
- nao houve criacao, movimento, renomeacao ou delecao fora do contrato
- nao houve impacto maior que o previsto
- nao houve violacao de areas protegidas

## Acao em caso de divergencia
- parar
- marcar `reapproval_required = true`
- registrar o desvio
- pedir nova aprovacao
