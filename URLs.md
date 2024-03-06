* **URL**: http://localhost:8081/api/petshop + base path

| Método | Base path       | Permissão    |
|:-------|:----------------|:-------------|
| POST   | /auth/token     | permitAll    |
| POST   | /auth/login     | permitAll    |
| POST   | /users          | permitAll    |
| GET    | /users          | Autenticated |
| GET    | /users/{id}     | Autenticated |
| PUT    | /users/{id}     | Autenticated |
| DELETE | /users/{id}     | Autenticated |
| POST   | /services       | Autenticated |
| GET    | /services       | Autenticated |
| GET    | /services/{id}  | Autenticated |
| PUT    | /services/{id}  | Autenticated |
| DELETE | /services/{id}  | Autenticated |
| POST   | /customers      | Autenticated |
| GET    | /customers      | Autenticated |
| GET    | /customers/{id} | Autenticated |
| PUT    | /customers/{id} | Autenticated |
| DELETE | /customers/{id} | Autenticated |