* **URL**: http://localhost:8081/api/petshop + base path

| Método | Base path       | Permissão    | CRUD                |
|:-------|:----------------|:-------------|:--------------------|
| POST   | /auth/token     | permitAll    | Gerar um novo token |
| POST   | /auth/login     | permitAll    | Efetuar Login       |
| POST   | /users          | permitAll    | Cadastrar           |
| GET    | /users          | Autenticated | Listar todos        | 
| GET    | /users/{id}     | Autenticated | Buscar por ID       |
| PUT    | /users/{id}     | Autenticated | Atualizar           |
| DELETE | /users/{id}     | Autenticated | Excluir             |
| POST   | /services       | Autenticated | Cadastrar           |
| GET    | /services       | Autenticated | Listar todos        |
| GET    | /services/{id}  | Autenticated | Buscar por ID       |
| PUT    | /services/{id}  | Autenticated | Atualizar           |
| DELETE | /services/{id}  | Autenticated | Excluir             |

* Implementação futura

| Método | Base path       | Permissão    | CRUD                |
|:-------|:----------------|:-------------|:--------------------|
| POST   | /customers      | Autenticated | Cadastrar           |
| GET    | /customers      | Autenticated | Listar todos        |
| GET    | /customers/{id} | Autenticated | Buscar por ID       |
| PUT    | /customers/{id} | Autenticated | Atualizar           |
| DELETE | /customers/{id} | Autenticated | Excluir             |

