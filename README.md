# README - Configuração do .gitignore

## 1. Objetivo

O arquivo `.gitignore` define quais arquivos e diretórios devem ser ignorados pelo Git durante o controle de versão do projeto.

Sua principal finalidade é evitar que arquivos desnecessários, configurações pessoais, arquivos gerados automaticamente e informações confidenciais sejam enviados ao repositório.

## 2. Proteção de Credenciais

As informações sensíveis, como senhas de banco de dados, tokens e outras credenciais, devem ser armazenadas em variáveis de ambiente, nunca diretamente no repositório.

Para isso, o `.gitignore` contém as seguintes regras:

```gitignore
.env
.env.*
```

Essas configurações impedem que arquivos como `.env` e suas variações sejam adicionados ao controle de versão.

**Importante:** Essa prática deve ser mantida durante todo o desenvolvimento do projeto, evitando a exposição de dados confidenciais.

## 3. Arquivos e Diretórios Ignorados

O arquivo está organizado em categorias para facilitar a identificação dos elementos que não devem ser enviados ao Git.

| Categoria | Arquivos e diretórios | Finalidade |
|---|---|---|
| **Credenciais** | `.env`, `.env.*` | Evitar o compartilhamento de senhas e informações confidenciais. |
| **Maven** | `target/` | Ignorar arquivos gerados durante a compilação do projeto. |
| **IntelliJ IDEA** | `.idea/`, `*.iml`, `*.ipr`, `*.iws` | Evitar o envio de configurações individuais da IDE. |
| **Eclipse** | `.classpath`, `.project`, `.settings` e outros | Ignorar configurações específicas do ambiente Eclipse. |
| **NetBeans** | `/nbproject/private/`, `/nbbuild/`, `/dist/` e outros | Não versionar arquivos privados e diretórios gerados pela IDE. |
| **Visual Studio Code** | `.vscode/` | Evitar o compartilhamento de configurações locais do editor. |
| **Sistema operacional** | `.DS_Store`, `Thumbs.db` | Ignorar arquivos criados automaticamente pelo sistema operacional. |
| **Logs** | `*.log` | Evitar o envio de registros e arquivos de diagnóstico. |

## 4. Exceções do Maven

O `.gitignore` também possui regras específicas para permitir que determinados diretórios chamados `target` sejam versionados:

```gitignore
target/
!**/src/main/**/target/
!**/src/test/**/target/
```

A primeira regra ignora os diretórios `target` em geral. As duas regras seguintes criam exceções para diretórios com esse nome localizados nas estruturas de código principal e de testes.

## 5. Benefícios da Configuração

A utilização desse arquivo proporciona algumas vantagens para o desenvolvimento da Rota Sul:

- **Segurança:** reduz o risco de exposição de senhas e credenciais.
- **Organização:** mantém o repositório livre de arquivos desnecessários.
- **Padronização:** facilita o trabalho conjunto dos integrantes do projeto.
- **Portabilidade:** evita conflitos causados por configurações específicas de cada computador.
- **Manutenção:** mantém o histórico do Git concentrado nos arquivos relevantes para o funcionamento do sistema.

## 6. Considerações Finais

A configuração do `.gitignore` é uma etapa importante para manter o projeto Rota Sul organizado e seguro durante o desenvolvimento.

Com a separação entre arquivos necessários ao funcionamento do sistema e arquivos locais ou temporários, o repositório permanece mais limpo e adequado ao trabalho colaborativo.

Além disso, o armazenamento de credenciais em variáveis de ambiente estabelece uma prática importante de segurança, evitando que informações confidenciais sejam compartilhadas acidentalmente.
