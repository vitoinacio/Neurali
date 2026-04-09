# Official Technology Research Protocol

## Objetivo
Garantir que recomendacoes de stack, framework, arquitetura guiada por framework e melhores praticas usem informacao atual e oficial.

## Quando usar
- sempre que sugerir uma stack nova em `blank-project`
- sempre que sugerir upgrade, escolha de framework ou ferramenta em `existing-project`
- sempre que a recomendacao depender de versao, compatibilidade ou melhores praticas atuais
- sempre antes de instalar, gerar, configurar ou codar com tecnologias relevantes

## Fontes prioritarias
1. documentacao oficial
2. repositorio oficial
3. release notes / changelog oficial
4. guia oficial de upgrade ou migracao
5. matriz oficial de compatibilidade, quando existir

## Politica de versao
### Projeto novo
- identificar a versao estavel/GA/LTS adequada
- priorizar melhor suporte atual e melhores praticas oficiais atuais

### Projeto existente
- primeiro identificar a versao real usada no projeto
- aplicar melhores praticas compativeis com essa versao
- nao assumir upgrade silencioso
- se houver beneficios importantes em versao mais nova, registrar como opcao separada de upgrade

## Checklist obrigatorio
- identificar a ultima versao estavel/GA/LTS adequada ou a versao real do projeto
- confirmar compatibilidade entre stack principal e dependencias-chave
- verificar breaking changes relevantes
- verificar recomendacoes oficiais de estrutura, roteamento, testes, build, deploy e organizacao
- priorizar opcoes com melhor suporte e ecossistema atual
- evitar sugerir versoes antigas apenas por memoria

## Saida obrigatoria
Ao sugerir tecnologia, registrar:
- tecnologia
- versao estavel recomendada ou versao atual do projeto
- fonte oficial consultada
- motivo da escolha
- compatibilidades observadas
- alternativas consideradas
- riscos ou limitacoes
- se ha opcao de upgrade separada
