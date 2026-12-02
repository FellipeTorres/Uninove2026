# Arquitetura de Sistemas Colaborativos - Rota Sul

- **Aluno:** Fellipe Torres Costa
- **RA:** 926104161
- **Disciplina:** Arquitetura de Software (Uninove 2026.2)
- **Aula:** 04 - Arquitetura de Sistemas Colaborativos

---

## 1. Modelos de Comunicação e Controle de Concorrência

### Comunicação Síncrona e Assíncrona
- **Síncrona:** Utilizada na verificação de saldo e limite de crédito do lojista, assim como na consulta de disponibilidade de produtos no armazém. Nessas operações, o solicitante precisa aguardar uma resposta imediata para continuar o processo.
- **Assíncrona:** Empregada na atualização das informações de rastreamento das entregas realizadas pela frota ou por transportadoras parceiras, além do envio de notificações sobre mudanças de status. O processamento acontece em segundo plano, sem manter a operação inicial bloqueada.

### Controle de Concorrência no Sistema Rota Sul
- **Pessimistа:** Utilizado durante a separação e alocação de produtos em uma `Remessa` no armazém. O item permanece bloqueado temporariamente enquanto o expedidor conclui a montagem do volume, impedindo que outro funcionário reserve o mesmo produto em uma remessa diferente.
- **Otimista:** Aplicado quando o motorista atualiza o andamento de uma entrega. Antes de confirmar a alteração, o sistema verifica a versão do registro para identificar possíveis modificações realizadas simultaneamente por outros usuários.

---

## 2. Modelo de Arquitetura Utilizado

- **Modelo:** **Arquitetura Híbrida (Centralizada e Distribuída)**
- **Justificativa:** As informações mais importantes para a operação, como `Pedido`, `Cliente` e `Faturamento`, são mantidas em uma estrutura **centralizada**, favorecendo a integridade dos dados e o controle das operações financeiras. Por outro lado, as atividades realizadas externamente, como o uso do aplicativo pelo motorista e a comunicação com transportadoras parceiras, seguem uma abordagem **distribuída e descentralizada**. A integração entre esses componentes ocorre por meio de troca de mensagens e APIs REST, permitindo a sincronização das informações.

---

## 3. Análise das Características de um Sistema Distribuído

| Característica | Aplicação Prática na Rota Sul |
|---|---|
| **Transparência da Distribuição** | O lojista utiliza o sistema como se fosse uma única plataforma integrada, mesmo que seu funcionamento envolva quatro subsistemas diferentes. |
| **Escalabilidade** | A API responsável pelo rastreamento consegue atender ao crescimento no número de consultas dos clientes sem comprometer o desempenho do painel utilizado pelos expedidores. |
| **Tolerância a Falhas** | Caso a API de uma transportadora responsável pela entrega final fique indisponível, as ocorrências podem ser armazenadas em uma fila local e enviadas novamente quando a comunicação for restabelecida. |
| **Interoperabilidade** | A comunicação entre plataformas e sistemas diferentes é realizada por meio de padrões compartilhados de troca de informações, utilizando JSON e APIs REST. |