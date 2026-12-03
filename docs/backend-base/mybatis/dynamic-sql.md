# 动态sql

在 MyBatis 的映射文件里，我们通常不会为每一种查询都写一条静态 SQL，而是用一组动态标签根据传入参数的不同，拼接出不同的 SQL 语句。本章介绍 `if`、`choose`、`where`、`trim`、`set`、`foreach`、`bind` 七个常用标签，并补充「注解方式实现动态 SQL」以及使用注意事项。

> 本章统一示例约定：
> - 实体类 `com.example.entity.User`：`Integer id; String username; String password; String email; Integer age;`
> - 数据表 `t_user(id, username, password, email, age)`
> - Mapper 接口 `com.example.mapper.UserMapper`
> - 映射文件 `UserMapper.xml`，`namespace="com.example.mapper.UserMapper"`

实体类（后续示例通用）：

```java
package com.example.entity;

public class User {
    private Integer id;
    private String username;
    private String password;
    private String email;
    private Integer age;

    // 省略 getter / setter
}
```

## if标签

`<if>` 是最常用的动态标签：它根据 `test` 属性中的 OGNL 表达式结果，决定是否把标签体内的 SQL 片段拼接到最终语句中。它主要用于 `where` 查询、`insert` 插入和 `update` 更新三种操作。

### test 表达式（OGNL）要点

`test` 中的表达式会被解析为布尔值，常用写法如下：

- 判断是否为 `null`：`test="username != null"`
- 判断是否为空串（`null` 与 `''` 都要排除）：`test="username != null and username != ''"`
- 数值比较：`test="age != null and age > 18"`。注意 XML 中 `<` 是特殊字符，必须写成 `&lt;`，例如「小于 18」写 `age &lt; 18`；也可以使用 OGNL 关键字 `lt`、`le`、`gt`、`ge`，如 `age gt 18`
- 布尔判断：`test="enabled"` 或 `test="enabled == true"`
- 集合非空判断：`test="list != null and list.size() > 0"`
- 逻辑运算：`and`、`or`、`not`，如 `test="username != null and (age == null or age > 18)"`
- 字符串比较：把常量放在前面可避免 `null` 引发空指针，如 `test="'男'.equals(sex)"`

> 关于 `&&` 和 `and`：OGNL 既支持 `&&` / `||`，也支持 `and` / `or`，二者等价。但 XML 里 `&` 是特殊字符，写 `&&` 必须转义成 `&amp;&amp;`，因此推荐直接使用 `and` / `or` / `not`，既简单又易读。

### where 中使用

```xml
<!-- UserMapper.xml -->
<mapper namespace="com.example.mapper.UserMapper">
  <select id="selectByUsername" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE age >= 18
    <!-- 可选条件：username 不为空时才追加 -->
    <if test="username != null and username != ''">
      AND username = #{username}
    </if>
  </select>
</mapper>
```

对应的 Mapper 接口：

```java
package com.example.mapper;

import com.example.entity.User;
import java.util.List;

public interface UserMapper {
    List<User> selectByUsername(User user);
}
```

调用 `selectByUsername(user)` 且 `user.username = "tom"` 时，生成的 SQL：

```sql
SELECT id, username, password, email, age FROM t_user WHERE age >= 18 AND username = ?
```

若 `user.username` 为 `null`，则 `<if>` 不拼接，生成的 SQL 为：

```sql
SELECT id, username, password, email, age FROM t_user WHERE age >= 18
```

### insert 中使用

通过 `<if>` 判断参数值是否为空，决定是否把字段和对应的值加入插入语句。通常会让某一列（这里是 `age`）始终存在，以避免全部字段都为空时出现语法错误：

```xml
<!-- UserMapper.xml -->
<insert id="insertUser" useGeneratedKeys="true" keyProperty="id">
  INSERT INTO t_user
  (
    <if test="username != null and username != ''">username,</if>
    <if test="password != null and password != ''">password,</if>
    <if test="email != null and email != ''">email,</if>
    age
  )
  VALUES
  (
    <if test="username != null and username != ''">#{username},</if>
    <if test="password != null and password != ''">#{password},</if>
    <if test="email != null and email != ''">#{email},</if>
    #{age}
  )
</insert>
```

接口方法：

```java
package com.example.mapper;

import com.example.entity.User;

public interface UserMapper {
    int insertUser(User user);
}
```

调用 `insertUser(user)` 且 `user.username = "tom"`、`user.password = "123"`、`user.age = 20`（`email` 为 `null`）时，生成的 SQL：

```sql
INSERT INTO t_user ( username, password, age ) VALUES ( ? , ? , ? )
```

### update 中使用

更新时，只有非空字段才会被更新，其余字段保持不变：

```xml
<!-- UserMapper.xml -->
<update id="updateUser">
  UPDATE t_user
  <set>
    <if test="username != null and username != ''">username = #{username},</if>
    <if test="password != null and password != ''">password = #{password},</if>
    <if test="email != null and email != ''">email = #{email},</if>
    <if test="age != null">age = #{age},</if>
  </set>
  WHERE id = #{id}
</update>
```

接口方法：

```java
package com.example.mapper;

import com.example.entity.User;

public interface UserMapper {
    int updateUser(User user);
}
```

调用 `updateUser(user)` 且 `user.id = 1`、`user.username = "tom"`、`user.age = 21`（其余为 `null`）时，生成的 SQL：

```sql
UPDATE t_user SET username = ? , age = ? WHERE id = ?
```

> 这里用 `<set>` 自动去除了最后多余的逗号，细节见后面的 set 标签。

## choose标签

有些时候我们并不想使用所有条件，而只想从中择其一。这时就可以用 `<choose>`，它类似 Java 的 `switch` 语句：多个 `<when>` 中只有**第一个** `test` 成立的分支会被拼进 SQL，若都不成立才走 `<otherwise>`（兜底，可选）：

```xml
<!-- UserMapper.xml -->
<select id="selectUserChoose" resultType="com.example.entity.User">
  SELECT id, username, password, email, age
  FROM t_user
  WHERE 1 = 1
  <!-- 有 id 就按 id 查；否则按用户名+密码查；都没有就兜底查成年用户 -->
  <choose>
    <when test="id != null">
      AND id = #{id}
    </when>
    <when test="username != null and password != null">
      AND username = #{username} AND password = #{password}
    </when>
    <otherwise>
      AND age >= 18
    </otherwise>
  </choose>
</select>
```

接口方法：

```java
package com.example.mapper;

import com.example.entity.User;
import java.util.List;

public interface UserMapper {
    List<User> selectUserChoose(User user);
}
```

调用时若 `user.id = 1`，生成的 SQL：

```sql
SELECT id, username, password, email, age FROM t_user WHERE 1 = 1 AND id = ?
```

> 即使 `id`、`username`、`password` 都有值，也只会命中第一个满足条件的 `<when>`。

## where标签

`<where>` 会在「至少有一个条件被拼接」时，才插入 `WHERE` 关键字；同时它会自动去掉紧跟其后的第一个 `AND` 或 `OR`（前缀），避免出现 `WHERE AND ...` 的语法错误。如果所有条件都不满足，则不会生成 `WHERE` 子句：

```xml
<!-- UserMapper.xml -->
<select id="selectUserLike" resultType="com.example.entity.User">
  SELECT id, username, password, email, age
  FROM t_user
  <where>
    <if test="username != null and username != ''">
      username = #{username}
    </if>
    <if test="id != null">
      AND id = #{id}
    </if>
    <if test="email != null and email != ''">
      AND email = #{email}
    </if>
  </where>
</select>
```

接口方法：

```java
package com.example.mapper;

import com.example.entity.User;
import java.util.List;

public interface UserMapper {
    List<User> selectUserLike(User user);
}
```

若 `username = null`、`id = 2`、`email = null`，生成的 SQL（首个 `AND` 被去掉）：

```sql
SELECT id, username, password, email, age FROM t_user WHERE id = ?
```

若三个条件都为 `null`，则生成的 SQL（不生成 `WHERE`）：

```sql
SELECT id, username, password, email, age FROM t_user
```

需要注意：`<where>` 只处理**前缀**的 `AND`/`OR`，**不会**处理尾随的 `AND`/`OR`。例如下面写法会给最后一个条件留下多余的 `AND`，导致语法错误：

```xml
<where>
  <if test="username != null and username != ''">
    username = #{username} AND
  </if>
  <if test="id != null">
    id = #{id} AND
  </if>
  <if test="email != null and email != ''">
    email = #{email}
  </if>
</where>
```

这种「尾随 and」的场景，应当使用 `<trim>` 的 `suffixOverrides` 来处理。

## trim标签

`<trim>` 是更底层的标签，用于给 SQL 片段增加前缀/后缀，或去掉首尾多余的字符。它有四个属性：

| 属性名 | 作用 |
| --- | --- |
| prefix | 给 SQL 片段增加前缀 |
| suffix | 给 SQL 片段增加后缀 |
| prefixOverrides | 去掉 SQL 片段前面多余的关键字或字符，多个用 `|` 分隔 |
| suffixOverrides | 去掉 SQL 片段后面多余的关键字或字符，多个用 `|` 分隔 |

### prefix 使用场景

```xml
<!-- UserMapper.xml -->
<select id="selectUserByTrimPrefix" resultType="com.example.entity.User">
  SELECT id, username, password, email, age FROM t_user
  <trim prefix="WHERE">
    username = #{username} AND age = #{age} AND email = #{email}
  </trim>
</select>
```

生成的 SQL：

```sql
SELECT id, username, password, email, age FROM t_user WHERE username = ? AND age = ? AND email = ?
```

### prefixOverrides 使用场景

`prefixOverrides` 会去掉片段开头匹配到的关键字（多个选项用 `|` 分隔，如 `"AND |OR "`）：

```xml
<!-- UserMapper.xml -->
<select id="selectUserByTrimPrefixOverrides" resultType="com.example.entity.User">
  SELECT id, username, password, email, age FROM t_user
  <trim prefix="WHERE" prefixOverrides="AND |OR ">
    <if test="username != null and username != ''">AND username = #{username}</if>
    <if test="age != null">AND age = #{age}</if>
    <if test="email != null and email != ''">AND email = #{email}</if>
  </trim>
</select>
```

若 `username = null`、`age = 20`、`email = null`，生成的 SQL（开头的 `AND` 被去掉）：

```sql
SELECT id, username, password, email, age FROM t_user WHERE age = ?
```

### suffix 与 suffixOverrides 使用场景

`suffixOverrides` 会去掉片段结尾匹配到的字符，`suffix` 则在片段结尾追加内容：

```xml
<!-- UserMapper.xml -->
<update id="updateUserByTrim">
  UPDATE t_user
  <trim prefix="SET" suffixOverrides="," suffix=" WHERE id = #{id}">
    <if test="username != null and username != ''">username = #{username},</if>
    <if test="password != null and password != ''">password = #{password},</if>
    <if test="age != null">age = #{age},</if>
  </trim>
</update>
```

若 `username = "tom"`、`password = null`、`age = 21`，生成的 SQL（去掉末尾多余的逗号后再追加 suffix）：

```sql
UPDATE t_user SET username = ? , age = ? WHERE id = ?
```

### where 与 set 本质是 trim 的封装

- `<where>` 等价于 `<trim prefix="WHERE" prefixOverrides="AND |OR ">`
- `<set>` 等价于 `<trim prefix="SET" suffixOverrides=",">`

理解这一点后，遇到 `<where>` / `<set>` 处理不了的场景（例如需要去掉尾随 `AND`），就可以直接改用 `<trim>` 自定义前缀/后缀覆盖规则。

## set标签

`<set>` 用于 `update` 语句，它会动态前置 `SET` 关键字，同时删除赋值列表结尾多余的逗号（因为条件成立与否很容易在末尾留下逗号）：

```xml
<!-- UserMapper.xml -->
<update id="updateUserIfNecessary">
  UPDATE t_user
  <set>
    <if test="username != null and username != ''">username = #{username},</if>
    <if test="password != null and password != ''">password = #{password},</if>
    <if test="email != null and email != ''">email = #{email},</if>
    <if test="age != null">age = #{age},</if>
  </set>
  WHERE id = #{id}
</update>
```

接口方法：

```java
package com.example.mapper;

import com.example.entity.User;

public interface UserMapper {
    int updateUserIfNecessary(User user);
}
```

若 `user.id = 1`、`user.username = "tom"`、`user.age = 21`（`password`、`email` 为 `null`），生成的 SQL：

```sql
UPDATE t_user SET username = ? , age = ? WHERE id = ?
```

## foreach 标签

`<foreach>` 用于遍历集合，最典型的场景是拼接 `IN` 条件和批量插入。

### 标签属性

`<foreach>` 的属性主要有 `collection`、`item`、`index`、`open`、`separator`、`close`，含义如下：

- collection：要遍历的对象。当遍历对象是 `List`、数组时，`collection` 默认值分别为 `"list"`、`"array"`；使用 `@Param` 注解后可以使用自定义名称
- item：集合元素在遍历时的别名，即每次迭代的变量名，必选
- index：在 `List`、数组中为元素的序号（从 0 开始）；在 `Map` 中为遍历元素的 key。可选
- open：遍历开始时的符号，常与 `close=")"` 搭配，用于 `IN()`、`VALUES()` 等场景。可选
- separator：元素之间的分隔符，例如 `IN()` 时 `separator=","`，可选
- close：遍历结束时的符号，常与 `open="("` 搭配，可选

> 可以使用 `@Param("keyName")` 注解自定义 `collection` 的属性值。设置 keyName 后，`list`、`array` 这些默认名称会失效，应使用 `keyName`。

### collection 属性取值

`collection` 的取值有三种情况：

- 参数类型为 `List` 时，`collection` 默认值为 `list`，也可用 `@Param` 自定义
- 参数类型为数组时，`collection` 默认值为 `array`，也可用 `@Param` 自定义
- 参数类型为 `Map` 时，`collection` 可写为 `map.keys`、`map.values`、`map.entrySet()`（若用 `@Param` 命名了 Map，则直接写该名称遍历整个 Map 的键值对）

### 示例一：IN 查询

```xml
<!-- UserMapper.xml -->
<select id="selectByIds" resultType="com.example.entity.User">
  SELECT id, username, password, email, age
  FROM t_user
  WHERE id IN
  <foreach collection="list" item="id" open="(" separator="," close=")">
    #{id}
  </foreach>
</select>
```

接口方法与调用：

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.Param;
import java.util.Arrays;
import java.util.List;

public interface UserMapper {
    // 单参数为 List，collection 默认取 "list"
    List<User> selectByIds(List<Integer> ids);

    // 用 @Param 自定义 collection 名称
    List<User> selectByIdsNamed(@Param("ids") List<Integer> ids);
}
```

```java
// 调用
List<User> list = userMapper.selectByIds(Arrays.asList(1, 2, 3));
```

当 `ids = [1, 2, 3]` 时，`selectByIds` 生成的 SQL：

```sql
SELECT id, username, password, email, age FROM t_user WHERE id IN ( ? , ? , ? )
```

使用 `@Param("ids")` 时，`collection` 要改成自定义名称：

```xml
<select id="selectByIdsNamed" resultType="com.example.entity.User">
  SELECT id, username, password, email, age
  FROM t_user
  WHERE id IN
  <foreach collection="ids" item="id" open="(" separator="," close=")">
    #{id}
  </foreach>
</select>
```

如果传入的是数组，`collection` 默认值则是 `array`：

```java
List<User> selectByIdArray(Integer[] ids);
```

```xml
<foreach collection="array" item="id" open="(" separator="," close=")">
  #{id}
</foreach>
```

### 示例二：批量插入

```xml
<!-- UserMapper.xml -->
<insert id="batchInsert" useGeneratedKeys="true" keyProperty="id">
  INSERT INTO t_user (username, password, email, age)
  VALUES
  <foreach collection="list" item="user" separator=",">
    (#{user.username}, #{user.password}, #{user.email}, #{user.age})
  </foreach>
</insert>
```

接口方法：

```java
package com.example.mapper;

import com.example.entity.User;
import java.util.List;

public interface UserMapper {
    int batchInsert(List<User> users);
}
```

若集合中有两个 `User`，生成的 SQL：

```sql
INSERT INTO t_user (username, password, email, age) VALUES ( ? , ? , ? , ? ) , ( ? , ? , ? , ? )
```

### 示例三：Map 遍历

用 `@Param` 给 Map 命名后遍历，`index` 为 key、`item` 为 value：

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.Param;
import java.util.List;
import java.util.Map;

public interface UserMapper {
    List<User> selectByMap(@Param("map") Map<String, Object> map);
}
```

```xml
<!-- UserMapper.xml -->
<select id="selectByMap" resultType="com.example.entity.User">
  SELECT id, username, password, email, age
  FROM t_user
  <foreach collection="map" index="key" item="value" open=" WHERE " separator=" AND ">
    ${key} = #{value}
  </foreach>
</select>
```

```java
// 调用
Map<String, Object> map = new HashMap<>();
map.put("username", "tom");
map.put("age", 20);
List<User> list = userMapper.selectByMap(map);
```

生成 SQL（注意列名用 `${key}`，值用 `#{value}`）：

```sql
SELECT id, username, password, email, age FROM t_user WHERE username = ? AND age = ?
```

如果不给 Map 命名，也可以使用 `map.keys`、`map.values`、`map.entrySet()` 来遍历。例如只遍历 key：

```xml
<foreach collection="keys" item="key" open=" AND " separator=" AND ">
  ${key} = #{params[${key}]}
</foreach>
```

### 示例四：index 在 list / array / map 中的不同含义

在 `List`、数组中，`index` 是元素的序号（从 0 开始）：

```java
List<User> selectByIndexList(List<String> usernames);
```

```xml
<select id="selectByIndexList" resultType="com.example.entity.User">
  SELECT id, username, password, email, age
  FROM t_user
  WHERE (id, username) IN
  <foreach collection="list" item="name" index="i" open="(" separator="," close=")">
    (#{i}, #{name})
  </foreach>
</select>
```

若 `usernames = ["tom", "jerry"]`，生成的 SQL：

```sql
SELECT id, username, password, email, age FROM t_user WHERE (id, username) IN ( (0, ?) , (1, ?) )
```

而在 `Map` 中，`index` 是遍历元素的 key（见「示例三」）。

## bind标签

`<bind>` 用于在映射文件中定义一个变量，把输入参数中的值与其它字符串拼接后赋值给该变量，之后就可以像使用普通参数一样用 `#{变量名}` 引用它。一个典型场景是构造 `LIKE` 模糊查询的参数：

```xml
<!-- UserMapper.xml -->
<select id="selectUserLikeName" resultType="com.example.entity.User">
  <bind name="pattern" value="'%' + _parameter.getUsername() + '%'" />
  SELECT id, username, password, email, age
  FROM t_user
  WHERE username LIKE #{pattern}
</select>
```

接口方法与调用：

```java
package com.example.mapper;

import com.example.entity.User;
import java.util.List;

public interface UserMapper {
    List<User> selectUserLikeName(User user);
}
```

```java
// 调用
User user = new User();
user.setUsername("tom");
List<User> list = userMapper.selectUserLikeName(user);
```

生成 SQL（`pattern` 被替换为 `%tom%`）：

```sql
SELECT id, username, password, email, age FROM t_user WHERE username LIKE ?
```

关于 `_parameter`：它代表**整个（单一）参数对象**。当方法只有一个参数对象时，`_parameter` 就是这个对象本身，因此 `_parameter.getUsername()` 等价于直接写 `username`。区别在于：

- 直接写属性名（如 `username`）依赖参数对象的属性访问，语义清晰、书写简洁
- `_parameter` 始终指向顶层参数对象，当参数被包装、或需要显式引用整个参数对象时更稳妥

`<bind>` 也可以用于拼接其它内容，例如同时构造前缀和后缀：

```xml
<select id="selectUserByNameAndEmail" resultType="com.example.entity.User">
  <bind name="usernamePattern" value="'%' + _parameter.getUsername() + '%'" />
  <bind name="emailPattern" value="'%' + _parameter.getEmail() + '%'" />
  SELECT id, username, password, email, age
  FROM t_user
  WHERE username LIKE #{usernamePattern}
    AND email LIKE #{emailPattern}
</select>
```

## 动态 SQL 的注解方式

除了在 XML 映射文件中编写动态 SQL，MyBatis 也支持在 Mapper 接口上用注解编写动态 SQL。

### @Select 内嵌 script

把动态 SQL 包在 `<script>` 标签中，直接通过 `@Select` 内嵌：

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;
import java.util.List;

@Mapper
public interface UserMapper {

    @Select({"<script>",
             "  SELECT id, username, password, email, age FROM t_user",
             "  <where>",
             "    <if test=\"username != null and username != ''\">",
             "      AND username = #{username}",
             "    </if>",
             "    <if test=\"age != null\">",
             "      AND age = #{age}",
             "    </if>",
             "  </where>",
             "</script>"})
    List<User> selectByCondition(User user);
}
```

当 `user.username = "tom"`、`user.age = null` 时，生成的 SQL：

```sql
SELECT id, username, password, email, age FROM t_user WHERE username = ?
```

### @SelectProvider 等 Provider 方式

`@SelectProvider` / `@InsertProvider` / `@UpdateProvider` / `@DeleteProvider` 允许把 SQL 的构建逻辑放到一个独立的 Provider 类中。两个关键属性：

- `type`：Provider 类（返回 SQL 的类）
- `method`：Provider 类中返回 SQL 字符串的方法名（建议始终显式指定）

Provider 类可以直接返回 SQL 字符串，也可以借助 MyBatis 提供的 `SQL` 类来构建：

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.jdbc.SQL;

public class UserSqlProvider {

    // 借助 SQL 类构建：SQL 会根据调用顺序自动拼接 WHERE 关键字
    public String selectByCondition(final User user) {
        return new SQL() {{
            SELECT("id, username, password, email, age");
            FROM("t_user");
            if (user.getUsername() != null && !user.getUsername().isEmpty()) {
                WHERE("username = #{username}");
            }
            if (user.getAge() != null) {
                WHERE("age = #{age}");
            }
        }}.toString();
    }
}
```

Mapper 接口使用 `@SelectProvider` 引用上面的 Provider：

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.SelectProvider;
import java.util.List;

@Mapper
public interface UserMapper {

    @SelectProvider(type = UserSqlProvider.class, method = "selectByCondition")
    List<User> selectByCondition(User user);
}
```

当 `user.username = "tom"`、`user.age = 20` 时，生成的 SQL：

```sql
SELECT id, username, password, email, age FROM t_user WHERE (username = #{username} AND age = #{age})
```

对应的增删改注解用法一致，例如批量插入用 `@InsertProvider`：

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.InsertProvider;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.jdbc.SQL;

@Mapper
public interface UserMapper {

    @InsertProvider(type = UserSqlProvider.class, method = "insertUser")
    int insertUser(User user);
}
```

```java
// UserSqlProvider 中的方法
public String insertUser(final User user) {
    return new SQL() {{
        INSERT_INTO("t_user");
        if (user.getUsername() != null) {
            VALUES("username", "#{username}");
        }
        if (user.getPassword() != null) {
            VALUES("password", "#{password}");
        }
        if (user.getEmail() != null) {
            VALUES("email", "#{email}");
        }
        if (user.getAge() != null) {
            VALUES("age", "#{age}");
        }
    }}.toString();
}
```

生成的 SQL（假设各字段都有值）：

```sql
INSERT INTO t_user (username, password, email, age) VALUES (#{username}, #{password}, #{email}, #{age})
```

> 补充：如果不指定 `method`，MyBatis 会尝试解析 Provider 类中与 Mapper 方法同名的方法，但这种隐式约定容易出错，建议始终显式写上 `method`。

## 使用注意事项小结

- `<if>` 必须写在 `<select>` / `<insert>` / `<update>` / `<delete>` 等标签**内部**，不能单独出现
- `<where>` 会自动去除开头的 `AND` / `OR`，全部条件为空时不生成 `WHERE`，但**不处理尾随**的 `AND` / `OR`
- `<set>` 会动态添加 `SET` 并去除结尾多余逗号
- 需要处理尾随 `AND` / `OR` 时，改用 `<trim prefixOverrides/suffixOverrides="...">`
- `<foreach>` 的 `separator` 要与 `open` / `close` 搭配正确，例如 `open="(" separator="," close=")"`，否则会生成错误 SQL
- `collection` 默认值：`List` 用 `list`、数组用 `array`、Map 需命名或使用 `map.keys` / `map.values` / `map.entrySet()`
- `test` 表达式里比较字符串时，建议把常量写在前面，如 `'男'.equals(sex)`，避免 `null` 空指针
- XML 中转义字符要注意：`<` 写成 `&lt;`，`&&` 写成 `&amp;&amp;`（推荐直接用 `and` / `or`）
