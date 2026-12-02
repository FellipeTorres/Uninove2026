# Representação Arquitetural em UML - Rota Sul

- **Aluno:** Fellipe Torres Costa
- **RA:** 926104161
- **Disciplina:** Arquitetura de Software (Uninove 2026.2)
- **Aula:** 05 - Arquitetura de Software e Representação em UML

---

## 1. Conceitos Fundamentais da UML
- **Origem:** A UML (Unified Modeling Language) foi desenvolvida a partir da união dos métodos de modelagem de Grady Booch, James Rumbaugh e Ivar Jacobson, conhecidos como "Os Três Amigos". Posteriormente, foi padronizada e passou a ser mantida pelo OMG (Object Management Group).
- **Objetivo Principal:** Oferecer uma linguagem visual padronizada para representar, documentar e compreender a estrutura e o comportamento de sistemas de software, facilitando a comunicação entre desenvolvedores e a análise de alterações na arquitetura.

---

## 2. Principais Diagramas UML Aplicados à Arquitetura de Software

| Diagrama | Tipo | Pergunta Principal que Responde |
|---|---|---|
| **Casos de Uso** | Comportamental | Quais usuários participam do sistema e quais operações podem realizar? |
| **Componentes** | Estrutural | Quais módulos compõem a aplicação e como eles se relacionam? |
| **Implantação (Deployment)** | Estrutural | Como os componentes do software são distribuídos entre servidores e dispositivos? |
| **Classes do Domínio** | Estrutural | Quais objetos representam as informações do negócio e como estão relacionados? |
| **Pacotes** | Estrutural | Como as classes e funcionalidades estão agrupadas e organizadas no projeto? |

---

## 3. Diagrama de Classes do Domínio (PlantUML)

Representação estrutural das 9 principais entidades do sistema Rota Sul, incluindo seus atributos e relacionamentos:

```plantuml
@startuml
skinparam classAttributeIconSize 0

class Cliente {
  - id : Long
  - nome : String
  - cnpj : String
}

class Pedido {
  - id : Long
  - dataCriacao : LocalDateTime
  - valorTotal : BigDecimal
  - status : String
}

class Remessa {
  - id : Long
  - codigoRastreio : String
  - dataEnvio : LocalDateTime
}

class Volume {
  - id : Long
  - pesoKg : Double
  - dimensoes : String
}

class Rota {
  - id : Long
  - origem : String
  - destino : String
}

class Veiculo {
  - id : Long
  - placa : String
  - modelo : String
}

class Motorista {
  - id : Long
  - nome : String
  - cnh : String
}

class Ocorrencia {
  - id : Long
  - descricao : String
  - dataHora : LocalDateTime
}

class Parceiro {
  - id : Long
  - nomeFantasia : String
  - apiEndpoint : String
}

Cliente "1" -- "0..*" Pedido : realiza >
Pedido "1" -- "1..*" Remessa : gera >
Remessa "1" -- "1..*" Volume : contem >
Remessa "0..*" -- "1" Rota : segue >
Rota "0..*" -- "1" Veiculo : aloca >
Veiculo "0..*" -- "1" Motorista : conduz >
Remessa "1" -- "0..*" Ocorrencia : registra >
Remessa "0..*" -- "0..1" Parceiro : repassa >

@enduml
```

---

## 4. Diagrama de Pacotes (PlantUML)

Organização dos módulos do projeto Rota Sul, demonstrando a separação das funcionalidades em camadas de apresentação, serviços, persistência e domínio:

```plantuml
@startuml
package "br.uni9.rotasul" {

  package "pedido" {
    package "pedido.web" {}
    package "pedido.service" {}
    package "pedido.repository" {}
    package "pedido.domain" {}
  }

  package "expedicao" {
    package "expedicao.web" {}
    package "expedicao.service" {}
    package "expedicao.repository" {}
    package "expedicao.domain" {}
  }

  package "rastreamento" {
    package "rastreamento.web" {}
    package "rastreamento.service" {}
    package "rastreamento.repository" {}
    package "rastreamento.domain" {}
  }

}

pedido.web ..> pedido.service
pedido.service ..> pedido.repository
pedido.service ..> pedido.domain
pedido.repository ..> pedido.domain

@enduml
```