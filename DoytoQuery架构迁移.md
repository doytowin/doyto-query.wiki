0.0.1
---
DoytoQuery作为一个SQL语句生成框架，使用SpringDataJpa和MyBatis作为底层SQL语句执行框架

![](https://raw.githubusercontent.com/doytowin/doyto-query/main/doc/images/architecture-0.0.x.png)

0.1.x
---
由于分表功能的限制，使用SpringJdbc替代SpringDataJpa和MyBatis

![](https://raw.githubusercontent.com/doytowin/doyto-query/main/doc/images/architecture-0.1.x.png)

0.2.x
---
将Demo的Controller相关实现抽取到doyto-query-web

![](https://raw.githubusercontent.com/doytowin/doyto-query/main/doc/images/architecture-0.2.x.png)

0.3.x
---
为支持响应式接口，将核心模块重新拆分出来

![](https://raw.githubusercontent.com/doytowin/doyto-query/main/doc/images/architecture-0.3.x.png)