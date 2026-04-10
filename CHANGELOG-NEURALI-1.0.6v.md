# CHANGELOG - Neurali 1.0.6v

## Objetivo da versao
Consolidar a linha alpha 1.0.x como um workflow de agentes mais robusto, mais auditavel e mais previsivel para substituir a 1.0.5v.

## Mudancas principais
- reposicionamento oficial para `workflow de agentes`
- pipeline obrigatorio por input: ler -> entender -> refinar -> quebrar em etapas -> quebrar em camadas -> prever impacto -> checkpoint -> aprovacao -> execucao -> revisao
- checkpoint obrigatorio antes de qualquer escrita com: o que fazer, por que fazer, impacto, arquivos, riscos, proibicoes e regras inviolaveis
- nova politica de codigo em `/iniciar` para `any` e `style` inline
- `any` proibido por padrao, salvo permissao explicita
- `style` inline proibido por padrao, salvo permissao explicita
- reforco de scope guard para bloquear `any` e `style` inline quando proibidos
- reforco do contrato de aprovacao com etapas e camadas
- novas estruturas: `coding-policy.json`, `protected-surface.json`, `policy-pack-resolver`, `session-indexer`, `diff-contract`, `policy-packs`, `session-index.template.md`, `approved-changeset.template.md`

## Compatibilidade
- pensado para substituir a base 1.0.5v mantendo o protocolo approval-first
- mantem a politica de modelo sem prometer troca automatica de host
