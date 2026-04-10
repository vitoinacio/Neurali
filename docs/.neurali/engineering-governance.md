# Engineering Governance

Scripts, tooling, testes, coverage, hooks, CI/CD e env/config.

## Politica de modelo
- `manual-model-checkpoint`, `fixed-model` ou `host-native-routing` deve ser confirmado no `/iniciar`.
- O padrao desta versao e `manual-model-checkpoint`.
- Antes de cada etapa relevante, o Neurali deve classificar a tarefa, sugerir o perfil/modelo e abrir checkpoint manual obrigatorio.
- O Neurali nao troca o modelo sozinho e nao afirma controle sobre o host.
- A decisao do usuario sobre troca manual, manutencao do modelo atual ou delegacao ao host deve ser auditada.
