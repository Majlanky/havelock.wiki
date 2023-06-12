## Basics ![](https://img.shields.io/badge/from%20version-v1.0.0-green)
Havelock respects the idea that not everything on a class path must be used. Nevertheless adding Havelock on you class path is the first thing. Maven:  
```xml
<dependency>
   <groupId>com.groocraft</groupId>
   <artifactId>havelock</artifactId>
  <version>${version}</version>
</dependency>
```
or Gradle:
```
implementation "com.groocraft:havelock:${version}"
```
The other thing is to use @EnableHavelock annotation. The annotation turns on the Havelock web security configuration and makes a configuration of Havelock possible. You can use the annotation on your web security configuration class for example like this: 
WARNING: WebSecurityConfigurerAdapter is removed from Spring, hence removed from Havelock from version 2.0.0
```java
@Configuration
@EnableWebSecurity
@EnableHavelock
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    ...
}
```
or you can use it on Application class directly if you security is without configuration:  
```java

@SpringBootApplication
@EnableHavelock
public class BusinessApplication {
    ...
}
```
By the way @Public annotation inherits swagger @SerucityRequirements which means all security items are removed for the annotated endpoint which makes SpringDoc settings and documentation easier and centralized as you can add global security requirement for all and Havelock remove it for `public` endpoints.

## Support of SecurityFilterChain ![](https://img.shields.io/badge/from%20version-v1.2.0-green)
WARNING: The following is removed from version 2.0.0, security filters are used by default!
If you want to use SecurityFilterChain instead of WebSecurityConfigurerAdapter you need to tell this to Havelock explicitly by:
```java
@EnableHavelock(useSecurityFilter = true)
```

## Exposure of SpringDoc endpoints ![](https://img.shields.io/badge/from%20version-v1.0.0-green)

[SpringDoc](https://springdoc.org/) is IMHO the best library for documenting of Spring Boot based REST API. It works out of the box it is very intuitive without any unwanted surprises. It is reason why we add support for it in Havelock (if you are using SpringFox and you want to move from it, there is [tutorial](https://springdoc.org/#migrating-from-springfox)).

Anyway If you want to expose Swagger UI and api docs all you need to do is set `exposeSpringDoc` to true:  
```java
@Configuration
@EnableWebSecurity
@EnableHavelock(exposeSpringDoc = true)
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    ...
}
```
## Exposure of public paths Actuator endpoint ![](https://img.shields.io/badge/from%20version-v1.3.0-green)
The following configuration works the same for both WebSecurityConfigurerAdapter and SecurityChain solution. By default Havelock do not provide the endpoint which provides list of all public paths or ant patterns to be more precise. If you want the endpoint `actuator/publicpaths` you need to 
change @EnableHavelock annotation attribute. 
```java
@Configuration
@EnableWebSecurity
@EnableHavelock(publicPathsEndpoint = true)
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    ...
}
```
Note that it is actuator endpoint which still respect Actuator configuration so you can hide endpoint there etc.

## Exposure of @Public endpoints ![](https://img.shields.io/badge/from%20version-v1.0.0-green)

Exposure it self is easily done by marking method of controller that handles an endpoint by @Public annotation:
```java
@Controller
public class Controller {

    @Public
    @GetMapping("/get/test")
    public String get() {
        return "test";
    }
}
```
If all endpoints of a controller should be present, @Public annotation can be used on a controller also:
```java
@Controller
@Public
public class Controller {

    @GetMapping("/get/test")
    public String get() {
        return "test";
    }

    @GetMapping("/get/test2")
    public String get2() {
        return "test2";
    }
}
```
### Security of public endpoints
Nevertheless we still talking about an API that can be exposed in the internet and we want secure it a little. For example we want to still protect it from CSRF or provide CORS. 

#### CSRF ![](https://img.shields.io/badge/from%20version-v1.0.0-green)
Havelock has CSRF protection **turned on** for public endpoints. It means you still get 403 when you hit *public* endpoint without CSRF_TOKEN. If you do not want to have CSRF protection on your `public` endpoints `csrf` must be set on false:  
```java
@Configuration
@EnableWebSecurity
@EnableHavelock(csrf = false)
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    ...
}
```
If CSRF protection is turned on, default token repository is used and there is no way to change repository for `public` endpoints (so far as we do not see reason to do it but it means that some do not exist). If you want to change it, let us know.

#### CORS ![](https://img.shields.io/badge/from%20version-v1.0.0-green)
Havelock by default do not apply CORS on `public` endpoints. If you want it, set `cors` on to true:  
```java
@Configuration
@EnableWebSecurity
@EnableHavelock(cors = true)
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    ...
}
```
If there is a CorsConfigurationSource bean present, it is used for `public` endpoint too. If there is more CorsConfigurationSource beans, you **must** specify which one will be used for `public` endpoints:  
```java
@Configuration
@EnableWebSecurity
@EnableHavelock(cors = true, corsConfigurationSource = "nameOfTheWantedBean")
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    ...
}
```

#### Adding custom behaviour ![](https://img.shields.io/badge/from%20version-v1.4.0-green)
Havelock provides basic setting like [CORS](#cors) or [CSRF](#csrf) except the basic feature. As always in development there are situation you need something extra. For example you want to have mixed endpoint. It can be accessed publicly for some small scope of information but if the endpoint is accessed with acceptable identity it provides more that the basic info. Problem is that `permitAll` without authorization setting do not parse token or similar hence no Authentication is in the security context. Solution is to provide bean of `HavelockPublicChainCustomizer` interface which can extend setting of public endpoint security chain. In the following example we add resource server setting so @Public endpoints will be parsing JWT token if present:
```java
@Bean
public HavelockPublicChainCustomizer havelockPublicChainCustomizer() {
    return http ->
        http.oauth2ResourceServer()
            .sessionManagement(c -> c
                .sessionAuthenticationStrategy(new NullAuthenticatedSessionStrategy())
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS));
}
```
Notice that there is no mention of cors not csrf and other setting because it was alredy done in Havelock it self. For better understanding check javadoc of `HavelockPublicChainCustomizer` interface