# Registro de Decisões Arquiteturais - Rota Sul

- **Aluno:** Fellipe Torres Costa
- **RA:** 926104161
- **Disciplina:** Arquitetura de Software (Uninove 2026.2)
- **Aula:** 02 - Padrões de Projeto e Frameworks

---

## 1. Mapeamento de Frameworks
Escolhas de tecnologias e componentes reutilizáveis utilizados na estruturação do projeto Rota Sul:

| Framework / Biblioteca | Papel na Arquitetura | Responsabilidade no Sistema Rota Sul |
|---|---|---|
| **Spring Boot 3.3.4** | Framework Principal | Facilitar a configuração e execução da aplicação, oferecendo gerenciamento de dependências e inicialização do servidor. |
| **Spring Data JPA / Hibernate** | Camada de Persistência | Realizar a comunicação entre os objetos da aplicação e o banco de dados MySQL, facilitando operações de consulta, inclusão, alteração e exclusão. |
| **Spring Web (MVC)** | Camada de Comunicação Web | Disponibilizar endpoints e controlar as requisições HTTP relacionadas ao gerenciamento de entregas, pedidos e consultas de informações. |

---

## 2. Mapeamento de Padrões de Projeto (Design Patterns)
Padrões de desenvolvimento utilizados como referência para organizar e estruturar o sistema Rota Sul:

| Padrão (Pattern) | Categoria | Aplicação Prática no Case Rota Sul |
|---|---|---|
| **MVC (Model-View-Controller)** | Arquitetural | Organizar o sistema em camadas distintas, separando a interface desenvolvida com Thymeleaf, os controladores e as regras de negócio. |
| **Repository Pattern** | Acesso a Dados | Centralizar as operações de comunicação com o banco de dados, facilitando o gerenciamento de informações relacionadas a `Pedido`, `Remessa` e `Volume`. |
| **Inversion of Control (IoC) / Dependency Injection** | Criação / Estrutural | Permitir que o Spring controle a criação e o gerenciamento dos componentes, fornecendo automaticamente as dependências necessárias para cada serviço.