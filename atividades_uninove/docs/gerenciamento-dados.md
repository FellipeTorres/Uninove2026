# Análise de Frameworks e APIs para Gerenciamento de Dados

**Nome:** Fellipe Torres Costa  
**RA:** 926104161  
**Disciplina:** Arquitetura de Software  
**Curso:** Análise e Desenvolvimento de Sistemas - Uninove  

---

## 1. Importância da Persistência de Dados
Uma das principais responsabilidades de um sistema corporativo é garantir o armazenamento e a organização das informações de maneira permanente. Quando os dados são mantidos apenas na memória da aplicação, por exemplo, utilizando listas em Java, eles podem ser perdidos quando o programa é encerrado ou reiniciado.

Para evitar esse problema, são utilizados os **SGBDs (Sistemas de Gerenciamento de Banco de Dados)**, que permitem armazenar, consultar e modificar informações com segurança e eficiência. Entre as principais soluções estão os bancos relacionais, baseados em SQL, e os bancos não relacionais, conhecidos como NoSQL.

---

## 2. Histórico e Evolução: ODBC e JDBC
- **ODBC (Open Database Connectivity):** Desenvolvido como um padrão de conectividade que permite que diferentes aplicações acessem bancos de dados sem depender diretamente das particularidades de cada fabricante de SGBD.
- **JDBC (Java Database Connectivity):** API disponibilizada pelo Java para estabelecer conexões com bancos de dados, executar instruções SQL e recuperar resultados por meio de drivers específicos.

---

## 3. Comparação entre Framework e API de Persistência

A camada responsável pelo armazenamento de dados pode ser implementada utilizando frameworks ou APIs, que possuem características diferentes quanto ao gerenciamento e à utilização dos recursos:

| Característica | Framework de Persistência | API de Persistência |
| :--- | :--- | :--- |
| **Definição** | Ambiente estruturado que oferece recursos e mecanismos prontos para organizar e administrar as operações de persistência. | Conjunto de interfaces e funcionalidades que estabelece os recursos disponíveis para comunicação com a camada de dados. |
| **Controle de Fluxo** | Gerencia parte do funcionamento interno, incluindo operações de persistência e gerenciamento dos objetos. | O desenvolvedor utiliza diretamente os métodos e contratos disponibilizados pela API para realizar as operações. |
| **Exemplo no ecossistema Java** | **Spring Data JPA** / Hibernate | **JPA (Jakarta Persistence API)** |

---

## 4. Mapeamento Objeto-Relacional (ORM)
Um dos principais desafios no desenvolvimento de sistemas é integrar a programação orientada a objetos com bancos de dados relacionais, pois os dois modelos organizam as informações de maneiras diferentes.

- **Modelo Relacional:** Utiliza tabelas compostas por registros e colunas, estabelecendo relacionamentos por meio de chaves primárias (`PK`) e chaves estrangeiras (`FK`).
- **Modelo Orientado a Objetos:** Estrutura os dados por meio de classes, objetos, atributos, métodos, relacionamentos e mecanismos de herança.

O **ORM (Object-Relational Mapping)** funciona como uma solução para aproximar esses dois modelos. Ele permite relacionar classes Java às tabelas do banco de dados e transformar operações realizadas nos objetos em comandos SQL, como `SELECT`, `INSERT`, `UPDATE` e `DELETE`.

---

## 5. Padrão de Projeto Repository (Repository Pattern)
O **Repository Pattern** tem como objetivo separar as operações de acesso ao banco de dados das regras de negócio da aplicação, mantendo uma estrutura mais organizada e independente.

Na Rota Sul, a interface `PedidoRepository` define os métodos necessários para consultar e manipular os pedidos. Essa separação permite modificar a tecnologia utilizada para armazenar os dados, como substituir uma implementação em memória por outra conectada a um banco de dados através de JDBC, sem exigir alterações diretamente na camada de serviços (`Service`).