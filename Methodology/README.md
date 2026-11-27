# Carlos Daniel Alves dos Santos

## Introdução
Desenvolvedor Full-Stack apaixonado por construir aplicações confiáveis, sustentáveis e
escaláveis.

Minha experiência percorre todo o ciclo de vida do software: desenvolvimento back-end com
Java/Spring Boot, Python/Django, Python/FastAPI, PHP/Laravel e .NET, construção de interfaces com
Vue.js e TypeScript, modelagem e otimização de bancos de dados relacionais, autenticação e
controle de acesso com Keycloak, integração entre serviços com filas de mensagens, busca
semântica com embeddings, testes automatizados e práticas de DevOps com Docker e CI/CD.

Gosto de transformar requisitos de negócio complexos em soluções simples e robustas. Seja no
desenho de APIs REST, na construção de sistemas corporativos, na otimização de consultas ou na
melhoria do fluxo de desenvolvimento do time, o foco é sempre entregar software fácil de manter,
com bom desempenho e que gere valor no longo prazo.

Meus interesses técnicos incluem arquitetura de software, sistemas distribuídos, cloud, DevOps e
práticas modernas de engenharia. Acredito que bom software nasce de design bem pensado,
aprendizado contínuo, colaboração e atenção à qualidade, não apenas de escrever código.

## Contatos
[![GitHub](https://skillicons.dev/icons?i=github)](https://github.com/darloscaniel)
[![Linkedin](https://skillicons.dev/icons?i=linkedin)](https://www.linkedin.com/in/carlos-daniel-9516952b4)

## Meus Principais Conhecimentos

- **Desenvolvimento Back-End:** Java (Spring Boot), Python (Django REST Framework e FastAPI), PHP (Laravel) e .NET/C#, com construção de APIs RESTful, organização em camadas (Controller, Service, Repository), clientes HTTP com timeouts e tratamento de falhas e integração com serviços e APIs de terceiros.

- **Segurança e Privacidade (LGPD):** Autenticação e autorização com Keycloak (OpenID Connect e tokens JWT), controle de acesso por papéis e por setor, gestão de usuários pela Admin API do Keycloak, trilha de auditoria das requisições, termos de uso versionados com registro de aceite e exclusão de conta pelo próprio titular.

- **Sistemas Distribuídos e Mensageria:** Comunicação entre serviços independentes, filas de processamento com Redis Streams (grupos de consumidores e confirmação após a gravação), idempotência e tratamento de falhas parciais.

- **Machine Learning Aplicado:** Geração de embeddings com Sentence Transformers, divisão de documentos em trechos e busca semântica com vetores armazenados no PostgreSQL (pgvector).

- **Desenvolvimento Front-End:** Vue.js 3 (Composition API), TypeScript e JavaScript, com criação de componentes reutilizáveis, consumo de APIs REST e cuidado com usabilidade e consistência visual.

- **Banco de Dados:** Modelagem conceitual, lógica e física com PostgreSQL, MySQL, Oracle e Supabase. Escrita e otimização de consultas SQL, definição de relacionamentos e restrições de integridade, normalização, mapeamento objeto-relacional com JPA/Hibernate, migrações versionadas com Flyway, busca vetorial com pgvector e noções de modelagem dimensional para Data Warehouse.

- **Testes e Qualidade:** Testes unitários e de integração com JUnit, pytest e Vitest, testes ponta a ponta com Playwright, análise estática com SonarCloud, code review, refatoração e atenção a legibilidade, desempenho e manutenibilidade do código.

- **DevOps e Infraestrutura:** Docker, Docker Compose e Dev Containers para padronização de ambientes, nginx como proxy reverso, noções de Kubernetes e orquestração de contêineres, pipelines de CI/CD com GitHub Actions e automação do fluxo de build, release e deploy.

- **Arquitetura e Engenharia de Software:** Programação Orientada a Objetos, padrões de projeto, arquitetura em camadas, princípios de código limpo e interesse por sistemas distribuídos e computação em nuvem.

- **Controle de Versão e Colaboração:** Git e GitHub com fluxo de branches (main, develop, feature, hotfix), Pull Requests, resolução de conflitos e commits rastreáveis. Atuação em times ágeis com Scrum e Kanban, incluindo experiência como Product Owner e Scrum Master.

- **Documentação:** Swagger/OpenAPI para documentação de APIs, escrita de User Stories, definição de critérios de DoD e DoR e manutenção da documentação técnica dos projetos.

- **Ferramentas de Apoio:** IntelliJ IDEA, Visual Studio, VS Code, MySQL Workbench, PgAdmin, DataGrip, Postman, Figma e Jira.

# Projetos

<details>
<summary><strong>2024-1 (1º Semestre) — Calculadora Científica</strong></summary>

<br>

Projeto desenvolvido em contexto acadêmico, com foco no aprendizado prático de programação e organização de software, atendendo a um cliente interno.
\
\
O objetivo do projeto foi construir uma aplicação em terminal capaz de executar operações matemáticas, conversões entre bases numéricas e cálculos complementares, como soma, subtração, multiplicação, divisão, fatorial, função de segundo grau, cálculo de juros e concatenação de strings.
\
\
O desenvolvimento foi dividido em sprints, com as primeiras entregas realizadas em VisualG e a evolução posterior para TypeScript, consolidando lógica de programação, modularização, versionamento e integração entre funcionalidades.

<div align="center">
<table>
  <tr>
    <td><img src="assets/1_semestre/calculadora-cientifica-menu-principal.png" alt="Menu principal da Calculadora Científica." width="450" /></td>
    <td><img src="assets/1_semestre/calculadora-cientifica-validacao-divisao.png" alt="Validação de entrada na operação de divisão." width="450" /></td>
  </tr>
  <tr>
    <td><img src="assets/1_semestre/calculadora-cientifica-demo.gif" alt="Demonstração da Calculadora Científica." width="450" /></td>
    <td><img src="assets/1_semestre/calculadora-cientifica-conversao-binario-octal.png" alt="Conversão de binário para octal." width="450" /></td>
  </tr>
</table>
</div>

[REPOSITÓRIO](https://github.com/Steam-Ducks/scientific-calculator)

### Tecnologias Utilizadas

- **VisualG** - Linguagem utilizada nas primeiras sprints para construção da lógica das operações em pseudocódigo.
- **TypeScript** - Linguagem utilizada na evolução do projeto, introduzindo tipagem estática, modularização e práticas mais próximas do desenvolvimento real.
- **Git** - Ferramenta de controle de versão e colaboração em equipe, mantendo o histórico de alterações do código.
- **GitHub** - Plataforma onde o repositório do projeto foi hospedado.

### Contribuições Pessoais

**Lógica das Operações :**

Contribuí com a implementação e organização das funcionalidades centrais da calculadora, com foco nas operações matemáticas e na consolidação do menu principal. As principais entregas foram:

- Implementação da função de segundo grau (cálculo das raízes), inicialmente em VisualG e posteriormente migrada para TypeScript na evolução do projeto.

- Ajustes na lógica das operações básicas (soma, subtração, multiplicação e divisão), incluindo o desenvolvimento de uma função de acumulação que permitia executar operações sucessivas com mais de dois valores.

- Estruturação do menu principal da calculadora, organizando o fluxo de seleção das operações e a limpeza do terminal após cada execução para melhorar a experiência de uso.

**Refatoração e Robustez :**

- Refatorações sucessivas no código para extrair rotinas reutilizáveis, deixar a base mais limpa e facilitar a integração com as funcionalidades desenvolvidas pelo restante do time.

- Tratamento de entradas inválidas e correções pontuais (caracteres incorretos, valores fora do esperado) para deixar a aplicação mais robusta no uso em terminal.

**Versionamento :**

- Versionamento das próprias entregas no repositório do projeto, com commits descritivos e organização do fluxo de alterações, contribuindo para o histórico colaborativo do time.

### Hard Skills

- **VisualG** - Construção da lógica das primeiras versões da calculadora em pseudocódigo, exercitando estruturas condicionais, laços de repetição, declaração de variáveis e organização do fluxo de operações em uma aplicação de terminal. Foi a base para consolidar os conceitos fundamentais de lógica de programação aplicados ao longo do projeto.

- **TypeScript** - Migração da aplicação para uma linguagem com tipagem estática, com prática de modularização do código, criação de funções, manipulação de strings e validação de entradas do usuário. Primeiro contato com práticas mais próximas do desenvolvimento real, como organização de arquivos, composição de funcionalidades e tratamento de erros em uma aplicação de terminal.

- **Git** - Utilização do controle de versão para registrar a evolução do projeto ao longo das sprints, com prática de commits descritivos, criação de branches e integração das alterações entre os integrantes da equipe.

- **GitHub** - Hospedagem do repositório do projeto, acompanhamento do histórico de alterações e organização da colaboração entre os integrantes da equipe ao longo do semestre.

### Soft Skills

- **Trabalho em equipe** - Primeiro contato com o desenvolvimento colaborativo, em que cada integrante era responsável por um conjunto de operações que precisavam conviver dentro da mesma aplicação. A estruturação do menu principal exigiu alinhar com os colegas como cada função seria chamada, garantindo que as entregas individuais formassem um produto único e coerente.

- **Adaptabilidade** - A migração das primeiras sprints em VisualG para TypeScript exigiu reescrever funcionalidades já concluídas, como o cálculo da função de segundo grau, em uma linguagem e um paradigma diferentes. Lidar com mudanças de direção no meio do projeto, sem perder o que já havia sido validado, foi um dos principais aprendizados do semestre.

- **Organização e autogestão** - Com o trabalho dividido em sprints, foi necessário planejar o próprio tempo, quebrar as tarefas em entregas menores e manter o versionamento em dia com commits descritivos, para que o andamento das atividades ficasse visível para o restante do time.

- **Atenção ao usuário** - O tratamento de entradas inválidas e a limpeza do terminal a cada operação nasceram da percepção de que o código precisava funcionar também para quem não o escreveu. Foi o início de um olhar voltado à experiência de uso, e não apenas ao funcionamento técnico.

</details>

<details>
<summary><strong>2024-2 (2º Semestre) — PACER Assessment System</strong></summary>

<br>

Projeto desenvolvido em contexto acadêmico, com o objetivo de tornar o processo de avaliação de equipes mais estruturado, transparente e organizado.
\
\
A solução consiste em um sistema desktop que permite a avaliação de integrantes de grupo a partir de critérios previamente definidos pelo administrador, contemplando autenticação de usuários, gerenciamento de grupos, definição de critérios de avaliação, cadastro de sprints e geração de relatórios.
\
\
Além da implementação, o projeto envolveu uma etapa importante de modelagem de dados e documentação, garantindo que a solução estivesse bem definida tanto do ponto de vista funcional quanto estrutural.

<div align="center">
<table>
  <tr>
    <td><img src="assets/2_semestre/pacer-tela-principal.png" alt="Tela Principal do PACER Assessment System." width="450" /></td>
    <td><img src="assets/2_semestre/pacer-tela-avaliacao.png" alt="Tela de avaliação do PACER Assessment System." width="450" /></td>
  </tr>
</table>
</div>

[REPOSITÓRIO](https://github.com/Steam-Ducks/pacer-assessment-system)

### Tecnologias Utilizadas

- **Java** - Linguagem utilizada no desenvolvimento da aplicação desktop, sem o uso de frameworks.
- **MySQL** - SGBD utilizado para persistência dos dados do sistema (usuários, grupos, critérios, sprints e relatórios).
- **MySQL Workbench** - Ferramenta utilizada para a modelagem do banco de dados e administração das instâncias.
- **Git** - Ferramenta de controle de versão e colaboração em equipe, mantendo o histórico de alterações do código.
- **GitHub** - Plataforma onde o repositório do projeto foi hospedado.

### Contribuições Pessoais

**Front-end (JavaFX / FXML) :**

Contribuí com o desenvolvimento das telas da aplicação desktop, especialmente nas funcionalidades ligadas à avaliação de sprints e ao gerenciamento de times:

- Criação das telas de avaliação e pontuação de sprints utilizando FXML, integradas ao menu principal da aplicação.

- Implementação do limitador de pontuação (point limit) com indicação visual ao usuário (professor) durante a avaliação dos integrantes da equipe.

- Construção das telas de filtro de times por semestre e gerenciamento de tarefas (tasks).

- Ajuste da função `loadView` para a navegação entre telas e correção do botão de logout.

- Correção da exibição em tabela e do botão de exclusão na listagem de sprints.

**Banco de Dados :**

Atuei na conexão entre as telas e o banco de dados MySQL, implementando os DAOs responsáveis pela persistência das diferentes entidades:

- Implementação da `SprintDAO` e integração com a tela de critérios (`CriteriosDAO`), conectando os formulários ao banco.

- Lógica de conexão para o limitador de pontos, garantindo que os totais respeitassem o ciclo de cada sprint.

- Integração da tabela de semestres com o componente de pontuação por sprint, permitindo o filtro correto dos dados conforme o período avaliado.

- Adição do arquivo de banco de dados ao projeto, formalizando a base utilizada pela aplicação.

**Gestão de Times :**

- Desenvolvimento das funções de remover aluno de um time e trocar aluno entre times, com persistência das alterações no banco.

- Correção da função de atualização de times (`update team`) e ajuste da consistência das datas de início e término das sprints.

**Padronização e Versionamento :**

- Renomeação de classes seguindo a padronização adotada pelo time (ex.: `notaSprint.java` → `NotaSprint.java`, `telaSprintController.java` → `TelaSprintController.java`).

- Resolução de conflitos de merge ao integrar as contribuições no repositório.

- Manutenção da documentação do projeto através da atualização do README.

### Hard Skills

- **Java** - Desenvolvimento de uma aplicação desktop sem o uso de frameworks, aplicando os princípios da Programação Orientada a Objetos (POO) na construção dos módulos do sistema. Estruturação de classes, encapsulamento, herança e polimorfismo na modelagem das entidades como Usuários, Grupos, Critérios e Sprints, além do tratamento de exceções e organização do fluxo de telas e regras de negócio.

- **MySQL** - Persistência dos dados do sistema com modelagem relacional das entidades de usuários, grupos, critérios de avaliação, sprints e relatórios. Escrita de consultas SQL para suportar as funcionalidades de cadastro, listagem, edição e geração dos relatórios consumidos pela aplicação.

- **MySQL Workbench** - Modelagem do banco de dados e criação do diagrama Entidade-Relacionamento (ER) representando as entidades e seus relacionamentos. Administração das instâncias do banco durante o desenvolvimento, com geração de scripts SQL e validação dos relacionamentos entre tabelas.

- **Git** - Versionamento do código ao longo das sprints, com prática de commits descritivos, criação de branches por funcionalidade e integração das contribuições do time, mantendo o histórico de alterações organizado.

- **GitHub** - Hospedagem do repositório do projeto, organização da documentação e acompanhamento da evolução das entregas ao longo do semestre, servindo como base para a colaboração e apresentação dos artefatos do produto.

### Soft Skills

- **Comunicação técnica** - As telas de avaliação e os DAOs de persistência eram desenvolvidos por pessoas diferentes, o que exigiu alinhar previamente os contratos entre as camadas. Explicar o que cada tela esperava do banco, e vice-versa, reduziu retrabalho e acelerou a integração das funcionalidades ao longo das sprints.

- **Resolução de problemas** - Situações como o limitador de pontuação por sprint, a inconsistência nas datas de início e término das sprints e as falhas na exibição das listagens exigiram investigar a origem do comportamento antes de corrigir, percorrendo o caminho da tela até a consulta no banco para entender onde o erro realmente começava.

- **Colaboração e resolução de conflitos** - A resolução de conflitos de merge ao integrar as contribuições do time demandou cuidado para preservar o trabalho dos colegas e validar com eles quais alterações deveriam ser mantidas, evitando sobrescrever entregas e perder histórico.

- **Disciplina e padronização** - A adoção das convenções de nomenclatura definidas pelo time, incluindo a renomeação de classes já existentes, e a manutenção do README do projeto reforçaram a noção de que a consistência do código e da documentação é uma responsabilidade coletiva, e não um detalhe secundário.

- **Visão de produto** - A modelagem das entidades e dos critérios de avaliação só fez sentido depois de compreender a rotina de quem usaria o sistema. Esse exercício de traduzir uma necessidade real em estrutura de dados e telas foi a base para a atuação como Product Owner no semestre seguinte.

</details>

<details>
<summary><strong>2025-1 (3º Semestre) — Pontual.</strong></summary>

<br>

Projeto desenvolvido para empresa parceira Altave, empresa com foco em monitoramento inteligente de grandes áreas através de videomonitoramento e inteligência artificial.
\
\
O objetivo do projeto foi criar uma aplicação web que permita o monitoramento de funcionários de empresas terceiras em uma determinada área de manutenção.
\
\
Foi entregue um sistema completo com capacidade de gerenciar os funcionários cadastrados, as empresas, os usuários do sistema e os registros de ponto dos funcionários, além da funcionalidade de exportar relatórios.

<div align="center">
<table>
  <tr>
    <td><img src="assets/3_semestre/imagem_sistema.png" alt="Tela de Login Pontual." width="450" /></td>
    <td><img src="assets/3_semestre/pontual.gif" alt="Demonstração geral do sistema Pontual." width="450" /></td>
  </tr>
  <tr>
    <td><img src="assets/3_semestre/registro_de_ponto.gif" alt="Registro de ponto." width="450" /></td>
    <td><img src="assets/3_semestre/folha_de_ponto.gif" alt="Folha de ponto." width="450" /></td>
  </tr>
</table>
</div>

[REPOSITÓRIO](https://github.com/Steam-Ducks/point-system) 

### Tecnologias Utilizadas

- **Java** - Linguagem utilizada para o desenvolvimento do back-end do projeto.
- **SpringBoot** - Framework Java utilizado para a construção do back-end da aplicação Web
- **Vue.Js** - Framework utilizado para o desenvolvimento da interface do sistema.
- **PostgreSQL** - SGBD utilizado para gerenciar o banco de dados
- **Supabase** - Serviço de nuvem utilizado para hospedar o banco de dados
- **Figma** - Utilizado na etapa de design para prototipagem e validação das telas.
- **Git** - Ferramenta de controle de versão e colaboração em equipe, mantendo o histórico de alterações do código.
- **GitHub** - Plataforma onde o repositório do projeto foi hospedado.

### Contribuições Pessoais

**Banco de Dados :**

Fui responsável por toda a modelagem e estruturação do banco de dados, abrangendo:

- Criação do modelo conceitual e do modelo Entidade-Relacionamento (ER) para representar de forma clara as entidades do sistema — como Funcionários, Empresas, Cargos e Registros de Ponto — seus atributos e relacionamentos.

- Implementação do esquema físico do banco de dados, definindo tabelas, chaves primárias e estrangeiras, e restrições de integridade necessárias para suportar as User Stories do projeto.

- Manutenção evolutiva do banco, incluindo alterações estruturais (adição, remoção e modificação de colunas e relacionamentos) conforme novas demandas surgiam ao longo das sprints.

- Garantia da consistência e normalização dos dados, assegurando desempenho adequado para as operações do sistema.


**Documentação :**

Atuei como Product Owner ao longo do desenvolvimento, sendo o principal ponto de contato entre a equipe técnica e o cliente. Minhas responsabilidades incluíram:

- Elaboração da documentação completa da API REST utilizando Swagger, descrevendo os endpoints, parâmetros, respostas e códigos de status para facilitar a integração e o entendimento da equipe.

- Levantamento e refinamento de requisitos junto ao cliente, convertendo necessidades de negócio em User Stories claras e priorizadas, como adicionar empresas e adicionar funcionários.

- Criação e manutenção do Backlog do Produto, com definição dos critérios de DoD (Definition of Done) e DoR (Definition of Ready) para padronizar as entregas.

- Acompanhamento das sprints, ajudando a equipe a compreender o escopo e os objetivos de cada ciclo.

**Front-end :**

Contribuí para o desenvolvimento e manutenção das interfaces administrativas do sistema, com foco na experiência do usuário e integração com a camada de negócios. As principais entregas foram:

- Criação das telas de Gerenciamento de Cargos e Gerenciamento de Empresas, incluindo funcionalidades de listagem, edição e exclusão de registros.

- Correção do bug de edição de cargos, garantindo que a edição funcionasse corretamente em qualquer página da lista paginada, e não apenas na primeira.

- Revisão de código front-end ao final das sprints, avaliando qualidade, padrões visuais e consistência entre os módulos da aplicação antes das entregas.

- Desenvolvimento de modais de cadastro com tratamento de validações e feedbacks visuais ao usuário.

- Integração com o back-end através de requisições assíncronas (API REST) para manipulação dos dados.

**Back-end :**

No back-end, concentrei meus esforços na implementação das funcionalidades centrais do sistema. As principais atividades realizadas foram:

- Desenvolvimento dos módulos de cadastro de empresas e de funcionários, permitindo ao gestor de contratos vincular funcionários a empresas e controlar seus horários de trabalho.

- Implementação do módulo de registro de ponto, abrangendo toda a lógica de armazenamento, validação e regras de negócio.

- Implementação de testes unitários utilizando JUnit, cobrindo as classes de Service e Controller para garantir o correto funcionamento das funcionalidades isoladas.

- Criação de testes de integração para as camadas de Repository e Service, validando a comunicação entre as diferentes partes do sistema.

- Otimização de consultas e melhorias de performance em trechos críticos do código.

**Versionamento :**

Fui responsável pela organização e manutenção do repositório do projeto no GitHub, garantindo boas práticas de versionamento e integração contínua.

- Configuração do `.gitignore` do projeto, assegurando que arquivos desnecessários (builds, dependências, configs locais) não fossem versionados.

- Gerenciamento de branches, adotando fluxos de trabalho padronizados (feature branches, hotfix, release).

- Revisão de Pull Requests e code review ao final das sprints, assegurando a qualidade do código antes da integração na branch principal.

- Resolução de conflitos e controle de versões para evitar retrabalho e perda de histórico.

### Hard Skills

- **Vue.JS** - Desenvolvimento de componentes reutilizáveis e correção de bugs em interfaces existentes, como a correção da edição de cargos em listas paginadas. Realizei code review no front-end ao final das sprints, garantindo padronização visual e consistência entre os módulos. Experiência na integração com APIs REST e uso de reatividade para otimizar a experiência do usuário.

- **Java** - Aplicação dos princípios da Programação Orientada a Objetos (POO) na construção dos módulos de cadastro de empresas e funcionários. Desenvolvimento de código limpo e estruturado com foco em boas práticas, padronização de arquitetura e facilidade de manutenção.

- **SpringBoot** - Criação de APIs RESTful completas para os módulos de empresas e funcionários, desde o mapeamento de entidades até as camadas Controller, Service e Repository. Documentação dos endpoints da API utilizando Swagger. Configuração de testes automatizados com JUnit e integração com o banco de dados via JPA/Hibernate.

- **SQL** - Criação do modelo conceitual do banco de dados, definindo entidades como Funcionários, Empresas, Cargos e Registros de Ponto. Implementação do esquema físico em PostgreSQL hospedado no Supabase, com scripts de criação de tabelas, chaves e restrições de integridade. Execução de consultas otimizadas e ajustes nos relacionamentos conforme a evolução do projeto.

- **Git** - Configuração do `.gitignore` do projeto e gerenciamento completo do versionamento, utilizando submódulos para separar back-end e front-end. Revisão de Pull Requests, resolução de conflitos de merge e padronização de commits, adotando um fluxo colaborativo com branches organizadas (main, develop, feature, hotfix).

### Soft Skills

- **Comunicação** - Exercitada na tradução das User Stories em requisitos técnicos claros para a equipe, e na documentação da API no Swagger, que serviu como ponte de entendimento entre front-end e back-end. Atuei como elo entre cliente e equipe, garantindo alinhamento de escopo e prioridades.

- **Trabalho em equipe** - Evidenciado nas revisões de código front-end ao final das sprints , onde colaborei com os colegas para manter a qualidade e a consistência do projeto. Compartilhei conhecimento técnico e contribuí para a resolução de problemas de forma cooperativa.

- **Priorização de Tarefas** - Experiência na organização do Backlog, priorizando tarefas como o modelo conceitual do banco e a configuração do gitignore antes das entregas, e identificando correções urgentes como o bug de edição de cargos. Capacidade de avaliar impacto e valor de negócio para definir a sequência de execução.

- **Gestão de Pessoas** - Apoiei o time na distribuição de tarefas a partir das User Stories, acompanhando o progresso e garantindo que as entregas estivessem alinhadas com os critérios de DoD e DoR. Promovi um ambiente colaborativo orientado a resultados, favorecendo produtividade e engajamento.

- **Negociação e gestão de expectativas** - Como principal ponto de contato com a Altave, participei do alinhamento entre o que o cliente esperava e o que era viável entregar dentro de cada sprint. Renegociar escopo, explicar limitações técnicas em linguagem de negócio e sustentar as prioridades definidas no Backlog foram habilidades desenvolvidas a partir da base de comunicação e colaboração construída nos dois primeiros semestres.

</details>

<details>
<summary><strong>2025-2 (4º Semestre) — Tráfegou!</strong></summary>

<br>

Projeto full stack desenvolvido para apoiar o monitoramento contínuo da mobilidade urbana, consolidando indicadores de tráfego por região e auxiliando a tomada de decisão sobre ações em campo.
\
\
O sistema atribui níveis de monitoramento às regiões, gera alertas automáticos a partir dos indicadores e registra protocolos de ação, contando com mapas interativos, dashboards, autenticação de usuários e processamento contínuo de dados.
\
\
Foi entregue uma aplicação web completa, com gestão de usuários e cargos, controle de acesso, ingestão e tratamento dos dados de velocidade, cálculo de indicadores regionais e visualização dos resultados em painéis interativos.

<div align="center">
<table>
  <tr>
    <td><img src="assets/4_semestre/trafegou-login.png" alt="Tela de login do Tráfegou!" width="450" /></td>
    <td><img src="assets/4_semestre/trafegou-dashboard-principal.png" alt="Dashboard Principal do Tráfegou!" width="450" /></td>
  </tr>
  <tr>
    <td><img src="assets/4_semestre/trafegou-admin-usuarios.png" alt="Tela administrativa de usuários e cargos." width="450" /></td>
    <td><img src="assets/4_semestre/trafegou-indicadores.png" alt="Indicadores e níveis de tráfego por região." width="450" /></td>
  </tr>
</table>
</div>

[REPOSITÓRIO](https://github.com/Steam-Ducks/traffic-monitoring-system)

### Tecnologias Utilizadas

- **Java 17** - Linguagem utilizada no desenvolvimento do back-end da aplicação.
- **SpringBoot** - Framework Java utilizado para a construção da API REST e da camada de segurança do back-end.
- **Vue.js 3** - Framework utilizado no desenvolvimento da interface da aplicação web.
- **TypeScript** - Linguagem utilizada no front-end para tipagem estática e organização do código.
- **Oracle** - SGBD utilizado para persistência de usuários, indicadores, regiões, níveis e protocolos.
- **Docker** - Utilizado para padronizar a build e o ambiente de execução do back-end.
- **Telegram Bot API** - Utilizada para integrar o sistema a um bot do Telegram, viabilizando o envio de notificações e o fluxo de vinculação de usuários.
- **Git** - Ferramenta de controle de versão e colaboração em equipe, mantendo o histórico de alterações do código.
- **GitHub** - Plataforma onde o repositório do projeto foi hospedado.

### Contribuições Pessoais

**Back-end (Java / Spring Boot) :**

Atuei no desenvolvimento de funcionalidades centrais do sistema, com foco em integração de dados regionais, indicadores e endpoints da API. As principais entregas foram:

- Configuração inicial da build do projeto com Docker, padronizando o ambiente de execução do back-end.

- Correção da conexão com o banco de dados e do mapeamento das entidades, eliminando inconsistências na criação dos `region_indicators`.

- Implementação da função `get_region_by_point` no repositório, permitindo identificar a região correspondente a um ponto geográfico — utilizada na validação das câmeras associadas a cada região.

- Desenvolvimento do endpoint de nível por cidade (`city level`), incluindo o ajuste dos parâmetros corretos no controller responsável.

- Implementação do endpoint de nível por indicador, com correção da descrição associada para garantir a exibição correta no front-end.

- Limpeza do repositório com a remoção de pastas e arquivos não versionados (`idea`, `build`), reduzindo ruído no histórico.

**Integração com Telegram Bot :**

Fui responsável pela construção da integração do sistema com um bot do Telegram, permitindo que usuários se vinculassem ao sistema e recebessem informações relacionadas aos níveis de tráfego. As entregas foram:

- Configuração inicial do bot do Telegram, incluindo as integrações necessárias para comunicação com a API.

- Implementação do webhook responsável por receber as mensagens do bot e disparar as ações no back-end.

- Desenvolvimento da função de envio de mensagens do bot, viabilizando o disparo de alertas e notificações aos usuários.

- Implementação do método de registro de usuários via bot, conectando o usuário do sistema ao seu identificador no Telegram.

- Implementação das funções de geração de código de validação (Telegram code generator) usadas no fluxo de vinculação entre o usuário do sistema e o seu Telegram.

**Front-end (Vue.js 3 / TypeScript) :**

Contribuí com componentes do dashboard ligados aos indicadores e à integração com o bot:

- Adição de novos componentes ao board principal e exibição do status do indicador diretamente nos cards.

- Conexão dos componentes do dashboard com o back-end, ajustando o fluxo de consumo das APIs e o comportamento dos elementos da interface.

- Desenvolvimento do componente de geração do ID do Telegram, utilizado pelo usuário no processo de vinculação com o bot.

**Versionamento :**

- Versionamento das próprias entregas nos repositórios `tms-server` e `tms-client`, com commits descritivos e rastreáveis aos cards do Jira (TMS-XX), facilitando a integração contínua e o acompanhamento das tarefas ao longo das sprints.

### Hard Skills

- **Java 17** - Desenvolvimento de funcionalidades do back-end aplicando os princípios da Programação Orientada a Objetos (POO), com estruturação de classes, organização em camadas (Controller, Service, Repository) e tratamento de exceções nas correções de mapeamento das entidades e na criação dos `region_indicators`.

- **SpringBoot** - Construção de endpoints da API REST utilizando a stack do Spring (Controller, Service, Repository), incluindo o endpoint de nível por cidade (`city level`), o endpoint de nível por indicador, o ajuste dos parâmetros nos controllers e o mapeamento da função `get_region_by_point` para identificar a região a partir de um ponto geográfico. Integração com o banco de dados via JPA/Hibernate.

- **Vue.js 3** - Desenvolvimento de componentes do dashboard utilizando a Composition API, com a adição de novos componentes ao board, exibição do status do indicador diretamente nos cards e construção do componente de geração do ID do Telegram, utilizado no fluxo de vinculação do usuário com o bot.

- **TypeScript** - Aplicação de tipagem estática no front-end para garantir consistência dos dados consumidos da API ao conectar os componentes do dashboard ao back-end, com definição de interfaces e contratos nos serviços de comunicação entre as camadas.

- **SQL / Oracle** - Persistência e consulta dos dados de regiões, câmeras, indicadores e níveis, com correção do mapeamento das entidades, ajuste das queries que sustentam os endpoints de `city level` e `indicator level` e implementação da consulta `get_region_by_point` no repositório, suportando a validação de câmeras por região.

- **Docker** - Configuração inicial da build do back-end com Docker, padronizando o ambiente de execução e facilitando a reprodutibilidade entre os integrantes do time.

- **Telegram Bot API** - Integração completa do sistema a um bot do Telegram: configuração inicial do bot, webhook para recebimento de mensagens, função de envio de mensagens, método de registro de usuários via bot e geração de código de validação no fluxo de vinculação entre o usuário do sistema e o seu Telegram.

- **Git** - Versionamento das entregas nos repositórios `tms-server` e `tms-client`, com branches por funcionalidade e commits descritivos rastreáveis aos cards do Jira (TMS-XX), facilitando o acompanhamento das tarefas ao longo das sprints.

- **GitHub** - Hospedagem dos submódulos do projeto, gestão das Pull Requests e acompanhamento do histórico de alterações ao longo do semestre.

### Soft Skills

- **Autonomia** - Assumi de ponta a ponta a integração com o Telegram, da configuração do bot ao fluxo de vinculação do usuário, em uma frente que nenhum integrante do time dominava. Conduzir uma entrega inteira sem depender de direcionamento constante foi a evolução natural após a experiência de coordenação vivida no semestre anterior.

- **Aprendizado contínuo** - Docker, Telegram Bot API e Oracle eram tecnologias novas para mim no início do projeto. Estudar a documentação, validar hipóteses em pequenas provas de conceito e só então aplicar no sistema tornou-se um método de trabalho, e não mais uma reação pontual a uma dificuldade.

- **Resolução de problemas complexos** - A correção da conexão com o banco e do mapeamento das entidades que gerava inconsistências nos `region_indicators` exigiu isolar o problema em meio a várias camadas até encontrar a causa real, em vez de tratar apenas o sintoma visível na aplicação.

- **Visão sistêmica** - Atuar simultaneamente no back-end, no front-end, no banco de dados, no ambiente de execução e na integração externa permitiu enxergar como uma decisão em uma camada se propaga pelas demais, antecipando impactos antes que virassem retrabalho para o time.

- **Maturidade de processo** - A rastreabilidade dos commits em relação aos cards do Jira (TMS-XX), nos repositórios `tms-server` e `tms-client`, tornou o andamento das tarefas transparente para todo o time e facilitou o acompanhamento das sprints, consolidando a disciplina de processo construída desde os primeiros semestres.

</details>

<details>
<summary><strong>2026-1 (5º Semestre) — SCAR</strong></summary>

<br>

Projeto desenvolvido para a empresa parceira SIATT (Sistemas Integrados de Alto Teor Tecnológico), empresa brasileira do setor de defesa especializada em sistemas embarcados críticos e integração de alta tecnologia.
\
\
O objetivo do projeto foi construir o SCAR (Sistema de Controle e Acompanhamento de Recursos), uma solução analítica baseada em Data Warehouse para consolidar e visualizar os custos estratégicos de projetos, reunindo dados de materiais, horas técnicas, projetos, programas e orçamento.
\
\
Foi entregue uma aplicação web completa, com dashboard executivo, análises de materiais e de horas técnicas, visão consolidada de custos, orçamento e saúde financeira dos projetos, importação de dados via CSV, exportação para CSV e Excel, trilha de auditoria das cargas e controle de acesso por perfil, sustentada por uma esteira de integração e entrega contínuas.

<div align="center">
<table>
  <tr>
    <td><img src="assets/5_semestre/scar-login.png" alt="Tela de login do SCAR." width="450" /></td>
    <td><img src="assets/5_semestre/scar-materiais.png" alt="Tela de análise de materiais do SCAR." width="450" /></td>
  </tr>
  <tr>
    <td><img src="assets/5_semestre/scar-saude-financeira.png" alt="Saúde financeira dos projetos no SCAR." width="450" /></td>
    <td><img src="assets/5_semestre/scar-auditoria.png" alt="Tela de auditoria e importação de dados do SCAR." width="450" /></td>
  </tr>
</table>
</div>

[REPOSITÓRIO](https://github.com/Steam-Ducks/strategic-cost-analytics)

### Tecnologias Utilizadas

- **Python** - Linguagem utilizada no desenvolvimento do back-end e das rotinas de carga e transformação dos dados.
- **Django / Django REST Framework** - Framework utilizado para a construção da API REST que expõe os indicadores analíticos.
- **PostgreSQL** - SGBD utilizado como camada de persistência do Data Warehouse, organizado em camadas bronze, silver e gold.
- **Vue.js 3** - Framework utilizado no desenvolvimento da interface da aplicação web.
- **TypeScript** - Linguagem utilizada no front-end para tipagem estática e organização do código.
- **Chart.js** - Biblioteca utilizada na construção dos gráficos dos dashboards.
- **Docker** - Utilizado para padronizar os ambientes de desenvolvimento, homologação e produção.
- **GitHub Actions** - Plataforma utilizada nas esteiras de integração contínua, release e deploy.
- **SonarCloud** - Ferramenta de análise estática utilizada para acompanhar cobertura, duplicação e qualidade do código.
- **Pytest, Vitest e Playwright** - Ferramentas utilizadas nos testes unitários, de integração e ponta a ponta.
- **Git** - Ferramenta de controle de versão e colaboração em equipe, mantendo o histórico de alterações do código.
- **GitHub** - Plataforma onde os repositórios do projeto foram hospedados.

### Contribuições Pessoais

**Scrum Master :**

Atuei como Scrum Master da equipe ao longo do semestre, sendo responsável por manter o processo funcionando e remover os impedimentos do time. Minhas responsabilidades incluíram:

- Condução das cerimônias das sprints e acompanhamento do andamento das tarefas junto aos integrantes da equipe.

- Apoio ao Product Owner na organização das entregas de cada sprint, alinhadas aos critérios de DoR e DoD definidos pelo time.

- Fechamento das sprints com a integração da branch `develop` na `main` dos repositórios `sca-server` e `sca-client`, garantindo que a versão entregue ao cliente estivesse validada.

**DevOps e Integração Contínua :**

Fui responsável pela construção e manutenção da esteira de CI/CD dos repositórios de back-end e front-end. As principais entregas foram:

- Criação dos workflows iniciais de CI no GitHub Actions para os dois repositórios, validando cada Pull Request aberta para a `develop` com lint, verificação de formatação, checagem de tipos, testes automatizados e build.

- Implementação do workflow de release agendado, que integra a `develop` na `main` nas datas de entrega de cada sprint após a análise de qualidade no SonarCloud.

- Configuração do SonarCloud nos dois repositórios, com geração dos relatórios de cobertura consumidos pela análise.

- Implementação da verificação automática do padrão de nomes de branch e de mensagens de commit (`<type>(SCA-NNN): <description>`), bloqueando Pull Requests fora do padrão adotado pelo time.

- Automação da sincronização dos submódulos: a cada atualização da `main` no `sca-server` ou no `sca-client`, um workflow notifica o repositório principal, que atualiza o submódulo correspondente automaticamente.

- Ajuste da esteira para executar os testes ponta a ponta (Playwright) contra a build de produção do front-end, e não contra o servidor de desenvolvimento.

- Revisão dos workflows de CI, release e deploy na reta final do projeto: unificação do módulo de configurações de teste, remoção de jobs duplicados, correção das regras de auto-merge e restrição das permissões do token por job.

- Correção dos workflows de deploy automático em VPS e da build de produção do front-end (`Dockerfile.prod`, `docker-compose.prod.yml` e variáveis de ambiente).

**Estrutura dos Projetos :**

- Criação da estrutura inicial do back-end (Django, Django REST Framework, Docker e Docker Compose) e do front-end (Vue.js 3, TypeScript, ESLint, Vitest e Playwright), servindo de base para o desenvolvimento do time.

- Escrita do guia de organização do back-end, descrevendo a estrutura por componentes, a criação de novos apps e o padrão de nomenclatura e localização dos testes.

**Front-end (Vue.js 3 / TypeScript) :**

- Desenvolvimento da estrutura das telas de Dashboard principal, Consolidado e Auditoria, com os composables responsáveis pela montagem dos gráficos em Chart.js.

- Implementação dos testes unitários das três telas com Vitest e do teste ponta a ponta de navegação com Playwright.

**Qualidade e Arquitetura :**

- Elaboração de um relatório técnico de arquitetura, duplicação e testes do back-end, convertido em um backlog priorizado de refatoração (centralização do tratamento de datas, padronização dos filtros, view base para as listagens e metas de cobertura).

- Correções pontuais de integração entre as camadas, como o endpoint de ingestão da camada bronze e a URL da API consumida pelo front-end.

**Versionamento :**

- Versionamento das próprias entregas nos repositórios `sca-server` e `sca-client`, com commits rastreáveis aos cards do board (SCA-NNN e DEVOPS-NNN), e organização do repositório principal com os dois projetos como submódulos.

### Hard Skills

- **GitHub Actions** - Construção da esteira de CI/CD dos dois repositórios: validação de Pull Requests, release agendado por sprint, verificação de padrão de branch e commit, deploy automático, testes de fumaça pós-deploy e sincronização de submódulos entre repositórios. Uso de jobs encadeados, serviços de banco de dados no pipeline, artefatos de relatório e permissões de token restritas por job.

- **SonarCloud** - Configuração da análise estática do back-end e do front-end, integrando os relatórios de cobertura do `pytest` e do Vitest e acompanhando indicadores de cobertura, duplicação, confiabilidade e manutenibilidade a cada release.

- **Docker** - Padronização dos ambientes com Docker e Docker Compose desde a estrutura inicial dos projetos, incluindo a correção da build de produção do front-end e dos arquivos de composição utilizados no deploy.

- **Python / Django** - Estruturação inicial do projeto Django com Django REST Framework, organização por componentes (views, serializers, selectors e testes), configuração dos módulos de settings por ambiente e análise da arquitetura do back-end para apontar duplicações e oportunidades de refatoração.

- **Vue.js 3** - Desenvolvimento das telas de Dashboard, Consolidado e Auditoria com a Composition API, separando a lógica de montagem dos gráficos em composables reutilizáveis.

- **TypeScript** - Aplicação de tipagem estática nas telas, composables e testes do front-end, garantindo consistência dos dados exibidos nos gráficos e tabelas.

- **Testes Automatizados** - Testes unitários de componentes e telas com Vitest, testes ponta a ponta com Playwright executados contra a build de produção e integração dos testes de back-end com `pytest` e PostgreSQL na esteira de CI.

- **PostgreSQL / Data Warehouse** - Contato com modelagem dimensional (tabelas fato e dimensão) e com a arquitetura de dados em camadas bronze, silver e gold, incluindo a criação dos schemas e a execução das migrações no pipeline.

- **Git** - Definição e automação do fluxo de versionamento do time, com branches por card, validação automática do padrão de commits, integração da `develop` na `main` a cada sprint e uso de submódulos para separar back-end e front-end.

- **GitHub** - Hospedagem dos repositórios do projeto, gestão das Pull Requests com merge automático condicionado à aprovação da esteira e configuração dos segredos e permissões utilizados pelos workflows.

### Soft Skills

- **Liderança e facilitação** - Atuar como Scrum Master exigiu deixar de olhar apenas para as próprias tarefas e passar a cuidar do andamento do time como um todo, acompanhando as entregas e removendo impedimentos. Depois da experiência como Product Owner no 3º semestre, foi a oportunidade de enxergar o processo pelo lado de quem sustenta a cadência da equipe.

- **Maturidade de processo** - A padronização de branches e commits deixou de depender de combinados e passou a ser verificada automaticamente a cada Pull Request. Transformar acordos do time em regras da esteira foi a evolução natural da disciplina de versionamento construída nos semestres anteriores.

- **Responsabilidade e senso de dono** - A esteira de CI/CD era o caminho obrigatório de toda entrega do time, de modo que uma falha no pipeline bloqueava todos os integrantes. Assumir essa frente exigiu resposta rápida e cuidado redobrado a cada alteração nos workflows.

- **Resolução de problemas sob pressão** - Na reta final do projeto, os ajustes de deploy, da build de produção e das regras de merge precisaram ser investigados e corrigidos em sequência, às vésperas da entrega, isolando a causa de cada falha sem interromper o trabalho do restante da equipe.

- **Visão crítica e comunicação técnica** - O relatório técnico do back-end exigiu analisar o código escrito pelos colegas, separar problemas reais de falsos positivos e apresentar os achados como um backlog priorizado e acionável, e não como uma lista de críticas.

</details>

<details>
<summary><strong>2026-2 (6º Semestre) — Akpedia</strong></summary>

<br>

Projeto desenvolvido para a empresa parceira Akaer, empresa brasileira de engenharia sediada em São José dos Campos, que atua nos setores aeronáutico, espacial e de defesa com projeto estrutural, engenharia de produto e integração de sistemas de alta complexidade.
\
\
O objetivo do projeto foi construir o Akpedia, uma solução de classificação automatizada de documentos técnicos, capaz de organizar o grande volume de documentação de engenharia produzido ao longo do ciclo de vida de um programa e facilitar a busca e a recuperação dessas informações.
\
\
A aplicação reúne busca semântica por palavra, frase ou pergunta em linguagem natural, chat com IA que responde citando os documentos de origem, envio de novos documentos com sugestão automática de título, descrição e categoria, fila de aprovação para curadoria humana, indexação assíncrona do conteúdo, login com perfis de acesso (Padrão, Aprovador e Administrador), visibilidade de categorias por setor, área administrativa e recursos de adequação à LGPD. A solução foi dividida em três serviços: um back-end em Java/Spring Boot, um serviço de Machine Learning em Python/FastAPI e um front-end em Vue.js 3, servidos em um único endereço por um nginx e autenticados pelo Keycloak.

<div align="center">
<table>
  <tr>
    <td><img src="assets/6_semestre/akpedia-login.png" alt="Tela de login do Akpedia, com o tema próprio no Keycloak." width="450" /></td>
    <td><img src="assets/6_semestre/akpedia-busca.png" alt="Busca semântica do Akpedia encontrando o documento certo a partir de uma frase." width="450" /></td>
  </tr>
  <tr>
    <td><img src="assets/6_semestre/akpedia-chat.png" alt="Chat com IA respondendo a partir dos documentos, com a fonte citada." width="450" /></td>
    <td><img src="assets/6_semestre/akpedia-revisao.png" alt="Tela de revisão de documento pendente, com pré-visualização do PDF." width="450" /></td>
  </tr>
  <tr>
    <td><img src="assets/6_semestre/akpedia-termos-aceite.png" alt="Aceite dos termos de uso antes de usar o sistema." width="450" /></td>
    <td><img src="assets/6_semestre/akpedia-usuarios.png" alt="Gestão de usuários, papéis e situação dos termos de uso." width="450" /></td>
  </tr>
  <tr>
    <td><img src="assets/6_semestre/akpedia-permissoes.png" alt="Permissões de categorias por setor." width="450" /></td>
    <td><img src="assets/6_semestre/akpedia-auditoria.png" alt="Trilha de auditoria das ações e requisições à API." width="450" /></td>
  </tr>
</table>
</div>

[REPOSITÓRIO](https://github.com/Steam-Ducks/akpedia)

### Tecnologias Utilizadas

- **Java 17** - Linguagem utilizada no desenvolvimento do back-end principal da aplicação.
- **Spring Boot** - Framework utilizado na construção da API REST, com Spring Security (OAuth2 Resource Server), Spring Data JPA, Bean Validation, Spring Mail e Spring Data Redis.
- **Keycloak** - Provedor de identidade utilizado no login, nos papéis de acesso e na gestão de usuários (OpenID Connect).
- **Python** - Linguagem utilizada no serviço de processamento de documentos e geração de embeddings.
- **FastAPI** - Framework utilizado na construção da API do serviço de Machine Learning.
- **Sentence Transformers (multilingual-e5-small)** - Modelo utilizado para gerar os embeddings dos trechos dos documentos e das consultas de busca semântica.
- **Ollama (Qwen 2.5)** - Modelo de linguagem executado localmente para responder às perguntas do chat a partir dos documentos encontrados.
- **PostgreSQL / pgvector** - SGBD utilizado na persistência dos dados, com a extensão pgvector para armazenar e comparar os vetores da busca semântica.
- **Flyway** - Ferramenta utilizada no versionamento das migrações do banco de dados.
- **Redis (Streams)** - Utilizado como fila de indexação entre o back-end e o worker de processamento de documentos.
- **Vue.js 3 / TypeScript** - Framework e linguagem utilizados no desenvolvimento da interface da aplicação web.
- **nginx** - Proxy reverso que serve o front-end, a API e o Keycloak em um único endereço.
- **Swagger / springdoc-openapi** - Utilizado na documentação interativa da API.
- **Docker / Dev Containers** - Utilizados para padronizar o ambiente de desenvolvimento e subir os serviços de apoio (banco, Redis, Keycloak, nginx, Mailpit e conversão de documentos).
- **GitHub Actions** - Plataforma utilizada na integração contínua dos três repositórios.
- **JUnit, Pytest e Vitest** - Ferramentas utilizadas nos testes automatizados do back-end, do serviço de ML e do front-end.
- **Git** - Ferramenta de controle de versão e colaboração em equipe, mantendo o histórico de alterações do código.
- **GitHub** - Plataforma onde os repositórios do projeto foram hospedados.

### Contribuições Pessoais

**Serviço de Machine Learning (Python / FastAPI) :**

Na primeira sprint, trabalhei na base do serviço de processamento de documentos, que sustenta a busca semântica do projeto:

- Implementação da rota de processamento de documentos, que extrai o texto, divide o conteúdo em trechos (chunks) e gera os embeddings de cada um, com limite de tamanho de upload (413 para arquivos grandes demais, sem carregar o arquivo inteiro em memória) e modelo configurável por variável de ambiente.

- Criação do estágio de desenvolvimento da imagem Docker, com hot reload, ferramentas de teste e cache do modelo, e testes marcados como `slow` contra o modelo real, mantidos fora da esteira de CI.

**Integração entre os Serviços (Java / Spring Boot) :**

- Criação do `EmbeddingClient`, o ponto único de comunicação do back-end com o serviço de ML, com timeouts de conexão e leitura configurados e tradução das falhas em respostas que o cliente consegue tratar (503 quando o serviço está fora, 4xx repassado quando o erro é da entrada e 502 nos demais casos), com testes de timeout sobre sockets reais.

- Configuração do springdoc/Swagger na API e correção das respostas de erro da rota de arquivos, que eram recusadas pelo Swagger UI por causa do cabeçalho `Accept`.

**Fluxo de Aprovação de Documentos :**

- Criação dos campos de revisão do documento e da carga inicial do catálogo de categorias via migração Flyway, com testes de schema.

- Alteração do upload para gravar o documento como pendente de aprovação, sem indexá-lo, junto com a categoria sugerida e o grau de confiança da sugestão.

- Implementação da rota paginada da fila de aprovação (`GET /api/v1/documents/pending`), com ordenação estável e um envelope de paginação próprio em vez do formato instável do `Page` do Spring.

**Indexação Assíncrona com Redis Streams :**

- Provisionamento do Redis no ambiente e na esteira de CI, com criação idempotente do grupo de consumidores da stream `documents:processing` na subida do servidor.

- Criação das rotas internas usadas pelo worker para baixar o arquivo e devolver os embeddings ou a falha do processamento, protegidas por token (`X-Internal-Token`). A gravação é idempotente e transacional, com bloqueio do documento, e a confirmação da mensagem (`XACK`) só acontece depois do commit, para que nenhum resultado se perca.

- Integração do worker ao comando `akpedia run` do ambiente de desenvolvimento, compartilhando o token interno entre o servidor e o worker.

**Autenticação e Controle de Acesso (Keycloak) :**

Na terceira sprint, fui responsável por toda a frente de login e controle de acesso do sistema, no back-end e no front-end:

- Inclusão do Keycloak no ambiente, com o realm `akpedia`, os papéis Padrão, Aprovador e Administrador, o setor do usuário dentro do token e telas de login com a identidade visual do Akpedia.

- Proteção de toda a API com o token do Keycloak, exigindo o papel de Aprovador ou Administrador para revisar documentos, com respostas 401 e 403 no formato de erro da API e recusa do token de contas desativadas.

- Criação automática do usuário no banco a partir do token no primeiro acesso, e atribuição dos envios, submissões e aprovações ao usuário logado.

- Configuração do nginx para servir o front-end, a API e o Keycloak em um único endereço, mantendo o login e a aplicação na mesma origem.

- No front-end, login pelo Keycloak antes de a aplicação abrir, envio do token em todas as chamadas, declaração dos papéis de cada página e tela de "sem permissão".

**Área Administrativa :**

- Gestão de usuários pela Admin API do Keycloak: criação de contas, alteração de papéis e de status, filtros por setor e papel e encerramento das sessões de um usuário desativado, sem nunca deixar o sistema sem um administrador ativo.

- Cadastro dos sete setores da empresa e tela de permissões, uma grade de setores por categorias que define quais documentos cada setor pode ver.

- Trilha de auditoria que registra todas as requisições à API e os principais eventos (termos aceitos, documentos aprovados, papéis alterados), com tela de consulta e filtros por tipo, ação, usuário e período.

**Privacidade e LGPD :**

- Termos de uso versionados: o administrador publica novas versões, numeradas em sequência, e todo usuário precisa aceitar a versão atual antes de usar a API (`403 terms_pending`), com registro de quem aceitou cada versão, de quem recusou e tela própria de aceite.

- Exclusão da conta pelo próprio usuário, com um registro que repete as exclusões caso um backup do banco seja restaurado, para que um dado apagado não volte.

- Página "Minha conta", onde o usuário edita seus dados e solicita ao administrador a troca de e-mail ou CPF, com validação dos dígitos e unicidade do CPF.

- Ajustes no aviso de vazamento de dados, como a contagem de destinatários atingidos, e inclusão do Mailpit no ambiente de desenvolvimento para testar o envio de e-mails.

**Revisão de Código e Integração :**

- Revisão e merge de Pull Requests dos colegas nos repositórios `akpedia-server`, `akpedia-ml` e `akpedia-client`, incluindo a resolução de conflitos ao integrar a `develop` nas branches das tarefas.

**Documentação e Versionamento :**

- Documentação técnica de cada entrega nos READMEs dos serviços (rotas, códigos de erro, variáveis de ambiente e comportamento em caso de falha), padronização dos comentários do código em inglês e commits rastreáveis aos cards do board (`type(AKP-NNN): descrição`).

### Hard Skills

- **Java / Spring Boot** - Desenvolvimento de controllers, services e clientes HTTP com tratamento de falhas e timeouts, Spring Security como servidor de recursos OAuth2, filtros para auditoria e para as regras de acesso (termos pendentes, conta desativada, CPF recusado) e paginação, com testes de unidade, de slice web e de timeouts sobre sockets reais.

- **Keycloak / OpenID Connect** - Configuração de realm, clientes, papéis e tema de login, leitura de claims do token JWT, uso da Admin API para gerenciar usuários e sessões e integração do login ao front-end.

- **Segurança e LGPD** - Controle de acesso por papel e por setor, trilha de auditoria, termos de uso versionados com aceite registrado, exclusão de conta resistente à restauração de backup e validação de dados pessoais como o CPF.

- **Python / FastAPI** - Construção da rota de processamento de documentos, com configuração centralizada e respostas de erro padronizadas.

- **Machine Learning / Busca Semântica** - Uso de modelos de embedding (Sentence Transformers, família e5), divisão de documentos em trechos e vetores normalizados de 384 dimensões.

- **Redis Streams** - Uso de grupos de consumidores, `XADD` e `XACK` para construir uma fila de processamento confiável, com confirmação apenas após a gravação.

- **PostgreSQL / pgvector / Flyway** - Armazenamento de embeddings para busca vetorial, migrações versionadas com carga de dados de referência e uso de transações com bloqueio de linha (`SELECT ... FOR UPDATE`) para evitar gravações duplicadas.

- **Sistemas Distribuídos** - Comunicação entre serviços independentes, idempotência, garantia de entrega "pelo menos uma vez" e tratamento de cenários de falha parcial (serviço fora do ar, confirmação perdida).

- **Vue.js 3 / TypeScript** - Telas de administração (usuários, permissões, auditoria e termos), página da conta e aceite dos termos, com rotas protegidas por papel, diálogos de confirmação e componentes reutilizáveis como o seletor de datas.

- **Docker / nginx** - Imagens com estágio de desenvolvimento, serviços de apoio no Docker Compose (Redis, Keycloak, nginx e Mailpit) e proxy reverso unificando front-end, API e autenticação.

- **Testes Automatizados** - Testes com JUnit e Mockito no back-end, Pytest no serviço de ML e Vitest no front-end, separando os testes lentos que dependem do modelo real.

- **Git / GitHub** - Trabalho com três repositórios como submódulos, branches por card, Conventional Commits com o código da tarefa, revisão e merge de Pull Requests e resolução de conflitos na integração com a `develop`.

### Soft Skills

- **Autonomia técnica** - Depois de atuar como Product Owner no 3º semestre e como Scrum Master no 5º, voltei ao time de desenvolvimento assumindo frentes inteiras de forma autônoma: a integração com o serviço de ML, a fila de indexação e, na última sprint, todo o login, a área administrativa e os recursos de LGPD.

- **Pensamento crítico e atenção a falhas** - Construir a comunicação entre serviços e as regras de acesso exigiu pensar no que acontece quando algo dá errado: um serviço que para de responder, uma confirmação que se perde, um administrador que desativa a própria conta ou um backup restaurado que traria de volta dados já excluídos. Antecipar esses cenários foi tão importante quanto fazer o caminho feliz funcionar.

- **Responsabilidade com dados pessoais** - Trabalhar com termos de uso, auditoria, CPF e exclusão de conta trouxe a preocupação de que o sistema não apenas funcionasse, mas tratasse os dados das pessoas de forma correta e rastreável.

- **Colaboração e revisão de código** - A revisão das Pull Requests dos colegas e a integração das branches com a `develop` exigiram leitura cuidadosa do código de outras pessoas e conversas para resolver conflitos sem descartar o trabalho de ninguém.

- **Comunicação técnica** - Cada entrega foi acompanhada de mensagens de commit e documentação explicando não só o que mudou, mas por que, facilitando a revisão e o uso das rotas pelo restante da equipe.

- **Aprendizado contínuo** - O projeto exigiu aprender tecnologias novas em pouco tempo, como modelos de embedding, busca vetorial, Redis Streams e Keycloak, e aplicá-las no projeto dentro do prazo de cada sprint.

</details>
