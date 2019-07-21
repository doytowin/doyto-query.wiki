## 根据后缀及注解生成WHERE语句
- Not("!=")
- NotLike("NOT LIKE")
- Start("LIKE")
- Like("LIKE")
- NotIn("NOT IN")
- In("IN")
- NotNull("IS NOT NULL")
- Null("IS NULL")
- Gt(">")
- Ge(">=")
- Lt("<")
- Le("<=")
- NONE("=")
- @SubQuery
- @NestedQuery
- @QueryField

e.g.  idNot -> id != ?

## 单表增删查改
- get(ID)
- fetch(ID)
- query(Query)
- count(Query)
- page(Query)
- batchInsert(List<Entity>)
- create(Entity)
- update(Entity)
- patch(Entity)
- patch(Entity, Query)
- delete(ID)
- delete(Query)

## 分表增删查改

## 二级缓存

## EntityAspect切面扩展

## Join/GroupBy查询

## Validation

## 数据库方言扩展

## 内存数据访问mock(TDD）

## userId注入

## [Associative Service Template](https://github.com/f0rb/doyto-query/wiki/Associative-Service-Template)

    


