# Website Style Profiler

## Objetivo
Ler um site, app ou base existente para capturar identidade visual real antes de criar ou refatorar interfaces.

## O que extrair
- paleta de cores real ou aproximada
- tipografias em uso
- tom visual predominante
- tipo de layout: grid, cards, editorial, marketing, dashboard, minimalista, etc.
- radius, sombras, bordas e densidade
- padrao de componentes
- sinais de acessibilidade e problemas de contraste
- coerencia entre homepage, paginas internas e CTA
- consistencia entre brand tokens e o que esta realmente em `globals.css` ou CSS global

## Fontes de evidencia
- codigo fonte do projeto
- tokens, variaveis CSS, tailwind config, theme files, design tokens
- `globals.css`, `app.css`, `index.css`, `theme.css` e equivalentes
- assets, branding docs e styleguides
- site publicado quando existir

## Regras de extracao
- detectar cores mesmo quando estiverem em nomes personalizados fora do padrao do framework
- detectar overrides de framework que escondem a paleta real
- consolidar duplicidades e alias de token
- separar cor oficial, cor utilitaria, cor de componente e cor acidental/hardcoded
- nunca inferir marca nova se houver identidade suficiente no projeto existente

## Saida obrigatoria
- identidade visual detectada
- tokens e fontes encontradas
- elementos reutilizaveis
- inconsistencias encontradas
- recomendacoes de consolidacao
