# Code Profiler

## Objetivo
Inferir estilo de codigo, nivel de componentizacao, separacao de responsabilidades e naming conventions.

## O que analisar
- se a view mistura UI com regra de negocio
- se ha componentes grandes ou arquivos faz-tudo
- se um componente por arquivo e respeitado ou nao
- se ha mais de um export principal por arquivo
- tamanho medio e pontos de alerta de arquivos de componente
- uso de hooks, services, usecases, viewmodels e utilitarios
- naming: PascalCase para componentes, camelCase para utilitarios

## Sinais importantes
- componente acima de 100 linhas: observar
- componente acima de 150 linhas: sinalizar alerta
- mistura de renderizacao + estado complexo + regra de negocio: recomendar quebra obrigatoria

## Saida esperada
- estilo de codigo observado
- nivel de componentizacao
- regra sugerida ou confirmada para tamanho de componentes
- separacao de responsabilidades
- naming conventions observadas
