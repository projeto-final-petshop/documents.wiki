## Users

| Atributo         | Tipo                      | Obrigatório | Regras e Observações                                            |
|:-----------------|:--------------------------|:------------|-----------------------------------------------------------------|
| id               | Long (int64)              | Sim         | Chave primária. Gerado automaticamente.                         |
| name             | String                    | Sim         | Mínimo 3 caracteres.                                            |
| username         | String                    | Sim         | Único. E-mail válido.                                           |
| password         | String                    | Sim         | Mínimo 8 caracteres.                                            |
| phoneNumber      | String                    | Sim         | Mínimo 4 e máximo 15 números (`regex = "^\\+?[1-9]\\d{1,14}$"`) |
| registrationDate | LocalDateTime (date-time) | Sim         | ISO-8601. Exemplo: `2024-03-06T11:19:52-03:00`                  |
| updateDate       | LocalDateTime (date-time) | Sim         | ISO-8601. Exemplo: `2024-03-06T11:19:52-03:00`                  |

> Melhorias futuras: incluir campo 'enabled' do tipo boolean. Para informar se o usuário está ativo ou não.
> Usuário inativo = false ou 0 e ativo = true ou 1
> O usuário inativo ficará com os dados salvos no banco por 30 dias (incluir Triggers para fazer o gerenciamento).

### De RegisterUserRequest para User - Cadastro de Usuário

| User        | RegisterUserRequest |
|:------------|:--------------------|
| name        | name                |
| username    | username            |
| password    | password            | 
| phoneNumber | phoneNumber         |

```json
{
  "name": "",
  "username": "",
  "password": "",
  "phoneNumber": ""
}
```

### De User para RegisterUserResponse - Cadastro de Usuário

| RegisterUserResponse | User             |
|:---------------------|:-----------------|
| id                   | id               |
| name                 | name             |
| username             | username         |
| password             | password         | 
| phoneNumber          | phoneNumber      | 
| registrationDate     | registrationDate |

```json
{
  "id": 1,
  "name": "",
  "username": "",
  "password": "",
  "phoneNumber": "",
  "registrationDate": "2024-03-06T11:19:52-03:00"
}
```

### De UpdateUserRequest para User - Atualizar dados do Usuário

| User        | UpdateUserRequest |
|:------------|:------------------|
| name        | name              |
| password    | password          | 
| phoneNumber | phoneNumber       |

```json
{
  "name": "",
  "password": "",
  "phoneNumber": ""
}
```

### De User para UserResponse - Atualizar dados do Usuário

| UserResponse | User        |
|:-------------|:------------|
| id           | id          |
| name         | name        |
| username     | username    |
| phoneNumber  | phoneNumber | 
| updateDate   | updateDate  |

```json
{
  "id": 1,
  "name": "",
  "username": "",
  "password": "",
  "phoneNumber": "",
  "updateDate": "2024-03-06T11:19:52-03:00"
}
```

### De UserResponse para User - Cadastro de Usuário

| User             | UserResponse     |
|:-----------------|:-----------------|
| id               | id               |
| name             | name             |
| username         | username         |
| password         | password         | 
| phoneNumber      | phoneNumber      |
| registrationDate | registrationDate |
| updateDate       | updateDate       |

```json
{
  "id": 1,
  "name": "",
  "username": "",
  "password": "",
  "phoneNumber": "",
  "registrationDate": "2024-03-06T11:19:52-03:00",
  "updateDate": "2024-03-06T11:19:52-03:00"
}
```