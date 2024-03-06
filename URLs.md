* **URL**: http://localhost:8081/api/petshop + base path

| Método | Base path             | Permissão    |
|:-------|:----------------------|:-------------|
| POST   | /auth/token           | permitAll    |
| POST   | /auth/login           | permitAll    |
| POST   | /users/register       | permitAll    |
| GET    | /users/list           | Autenticated |
| GET    | /users/search/{id}    | Autenticated |
| PUT    | /users/update/{id}    | Autenticated |
| DELETE | /users/delete/{id}    | Autenticated |
| POST   | /services/register    | Autenticated |
| GET    | /services/list        | Autenticated |
| GET    | /services/search/{id} | Autenticated |
| PUT    | /services/update/{id} | Autenticated |
| DELETE | /services/delete/{id} | Autenticated |