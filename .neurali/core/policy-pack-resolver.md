# Policy Pack Resolver

## Objetivo
Resolver quais packs de politica e guardrails devem ser aplicados ao contexto atual antes do planejamento ou da execucao.

## Packs base desta versao
- `base`
- `frontend`

## Regras
- sempre aplicar `base`
- aplicar `frontend` quando houver UI, CSS, estilos, temas, paginas ou componentes visuais
- packs adicionais podem reforcar regras, mas nunca relaxar governanca sem checkpoint aprovado
