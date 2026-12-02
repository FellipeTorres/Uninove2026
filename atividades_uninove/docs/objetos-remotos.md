# Comparativo de Objetos Remotos: RMI, SOAP e REST

**Nome:** Fellipe Torres Costa  
**RA:** 926104161  
**Disciplina:** Arquitetura de Software  
**Curso:** Análise e Desenvolvimento de Sistemas - Uninove  

---

## 1. RMI (Remote Method Invocation)
O RMI é uma tecnologia do Java utilizada para executar métodos de objetos localizados em outra máquina. Seu objetivo é permitir que aplicações distribuídas realizem chamadas remotas de maneira semelhante à chamada de métodos dentro do próprio programa.

- **Funcionamento:** O cliente acessa uma interface remota e o RMI realiza a comunicação com o servidor, transmitindo as informações necessárias por meio da rede.
- **Vantagens:** Possui integração direta com a plataforma Java, facilitando a comunicação entre aplicações desenvolvidas na mesma tecnologia.
- **Desvantagens:** Apresenta baixa compatibilidade com outras linguagens de programação, além de exigir tratamento de possíveis falhas de comunicação, como as exceções `RemoteException`.

---

## 2. SOAP (Simple Object Access Protocol)
O SOAP é um protocolo de comunicação utilizado para integrar aplicações desenvolvidas em diferentes linguagens e plataformas. Sua estrutura é baseada em mensagens XML padronizadas, sendo bastante utilizado em ambientes corporativos que exigem contratos de comunicação bem definidos.

- **Funcionamento:** A comunicação ocorre por meio de mensagens XML organizadas em elementos como `Envelope`, `Header`, `Body` e `Fault`. A descrição dos serviços e suas operações é disponibilizada por meio de um documento chamado WSDL.
- **Vantagens:** Oferece um padrão de comunicação estruturado, suporte a extensões de segurança e confiabilidade, sendo adequado para integrações complexas entre sistemas empresariais.
- **Desvantagens:** Sua estrutura XML possui maior quantidade de informações adicionais, aumentando o tamanho das mensagens e podendo tornar a comunicação e o processamento mais demorados.

---

## 3. REST (Representational State Transfer)
O REST é um estilo arquitetural desenvolvido para organizar a comunicação entre sistemas utilizando os recursos e mecanismos do protocolo HTTP. Diferentemente do SOAP, não estabelece um formato obrigatório de mensagem, permitindo maior flexibilidade na construção de APIs.

- **Funcionamento:** Utiliza métodos HTTP, como `GET`, `POST`, `PUT` e `DELETE`, para consultar, criar, atualizar e remover recursos identificados por endereços específicos, como `/pedidos` e `/remessas`. As informações podem ser transmitidas em formatos como JSON e XML.
- **Vantagens:** Possui estrutura simples, baixo custo de comunicação e facilidade de integração com aplicações web, dispositivos móveis e diferentes linguagens de programação.
- **Desvantagens:** Não possui um mecanismo obrigatório de definição formal de contratos, sendo comum utilizar ferramentas complementares, como OpenAPI e Swagger, para documentar os serviços.

---

## Resumo Comparativo

| Característica | RMI | SOAP | REST |
| :--- | :--- | :--- | :--- |
| **Protocolo Base** | JRMP / TCP | Principalmente HTTP | HTTP |
| **Formato dos Dados** | Objetos Java Serializados | Mensagens XML estruturadas | JSON, XML e Texto |
| **Interoperabilidade** | Limitada ao ecossistema Java | Alta (Diferentes linguagens) | Alta (Diferentes linguagens) |
| **Complexidade** | Média | Alta | Baixa |
| **Aplicação Principal** | Comunicação entre sistemas Java distribuídos | Integrações empresariais e sistemas corporativos | APIs modernas, aplicações Web e dispositivos móveis |