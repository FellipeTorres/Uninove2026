# Arquitetura Orientada a Serviços (SOA) - Rota Sul

- **Aluno:** Fellipe Torres Costa
- **RA:** 926104161
- **Disciplina:** Arquitetura de Software (Uninove 2026.2)
- **Aula:** 07 - Arquitetura Orientada a Serviços (SOA)

---

## 1. Formas de Comunicação Entre Componentes

| Modelo | Funcionamento no Case Rota Sul | Vantagens / Desvantagens |
|---|---|---|
| **Ponto a Ponto (Unicast)** | Envio de informações diretamente do Expedidor para um Motorista responsável por determinada entrega. | Comunicação objetiva e direcionada, porém apresenta maior dependência entre os participantes e limitações para expansão. |
| **Cliente-Servidor** | O sistema utilizado pelo lojista solicita ao servidor central os dados referentes aos pedidos e às entregas cadastradas. | Facilita a centralização das informações e o gerenciamento dos dados, mas depende da disponibilidade do servidor. |
| **Broadcast** | Envio de avisos gerais aos funcionários do armazém quando ocorre alguma alteração importante na operação logística. | Permite divulgar informações rapidamente para vários destinatários, mas pode gerar excesso de notificações e exige que os dispositivos estejam preparados para recebê-las. |

---

## 2. Elementos Fundamentais da Arquitetura SOA

1. **Provedor de Serviço (Service Provider):** Responsável por disponibilizar funcionalidades para outros componentes do sistema, como o serviço `PedidoServicePadrao`, que executa operações relacionadas aos pedidos.
2. **Consumidor de Serviço (Service Requester):** Componente que solicita e utiliza as funcionalidades disponibilizadas pelo provedor, como o `PedidoController`, responsável por encaminhar as requisições.
3. **Registro de Serviço (Service Registry / Broker):** Responsável por manter informações sobre os serviços disponíveis e facilitar sua localização pelos consumidores. Em arquiteturas SOA tradicionais, essa função pode ser realizada por um registro de serviços específico.

---

## 3. Redução do Acoplamento por Interfaces na Rota Sul
A utilização da interface `PedidoService`, separada de sua implementação `PedidoServicePadrao`, permite que o sistema trabalhe com diferentes estratégias de processamento sem modificar diretamente os componentes que utilizam o serviço.

Dessa forma, novas implementações podem ser adicionadas para atender situações específicas, como análise de pedidos de risco ou atendimento de clientes corporativos. O Spring realiza o gerenciamento e a injeção da implementação configurada, contribuindo para uma arquitetura mais flexível, organizada e simples de manter.