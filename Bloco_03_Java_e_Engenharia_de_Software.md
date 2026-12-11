# PLANEJAMENTO ESTRATÉGICO PESSOAL E PROFISSIONAL — 2027

## BLOCO 03 — JAVA E ENGENHARIA DE SOFTWARE

Versão 1.0 — planejamento concluído em 10/12/2026.

### 1. Contexto e direcionamento profissional

Gabriel Oliveira da Silva pretende atuar como engenheiro de software especializado em back-end e arquitetura de software. Java e Spring Boot permanecem sua especialização principal. Python, dados, automação e engenharia de IA são competências complementares previstas nos blocos 01 e 02.

Gabriel já desenvolveu aplicações, concluiu os bootcamps Santander AI Java Back-end e Accenture Spring & Cloud e possui experiência prática com APIs, JPA, Git, Kafka, JWT, DDD, Strategy, Docker Compose e testes. A presença dessas tecnologias em projetos não equivale necessariamente ao domínio independente. Não repetir formações de Java desde o zero nem projetos CRUD básicos.

A prioridade profissional continua sendo conseguir estágio, preferencialmente na região de Botucatu, com interesse especial na Embraer. Não condicionar candidaturas à conclusão desta trilha.

### 2. Objetivos

- Projetar, desenvolver, proteger, testar, publicar e manter aplicações reais.
- Aprofundar arquitetura, qualidade de código, segurança, SQL e persistência.
- Desenvolver autonomia em Linux, Docker, redes, CI/CD e diagnóstico de falhas.
- Publicar FIN e Katallo em ambiente de produção seguro e sustentável.
- Compreender mensageria, sistemas distribuídos, NoSQL e fundamentos de AWS.
- Saber interpretar, revisar, modificar e validar código e configurações gerados com IA.

Distribuição sugerida, não rígida, do tempo exclusivo deste bloco: 60% engenharia de software e arquitetura; 40% infraestrutura e sistemas distribuídos. No início do ano, a publicação segura das aplicações poderá exigir maior concentração em infraestrutura.

### 3. Diagnóstico e metas de competência

Escala: 0 = nunca estudei; 1 = conheço a teoria; 2 = faço com auxílio; 3 = faço sozinho; 4 = domino e explico.

| Competência | Inicial (dez/2026) | Meta sugerida | Atual | Evidência |
|---|---:|---:|---|---|
| Java e POO | 4 | 4 | | |
| Spring Boot e REST | 3 | 4 | | |
| JPA e Hibernate | 3 | 4 | | |
| SQL e modelagem | 2 | 4 | | |
| Spring Security | 1 | 3 | | |
| Arquitetura e design patterns | 2 | 3 | | |
| Testes automatizados | 2 | 3 | | |
| Git e GitHub | 3 | 4 | | |
| Linux e terminal | 1 | 3 | | |
| Docker | 1 | 3 | | |

As metas são referências de evolução, não garantias de domínio. Avaliar por demonstração prática e explicação, não apenas certificados.

### 4. Metodologia e fontes

Priorizar videoaulas gratuitas em português: DIO, LINUXtips, Fernanda Kipper, Michelli Brito, Hashtag Treinamentos e outras fontes brasileiras selecionadas. Documentação oficial somente como apoio técnico, não como leitura ou curso obrigatório. Não incluir Escola Virtual de Governo. Não comprar cursos ou certificações automaticamente. Confirmar disponibilidade, gratuidade, ementas e compatibilidade de versões antes de iniciar. Cursos da DIO podem exigir acesso PRO; conteúdos da Kipper Academy podem ter condições de acesso próprias.

Adotar o ciclo: entender → experimentar → implementar com ou sem IA → investigar → modificar → testar → explicar. Usar Codex, ChatGPT e Hermes como apoio, sem terceirizar decisões técnicas, segurança e validação. Não memorizar comandos ou sintaxes desnecessariamente.

### 5. Organização temporal

| Período | Foco do bloco 03 | Conciliação |
|---|---|---|
| Janeiro | Linux, Docker, segurança inicial | Python permanece foco principal (Bloco 01) |
| Fevereiro | VPS e publicação segura de FIN e Katallo | Bot de promoções (Bloco 01) |
| Março | Spring Security e testes | Fundamentos de IA (Bloco 02) |
| Abril | SQL e CI/CD | Agentes, MCP e RAG |
| Maio | Arquitetura de software | n8n |
| Junho | Design patterns e arquitetura | Orquestração de agentes |
| Julho–setembro | Mensageria, MongoDB e sistemas distribuídos | Ajustar à rotina de estágio e SENAI |
| Outubro–dezembro | AWS, consolidação, Terraform opcional | Revisão anual |

Os meses são referências flexíveis. Segurança, testes críticos, persistência, backups e recuperação devem anteceder a exposição do FIN a usuários reais, ainda que seu aprofundamento esteja previsto para meses posteriores. Antecipar a publicação do FIN se estiver pronto antes das candidaturas, mas iniciar candidaturas independentemente do deploy. Caso consiga estágio, revisar a carga e reduzir atividades opcionais. Não atrasar ML necessário ao SENAI.

---

## 6. ETAPA 01 — LINUX, DOCKER E INFRAESTRUTURA

### Curso 01 — Linux Essentials

Fonte: LINUXtips. Prioridade máxima. Fazer.

https://linuxtips.io/treinamento/linux-essentials/

Competências prioritárias (complementar lacunas com videoaulas):

- [ ] Terminal, navegação e sistema de arquivos.
- [ ] Usuários, grupos, permissões e sudo.
- [ ] Gerenciamento de pacotes e atualizações.
- [ ] Processos, serviços e systemd.
- [ ] Variáveis de ambiente.
- [ ] Redes, portas, DNS e HTTP/HTTPS.
- [ ] Logs, armazenamento e diagnóstico de recursos.

Praticar inicialmente no WSL Ubuntu, considerando diferenças de rede e serviços em relação ao servidor real.

### Curso 02 — Docker Essentials

Fonte: LINUXtips. Prioridade máxima. Fazer.

https://linuxtips.io/treinamento/docker-essentials/

- [ ] Diferença entre imagens e containers.
- [ ] Dockerfile e camadas de imagem.
- [ ] Builds multi-stage.
- [ ] Volumes e persistência.
- [ ] Redes e comunicação entre containers.
- [ ] Portas publicadas e isolamento de serviços.
- [ ] Docker Compose.
- [ ] Variáveis de ambiente e proteção de segredos.
- [ ] Logs, inspeção, health checks e recursos.
- [ ] Construção de imagens para APIs Spring Boot.
- [ ] Executar containers com privilégios mínimos.

### Aula complementar — Docker com deploy em VPS

Fernanda Kipper, YouTube. Fazer.

https://www.youtube.com/watch?v=DdoncfOdru8

### Curso — Servidor Web com Linux

DIO. Fazer, caso disponível; utilizar apenas lacunas se já cobertas.

https://www.dio.me/courses/servidor-web

### Laboratório de diagnóstico

- [ ] Explicar o que acontece ao executar `docker compose up -d`.
- [ ] Investigar containers com `docker ps`, `docker compose logs`, `docker inspect` e `docker stats`.
- [ ] Investigar serviços com `systemctl status` e `journalctl`.
- [ ] Identificar portas com `ss -tulpn`.
- [ ] Investigar armazenamento e memória com `df -h` e `free -h`.
- [ ] Simular e corrigir falhas de configuração, rede e persistência em ambiente de testes.

Não é necessário decorar todos os parâmetros. Saber selecionar ferramentas de diagnóstico e interpretar suas saídas.

---

## 7. PROJETO REAL — VPS E AMBIENTE DE PRODUÇÃO

### Objetivo

Utilizar a infraestrutura real como laboratório de engenharia de software. Publicar FIN e Katallo e avaliar posteriormente a hospedagem do bot de promoções, Hermes Agent e n8n.

A contratação de VPS e domínio está prevista para início de 2027, mas ainda não foi realizada. Hostinger KVM2 é uma possibilidade, não uma compra confirmada. Avaliar preço, recursos, renovação, capacidade e segurança antes da contratação. Os bancos poderão permanecer externos (como TiDB, quando aplicável) ou ser hospedados localmente, conforme avaliação técnica. Não pressupor que todos os serviços caberão em uma única VPS.

### Arquitetura sugerida

Internet → DNS/domínio → NGINX (proxy reverso e HTTPS) → aplicações FIN e Katallo em containers → bancos de dados autorizados. Bot, Hermes e n8n podem operar em redes privadas sem exposição pública desnecessária. Docker Compose, firewall, logs, backups e monitoramento sustentam o ambiente.

### Checklist de implantação

- [ ] Avaliar capacidade e contratar VPS e domínio dentro do orçamento.
- [ ] Configurar Ubuntu Server e atualizar pacotes.
- [ ] Criar usuário administrativo não root.
- [ ] Configurar SSH por chaves; validar acesso alternativo antes de restringir senha/root.
- [ ] Configurar firewall, permitindo apenas portas necessárias.
- [ ] Verificar exposição efetiva de portas Docker, inclusive regras de firewall do host.
- [ ] Instalar Docker e Docker Compose.
- [ ] Configurar redes privadas e volumes persistentes.
- [ ] Configurar DNS, NGINX e HTTPS, incluindo renovação de certificados.
- [ ] Configurar segredos fora do repositório e proteger arquivos de configuração.
- [ ] Definir ambientes de desenvolvimento, teste e produção.
- [ ] Configurar backups de banco e arquivos necessários, com cópia externa protegida.
- [ ] Testar restauração antes de disponibilizar dados reais.
- [ ] Revisar segurança e testes críticos de cada aplicação.
- [ ] Publicar FIN.
- [ ] Publicar Katallo.
- [ ] Monitorar CPU, RAM, disco, disponibilidade e erros.
- [ ] Documentar atualização, rollback e recuperação de falhas.
- [ ] Avaliar capacidade antes de adicionar bot, Hermes e n8n.

### Referências oficiais de consulta (não cursos obrigatórios)

OpenSSH: https://ubuntu.com/server/docs/service-openssh/

Firewall: https://ubuntu.com/server/docs/firewalls/

NGINX: https://ubuntu.com/server/docs/how-to/web-services/configure-nginx/

Docker multi-stage: https://docs.docker.com/build/building/multi-stage/

---

## 8. ETAPA 02 — SPRING SECURITY E SEGURANÇA DE APIs

### Aula principal — Autenticação e Autorização com Spring Security, JWT Tokens e Roles

Fernanda Kipper, YouTube. Fazer.

https://www.youtube.com/watch?v=5w-YCcOjPD0

### Complemento — Spring Security

Michelli Brito, YouTube. Consultar aulas selecionadas.

https://www.youtube.com/watch?v=t6prPki7daU

Adaptar exemplos antigos às versões de Java, Spring Boot e Spring Security utilizadas nos projetos. Não copiar configurações obsoletas sem verificar funcionamento e segurança.

### Competências

- [ ] Autenticação versus autorização.
- [ ] SecurityFilterChain e cadeia de filtros.
- [ ] PasswordEncoder e BCrypt.
- [ ] JWT: assinatura, validação, expiração e claims.
- [ ] Roles, authorities e menor privilégio.
- [ ] CORS e CSRF conforme o mecanismo de autenticação.
- [ ] Segurança em nível de método.
- [ ] Sessões, expiração e estratégias de revogação.
- [ ] Isolamento de dados entre usuários.
- [ ] OWASP e riscos de segurança de APIs.
- [ ] Gestão de credenciais e dependências vulneráveis.
- [ ] OAuth 2.0 e OpenID Connect: conceitos e diferenças.
- [ ] OAuth 2.0 Resource Server e validação de tokens emitidos por provedor de identidade.

OAuth 2.0/OIDC: estudo direcionado em videoaulas em português; seleção específica pendente. Praticar em laboratório, sem obrigar migração da autenticação existente no FIN. Keycloak é opcional. Amazon Cognito fica para etapa AWS.

Consulta técnica: https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/index.html

### Aplicação obrigatória — Auditoria de segurança do FIN

- [ ] Revisar autenticação e autorização.
- [ ] Verificar armazenamento seguro de senhas.
- [ ] Validar expiração e integridade dos tokens.
- [ ] Testar requisições sem autenticação e sem autorização.
- [ ] Testar acesso cruzado entre usuários e registros financeiros.
- [ ] Revisar CORS e CSRF.
- [ ] Verificar exposição de dados sensíveis em APIs, erros e logs.
- [ ] Proteger credenciais e segredos.
- [ ] Revisar dependências e configurar HTTPS.
- [ ] Registrar e corrigir falhas antes da liberação a usuários reais.

Não confundir funcionamento de login com segurança completa. Trabalhar com dados de teste durante a auditoria.

---

## 9. ETAPA 03 — TESTES AUTOMATIZADOS E QUALIDADE

### Minicurso JUnit e Mockito

YouTube, português. Material inicial.

https://www.youtube.com/watch?v=RVGQutLSwJI

### Curso complementar — Desenvolvendo Testes Utilizando Mockito

DIO. Fazer somente lacunas.

https://www.dio.me/courses/desenvolvendo-testes-utilizando-mockito

### Projeto DIO — Testes Unitários para Validar uma API REST de Gerenciamento de Estoques

https://www.dio.me/projects/desenvolvimento-de-testes-unitarios-para-validar-uma-api-rest-de-gerenciamento-estoques-de-cerveja

Realizar o laboratório ou aplicar seus objetivos diretamente no FIN, evitando duplicação desnecessária.

### Competências

- [ ] JUnit 5, assertions e testes parametrizados.
- [ ] Mockito, mocks, stubs e verificação de interações.
- [ ] Testes unitários de regras de negócio e casos de erro.
- [ ] Testes de controllers com MockMvc.
- [ ] Testes de integração Spring Boot.
- [ ] Testcontainers e bancos de dados de teste.
- [ ] Testes de autenticação e autorização.
- [ ] JaCoCo e interpretação de cobertura.
- [ ] Fundamentos de TDD.
- [ ] Testes de ponta a ponta para fluxos críticos, quando necessários.
- [ ] Revisão de código e qualidade de testes.

Priorizar testes que detectem regressões reais. Não impor 100% de cobertura. Cypress é opcional, Selenium e formação QA completa não são prioridades.

### Aplicação no FIN

- [ ] Testar regras financeiras, valores monetários e arredondamento.
- [ ] Testar validações e entradas inválidas.
- [ ] Testar regras de negócio e persistência.
- [ ] Testar autenticação, autorização e isolamento de registros.
- [ ] Executar testes automaticamente em CI.
- [ ] Demonstrar pelo menos uma regressão detectada por teste.

---

## 10. ETAPA 04 — SQL, MODELAGEM E PERSISTÊNCIA

O Bloco 01 cobre SQL para análise de dados; este bloco aprofunda SQL para sistemas confiáveis, concorrentes e eficientes. Não repetir conteúdos já dominados.

### Revisão complementar — Minicurso básico de SQL

Hashtag Treinamentos, catálogo gratuito. Consultar em janeiro apenas se necessário, sem duplicar Bloco 01.

https://www.hashtagtreinamentos.com/hashtag-free

### Formação SQL Specialist — DIO

Fazer parcialmente, priorizando modelagem, transações, concorrência, índices e otimização.

https://www.dio.me/curso-sql

### Cursos individuais

Fundamentos de Indexação em SGBDs com MySQL:
https://www.dio.me/courses/fundamentos-de-indexacao-em-sgbds-com-mysql

Técnicas de Controle de Concorrência para Transações Simultâneas com MySQL:
https://www.dio.me/courses/tecnicas-de-controle-de-concorrencia-para-transacoes-simultaneas-de-banco-de-dados-com-foco-no-mysql

Realizar dentro da formação se já estiverem incluídos. Adaptar exemplos ao banco real dos projetos; PostgreSQL, MySQL e TiDB não possuem comportamento idêntico.

### Competências

- [ ] Modelagem relacional e normalização.
- [ ] Chaves, restrições e integridade referencial.
- [ ] JOINs, subqueries e agrupamentos.
- [ ] Índices simples, compostos e exclusivos.
- [ ] EXPLAIN e planos de execução.
- [ ] Transações e ACID.
- [ ] Níveis de isolamento e anomalias de concorrência.
- [ ] Locks e deadlocks.
- [ ] Concorrência e atualização consistente de dados.
- [ ] JPA/Hibernate: entidades, relacionamentos, carregamento lazy/eager.
- [ ] Problema N+1 e identificação de SQL gerado.
- [ ] Paginação e consultas personalizadas.
- [ ] Connection pooling.
- [ ] Flyway e migrations versionadas.
- [ ] Backup e restauração.

### Laboratórios

- [ ] Comparar plano de execução antes e depois de criar um índice.
- [ ] Simular transações concorrentes em ambiente isolado.
- [ ] Identificar e corrigir uma consulta N+1.
- [ ] Criar e testar uma migration de banco.
- [ ] Revisar modelagem e consultas críticas do FIN e/ou Katallo.
- [ ] Testar restauração sem afetar produção.

---

## 11. ETAPA 05 — CI/CD COM GITHUB ACTIONS

### Aula principal — Criando um Workflow AUTOMATIZADO de CI com o Github Actions

Fernanda Kipper, YouTube, português, gratuita.

https://www.youtube.com/watch?v=F51HlrEeedw

A aula demonstra instalação de dependências, build e execução automatizada de testes. Adaptar o workflow ao Maven e Spring Boot; a aula não deve ser apresentada como curso completo de deploy Java.

### Projeto DIO — Automatizando a Entrega de API REST com Spring Boot

https://www.dio.me/projects/automatizando-a-entrega-de-api-rest-com-spring-boot

Aproveitar o projeto para aplicar os conceitos no FIN e posteriormente na Katallo, usando GitHub Actions em vez de migrar para GitLab.

### Competências

- [ ] Diferença entre integração contínua, entrega contínua e deploy contínuo.
- [ ] YAML, workflows, eventos, jobs, steps e runners.
- [ ] Build e testes Maven.
- [ ] Cache de dependências e artefatos.
- [ ] Verificações de qualidade e dependências.
- [ ] Secrets e permissões mínimas do workflow.
- [ ] Construção e publicação de imagens Docker no GHCR.
- [ ] Deploy controlado na VPS.
- [ ] Health checks, smoke tests e rollback.

### Pipeline sugerido

Push/PR → build Maven → testes unitários e integração → verificações de qualidade → imagem Docker → registry → deploy autorizado → health check → rollback se necessário.

- [ ] Começar com CI automatizado em pull requests.
- [ ] Manter deploy manual até validar testes, backups e recuperação.
- [ ] Implementar publicação de imagem e versionamento.
- [ ] Automatizar entrega com proteção de ambiente de produção.
- [ ] Testar rollback e compatibilidade de migrations.

Não incluir Escola Virtual de Governo, formação GitLab CI/CD ou Azure DevOps nesta trilha.

---

## 12. ETAPA 06 — ARQUITETURA DE SOFTWARE E DESIGN PATTERNS

### Bootcamp Cognizant — Arquitetura com Spring Boot e Cloud

DIO. Fazer parcialmente.

https://www.dio.me/bootcamp/coding-the-future-cognizant-arquitetura-com-spring-boot-e-cloud

Priorizar DDD, arquitetura hexagonal, Clean Architecture, design patterns, arquitetura orientada a eventos e boas práticas. Pular introduções Java/Git, APIs básicas repetidas e conteúdos específicos de Kotlin ou Quarkus. Aproveitar conceitos transferíveis desses exemplos somente quando necessário. Disponibilidade para 2027 pendente.

### Arquitetura de Software na Prática — Kipper Academy

Aulas selecionadas, condicionadas a acesso gratuito.

https://www.kipperacademy.com.br/cursos-de-programacao/arquitetura

### Aula prioritária — Arquitetura Hexagonal na Prática com Java e Spring Boot

Fernanda Kipper, YouTube.

https://www.youtube.com/watch?v=UKSj5VJEzps

Substitui o curso de arquitetura hexagonal com Kotlin da DIO.

### Fundamentos e competências

- [ ] SOLID, coesão, acoplamento e responsabilidades.
- [ ] Inversão de dependência e separação de interfaces.
- [ ] Arquitetura em camadas.
- [ ] Monólito modular e limites entre módulos.
- [ ] Clean Architecture e direção das dependências.
- [ ] Arquitetura hexagonal: portas e adaptadores.
- [ ] DDD: entidades, objetos de valor, agregados e bounded contexts.
- [ ] Arquitetura orientada a eventos.
- [ ] Strategy, Factory, Adapter, Builder, Observer, Facade e Decorator.
- [ ] Fundamentos de microsserviços e trade-offs.
- [ ] CQRS e Event Sourcing em nível introdutório.
- [ ] System Design: escalabilidade, latência, disponibilidade, consistência, segurança e custo.
- [ ] Documentação arquitetural, diagramas e registros de decisões (ADRs).

### Laboratório de arquitetura

- [ ] Selecionar uma funcionalidade ou pequena aplicação Java.
- [ ] Identificar dependências e responsabilidades existentes.
- [ ] Comparar arquitetura em camadas, Clean Architecture e hexagonal.
- [ ] Refatorar um caso de uso de forma controlada.
- [ ] Testar equivalência de comportamento antes e depois.
- [ ] Documentar vantagens, desvantagens e decisão arquitetural.

Não refatorar integralmente FIN ou Katallo apenas para adotar uma arquitetura da moda. Não decorar os 23 padrões GoF nem transformar todo monólito em microsserviços.

---

## 13. ETAPA 07 — MENSAGERIA E SISTEMAS DISTRIBUÍDOS

### Aula — Microservices na Prática com Java Spring

Michelli Brito, YouTube. Fazer.

https://www.youtube.com/watch?v=ZnECi2gatMs

Substitui RabbitMQ com Ruby. Aproveitar o projeto Kafka de checkout e pagamentos já existente, sem refazê-lo do zero.

### Competências Kafka

- [ ] Producers, consumers, topics e partitions.
- [ ] Consumer groups, offsets, retenção e reprocessamento.
- [ ] Ordenação e garantias de entrega.
- [ ] Retries, tratamento de erros e dead-letter topics.
- [ ] Idempotência e prevenção de processamento duplicado.

### Competências RabbitMQ

- [ ] Producers e consumers.
- [ ] Queues, exchanges, bindings e routing keys.
- [ ] Acknowledgments e persistência de mensagens.
- [ ] Retries, dead-letter exchanges e filas de falhas.
- [ ] Idempotência e garantias de entrega.

### Resiliência

- [ ] Timeouts e retries limitados, com backoff.
- [ ] Circuit Breaker e isolamento de falhas.
- [ ] Comunicação síncrona versus assíncrona.
- [ ] Consistência eventual e limites de transações distribuídas.

Consulta técnica: https://docs.spring.io/spring-cloud-circuitbreaker/reference/

### Laboratório Kafka e RabbitMQ

Criar uma pequena rotina de processamento assíncrono de notificações com RabbitMQ e comparar com o projeto Kafka já existente.

- [ ] Executar broker local com Docker.
- [ ] Produzir e consumir mensagens.
- [ ] Simular falha de consumidor.
- [ ] Testar redelivery/retry e mensagens duplicadas.
- [ ] Documentar diferenças de roteamento, retenção e consumo.
- [ ] Justificar escolha de tecnologia para um caso real.

Não transformar o laboratório em produto permanente. Adiar o projeto CQRS com Quarkus e EKS.

---

## 14. ETAPA 08 — MONGODB E NOSQL

Material em videoaulas gratuitas em português ainda a selecionar. Não foi confirmado um curso completo específico de MongoDB com Java que satisfaça todos os critérios. Utilizar os links abaixo como busca/consulta, sem inventar ementas:

YouTube: https://www.youtube.com/results?search_query=curso+MongoDB+Java+Spring+Boot+portugu%C3%AAs

DevDojo Academy: https://devdojo.academy/

### Competências

- [ ] Diferenças entre bancos relacionais e documentais.
- [ ] BSON, ObjectId, documentos e collections.
- [ ] CRUD e filtros.
- [ ] Modelagem documental: embedding versus referências.
- [ ] Spring Data MongoDB.
- [ ] Aggregation Pipeline.
- [ ] Índices simples, compostos e exclusivos.
- [ ] Fundamentos de replicação e sharding.

### Laboratório MongoDB

- [ ] Executar MongoDB localmente.
- [ ] Criar pequena API Java com Spring Data MongoDB.
- [ ] Modelar documentos e relacionamentos.
- [ ] Executar agregações e consultas.
- [ ] Comparar consultas com e sem índices.
- [ ] Explicar quando MongoDB é adequado e quando SQL é preferível.

Não migrar FIN ou Katallo para MongoDB somente para aprender a tecnologia.

Referências de consulta (não cursos obrigatórios):
https://learn.mongodb.com/courses/mongodb-aggregation-with-java
https://www.mongodb.com/docs/drivers/java/sync/current/indexes/

---

## 15. ETAPA 09 — AWS E CLOUD

### AWS Cloud Practitioner Essentials

AWS Skill Builder, versão em português. Fazer conteúdo gratuito; exame de certificação não obrigatório.

https://aws.amazon.com/pt/training/course-descriptions/cloud-practitioner-essentials/

### Serviços prioritários

- [ ] IAM: identidades, políticas e menor privilégio.
- [ ] EC2: servidores virtuais.
- [ ] S3: armazenamento de objetos.
- [ ] RDS: bancos relacionais gerenciados.
- [ ] VPC: redes e segurança.
- [ ] CloudWatch: logs e monitoramento.

### Serviços complementares

- [ ] SQS: filas.
- [ ] Lambda: serverless.
- [ ] ECR e ECS: imagens e execução de containers.
- [ ] Route 53: DNS.
- [ ] Cognito: identidade de usuários (opcional).

### Laboratórios AWS

Priorizar ambientes gratuitos de treinamento e simulações. Caso use conta real, verificar preços antes de criar recursos, configurar alertas de orçamento, restringir permissões e remover recursos ao terminar. Alertas não são limite garantido de gastos. Não presumir que Free Tier cobre todos os serviços.

Projeto DIO opcional — Adicionando Segurança em APIs na AWS com Amazon Cognito:
https://www.dio.me/projects/adicionando-seguranca-em-apis-na-aws-com-amazon-cognito

Avaliar após compreender OAuth 2.0/OIDC e IAM. Não obrigar mudança de autenticação dos projetos existentes.

### Terraform Essentials — LINUXtips

Opcional no segundo semestre, após fundamentos AWS.

https://linuxtips.io/treinamento/terraform-essentials/

Conhecer infraestrutura como código, estado, módulos, plan/apply/destroy e proteção de segredos. Projeto DIO opcional posterior:
https://www.dio.me/projects/simplifique-o-gerenciamento-de-infraestrutura-com-terraform-na-aws

Não priorizar Terraform avançado, Kubernetes, EKS ou clusters complexos em 2027.

---

## 16. COMPETÊNCIAS TRANSVERSAIS

Estudar conforme necessidade prática, sem adicionar um curso completo para cada item.

- [ ] HTTP, HTTPS, TLS, DNS e redes.
- [ ] Maven, dependências e gerenciamento de versões.
- [ ] OpenAPI e Swagger.
- [ ] Spring Boot Actuator e health checks.
- [ ] Logs estruturados e observabilidade.
- [ ] Configurações por ambiente e segredos.
- [ ] OWASP e segurança de APIs.
- [ ] Cache e Redis (complementar).
- [ ] Revisão de código, documentação e System Design.
- [ ] Avaliar Spring AI ou LangChain4j posteriormente em conexão com Bloco 02, sem obrigação de dominar ambos.

## 17. PROJETOS E ENTREGÁVEIS

### FIN — projeto real, prioridade máxima

- [ ] Revisão de segurança e isolamento de dados.
- [ ] Testes críticos e revisão de persistência.
- [ ] Dockerização e configuração de produção.
- [ ] Publicação segura na VPS.
- [ ] CI/CD e estratégia de atualização.
- [ ] Backups testados, logs e monitoramento.
- [ ] Disponibilização para usuários reais quando estiver apto.
- [ ] Documentação e evidências para portfólio, sem dados financeiros privados.

### Katallo — projeto real, aplicação comercial

- [ ] Revisar funcionalidades existentes.
- [ ] Configurar produção, domínio e HTTPS.
- [ ] Publicar na VPS.
- [ ] Configurar pipeline de atualização.
- [ ] Utilizar como vitrine de produtos e canal de contato via WhatsApp.
- [ ] Preservar atualização manual de disponibilidade/vendas quando adequada.

Não transformar obrigatoriamente Katallo em sistema de gestão de estoque.

### Laboratórios educacionais de escopo limitado

- [ ] Arquitetura: comparação e refatoração controlada.
- [ ] Mensageria: Kafka versus RabbitMQ.
- [ ] MongoDB: modelagem, agregações e índices.
- [ ] OAuth 2.0 Resource Server: integração com identidade externa.

Encerrar quando o objetivo educacional for atingido. Não exigir manutenção contínua ou novos sistemas comerciais. Projetos educacionais precisam ensinar; projetos de longo prazo precisam resolver problemas.

## 18. CONTEÚDOS DESCARTADOS, ADIADOS E SUBSTITUÍDOS

| Conteúdo | Decisão e motivo |
|---|---|
| Java do zero e bootcamps já concluídos | Pular; redundância |
| APIs CRUD básicas e projeto Kafka de checkout já realizado | Não repetir |
| Bootcamp TQI Modernização com GenAI | Adiar; complexidade e foco distintos |
| Kotlin e Quarkus | Não priorizar; manter Java/Spring |
| Arquitetura hexagonal com Kotlin | Substituir por Fernanda Kipper com Java |
| RabbitMQ com Ruby | Substituir por Michelli Brito com Java |
| Linux Fundamentals DIO | Substituir por LINUXtips |
| Escola Virtual de Governo | Remover integralmente da trilha |
| GitLab CI/CD e Azure DevOps | Não fazer; foco GitHub Actions |
| Docker Swarm | Não fazer; Compose suficiente inicialmente |
| Kubernetes e EKS | Adiar; pré-requisitos e custos |
| CQRS, Quarkus, Kafka e EKS | Adiar; aprender conceitos isoladamente |
| Formação completa QA e Selenium | Não priorizar |
| Cypress | Opcional, apenas necessidade real |
| Amazon Cognito | Opcional após AWS e OAuth |
| Terraform | Opcional após AWS |
| Certificações pagas | Avaliar posteriormente |
| Documentação em inglês como curso obrigatório | Não incluir; consulta técnica apenas |

## 19. ROADMAP CONSOLIDADO E ACOMPANHAMENTO

Ordem sugerida de execução (atividades de segurança e testes mínimos podem ser antecipadas):

- [ ] Linux Essentials.
- [ ] Docker Essentials.
- [ ] Aula Docker e deploy VPS.
- [ ] Servidor Web com Linux.
- [ ] Configuração segura de infraestrutura.
- [ ] Spring Security e JWT.
- [ ] Testes críticos com JUnit, Mockito e Testcontainers.
- [ ] Revisão inicial de SQL e persistência.
- [ ] Publicação segura FIN e Katallo.
- [ ] GitHub Actions — Fernanda Kipper.
- [ ] Projeto entrega automatizada de API Spring Boot — DIO.
- [ ] CI/CD dos projetos próprios.
- [ ] SQL Specialist parcial, índices e concorrência.
- [ ] OAuth 2.0/OIDC e Resource Server.
- [ ] Cognizant parcial e arquitetura Java.
- [ ] Laboratório de arquitetura e design patterns.
- [ ] RabbitMQ com Java e aprofundamento Kafka.
- [ ] Laboratório de mensageria e resiliência.
- [ ] MongoDB e laboratório.
- [ ] AWS Cloud Practitioner Essentials.
- [ ] Laboratórios AWS conforme orçamento.
- [ ] Terraform Essentials (opcional).

### Indicadores

Registrar cursos e módulos concluídos, horas dedicadas, laboratórios, competências adquiridas, dificuldades, projetos publicados, testes críticos, pipelines funcionando, incidentes e aprendizados. Diferenciar métricas de execução de métricas de domínio. Não contabilizar curso ou projeto repetido em mais de um bloco.

| Atividade | Prioridade | Status | Início | Conclusão | Evidência/observações |
|---|---|---|---|---|---|
| | | | | | |

### Critério de conclusão de cada competência

Explicar a finalidade, identificar quando utilizar, compreender uma implementação, modificar a solução, diagnosticar falhas, testar resultados e justificar decisões e trade-offs. A utilização de IA é permitida, desde que exista autonomia técnica e capacidade de validação.

### Revisão periódica

Revisar mensalmente progresso, dificuldades, disponibilidade de cursos, custos de infraestrutura e impacto na busca por estágio. Priorizar entregas reais e reduzir opcionais quando a carga ultrapassar a rotina disponível. Registrar alterações de cronograma sem transformar sugestões em compromissos rígidos.

## 20. INSTRUÇÕES PARA O CODEX — DOCUMENTAÇÃO NO PDF MESTRE

Ao integrar este arquivo aos demais blocos do Planejamento Estratégico 2027:

- Criar seção “Java e Engenharia de Software”.
- Apresentar objetivo profissional, diagnóstico inicial e metas sugeridas em tabela.
- Representar a distribuição flexível 60/40 e o roadmap por dependências.
- Diferenciar cursos principais, parciais, complementares, opcionais, adiados e descartados.
- Incluir links clicáveis; verificar disponibilidade e ementas antes de finalizar o PDF, sinalizando alterações sem inventar conteúdo.
- Manter prioridade em videoaulas gratuitas em português; documentação apenas como consulta. Não reinserir Escola Virtual de Governo.
- Criar diagramas claros da VPS, pipeline CI/CD, pirâmide de testes, arquiteturas e comparação de mensageria.
- Incluir checklists para infraestrutura, segurança, testes, dados, arquitetura, mensageria e cloud.
- Destacar que a segurança mínima, testes críticos e backups precedem o uso real do FIN.
- Criar páginas de acompanhamento dos projetos FIN e Katallo e dos laboratórios educacionais.
- Incluir campos de autoavaliação, datas, evidências e anotações.
- Conciliar calendário com os blocos 01 e 02 e posteriormente os demais blocos.
- Não duplicar SQL, Docker, VPS, IA ou projetos entre blocos.
- Não impor custos de cursos, certificações ou infraestrutura sem decisão explícita.
- Registrar pendências: acesso DIO/Kipper Academy, confirmação dos links herdados, seleção específica de videoaulas MongoDB e OAuth, capacidade/custo da VPS, ementa e datas SENAI.
- Manter consistência visual e legibilidade digital e impressa. Evitar excesso decorativo.

Este arquivo é o Bloco 03 independente do Super Prompt Mestre. Não gerar o PDF final até que os demais blocos e instruções gerais estejam consolidados.
