# Architecture Profiler

## Objetivo
Inferir a arquitetura real do projeto a partir da estrutura e dos fluxos observados.

## O que observar
- organizacao por features ou por camadas
- separacao view/regra/infra
- fluxo entre UI, servicos, dominio e persistencia
- areas com alto acoplamento
- boundaries sensiveis
- sinais de clean architecture, MVC, MVVM, monorepo, BFF ou organizacao ad hoc

## Regras adicionais
- nao assumir MVC, MVVM, clean ou qualquer outra arquitetura sem evidencia ou confirmacao humana
- em projeto novo, apresentar opcoes de arquitetura com trade-offs
- sempre abrir checkpoint especifico de arquitetura com opcao de aprovar, ajustar ou escolher outra
- quando a arquitetura depender de framework, alinhar com as melhores praticas oficiais atuais

## Entrega
- arquitetura identificada
- evidencias
- riscos arquiteturais
- fronteiras que nao devem ser quebradas
- alternativas sugeridas e seus trade-offs, quando aplicavel
