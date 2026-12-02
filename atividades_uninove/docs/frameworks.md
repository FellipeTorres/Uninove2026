# Análise de Frameworks, Inversão de Controle (IoC) e Containers

**Nome:** Fellipe Torres Costa  
**RA:** 926104161  
**Disciplina:** Arquitetura de Software  
**Curso:** Análise e Desenvolvimento de Sistemas - Uninove  

---

## 1. Conceito de Framework
Um **framework** é uma base de desenvolvimento que oferece componentes, funcionalidades e estruturas prontas para facilitar a criação de sistemas. Diferentemente de uma biblioteca convencional, que é utilizada quando o programador solicita suas funções, o framework controla a execução da aplicação e determina quando determinadas partes do código devem ser executadas.

---

## 2. Inversão de Controle (IoC - Inversion of Control)
A **Inversão de Controle** é um princípio utilizado no desenvolvimento de software em que o gerenciamento dos objetos, a criação de instâncias e a organização das dependências são transferidos do código do desenvolvedor para o próprio framework.

- **Princípio "Hollywood":** *"Não nos chame, nós chamaremos você"*.
- **Aplicação na Rota Sul:** O Spring é responsável por criar e disponibilizar automaticamente os componentes utilizados pelo sistema. Por exemplo, serviços como `PedidoService` são identificados por anotações como `@Service`, dispensando a criação manual de suas instâncias com o operador `new`.

---

## 3. Injeção de Dependências e o Container IoC
O Spring utiliza o container IoC, representado pelo `ApplicationContext`, para administrar os componentes da aplicação, conhecidos como **Beans**. Esse mecanismo permite controlar a criação, configuração e disponibilização dos objetos necessários ao funcionamento do sistema.

Existem duas maneiras principais de configurar essas dependências:

1. **Configuração por Anotações:** Utiliza recursos como `@Service`, `@Repository` e `@Autowired` para identificar e registrar automaticamente os componentes durante o escaneamento dos pacotes (*component scan*).
2. **Configuração por Código Java:** Utiliza classes com `@Configuration` e métodos identificados por `@Bean`, permitindo definir manualmente como determinados objetos devem ser criados e disponibilizados, principalmente quando envolvem bibliotecas externas.

---

## 4. Gerenciamento de Componentes por Perfil (`@Profile`)
A anotação `@Profile` permite configurar diferentes comportamentos para os componentes da aplicação, de acordo com o ambiente ou a necessidade do sistema. Com esse recurso, o Spring pode selecionar e disponibilizar Beans específicos conforme o perfil ativo, como `spring.profiles.active=padrao` ou `spring.profiles.active=risco`. Dessa maneira, é possível modificar determinadas configurações e funcionalidades pelo arquivo `application.properties`, sem precisar modificar diretamente o código-fonte Java.

---

## 5. Pontos Positivos e Negativos

| Vantagens | Desvantagens |
| :--- | :--- |
| **Desenvolvimento mais rápido:** Disponibiliza recursos prontos para tarefas como comunicação web, persistência de dados e segurança. | **Necessidade de aprendizado:** Exige conhecimento sobre as funcionalidades, configurações e padrões de funcionamento do framework. |
| **Facilidade de manutenção:** A Injeção de Dependências reduz o acoplamento entre componentes e facilita a realização de testes. | **Maior consumo de recursos:** A utilização de diversas bibliotecas e dependências pode aumentar o tamanho da aplicação e seu consumo de memória. |
| **Organização do código:** Estabelece padrões de desenvolvimento que contribuem para uma estrutura mais consistente e organizada. | **Dependência tecnológica:** A aplicação pode ficar muito vinculada às ferramentas e convenções do framework escolhido, dificultando uma eventual migração. |