# Arquitetura em Três Camadas e MVC - Rota Sul

- **Aluno:** Fellipe Torres Costa
- **RA:** 926104161
- **Disciplina:** Arquitetura de Software (Uninove 2026.2)
- **Aula:** 06 - Arquitetura em 3 Camadas e a Evolução do MVC

---

## 1. Organização das Camadas no Contexto de Pedidos

| Camada | Pacote Java | Responsabilidade no Sistema |
|---|---|---|
| **Apresentação (Web)** | `br.uni9.rotasul.pedido.web` | Disponibilizar os endpoints REST, como `/pedidos`, por meio do componente `PedidoController`. |
| **Negócio (Service)** | `br.uni9.rotasul.pedido.service` | Concentrar as regras de negócio e realizar as validações necessárias utilizando o `PedidoService`. |
| **Acesso a Dados (Repository)** | `br.uni9.rotasul.pedido.repository` | Responsável pela persistência e recuperação das informações, utilizando o `PedidoRepository` para armazenamento em memória. |
| **Domínio (Domain)** | `br.uni9.rotasul.pedido.domain` | Representar os elementos centrais do sistema por meio de modelos de dados, como a entidade `Pedido`. |

---

## 2. Componentes e Independência Operacional

- **Componente:** Representa uma unidade funcional organizada em torno de uma responsabilidade específica do sistema. No contexto da Rota Sul, o módulo de Pedidos é um exemplo de componente dedicado ao gerenciamento dessas operações.
- **Independência de Falhas:** O serviço responsável pelos pedidos deve manter suas funções principais mesmo quando ocorrerem problemas em sistemas externos de parceiros. Dessa forma, uma falha na integração com outro serviço não deve interromper diretamente o funcionamento do módulo de pedidos.