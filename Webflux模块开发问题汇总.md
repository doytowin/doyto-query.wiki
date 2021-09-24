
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
### 使用WebTestClient对json响应进行校验

```java
    @Test
    void getByNonExistId() {
        webTestClient.get().uri("/user/-1").exchange()
                     .expectBody()
                     .jsonPath("$.code").isEqualTo(9)
                     .jsonPath("$.message").isEqualTo("查询记录不存在");
    }
```

---
### JsonResponseAdvice替代

---
### PageList响应式改造

```java
    default <V> Mono<PageList<V>> page(Q query, Function<E, V> transfer) {
        query.forcePaging();
        return query(query, transfer)
                .collectList()
                .zipWith(count(query))
                .map(t -> new PageList<>(t.getT1(), t.getT2()));
    }
```
---
webtestclient log response bodysonResponseAdvice替代

---
PageList响应式改造

```java
    default <V> Mono<PageList<V>> page(Q query, Function<E, V> transfer) {
        query.forcePaging();
        return query(query, transfer)
                .collectList()
                .zipWith(count(query))
                .map(t -> new PageList<>(t.getT1(), t.getT2()));
    }
```
---
webtestclient log response body


***
@Transactional





***
