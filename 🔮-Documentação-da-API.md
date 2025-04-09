# 🔮 Documentação da API
Esse documento descreve todos os endpoints presentes na branch main

Existem algumas observações importantes:
- Para poder utilizar endpoints que são autenticados, é necessário possuir um cookie válido com o nome access_token.
- Todos os retornos da API seguem a mesma estrutura.
- Existem atualmente dois cookies utilizados pela API, o access_token e o refresh_token.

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
  errorCode: "common.unauthorized" | "access.token.expired",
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