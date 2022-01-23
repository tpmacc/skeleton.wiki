Metrics are implemented through Spring Boot Actuator and Micrometer.

``` xml
<dependencies>
   <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
   </dependency>
   <dependency>
      <groupId>io.micrometer</groupId>
      <artifactId>micrometer-registry-prometheus</artifactId>
      <version>1.8.2</version>
   </dependency>
</dependencies
```

They are enabled in application.yaml

``` yaml
# expose actuator endpoints
management:
  endpoints:
    web:
      exposure:
        include: "*"
    info:
      enabled: true
```

Available actuator metrics are listed at the **/actuator** endpoint.
