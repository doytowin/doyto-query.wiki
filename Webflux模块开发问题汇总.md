
集成测试的编写

jar包依赖
```xml
     <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webflux</artifactId>
        <scope>test</scope>
    </dependency>
```

```java
@ActiveProfiles("test")
@SpringBootTest(classes = DemoApplication.class)
@ExtendWith(SpringExtension.class)
@AutoConfigureWebTestClient
abstract class DemoApplicationTest {

    @Resource
    protected WebTestClient webTestClient;
}
```

---
使用WebTestClient对json响应进行校验


---
JsonResponseAdvice替代

---
PageList响应式改造

---
webtestclient log response body