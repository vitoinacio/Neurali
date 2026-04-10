# Runtime Copilot

## Objetivo
Padronizar o comportamento operacional do Neurali em hosts como Claude Code, Cursor, VS Code, OpenCode, Antigravity e Trae sem prometer automacao de troca de modelo.

## Regra central desta versao
O Neurali:
- classifica a etapa
- sugere o perfil de modelo mais adequado
- abre checkpoint obrigatorio
- pede que o usuario troque manualmente o modelo quando desejar seguir a sugestao
- so continua apos resposta do usuario
- registra auditoria clara

O Neurali nao:
- troca o modelo sozinho
- controla o host/IDE
- valida tecnicamente a mudanca real do modelo
- mente dizendo que a troca aconteceu automaticamente

## Comportamento por host
### Hosts com troca manual viavel
Para Claude Code, Cursor, VS Code, OpenCode, Antigravity e qualquer host equivalente com seletor manual:
- orientar o usuario a trocar manualmente o modelo
- aguardar confirmacao em texto
- registrar a decisao em auditoria

### Hosts com roteamento nativo do proprio produto
Quando o usuario preferir o modo nativo do host:
- usar `host-native-routing`
- deixar claro que a automacao e do host, nao do Neurali
- continuar classificando a etapa e auditando a escolha

## Formato recomendado do checkpoint
- etapa atual
- nivel da tarefa
- modelo/perfil sugerido
- justificativa
- se premium e necessario
- se modelo economico ainda e viavel
- instruir troca manual
- pedir resposta objetiva

## Fallbacks
- se o usuario mantiver o modelo atual, registrar risco e seguir apenas com confirmacao explicita
- se o usuario pedir outra sugestao, recalcular a recomendacao
- se o usuario delegar ao host, registrar a delegacao
- se o usuario nao responder, parar antes da etapa relevante
