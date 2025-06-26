# Documentação da API
Esse documento descreve todos os endpoints presentes na branch main

Existem algumas observações importantes:
- Para poder utilizar endpoints que são autenticados, é necessário possuir um cookie válido com o nome access_token.
- Todos os retornos da API seguem a mesma estrutura.
- Existem atualmente dois cookies utilizados pela API, o access_token e o refresh_token.
- A API apenas trabalha com JSON.

## Endpoint de Usuários (/api/users)
Um endpoint simples que tem como foco resgatar informações dos usuários ou na modificação do usuário atual.

### GET /{id}
Resgata um usuário através de um ID Long. Pode retornar o e-mail e o cargo, caso o Usuário que esteja requisitando seja um Moderador ou Administrador.

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "id": number,
    "name": string,
    "userName": string,
    "email": string | null,
    "role": string | null
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "user.not.found",
  "errorMessage": string
}
```

### GET /username/{username}
Resgata um usuário através de um username. Pode retornar o e-mail e o cargo, caso o Usuário que esteja requisitando seja um Moderador ou Administrador.

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "id": number,
    "name": string,
    "userName": string,
    "email": string | null,
    "role": string | null
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "user.not.found",
  "errorMessage": string
}
```


### GET /me
Resgata o usuário autenticado atual.

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "id": number,
    "name": string,
    "userName": string,
    "email": string,
    "role": string
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

### PUT /me/info
Edita informações gerais do usuário atual, como nome de usuário e nome
```ts
{
  "userName": string,
  "name": string
}
```

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "id": number,
    "name": string,
    "userName": string,
    "email": string,
    "role": string
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "user.name.empty" | "user.name.invalid.length" | "user.name.invalid.character" | "user.name.invalid" | "user.name.already.exists" | "name.empty" | "name.invalid.length" | "name.invalid"
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

### PUT /me/password
Edita a senha do usuário atual
```ts
{
  "oldPassword": string,
  "newPassword": string
}
```

Retorno OK (200):
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "password.empty" | "password.invalid.length" | "password.invalid.character" | "password.invalid.bytes" | "invalid.old.password",
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

### PUT /me/email
Faz uma requisição de mudança de e-mail do usuário atual. É necessário confirmar o e-mail para aplicar a mudança.

```ts
{
  "email": string
}
```

Retorno OK (200):
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "email.empty" | "email.invalid.length" | "email.invalid" | "email.already.exists" | "pending.email.confirmation",
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

### DELETE /me
Deleta o usuário autenticado atual.

Retorno OK (200):
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

## Endpoint de Autenticação (/api/auth)
Um endpoint com foco em operações de autenticação do usuário

### POST /register
Registra um novo usuário. É necessário confirmar o e-mail após o cadastro, se não a conta é deletada

OBS: Como não há um serviço de e-mail para o Votify, a API retorna em data uma string com o código de confirmação de e-mail.
```ts
{
  "userName": string,
  "name": string,
  "email": string,
  "password": string
}
```

Retorno Created (201):
```ts
{
  "success": true,
  "data": {
    "id": number,
    "userName": string,
    "name": string,
    "email": string,
    "role": string
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "user.name.empty" | "user.name.invalid.length" | "user.name.invalid.character" | "user.name.invalid" | "user.name.already.exists" | "email.empty" | "email.invalid.length" | "email.invalid" | "email.already.exists" | "password.empty" | "password.invalid.length" | "password.invalid.character" | "password.invalid.bytes" | "name.empty" | "name.invalid.length" | "name.invalid"
  "errorMessage": string
}
```

### POST /login
Entra no Sistema com as credenciais de um Usuário.
```ts
{
  "email": string,
  "password": string
}
```

Retorno OK (200):

OBS: O retorno dá os seguintes cookies: refresh_token e access_token.
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "login.already.logged" | "pending.email.confirmation",
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "login.unauthorized",
  "errorMessage": string
}
```

### POST /logout
Faz o logout do Usuário no Sistema.

Retorno OK (200):

OBS: O retorno dá os seguintes cookies: refresh_token e access_token.
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

### POST /refresh-tokens
Regenera os tokens atuais, tanto o access_token, quanto o refresh_token. Necessário apenas o cookie refresh_token

Retorno OK (200):

OBS: O retorno dá os seguintes cookies: refresh_token e access_token.
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "refresh.token.invalid",
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "refresh.token.expired",
  "errorMessage": string
}
```

### POST /forgot-password
Pede para a API o reset de senha (Esqueci minha senha).

Obs: Atualmente não há implementação de serviço de e-mail, então o código é retornado na mesma requisição por enquanto
```ts
{
  "email": string
}
```

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "code": string,
    "expirationMinutes": number
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "password.reset.request.exists" | "password.reset.email.not.found",
  "errorMessage": string
}
```

### POST /reset-password
Reseta a senha, através do código recebido no esqueci minha senha
```ts
{
  "code": string,
  "newPassword": string
}
```

Retorno OK (200):
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "password.reset.code.invalid" | "password.empty" | "password.invalid.length" | "password.invalid.character" | "password.invalid.bytes",
  "errorMessage": string
}
```

### POST /confirm-email
Confirma um e-mail específico. No caso de uma edição de e-mail, é possível enviar um e-mail nulo caso o usuário esteja autenticado.
```ts
{
  "code": string,
  "email": string | null
}
```

Retorno OK (200):
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "email.confirmation.code.invalid" | "email.already.confirmed",
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

## Endpoint de Enquetes (/api/polls)
Um endpoint focado em operações com as enquetes.

### GET /{id}
Resgata a enquete com base no identificador.

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "id": number,
    "title": string,
    "description": string,
    "startDate": string, // ISO Format
    "endDate": string, // ISO Format
    "userRegistration": bool,
    "choiceLimitPerUser": number,
    "responsibleId": number,
    "votedOption": number,
    "voteOptions": [
      {
        "name": string,
        "count": number
      }
    ]
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.not.found",
  "errorMessage": string
}
```

### GET /user/{userId}
Resgata as enquetes de um Usuário específico. O endpoint possui as seguintes variáveis de URL:
- page: A página a ser resgatada. (Opcional)
- size: O tamanho da página. (Opcional)

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "content" [
      {
        "id": number,
        "title": string,
        "description": string,
        "startDate": string, // ISO Format
        "endDate": string, // ISO Format
        "responsibleId": number
      }
    ],
    "pageNumber": number,
    "pageSize": number,
    "totalElements": number,
    "totalPages": number,
    "first": bool,
    "last": bool
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.page.invalid.page" | "poll.page.length.invalid",
  "errorMessage": string
}
```

### GET /me
Resgata as enquetes do Usuário autenticado atual. O endpoint possui as seguintes variáveis de URL:
- page: A página a ser resgatada. (Opcional)
- size: O tamanho da página. (Opcional)

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "content" [
      {
        "id": number,
        "title": string,
        "description": string,
        "startDate": string, // ISO Format
        "endDate": string, // ISO Format
        "responsibleId": number
      }
    ],
    "pageNumber": number,
    "pageSize": number,
    "totalElements": number,
    "totalPages": number,
    "first": bool,
    "last": bool
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.page.invalid.page" | "poll.page.length.invalid",
  "errorMessage": string
}
```

### GET /active
Resgata as enquetes ativas. O endpoint possui as seguintes variáveis de URL:
- page: A página a ser resgatada. (Opcional)
- size: O tamanho da página. (Opcional)

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "content" [
      {
        "id": number,
        "title": string,
        "description": string,
        "startDate": string, // ISO Format
        "endDate": string, // ISO Format
        "responsibleId": number
      }
    ],
    "pageNumber": number,
    "pageSize": number,
    "totalElements": number,
    "totalPages": number,
    "first": bool,
    "last": bool
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.page.invalid.page" | "poll.page.length.invalid",
  "errorMessage": string
}
```

### GET /search
Resgata as enquetes com base no título. O endpoint possui as seguintes variáveis de URL:
- title: O texto a ser buscado. (Requerido)
- page: A página a ser resgatada. (Opcional)
- size: O tamanho da página. (Opcional)

Retorno OK (200):
```ts
{
  "success": true,
  "data": {
    "content" [
      {
        "id": number,
        "title": string,
        "description": string,
        "startDate": string, // ISO Format
        "endDate": string, // ISO Format
        "responsibleId": number
      }
    ],
    "pageNumber": number,
    "pageSize": number,
    "totalElements": number,
    "totalPages": number,
    "first": bool,
    "last": bool
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.page.invalid.page" | "poll.page.length.invalid" | "poll.title.search.empty",
  "errorMessage": string
}
```

### POST
Cria uma nova enquete, precisa estar autenticado para utilizar.
```ts
{
  "title": string,
  "description": string,
  "startDate": string | null, // ISO Format
  "endDate": string, // ISO Format
  "userRegistration": bool,
  "choiceLimitPerUser": number,
  "voteOptions": [
    {
      "name": string
    }
  ]
}
```

Retorno Created (201):
```ts
{
  "success": true,
  "data": {
    "id": number,
    "title": string,
    "description": string,
    "startDate": string, // ISO Format
    "endDate": string, // ISO Format
    "userRegistration": bool,
    "choiceLimitPerUser": number,
    "responsibleId": number,
    "votedOption": number,
    "voteOptions": [
      {
        "name": string,
        "count": number
      }
    ]
  },
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.title.empty" | "poll.title.invalid.length" | "poll.description.empty" | "poll.description.invalid.length" | "poll.vote.options.empty" | "poll.vote.options.invalid.length" | "poll.invalid.choice.limit.per.user" | "poll.date.empty" | "poll.date.invalid" | "vote.option.name.empty" | "vote.option.name.invalid.length",
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

### POST /{id}/vote
Vota em uma enquete. Precisa estar autenticado. O voto é representado por um número inteiro (2^32).
Exemplos:
- Quando o usuário vota na primeira opção, o primeiro bit é ligado, representando o inteiro 1.
- Quando o usuário vota na primeira e segunda opção, os dois primeiros bits são ligados, representando o inteiro 3.
- Quando o usuário vota na terceira opção, o terceiro bit é ligado, representando o inteiro 4.
```ts
{
  "value": number
}
```

Retorno Created (201):
```ts
{
  "success": true,
  "data": number,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.voted.already" | "poll.not.found" | "poll.vote.empty" | "poll.vote.invalid" | "poll.vote.out.of.date.interval",
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

### DELETE /cancel/{id}
Cancela uma enquete do usuário atual. Deleta caso a enquete não tenha começado, arquiva caso tenha começado.

Retorno OK (200):
```ts
{
  "success": true,
  "data": null,
  "errorCode": null,
  "errorMessage": null
}
```

Retorno BadRequest (400):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.not.found",
  "errorMessage": string
}
```

Retorno Unauthorized (401):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "common.unauthorized" | "access.token.expired",
  "errorMessage": string
}
```

Retorno Forbidden (403):
```ts
{
  "success": false,
  "data": null,
  "errorCode": "poll.not.owner",
  "errorMessage": string
}
```

## Endpoint de Enquetes Websocket (/ws)
Um endpoint de operações em tempo real focado para enquetes.

### Inscrição (/receiver/polls/{id})
Recebe atualizações da enquete, como votos em tempo real ou edições.

Retorno:
```ts
{
  "id": number,
  "title": string,
  "description": string,
  "startDate": string, // ISO Format
  "endDate": string, // ISO Format
  "userRegistration": bool,
  "choiceLimitPerUser": number,
  "responsibleId": number,
  "votedOption": number,
  "voteOptions": [
    {
      "name": string,
      "count": number
    }
  ]
}
```