# Design Governance

## Objetivo
Garantir que interfaces novas ou existentes evoluam com consistencia, legibilidade, identidade visual clara e criterio de escalabilidade.

## Regras principais
- toda interface deve ser classificada como `landing`, `dashboard` ou `app`
- toda descoberta visual deve extrair tipografia, paleta, tokens, css global, theme files e overrides relevantes
- toda interface deve receber um score de qualidade visual antes de um redesign mais profundo
- modernizacao deve usar `brand-safe redesign` quando a marca existente precisa ser preservada
- dark mode deve ter papeis claros para fundo, superficie, texto, borda, destaque e feedback

## Escala sugerida de score de qualidade visual
- 90-100: excelente consistencia visual e UX madura
- 75-89: boa base com pequenos ajustes
- 60-74: funcional, mas com inconsistencias importantes
- 40-59: qualidade irregular, precisa consolidacao
- 0-39: interface fragil, incoerente ou com problemas severos

## Checklist por tipo de interface
### landing
- proposta de valor clara acima da dobra
- CTA principal evidente
- hierarquia de secoes e ritmo visual
- prova social, confianca e fechamento coerentes
- navegacao simples e escaneavel

### dashboard
- foco em legibilidade de dados
- densidade visual controlada
- estados vazios, filtros e feedback claros
- prioridade correta de metricas e acoes
- tabelas, cards e navegacao consistentes

### app
- fluxo principal obvio
- componentes interativos consistentes
- formularios e feedback previsiveis
- navegacao, estados e acessibilidade coerentes
- escalabilidade visual entre modulos
