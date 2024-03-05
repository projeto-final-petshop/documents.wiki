# Spring Security 6.1 & Spring Boot 3.1.0

Por padrão, o **Spring Security Framework** protege todos os caminhos presentes dentro da aplicação web. Esse
comportamento é devido ao código presente dentro do método `defaultSecurityFilterChain(HttpSecurity http)` da
classe `SpringBootWebSecurityConfiguration`.

```yaml
spring:
  security:
    user:
      name: admin
      password: 12345678
```

A partir das versões **Spring Security 6.1** e **Spring Boot 3.1.0**, a equipe do framework Spring Security recomenda o
uso do estilo Lambda DSL para configurar a segurança de APIs, caminhos da web etc. Consequentemente, alguns métodos do
framework foram marcados como obsoletos. Esses métodos obsoletos devem ser removidos no Spring Security 7, cuja previsão
de lançamento é para os próximos 2-3 anos. Esse prazo permite tempo suficiente para todos os desenvolvedores migrarem
seu código.

No entanto, não há necessidade de se preocupar, pois essa mudança não altera os conceitos subjacentes. Em vez de usar
configurações Java normais, agora empregaremos o Lambda DSL. Abaixo, você encontrará um exemplo de código ilustrando as
diferenças entre os dois estilos:

### Sem Lambda DSL

```java

@Configuration
public class SecurityConfig {

	@Bean
	public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {

		http.authorizeHttpRequests()
				.requestMatchers("/myAccount", "/myBalance", "/myLoans", "/myCards").authenticated()
				.requestMatchers("/notices", "/contact").permitAll()
				.and().formLogin()
				.and().httpBasic();
		return http.build();

	}

}
```

### Com Lambda DSL

```java

@Configuration
public class SecurityConfig {

	@Bean
	public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {

		http.authorizeHttpRequests((requests) -> requests
						.requestMatchers("/myAccount", "/myBalance", "/myLoans", "/myCards").authenticated()
						.requestMatchers("/notices", "/contact").permitAll())
				.formLogin(Customizer.withDefaults())
				.httpBasic(Customizer.withDefaults());
		return http.build();

	}

}
```

Observe que o curso foi gravado usando as versões Spring Boot 3 e Spring Security 6, onde as configurações normais do
estilo Java são usadas em vez do Lambda DSL. Portanto, eu recomendo que você siga os vídeos para entender os conceitos,
métodos, configurações etc. e tente usar configurações do estilo Lambda DSL.

Para sua referência, atualizei o código no repositório GitHub para usar o estilo Lambda DSL. Você deve ser capaz de
compreender o estilo Lambda DSL, mas se tiver alguma dúvida, não hesite em entrar em contato comigo.

### Objetivos do Lambda DSL

* Indentação automática torna a configuração mais legível.
* Não há necessidade de encadear opções de configuração usando `.and()`.
* O Spring Security DSL possui um estilo de configuração semelhante a outros DSLs do Spring, como Spring Integration e
  Spring Cloud Gateway.

### Configurando Usuários

Observação: Não é recomendado utilizar em produção.

Ao invés de definir um único usuário dentro do application.yaml, como próximo passo, podemos definir vários usuários
junto com suas autorizações com a ajuda do `InMemoryUserDetailsManager` e `UserDetails`.

* A Abordagem 1 usa o método `withDefaultPasswordEncoder()` para criar os detalhes do usuário.

```java

import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;

@Configuration
public class SecurityConfig {

	/**
	 * Approach 1 where we use `withDefaultPasswordEncoder()` method while creating the user details.
	 * InMemoryUserDetailsManager: Gerador de usuários em memória
	 * UserDetails: detalhes do usuário
	 * withDefaultPasswordEncoder(): com codificador de senha padrão
	 */
	@SuppressWarnings("deprecation")
	@Bean
	public InMemoryUserDetailsManager userDetailsManager() {

		UserDetails admin = User.withDefaultPasswordEncoder()
				.username("admin") // nome do usuário
				.password("12345") // senha
				.authorities("admin") // authoridades (permissões do usuário)
				.build(); // constrói o objeto UserDetails

		UserDetails user = User.withDefaultPasswordEncoder()
				.username("user") // nome do usuário
				.password("12345") // senha
				.authorities("read") // permissão leitura
				.build(); // constrói o objeto UserDetails

		return new InMemoryUserDetailsManager(admin, user);

	}

}
```

* A Abordagem 2 utiliza o `NoOpPasswordEncoder` `Bean` ao criar os detalhes do usuário.

**Observação**: É importante ressaltar que o `NoOpPasswordEncoder` NÃO É SEGURO para ambientes de produção. Ele armazena
as senhas como plain text, o que as torna vulneráveis a ataques. Use esta abordagem apenas para fins de desenvolvimento
ou demonstração.

```java

@Configuration
public class SecurityConfig {

	@Bean
	public InMemoryUserDetailsManager userDetailsManager() {

		UserDetails admin = User.withUsername("admin") // nome do usuário
				.password("12345") // senha
				.authorities("admin") // authoridades (permissões do usuário)
				.build(); // constrói o objeto UserDetails

		UserDetails user = User.withUsername("user") // nome do usuário
				.password("12345") // senha
				.authorities("read") // permissão leitura
				.build(); // constrói o objeto UserDetails

		return new InMemoryUserDetailsManager(admin, user);

	}

	@SuppressWarnings("deprecation")
	@Bean
	public PasswordEncoder passwordEncoder() {
		return NoOpPasswordEncoder.getInstance();
	}
}
```

## Spring Security Internal Flow

![](spring_security_internal_flow.png)

* User entered credentials
* Spring Security Filters
* `Authentication`
* Security Context
* Authentication Manager
* Authentication Providers
* `UserDetailsManager` e `UserDetailsService`
* `PasswordEncoder`

## User Management

![](spring_security_user_management.png)

* `UserDetailsService` (Interface): Interface principal que carrega dados específicos do usuário.
    * `loadUserByUsername(String username)`: Método responsável por carregar o usuário baseado no seu nome de usuário.
* `UserDetailsManager` (Interface): Uma extensão da `UserDetailsService` que fornece a capacidade de criar novos
  usuários e atualizar os existentes.
    * `createUser(UserDetails user)`: Cria um novo usuário.
    * `updateUser(UserDetails user)`: Atualiza um usuário existente.
    * `deleteUser(String username)`: Exclui um usuário.
    * `changePassword(String oldPwd, String newPwd)`: Altera a senha de um usuário.
    * `userExists(String username)`: Verifica se um determinado usuário existe.
* `InMemoryUserDetailsManager`, `JdbcUserDetailsManager` e `LdapUserDetailsManager`: Classes de exemplo de implementação
  fornecidas pela equipe do Spring Security.
* `UserDetails`:  Todas as interfaces e classes citadas acima utilizam a interface `UserDetails` e sua implementação,
  que fornece informações básicas do usuário.

## Relação entre UserDetails & Authentication

* Por que temos duas formas separadas de armazenar detalhes do usuário logado?

No Spring Security, utilizamos duas interfaces distintas para representar informações relacionadas ao usuário
logado: `UserDetails` e `Authentication`. Elas possuem finalidades específicas e trabalham em conjunto para o processo
de autenticação.

* **UserDetails**: Representa os dados do usuário recuperados do armazenamento (banco de dados, LDAP, etc.). Esta
  interface define métodos para obter informações como nome de usuário, senha (armazenada de forma segura),
  autoridades (roles) e status da conta (expirada, bloqueada, etc.). O `UserDetails` é usado principalmente para
  carregar informações do usuário a partir de um repositório.
* **Authentication**: Representa o estado atual da autenticação de um usuário. Esta interface define métodos para
  verificar se o usuário está autenticado, obter seu nome de usuário, autoridades e credenciais (senha usada para
  autenticação). A `Authentication` é usada para gerenciar o contexto de autenticação durante o fluxo de uma requisição.

### `UserDetails` (interface)

* Representa os dados do usuário obtidos do armazenamento (banco de dados, LDAP etc.);
* É implementada pela classe `User` (fornecida pelo Spring Security) ou por classes customizadas que contenhum os mesmos
  métodos.
* Métodos principais:
    * `getPassword()`: retorna a senha do usuário (armazenada de forma segura, geralmente como hash).
    * `getUsername()`: retorna o nome do usuário.
    * `getAuthorities()`: retorna as autoridades (papéis) do usuário.
    * Outros métodos verificam o status da conta, como expiração, bloqueio e credenciais não expiradas.
        * `isAccountNonExpired()`: verifica se a conta do usuário não está expirada
        * `isAccountNonLocked()`: verifica se a conta do usuário não está bloqueada
        * `isEnabled()`: verifica se o usuário está habilitado
        * `isCredentialsNonExpired()`: verifica se a credencial do usuário (senha) não está expirada.
        * `eraseCredentials()`: (opcional) Pode ser implementado para apagar a senha do objeto `UserDetails` após o uso.

### `Authentication` (interface)

* Representa o estado atual da autenticação do usuário.
* Normalmente implementada pela classe `UsernamePassowrdAuthenticationToken` (para autenticação básica por nome de
  usuário e senha).
* Métodos principais:
    * `getName()`: retorna o nome do usuário (mesmo valor de `getUsername()` em `UserDetails`).
    * `getPrincipal()`: retorna a instância `UserDetails` associada à autenticação. Esta é a conexão entre as duas
      interfaces.
    * `getAuthorities()`: Retorna as autoridades (papéis) do usuário (mesmos valores de `getAuthorities()`
      em `UserDetails`).
    * `getCredentials()`: retorna as credenciais do usuário (normalmente a senha, mas pode ser apagada após a
      validação).
    * `getDetails()`: pode conter informações adicionais sobre a autenticação.
    * `isAuthenticated()`: verifica se o usuário está autenticado.
    * `setAuthenticated()`: é um boolean; define o estado de autenticação do usuário.
    * `eraseCredentials()`: apaga a senha após a validação para fins de segurança.
    * Métodos para verificar e altera o estado de autenticação (`isAuthenticated()` e `setAuthenticated()`) e apagar
      credenciais (`eraseCredentials()`).

* `UserDetailsService`: é usado para carregar as informações do usuário.
* `Authentication`: é usado para gerenciar o contexto de autenticação durante o fluxo de uma requisição.

### Resumo da relação]

1. Durante a autenticação, o sistema tenta validar as credenciais do usuário (normalmente nome de usuário e senha).
2. Se a autenticação for bem-sucedida, os detalhes do usuário são carregados do armazenamento
   usando `UserDetailsService` (que retorna um objeto `UserDetails`).
3. Um objeto `UsernamePassowrdAuthenticationToken` é criado contendo o nome de usário (obtido de `UserDetails`), as
   autoridades e as credenciais (normalmente apagadas após a validação).
4. O objeto `Authentication` é retornado para indicar sucesso na autenticação. Este objeto encapsula a
   instância `UserDetails` como seu `principal` (elemento principal).

# Referências

* [Spring Security](https://docs.spring.io/spring-security/reference/migration-7/configuration.html)