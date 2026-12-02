# Análise de Empacotamento: Servidores de Aplicação vs. Spring Boot

## 1. Modelo Convencional (Java EE / Jakarta EE)
- **Formato de Distribuição:** Pacotes `.war` (Web Application Archive) ou `.ear` (Enterprise Application Archive), utilizados para disponibilizar aplicações corporativas.
- **Infraestrutura:** Necessita de um servidor de aplicação previamente instalado e configurado, como Apache Tomcat, WildFly/JBoss ou IBM WebSphere.
- **Processo de Implantação:** O arquivo gerado após a compilação é enviado e executado dentro de um servidor de aplicação que já esteja funcionando no ambiente de hospedagem.

## 2. Modelo Atual (Spring Boot / Executable JAR)
- **Formato de Distribuição:** Arquivo `.jar` executável que reúne os componentes da aplicação, suas bibliotecas e um servidor web integrado, como o Embedded Tomcat.
- **Infraestrutura:** Dispensa a instalação de um servidor web separado, sendo necessário apenas possuir um ambiente Java compatível, como JRE ou JDK 21.
- **Processo de Implantação:** A inicialização ocorre diretamente pelo terminal, utilizando o comando `java -jar nome-da-aplicacao.jar`, sem depender de um servidor externo.

## 3. Conclusão e Benefícios da Arquitetura com Servidor Embutido
A adoção do modelo de empacotamento executável do Spring Boot proporciona maior praticidade na distribuição e execução do sistema. Essa abordagem reduz a necessidade de configurações externas, facilita a padronização dos ambientes de desenvolvimento e produção e torna o processo de implantação mais simples. Além disso, favorece o uso de tecnologias de conteinerização, como Docker, e permite maior flexibilidade na construção de aplicações baseadas em microsserviços.