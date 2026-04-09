# Code Standards Baseline

Documento oficial dos padroes de codigo observados ou aprovados.

## Regras oficiais da versao 1.3.4v
- registrar componentizacao, tamanho de arquivo e separacao de responsabilidades
- registrar se um componente por arquivo e obrigatorio ou nao
- registrar quando usar hooks, services, usecases ou viewmodels
- tratar README como documentacao viva alinhada ao estado real do projeto

## Guardrail oficial de componentes
Um componente deve possuir uma unica responsabilidade, um unico export principal por arquivo e tamanho preferencial de ate 100 linhas ou menos. A partir de 150 linhas deve gerar alerta e ser avaliado para quebra obrigatoria. Se misturar renderizacao, estado complexo e regra de negocio, deve ser refatorado em subcomponentes, hooks, utilitarios ou camadas apropriadas.

## Convencoes oficiais de nomenclatura
- PascalCase para componentes
- camelCase para utilitarios
- hooks no padrao `useX`

## Campos para registrar por projeto
- regra de um componente por arquivo:
- limite preferencial de linhas por componente:
- alerta de linhas:
- estrategia para quebrar arquivos grandes:
- separacao entre view e regra de negocio:
- uso de hooks/services/usecases/viewmodels:
