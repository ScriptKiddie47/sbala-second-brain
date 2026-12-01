
1. We send Authentication headers
2. Base64 Encoded -> Username and Password.
3. So setup spring security. You will see password in the console. Default username is 'user'
4. So if you use postman and attach username and password. The request header will look something like - 

```bash
curl --location 'http://localhost:8080/cuello/api/v1/task/all' \
--header 'Authorization: Basic dXNlcjpkOGYyZTU3My0zODg2LTQ0YjUtOTQ4OC1hNzk4ZmI5ZjgwMzI='
```

### Configure username and password - Static Creds

1. We can configure username and password of our own. Instead of having dynamic password printed in console.

```yaml
spring:  
  application:  
    name: cuello-api  
  security:  
    user:  
      name: test  
      password: test
```


1. Now POST & PUT will still not work. Refer the [[[SS Basics]]] -> because we need CSRF Token.

### User Cred Local In Memory

```java
	 @Bean
    public UserDetailsService userDetailsService() {
        UserDetails john = User.withUsername("john")
                .password("{noop}test")
                .roles("USER")
                .build();
        UserDetails derek = User.withUsername("derek")
                .password("{noop}test")
                .roles("ADMIN")
                .build();
        return new InMemoryUserDetailsManager(john,derek);
    }
```

### User Credentials Postgres DB

1. User is defined here

```java
public class JdbcDaoImpl extends JdbcDaoSupport implements UserDetailsService, MessageSourceAware {
	public static final String DEFAULT_USER_SCHEMA_DDL_LOCATION = "org/springframework/security/core/userdetails/jdbc/users.ddl";
```

1. We can run the DDL to create the tables

```java
    @Bean
    public UserDetailsService userDetailsService(DataSource dataSource) {
        UserDetails john = User.withUsername("john")
                .password("test")
                .passwordEncoder(s -> bCryptPasswordEncoder().encode(s))
                .roles("USER")
                .build();

        UserDetails derek = User.withUsername("derek")
                .password("test")
                .passwordEncoder(s -> bCryptPasswordEncoder().encode(s))
                .roles("ADMIN","USER")
                .build();

        JdbcUserDetailsManager jdbcUserDetailsManager = new JdbcUserDetailsManager(dataSource);
        jdbcUserDetailsManager.createUser(john);
        jdbcUserDetailsManager.createUser(derek);
        return jdbcUserDetailsManager;
    }
    @Bean
    public BCryptPasswordEncoder bCryptPasswordEncoder(){
        return new BCryptPasswordEncoder();
    }
```





