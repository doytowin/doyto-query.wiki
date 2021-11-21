
### Query对象特殊字段类型：

- Boolean vs boolean

Null/NotNull的字段类型限定为boolean

取值\类型 | Boolean | boolean
---| ----- | -----
null | 忽略该字段 | -
true | 生成 field = ?<br>参数为true | 根据后缀或注解生成SQL<br>参数为空
false | 生成 field = ?<br>参数为false | 忽略该字段

- Collection

In/NotIn的字段类型限定为Collection接口的实现类

当Collection为空集时，两个后缀的SQL语句生成策略又不一样

In生成column in (null)

NotIn不生成任何语句

比如，在一张表中，有id为1，2，3，4，5的五条记录：[1,2,3,4,5]

字段 | 参数 | SQL | 结果
---|---|---|---
idIn | [1,2,3] | id in (1, 2, 3) | [1,2,3]
 | | [1,2] | id in (1, 2) | [1,2]
 | | [1] | id in (1) | [1]
 | | [] | id in (null) | []
idNotIn | [1,2,3] | id not in (1, 2, 3) | [4,5]
| |  [1,2] | id not in (1, 2) | [3,4,5]
 | | [1] | id not in (1) | [2,3,4,5]
 | | [] | - | [1,2,3,4,5]




