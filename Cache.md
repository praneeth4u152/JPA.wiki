https://codeboje.de/caching-spring-boot/#caching-in-spring-boot
https://www.developer.com/java/using-second-level-caching-in-a-jpa-application.html
https://www.baeldung.com/spring-cache-tutorial
https://www.youtube.com/watch?v=6uWU3gDhZk
https://www.youtube.com/watch?v=Yjm-izEb7TM

Caching in Spring Boot can be enabled using starter pom

<spring-boot-starter> cache and if want to go to 3rd pirty cache provider use <spring-boot-starter-data-redis>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

@EnableCaching : On top of configuration class where @SpringBootApplication is used

@Cacheable,@CachePut,CacheEvict : on top of each methods in the repository that are suposed to be cached and removed from cache

@Cacheable("xxxx"),@CachePut("XXXX",key="#name")

redis cache urls defined in application.properties

spring.cache.type=redis
spring.redis.host=localhost
spring.redis.port=8989