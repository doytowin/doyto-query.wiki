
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

https://stackoverflow.com/questions/48705172/webflux-doesnt-support-responsebodyadvice-yet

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
WebTestClient log response body


***
@Transactional

https://stackoverflow.com/questions/57700104/spring-r2dbc-how-to-close-databaseclient-and-transactionaloperator

> TL;DR: There's nothing to close unless you use a connection pool.
>
> Spring Data R2DBC's DatabaseClient allocates a connection per invoked operation. It's similar to JdbcTemplate that asks its DataSource to create a Connection for each method that you invoke. Once a method call is finished, it releases (closes) the connection.
>
> Same applies for DatabaseClient. Once an operation finishes, the underlying connection is closed.
> 
> When using TransactionalOperator or @Transactional there's a slight change in the behavior but similar to JDBC: R2DBC Connections are bound during an active transaction to the transaction itself which makes DatabaseClient to reuse the same connection until the transaction completes. After a transaction is completed, the bound connection is released.
这里介绍了DatabaseClient对于连接关闭的处理，以及R2DBC与JDBC的对比。
每次数据库操作执行完，对应的连接就会被关闭（释放）。
在事务处理上，R2DBC会将Connection绑定到一个活动的事务上，这样DatabaseClient就会重用同一个Connection直到事务结束。

***
缓存使用


***
EntityAspect


***
