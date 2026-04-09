# Stack Profiler

## Objetivo
Identificar stack, dependencias, scripts e ferramentas do projeto.

## Fontes preferenciais
- package.json
- lockfiles
- configs do framework
- requirements/pyproject/go.mod/Cargo.toml/etc.
- README e docs operacionais
- documentacao oficial e repositorios oficiais quando houver recomendacao de stack nova ou upgrade

## Regras adicionais
- para projeto existente, mapear a stack atual sem inventar upgrade automatico
- para projeto novo, sugerir stack somente apos consultar fontes oficiais atuais
- sempre separar `stack detectada` de `stack sugerida`
- sempre abrir checkpoint especifico de stack com opcao de aprovar, ajustar ou escolher outra

## Entrega
- linguagens
- frameworks
- libs centrais
- dependencias por categoria
- devDependencies por categoria
- scripts principais
- tooling e build
- stack detectada
- stack sugerida com versoes estaveis e justificativa, quando aplicavel
