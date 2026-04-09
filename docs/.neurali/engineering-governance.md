# Engineering Governance

Scripts, tooling, testes, coverage, hooks, CI/CD e env/config.

## Politica de modelo
- `manual-model-checkpoint`, `fixed-model` ou `host-native-routing` deve ser confirmado no `/iniciar`.
- O padrao da versao 1.0.5v e `manual-model-checkpoint`.
- O Neurali nao troca o modelo sozinho.
- Antes de cada etapa relevante, o Neurali deve classificar a tarefa, sugerir o perfil de modelo, abrir checkpoint obrigatorio e registrar auditoria da decisao do usuario.
- Em etapas `heavy` e `critical`, o sistema deve justificar claramente quando um perfil premium e sugerido.
- Se o usuario mantiver o modelo atual, a decisao deve ser registrada sem fingir adequacao automatica.
