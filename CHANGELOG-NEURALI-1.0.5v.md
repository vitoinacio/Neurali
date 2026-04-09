# Changelog - Neurali 1.0.5v

## Added
- novo modo `manual-model-checkpoint` como politica padrao de modelo
- novo modo `host-native-routing`
- protocolo de checkpoint manual de modelo por etapa
- protocolo de auditoria de sugestao/decisao de modelo
- template de auditoria `model-routing-audit.template.json`
- exemplo de auditoria em `docs/.neurali/sessions/example-feature/model-routing-audit.json`
- campos de estado para classificacao, sugestao, checkpoint e decisao do usuario

## Changed
- `smart-routing` deixa de ser o modo padrao e sai da politica oficial desta versao
- `/iniciar` agora exige checkpoint inicial de modelo antes de discovery/foundation aprofundada
- `/planejar` e `/executar` passam a respeitar classificacao por etapa + checkpoint + auditoria
- `pipeline-runner` ganha `GATE-M1`, `GATE-M2` e `GATE-M3`
- `docs/.neurali/*` atualizada para refletir a nova politica honesta de sugestao manual

## Removed
- pressuposto de que o Neurali escolhe ou troca automaticamente o melhor modelo por etapa
- linguagem que confunde sugestao de modelo com automacao real do host

## Notes
- a troca de modelo agora e manual e orientada por checkpoint
- qualquer economia real deve ser validada por evidencia externa do host/plano, nunca presumida pelo Neurali
