1. How Web Request Works : Request -> Dispatcher Servlet -> Controller
2. Spring Security Intercepts all requests to Dispatcher Servlet so it becomes : Request -> Spring Security ( Filter Chain ) -> Dispatcher Servlet -> Controller
3. Spring Security executes a series of filters once a request comes in 
	1. Authentication -> Valid User Ex; BasicAuthenticationFilter
	2. Authorization -> Does the user have right access ? ( Ex: AuthorizationFilter)
	3. Other Features
		1. CORS
		2. CSRF : Malicious website making use of previous authentication on our website - Enabled for Update request
		3. Login Page,Logout Page
		4. Translating Exception 

### Add Gradle Dependency

```groovy
implementation 'org.springframework.boot:spring-boot-starter-security'
```

### Default Behavior

1. Everything is authenticated
2. Using the browser opens the Login Page -> So Form based authentication is enabled by default. Username is 'user' and password is printed in the console.
3. When you inspect the web request in browser - You will see with every request a cookie is thrown around 'JSESSIONID=A5140813AF75FCEFEDF2A0A38346D93C' with every request. Spring security authenticates us using this cookie.
4. If you delete this cookie or use localhost:8080/logout. The cookie usage is done.

## CSRF

1. Source: https://www.udemy.com/course/spring-boot-and-spring-framework-tutorial-for-beginners/learn/lecture/35017674#overview
2. Website 'A' creates cookie 'Cookie-A'. You exit the website without logging out
3. Website 'B' utilizes cookie 'Cookie-A' & does malicious activity
4. How to protect from CSRF ?
	1. Synchronizer token pattern
		1. Token for each request
		2. To make an update ( POST,PUT ) you need a CSRF token from the previous request
		3. Enabled by default.
	2. Same Site Cookie ( Cookie is sent only to the site )
5. So how to get CSRF token in REST API ?


```java
@RestController
public class CuelloSecurityController {
    @GetMapping("/csrf-token")
    public CsrfToken retrieveCsrfToken(HttpServletRequest httpServletRequest){
        return (CsrfToken) httpServletRequest.getAttribute("_csrf");
    }
}
```

```bash
cuello-api on  main [!+] is 📦 v0.0.1-SNAPSHOT via 🅶 v9.8.2 via ☕ v21
❯ curl --location 'http://localhost:8080/csrf-token' --header 'Authorization: Basic dGVzdDp0ZXN0'
{"headerName":"X-CSRF-TOKEN","parameterName":"_csrf","token":"zEfF_uTC5JokRDEfWzHA8Eog4rjqEzFd8Pm_wGGN04IaHt3iqHLwxtf6gKoJIAl5Pxz0w3xEz4HfdlBwxcDZ9FDs4-N-J-vT"}
```

1. Use the token in a API request

```bash
curl --location 'http://localhost:8080/cuello/api/v1/task' \
--header 'X-CSRF-TOKEN: yfrjkcJn1Bl-5kOASM38dTIYveGi11P6bZ_sCAtyN_F2mw-O_c3Rp_RQ5C5T1SLke-DIEFAtkIOR72vXXK_YPmpFUcJF-Gq9' \
--header 'Content-Type: application/json' \
--header 'Authorization: Basic dGVzdDp0ZXN0' \
--data '{
    "taskName":"PG Migration",
    "taskDescription":"Complete PG Migration",
    "taskCreatedByUser":{
        "userId": 1,
        "userName": "Fundu"
    },
    "taskStatus": "Pending"
}'
```

Its best to disable CSRF if its a Stateless REST API

### Remove CSRF

1. By default we use -> SecurityFilterChainConfiguration in package org.springframework.boot.security.autoconfigure.web.servlet;
2. We will overwrite it. We should see POST AND POST without CSRF.
3. We disabled form login/logout as well.


```java
@Configuration
public class CuelloSecurityConfig {

    @Bean
    SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) {
        http.authorizeHttpRequests((requests) -> requests.anyRequest().authenticated());
        http.httpBasic(withDefaults());
        // Spring Security will never create an HttpSession and it will never use it to obtain the SecurityContext
        http.sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        // Disable CSRF
        http.csrf(AbstractHttpConfigurer::disable);
        return http.build();
    }
}
```


### CORS

### Encoding - Data Transform

1. Base64,Wav,MP3
2. Use cases are data compression , streaming.

### Hashing

1. One way processs
2. Not reversible
3. bcrypt,scrypt
4. Use case : Validate Data Integrity

### Encryption

1. Key to encrypt / decrypt
2. Ex : RSA



