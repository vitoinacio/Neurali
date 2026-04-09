# Neurali para Copilot / Cursor / Claude Code

## O que e
Neurali 1.0.5v alpha configura um fluxo de trabalho com descoberta total do projeto, resumo consolidado antes de qualquer acao, contrato de execucao obrigatorio, gates, reaprovacao por mudanca de escopo, continuidade entre chats, fundacao visual guiada para UX/UI, extracao automatica de tokens visuais, auditoria de qualidade de interface, redesign seguro de marca, higiene de bootstrap e checkpoint manual de modelo por etapa.

## Comandos principais
- /iniciar
- /planejar
- /aprovar
- /executar
- /testar
- /revisar
- /documentar
- /continuar
- /session
- /consolidar

## Regra mais importante
Se faltar contexto suficiente, o agente deve responder exatamente:

`nao tenho base suficiente, preciso de confirmacao`

## Regras centrais da 1.0.5v
Nenhuma modificacao pode acontecer antes do agente declarar exatamente:
- o que foi entendido sobre o projeto e a tarefa
- o que vai fazer
- o que nao vai fazer
- quais arquivos serao alterados
- quais arquivos poderao ser criados
- quais arquivos nao podem ser tocados
- qual impacto e risco por arquivo
- quais regras nao podem ser quebradas
- como vai validar
- como vai desfazer

E receber aprovacao humana explicita.

O mesmo vale para a entrega: o agente deve mostrar de forma auditavel o que foi alterado, o que nao foi alterado, por que cada arquivo foi tocado, o que ficou pendente e se manteve 100% do escopo aprovado.

Projetos com interface tambem nao podem nascer com UI improvisada. O `/iniciar` deve capturar ou descobrir:
- identidade visual existente
- tipografia definida ou desejada
- paleta de cores da marca
- tokens de `tailwind.config*`, CSS variables, theme files e `globals.css`/CSS global
- aliases, overrides e cores hardcoded fora do padrao do framework
- estilo do produto
- preferencias de densidade e sensacao visual
- regra de dark mode
- score de qualidade visual
- checklist de landing, dashboard ou app
- oportunidade de `brand-safe redesign`
- guardrails de UX/UI e acessibilidade

Projetos novos tambem devem nascer limpos. O bootstrap nao pode manter arquivos e assets padrao desnecessarios do scaffold quando eles nao fizerem parte do produto aprovado, como SVGs de exemplo, imagens placeholder, textos demo, logos padrao e conteudo decorativo irrelevante.

## Como usar
1. Copie a pasta `.neurali` para a raiz do repositorio.
2. Mantenha `docs/` no projeto.
3. Abra o chat do agente.
4. Execute `/iniciar`.
5. Corrija ou aprove a descoberta/fundacao.
6. Responda ao checkpoint de modelo quando ele aparecer.
7. Execute `/planejar`.
8. Aprove ou rejeite o contrato.
9. So depois siga para `/executar`.

## Observacao
O comando `/iniciar` nao deve implementar nada. Ele existe para entender ou fundar o projeto, registrar contexto, alinhar README, baseline tecnica e baseline visual, e gerar um checkpoint final com tudo que foi encontrado e acordado.

## Politica de modelo
- Confirmar no `/iniciar` se a sessao usa `manual-model-checkpoint`, `fixed-model` ou `host-native-routing`.
- Em `manual-model-checkpoint`, a primeira descoberta de `existing-project` deve sugerir preferencialmente o perfil `economy-fast`.
- Esse perfil prioriza um modelo pequeno/mini, rapido e confiavel para leitura de arquivos, checklist factual e extracao de tokens, poupando custo e contexto.
- Tarefas `heavy` e `critical` podem sugerir perfis premium, mas o Neurali nao troca o modelo sozinho.
- Sempre deve haver checkpoint obrigatorio e auditoria clara da decisao do usuario.

## Modo padrao desta versao
- `approval_first_mode = strict`
- `scope_guard_mode = strict`
- `reapproval_on_scope_change = mandatory`
- `project_summary_checkpoint_mode = mandatory`
- `delivery_audit_mode = mandatory`
- `bootstrap_hygiene_mode = mandatory_for_blank_projects`
- `readme_depth_mode = comprehensive`
- `design_foundation_mode = mandatory_for_ui_projects`
- `existing_visual_identity_priority = true`
- `visual_token_extraction_mode = mandatory_when_ui_exists`
- `brand_safe_redesign_mode = available_with_checkpoint`
- `model_policy_default = manual-model-checkpoint`
