# Arquitetura do Projeto
Nesse tópico estará informações sobre a arquitetura do Votify e o fluxo do projeto.

## Separação de módulos
O Votify é dividido em múltiplos módulos:
- **votify-api**: Responsável pelos endpoints REST da aplicação.
- **votify-core**: Contém a lógica de domínio, modelos, interfaces de repositório e serviços.
- **votify-dto**: Contém as DTO's utilizadas pela API.
- **votify-infra**: Contém as entidades do JPA e implementação dos repositórios.
- **votify-test**: Onde há todos os testes do projeto.
- **votify-web**: A aplicação web criado com React e Next.JS.

Os módulos foram divididos de forma a seguir um padrão DDD (Domain Driven Design) de modo a facilitar a criação de novas funcionalidades. Dos 6 módulos, 5 são gerenciados pelo Maven, onde cada um possui dependências entre si.
- **votify-api** -> Requer: votify-core, votify-dto e votify-infra.
- **votify-core** -> Não depende de nenhum módulo.
- **votify-dto** -> Requer: votify-core.
- **votify-infra** -> Requer: votify-core.
- **votify-test** -> Depende de todos os módulos.

## Fluxo do Projeto
Existem múltiplos fluxos no projeto, aqui será citado alguns exemplos.

Termos:
- Proxy / NGINX: Referente ao proxy do projeto que utiliza NGINX
- API / votify-api: Referente a API que processa os dados e se comunica com o banco de dados
- Banco de dados / MySQL: Referente ao banco de dados do projeto que utiliza MySQL
- votify-web (Servidor WEB): Referente ao servidor WEB
- votify-web (Frontend): Referente a página web do usuário que pode mudar reativamente

### Usuário entra na página Home
- Usuário requisita para o Proxy a página WEB /home.
- Proxy envia requisição do usuário para o Servidor WEB.
- O Servidor WEB precisa das informações da primeira página de enquetes ativas para gerar a página, então envia uma requisição para /api/polls/active por meio do Proxy.
- Proxy envia requisição do Servidor WEB para a API.
- API resgata os dados do banco de dados MySQL e retorna uma resposta para o Proxy.
- Proxy envia os dados para o Servidor WEB.
- Servidor WEB verifica que é um sucesso e monta a página WEB para o usuário, enviando para o Proxy.
- Proxy envia a página /home para o usuário.
```mermaid
sequenceDiagram
    actor Usuário
    participant Proxy as Proxy (NGINX)
    participant Web as Servidor WEB (votify-web)
    participant API as API (votify-api)
    participant BD as Banco de Dados (MySQL)
    
    Usuário->>Proxy: 1. GET /home
    activate Proxy
    Proxy->>Web: 2. Encaminha requisição
    activate Web
    Web->>Proxy: 3. GET /api/polls/active
    deactivate Web
    Proxy->>API: 4. Encaminha requisição
    activate API
    API->>BD: 5. SELECT * FROM polls...
    activate BD
    BD-->>API: 6. Dados das enquetes
    deactivate BD
    API-->>Proxy: 7. 200 OK + JSON
    deactivate API
    Proxy-->>Web: 8. Resposta da API
    activate Web
    Web-->>Proxy: 9. HTML renderizado
    deactivate Web
    Proxy-->>Usuário: 10. Página /home
    deactivate Proxy
```

### Usuário após o recebimento da página home
- Usuário requisita para o Proxy por meio do axios do Frontend para o endpoint /api/users/me.
- Proxy envia requisição do Usuário para a API.
- A API resgata os cookies da requisição e faz a verificação.
- A verificação é um sucesso e a API resgata o usuário no banco de dados MySQL.
- A API retorna os dados do Usuário para o Proxy.
- O Proxy envia as informações do Usuário para o próprio.
- O Frontend recebe a informação e muda reativamente a página, mostrando que ele está autenticado.
```mermaid
sequenceDiagram
    actor Usuário
    participant Front as Frontend (votify-web)
    participant Proxy as Proxy (NGINX)
    participant API as API (votify-api)
    participant BD as Banco de Dados (MySQL)
    
    Usuário->>+Front: 1. Axios: GET /api/users/me
    Front->>+Proxy: 2. Requisição API
    Proxy->>+API: 3. Encaminha requisição
    API->>API: 4. Verifica cookies (JWT)
    API->>+BD: 5. SELECT * FROM users
    BD-->>-API: 6. Dados do usuário
    API-->>-Proxy: 7. 200 OK + JSON
    Proxy-->>-Front: 8. Resposta
    Front->>Front: 9. Atualização reativa (React)
    Front-->>-Usuário: 10. UI atualizada
```

## Dependências externas
O projeto possui dependências externas no qual são dependências obrigatórias:
- MySQL: Utilizado para armazenar todas as informações das entidades, como usuários, enquetes e outros.
- NGINX: Utilizado para que o servidor WEB possa acessar facilmente a API e que o usuário possa acessar ambos sem gerar problemas com CORS.

## Bibliotecas da API
A API se utiliza do framework SpringBoot por ser uma ferramenta sólida para a criação de endpoints e para o gerenciamento de serviços internos do projeto, facilitando o desenvolvimento das funcionalidades.

Também é utilizado o JPA para facilitar a comunicação com o banco de dados MySQL, removendo a necessidade de criar diversos comandos SQL.

## Estratégia de testes
O projeto usa o ambiente de testes JUnit 5 e Jqwik para executar os testes. O Votify requer uma cobertura de testes mínima de 90% para manter a robustez da aplicação e evitar possíveis erros. O JaCoCo é utilizado para gerar a cobertura dos testes em arquivo.

O JUnit 5 é utilizado para testes mais estáticos sem necessidade de vários parâmetros, já o Jqwik é usado para facilitar testes parametrizados como em validações de e-mail, nome, senha e outros.

Além do que foi citado, o projeto também inclui análise do SonarCloud no Maven para garantir que Pull Requests novos possuam pelo menos 80% de cobertura em novo código. Também todos os Pull Requests são construídos, testados e verificados pelo Github Actions para garantir que a funcionalidade nova não quebrará o sistema atual.

Para testes de integração, foi utilizado o Selenium para testar o projeto como um todo, sendo feito interações na página Web de modo a simular os usuários em uma aplicação real. O selenium testa em dois navegados específicos para garantir a estabilidade:
- Firefox
- Chrome

## Deploy do Projeto
O projeto possui duas imagens que foram criadas utilizando Dockerfile, elas são disponibilizadas no Dockerhub, sendo criadas a partir de um workflow manual no projeto chamada de deploy.yml.
- Imagem votify-api: https://hub.docker.com/repository/docker/byces/votify-api/general
- Imagem votify-web: https://hub.docker.com/repository/docker/byces/votify-web/general

Além disso, o projeto possui diversas formas de executar a aplicação em container, tanto por docker-compose quanto por kubernetes.

### Kubernetes
De modo a facilitar o deploy do projeto a diversos ambientes, foi criado um empacotamento helm que se encontra em /helm/votify, no qual configura e gerencia os pods.

No namespace é criado 4 pods:
- API do Votify
- Sevidor WEB do Votify
- Proxy NGINX
- Banco de dados MySQL

O pacote é altamente configurável e é utilizado apenas para o ambiente de produção.

### Docker Compose
O Docker Compose foi utilizado principalmente para facilitar o desenvolvimento do projeto, facilitando a criação do aplicativo completo de modo a testar. Os arquivos relacionados a docker ficam em /docker

Existem 3 docker composers:
- DEV: Executa o projeto em modo desenvolvimento, com hot reload para o front-end
- PROD: Executa o projeto em modo produção, usando tudo disponível que seria usado em produção
- TEST: Um ambiente seguro de testes para reprodução em qualquer ambiente

O docker compose de teste é muito utilizado no workflow de teste do repositório, garantindo uma testabilidade fácil.

## Segurança
O projeto se utiliza de várias tecnologias para garantir a segurança dos usuários.
- Tokens JWT: Utilizado para manter o usuário autenticado e garantir um token difícil de ser descoberto
- Criptografia ByCrypt: As senhas dos usuários são criptografadas, de modo a proteger as senhas dos mesmos.

## Github Actions (CI/CD)
Para garantir que as entregas de funcionalidades não quebrem o projeto e possuam uma consistência de qualidade pedida, foi criado múltiplos workflows com diversas propostas para melhorar o desenvolvimento e garantir a qualidade do produto.
- pull-java-ci.yml: Workflow acionado quando há a criação ou atualização de um Pull Request, útil para validar se uma nova funcionalidade está segura para ser mesclada com a branch principal. Executa testes, build, verificação de cobertura de código, vulnerabilidades e análise do Sonar.
- java-ci.yml: Workflow acionado quando há uma atualização na branch principal. Executa testes, build, verificação de cobertura de código, vulnerabilidades, análise do Sonar e faz upload do badge de coverage para o repositório.
- sonar.yml: Responsável por permitir a análise do SonarCloud.
- test.yml: Responsável por executar testes, cria artefatos com screenshots de testes falhos do Selenium e gera um relatório.
- coverage.yml: Responsável por garantir a cobertura mínima de 90%.
- docker-vuln-scan.yml: Responsável por analisar possíveis vulnerabilidades nas imagens Docker.
- build-docker-files.yml: Verifica se a construção da imagens Dockerfile é feita com sucesso.
- deploy.yml: Workflow manual que faz o deploy das imagens DockerFile do repositório principal para o DockerHub, utiliza o ambiente prod
