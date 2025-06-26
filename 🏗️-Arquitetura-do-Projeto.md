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

## Dependências externas
O projeto possui dependências externas no qual são dependências obrigatórias:
- MySQL: Utilizado para armazenar todas as informações das entidades, como usuários, enquetes e outros.
- NGINX: Utilizado para que o servidor WEB possa acessar facilmente a API e que o usuário possa acessar ambos sem gerar problemas com CORS.

## Bibliotecas da API
A API se utiliza do framework SpringBoot por ser uma ferramenta sólida para a criação de endpoints e para o gerenciamento de serviços internos do projeto, facilitando o desenvolvimento das funcionalidades.

Também é utilizado o JPA para facilitar a comunicação com o banco de dados MySQL, removendo a necessidade de criar diversos comandos SQL.