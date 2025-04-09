## Endpoint de Usuários (/users)
Um endpoint simples que tem como foco resgatar informações dos usuários.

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