# 🔮 Documentação da API
Esse documento descreve todos os endpoints presentes na branch main

Existem algumas observações importantes:
- Para poder utilizar endpoints que são autenticados, é necessário possuir um cookie válido com o nome access_token.
- Todos os retornos da API seguem a mesma estrutura.
- Existem atualmente dois cookies utilizados pela API, o access_token e o refresh_token.
- A API apenas trabalha com JSON.
- Possuir um access_token inválido automaticamente dá um BadRequest 400 com o errorCode access.token.invalid

## Endpoint de Usuários (/users)
Um endpoint simples que tem como foco resgatar informações dos usuários ou na modificação do usuário atual.

### GET /{id}
Resgata um usuário através de um ID Long. Pode retornar o e-mail e o cargo, caso o Usuário que esteja requisitando seja um Moderador ou Administrador.

Retorno OK (200):
```ts
{
  success: true,
  data: {
    id: number,
    name: string,
    userName: string,
    email: string | null,
    role: string | null
  },
  errorCode: null,
  errorMessage: null
}
```

Retorno BadRequest (400):
```ts
{
  success: false,
  data: null,
  errorCode: "user.not.found",
  errorMessage: string
}
```

### GET /me
Resgata o usuário autenticado atual.

Retorno OK (200):
```ts
{
  success: true,
  data: {
    id: number,
    name: string,
    userName: string,
    email: string,
    role: string
  },
  errorCode: null,
  errorMessage: null
}
```

Retorno Unauthorized (401):
```ts
{
  success: false,
  data: null,
  errorCode: "common.unauthorized" | "access.token.expired" | "access.token.invalid",
  errorMessage: string
}
```

### DELETE /me
Deleta o usuário autenticado atual.

Retorno OK (200):
```ts
{
  success: true,
  data: null,
  errorCode: null,
  errorMessage: null
}
```

Retorno Unauthorized (401):
```ts
{
  success: false,
  data: null,
  errorCode: "common.unauthorized" | "access.token.expired",
  errorMessage: string
}
```

## Endpoint de Autenticação (/auth)
Um endpoint com foco em operações de autenticação do usuário

### POST /register
Registra um novo usuário.
```ts
{
  userName: string,
  name: string,
  email: string,
  password: string
}
```

Retorno Created (201):
```ts
{
  success: true,
  data: {
    id: number,
    userName: string,
    name: string,
    email: string,
    role: string
  },
  errorCode: null,
  errorMessage: null
}
```

Retorno BadRequest (400):
```ts
{
  success: false,
  data: null,
  errorCode: "user.name.empty" | "user.name.invalid.length" | "user.name.invalid.character" | "user.name.invalid" | "user.name.already.exists" | "email.empty" | "email.invalid.length" | "email.invalid" | "email.already.exists" | "password.empty" | "password.invalid.length" | "password.invalid.character" | "password.invalid.bytes" | "name.empty" | "name.invalid.length" | "name.invalid"
  errorMessage: string
}
```

### POST /login
Entra no Sistema com as credenciais de um Usuário.
```ts
{
  email: string,
  password: string
}
```

Retorno OK (200):

OBS: O retorno dá os seguintes cookies: refresh_token e access_token.
```ts
{
  success: true,
  data: null,
  errorCode: null,
  errorMessage: null
}
```

Retorno BadRequest (400):
```ts
{
  success: false,
  data: null,
  errorCode: "login.already.logged",
  errorMessage: string
}
```

Retorno Unauthorized (401):
```ts
{
  success: false,
  data: null,
  errorCode: "login.unauthorized",
  errorMessage: string
}
```

### POST /logout
Faz o logout do Usuário no Sistema.

Retorno OK (200):

OBS: O retorno dá os seguintes cookies: refresh_token e access_token.
```ts
{
  success: true,
  data: null,
  errorCode: null,
  errorMessage: null
}
```

### POST /refresh-tokens
Regenera os tokens atuais, tanto o access_token, quanto o refresh_token. Necessário apenas o cookie refresh_token

Retorno OK (200):

OBS: O retorno dá os seguintes cookies: refresh_token e access_token.
```ts
{
  success: true,
  data: null,
  errorCode: null,
  errorMessage: null
}
```

Retorno BadRequest (400):
```ts
{
  success: false,
  data: null,
  errorCode: "refresh.token.invalid",
  errorMessage: string
}
```

Retorno Unauthorized (401):
```ts
{
  success: false,
  data: null,
  errorCode: "refresh.token.expired",
  errorMessage: string
}
```

### POST /forgot-password
Pede para a API o reset de senha (Esqueci minha senha).

Obs: Atualmente não há implementação de serviço de e-mail, então o código é retornado na mesma requisição por enquanto
```ts
{
  email: string
}
```

Retorno OK (200):
```ts
{
  success: true,
  data: {
    code: string,
    expirationMinutes: number
  },
  errorCode: null,
  errorMessage: null
}
```

Retorno BadRequest (400):
```ts
{
  success: false,
  data: null,
  errorCode: "password.reset.request.exists" | "password.reset.email.not.found",
  errorMessage: string
}
```

### POST /reset-password
Reseta a senha, através do código recebido no esqueci minha senha
```ts
{
  code: string,
  newPassword: string
}
```

Retorno OK (200):
```ts
{
  success: true,
  data: null,
  errorCode: null,
  errorMessage: null
}
```

Retorno BadRequest (400):
```ts
{
  success: false,
  data: null,
  errorCode: "password.reset.code.invalid" | "password.empty" | "password.invalid.length" | "password.invalid.character" | "password.invalid.bytes",
  errorMessage: string
}
```

## Endpoint de Enquetes (/polls)
A ser adicionado...