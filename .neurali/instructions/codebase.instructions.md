---
applyTo: "**/*"
---
## Regras centrais de codigo
- nao expandir escopo sem aprovacao
- manter responsabilidade unica por arquivo sempre que possivel
- componentes devem ter um unico export principal por arquivo
- tamanho preferencial de componentes: ate 100 linhas
- alerta a partir de 150 linhas
- se um componente crescer demais ou misturar UI, estado complexo e regra de negocio, refatorar em subcomponentes, hooks, utilitarios, services, usecases ou viewmodels
- usar PascalCase para componentes e camelCase para utilitarios
- nao deixar README desalinhado com mudancas relevantes do projeto
- nao usar `any` por padrao; preferir tipos explicitos, generics, unions, interfaces e guards
- `any` so pode entrar quando a politica ativa permitir e com justificativa auditavel
- nao usar `style` inline por padrao; `style` inline so pode entrar quando a politica ativa permitir e com justificativa auditavel
