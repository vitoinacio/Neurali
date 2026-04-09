# Design Token Extractor

## Objetivo
Extrair automaticamente sinais visuais reais do projeto antes de qualquer redesenho ou consolidacao de baseline.

## Fontes obrigatorias
- `tailwind.config.js`, `tailwind.config.ts`, `tailwind.config.cjs`, `tailwind.config.mjs`
- `globals.css`, `app.css`, `index.css`, `theme.css` e arquivos globais equivalentes
- CSS variables em `:root`, `[data-theme]`, `.dark`, temas customizados e providers
- arquivos de tema, tokens, constantes de cor, design-tokens, theme objects e system tokens
- componentes base que centralizam tema ou variants

## O que extrair
- tokens de cor oficiais e aliases
- variaveis CSS e seus valores
- families, fallbacks e escalas tipograficas
- radius, sombras, espacamento e z-index semanticos quando existirem
- cores hardcoded recorrentes fora do sistema oficial
- nomes customizados de paleta fora do padrao do framework
- divergencias entre `globals.css`, theme files e config do framework

## Classificacao obrigatoria
Separar tudo em:
- `official-brand-tokens`
- `semantic-ui-tokens`
- `framework-default-overrides`
- `custom-named-palette`
- `hardcoded-colors`
- `legacy-orphan-tokens`

## Saida obrigatoria
- lista consolidada de tokens encontrados
- fonte de cada token
- conflitos e duplicidades
- suspeitas de palette paralela
- recomendacao de consolidacao
