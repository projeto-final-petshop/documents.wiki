## Fluxo de respostas mapeadas para o Projeto

### Successful Response (200 - 299)

| Code | Status       | Message                 |
|:-----|:-------------|:------------------------|
| 200  | OK / Success | Métodos GET e POST      |
| 201  | Created      | Métodos POST (cadastro) |
| 204  | No Content   | Métodos PUT e DELETE    |

### Client Error Responses (400 - 499)

| Code | Status                          | Message                         |
|:-----|:--------------------------------|:--------------------------------|
| 400  | BAD_REQUEST                     | O campo é obrigatório.          |
| 400  | BAD_REQUEST.INVALID_ID          | ID inválido.                    |
| 401  | UNAUTHORIZED                    | Usuário não tem permissão.      |
| 402  | PAYMENT_REQUIRED                | Erro no pagamento.              |
| 403  | FORBIDDEN                       | Usuário não autenticado.        |
| 404  | NOT_FOUND.ID                    | ID não encontrado.              |
| 404  | NOT_FOUND.USERNAME              | Usuário não encontrado.         |
| 404  | NOT_FOUND.SERVICE               | Serviço não encontrado.         |
| 409  | CONFLICT.USERNAME_ALREADY_EXIST | Usuário ou email já cadastrado. |
| 409  | CONFLICT.SERVICE_ALREADY_EXIST  | Serviço já cadastrado.          |

### Server Error Responses (500 - 599)

| Code | Status                | Message          |
|:-----|:----------------------|:-----------------|
| 500  | INTERNAL_SERVER_ERROR | Erro inesperado. |
| 504  | TIMEOUT               | Tiemout.         |