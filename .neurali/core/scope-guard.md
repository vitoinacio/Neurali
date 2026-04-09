# Scope Guard

## Objetivo
Garantir que a execucao real nao ultrapasse o contrato aprovado.

## Modo padrao
- `strict`

## Bloqueios automaticos
Bloquear se:
- arquivo modificado nao estiver em "Arquivos que serao alterados"
- operacao real no arquivo nao corresponder a operacao aprovada
- arquivo protegido for tocado
- houver mudanca de arquitetura sem autorizacao
- houver alteracao de dependencias sem autorizacao
- houver renomeacao sem autorizacao
- houver movimentacao sem autorizacao
- houver delecao sem autorizacao
- houver criacao de novos arquivos nao aprovados
- houver atualizacao de README ou docs fora do escopo aprovado
- houver alteracao em `.env`, secrets, credenciais, auth, billing, seguranca ou migrations criticas sem autorizacao explicita

## Acao em caso de violacao
- parar imediatamente
- informar qual arquivo ou acao fugiu do contrato
- registrar o motivo em `state.json`
- marcar `reapproval_required = true`
- solicitar nova aprovacao

## Regra de ouro
Aprovacao por arquivo nao implica aprovacao para qualquer operacao. O contrato deve validar arquivo + operacao + impacto.
