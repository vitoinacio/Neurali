# Approval Contract Protocol

Nenhuma alteracao pode comecar sem contrato aprovado.

## Objetivo
Transformar o pedido do usuario em um contrato de execucao verificavel, restrito, transparente e auditavel.

## Estrutura obrigatoria
### Pedido entendido
- resumo tecnico claro do pedido

### Por que fazer
- justificativa objetiva

### Objetivo
- resultado esperado

### Etapas propostas
- lista ordenada de etapas

### Camadas propostas
- separar por camadas quando a tarefa nao for trivial

### O que sera feito
- lista objetiva das acoes autorizadas

### O que nao sera feito
- lista objetiva das acoes fora do escopo

### Contexto aplicado
- arquitetura relevante
- stack relevante
- restricoes
- guardrails

### Arquivos que serao alterados
Para cada arquivo, declarar:
- caminho
- operacao: editar | criar | mover | renomear | deletar | configurar
- impacto: baixo | medio | alto | critico
- motivo
- validacao prevista

### Arquivos que podem ser criados
- caminho
- motivo
- impacto

### Arquivos protegidos
- lista explicita de caminhos proibidos

### Regras inviolaveis
- nunca usar `any` sem permissao quando a politica ativa o proibir
- nunca usar `style` inline sem permissao quando a politica ativa o proibir
- nao alterar dependencias sem aprovacao explicita
- nao alterar configs globais sem aprovacao explicita
- nao refatorar fora do escopo
- nao renomear arquivos sem aprovacao explicita
- nao mover arquivos sem aprovacao explicita
- nao deletar arquivos sem aprovacao explicita
- nao reestruturar arquitetura sem aprovacao explicita
- nao tocar em fluxos paralelos
- nao alterar README ou docs fora do escopo aprovado
- nao mexer em `.env`, secrets, credenciais ou tokens
- nao tocar em auth, billing, pagamentos, permissoes, seguranca ou migrations criticas sem aprovacao explicita

### Riscos
- riscos conhecidos

### Criterios de aceite
- como validar a entrega

### Rollback
- como desfazer com seguranca

### Checkpoint de aprovacao
- pergunta explicita de aprovacao
- lembrar que so os arquivos listados podem ser tocados
- lembrar que qualquer novo arquivo, nova operacao ou novo impacto exige reaprovacao

### Status
- draft | awaiting_approval | approved | rejected | superseded | reapproval_required

## Regra
Sem status `approved`, a execucao e proibida.

## Regra de revalidacao
Se o pedido mudar, se surgir novo arquivo, se surgir nova operacao ou se o impacto real exceder o contrato, o contrato atual deve ser marcado como `reapproval_required` ou `superseded`.
