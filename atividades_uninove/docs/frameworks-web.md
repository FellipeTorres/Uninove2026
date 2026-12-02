# Análise de Frameworks para Aplicativos Web

**Nome:** Fellipe Torres Costa  
**RA:** 926104161  
**Disciplina:** Arquitetura de Software  
**Curso:** Análise e Desenvolvimento de Sistemas - Uninove  

---

## 1. Desenvolvimento das Aplicações Web
As aplicações web passaram por diversas transformações desde o surgimento da internet. Inicialmente, eram compostas principalmente por páginas estáticas em HTML. Com o avanço da tecnologia, passaram a oferecer funcionalidades interativas e sistemas mais complexos, como plataformas de comércio eletrônico, sistemas empresariais e redes sociais.

Para atender às novas necessidades, foram incorporadas tecnologias como CSS, responsável pela aparência das páginas, JavaScript, utilizado para implementar interações no navegador, e linguagens executadas no servidor, como Java, responsáveis pelo processamento de dados e pelas regras da aplicação.

---

## 2. Arquitetura Java Web Tradicional vs. Spring MVC

Na arquitetura tradicional do Java EE, o desenvolvimento de aplicações web era baseado em componentes específicos responsáveis pela apresentação, processamento das requisições e manipulação dos dados:

| Componente Tradicional (Java EE) | Função | Equivalente no Spring Boot (Rota Sul) |
| :--- | :--- | :--- |
| **JSP (JavaServer Pages)** | Permitia construir páginas dinâmicas combinando elementos HTML com recursos Java para apresentar informações ao usuário. | **Thymeleaf** (Motor de templates que organiza as páginas HTML armazenadas em `resources/templates`). |
| **Servlet** | Responsável por receber requisições HTTP, interpretar informações enviadas pelo usuário e encaminhar o processamento. | **Controller Spring** (`@Controller`, como o `PedidoFormController`, responsável por controlar as requisições da interface). |
| **JavaBeans** | Estruturas utilizadas para armazenar informações e representar objetos manipulados pela aplicação. | **Services e Entities** (`PedidoService`, `Pedido`), responsáveis pelas regras de negócio e representação dos dados. |
| **web.xml** | Arquivo utilizado para configurar manualmente os componentes web, incluindo o mapeamento de endereços e Servlets. | **Anotações Spring** (`@GetMapping`, `@PostMapping`), que permitem configurar os caminhos das requisições diretamente nas classes Java. |

---

## 3. Comunicação e Atualização de Dados: PUSH vs. PULL

- **Modelo PULL (Requisição):** O navegador solicita informações ao servidor por meio de uma requisição HTTP e recebe uma resposta após o processamento. Esse modelo é utilizado nas operações convencionais dos formulários desenvolvidos com Thymeleaf.
- **Modelo PUSH (Envio Proativo):** O servidor transmite informações ao cliente automaticamente quando existem atualizações relevantes, sem depender de uma nova solicitação a cada instante. Tecnologias como WebSockets permitem implementar comunicação em tempo real e notificações automáticas.

---

## 4. Independência entre Interface e Regras de Negócio (View vs. Business Logic)
A separação entre a interface visual e as regras de negócio permite que o sistema mantenha sua organização mesmo quando diferentes formas de acesso são utilizadas. Na Rota Sul, o Thymeleaf é responsável pela apresentação das informações, enquanto o `PedidoFormController` recebe os dados enviados pelo usuário e encaminha as operações ao `PedidoService`.

Essa divisão evita a repetição de regras de negócio e permite que funcionalidades semelhantes sejam utilizadas tanto pela interface web quanto pela API REST. Com isso, o sistema apresenta maior facilidade de manutenção, organização e possibilidade de expansão.