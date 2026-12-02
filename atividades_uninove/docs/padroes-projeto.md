# Análise de Design Patterns (Padrões de Projeto)

**Nome:** Fellipe Torres Costa  
**RA:** 926104161  
**Disciplina:** Arquitetura de Software  
**Curso:** Análise e Desenvolvimento de Sistemas - Uninove  

---

## 1. Conceito de Design Patterns
Design Patterns (Padrões de Projeto) são modelos de soluções reutilizáveis desenvolvidos para resolver problemas comuns encontrados durante a criação de sistemas orientados a objetos.

Seu principal objetivo é aproveitar soluções já conhecidas e aplicadas em outros projetos, evitando estruturas desorganizadas e retrabalho. A utilização desses padrões contribui para desenvolver códigos mais organizados, flexíveis e fáceis de testar, manter e ampliar.

---

## 2. Diferenças entre Padrão de Projeto e Framework
Embora sejam conceitos relacionados ao desenvolvimento de software, padrões de projeto e frameworks possuem finalidades diferentes:

- **Padrão de Projeto:** Representa uma solução conceitual que orienta a organização e a interação entre classes e objetos para resolver determinado problema. Exemplos: *Strategy*, *Factory Method* e *MVC*.
- **Framework:** Consiste em uma estrutura de software composta por códigos, bibliotecas e funcionalidades prontas que auxiliam na construção de aplicações. Exemplos: *Spring Boot* e *Hibernate*.

---

## 3. Arquitetura MVC (Model-View-Controller)
O padrão MVC surgiu na década de 1970 e tem como finalidade organizar uma aplicação em três componentes principais, separando as responsabilidades de cada parte do sistema:

1. **Model:** Responsável por representar os dados e concentrar as regras relacionadas ao funcionamento da aplicação. No projeto Rota Sul, pode ser representado por elementos como `Pedido` e `PedidoService`.
2. **View:** Corresponde à parte visual do sistema, responsável por apresentar informações e permitir a interação dos usuários, utilizando páginas HTML e interfaces desenvolvidas com Thymeleaf.
3. **Controller:** Atua como intermediário entre a interface e a lógica da aplicação, recebendo requisições, interpretando os dados enviados e encaminhando as operações necessárias, como ocorre no `PedidoController`.

A separação dessas responsabilidades facilita a manutenção do sistema, permitindo modificar a interface ou as regras de negócio sem comprometer diretamente os demais componentes.

---

## 4. Classificação dos Padrões GoF (Gang of Four)
Os 23 padrões de projeto clássicos apresentados no catálogo da *Gang of Four* são organizados em três categorias principais:

1. **Criacionais (Creational):** São padrões voltados ao processo de criação de objetos, permitindo controlar e organizar a instanciação sem deixar essa responsabilidade espalhada pelo código.
   - *Exemplo:* **Factory Method**, utilizado para centralizar a criação de objetos, como uma instância de `Ocorrencia`, evitando dependências diretas com sua implementação.

2. **Estruturais (Structural):** Definem maneiras de organizar e conectar classes e objetos, facilitando a construção de estruturas maiores e melhorando a reutilização dos componentes.
   - *Exemplos:* **Adapter**, utilizado para compatibilizar interfaces diferentes, e **Decorator**, que permite adicionar funcionalidades a objetos sem modificar sua estrutura original.

3. **Comportamentais (Behavioral):** Tratam da comunicação entre objetos e da distribuição de responsabilidades, tornando o comportamento do sistema mais flexível.
   - *Exemplo:* **Strategy**, aplicado ao cálculo de frete da Rota Sul, permitindo utilizar diferentes métodos de cálculo conforme a modalidade de entrega, sem precisar criar diversas condições `if/else` no código principal.