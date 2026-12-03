# sql映射

MyBatis 真正强大之处在于它的 SQL 映射，在 MyBatis 中实现 SQL 映射的常见标签有：`select`（映射查询语句）、`insert`（映射插入语句）、`update`（映射更新语句）、`delete`（映射删除语句）和 `sql`（可被其他语句引用的可重用 SQL 片段）。此外还会用到 `selectKey` 处理主键回填，以及 `#{}` / `${}` 两种占位符处理参数映射。

> 本文所有示例统一使用如下领域模型，便于对照阅读：
>
> - 实体类 `com.example.entity.User`（字段：`Integer id; String username; String password; String email; Integer age`）
> - 数据表 `t_user(id, username, password, email, age)`
> - Mapper 接口 `com.example.mapper.UserMapper`
> - 映射文件 `UserMapper.xml`（`namespace="com.example.mapper.UserMapper"`）

## 统一示例模型

实体类：

```java
package com.example.entity;

public class User {
    private Integer id;
    private String username;
    private String password;
    private String email;
    private Integer age;

    // 省略无参构造方法、getter/setter 与 toString()
    public User() {
    }

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }
}
```

建表语句（MySQL）：

```sql
CREATE TABLE t_user (
    id       INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(32),
    password VARCHAR(32),
    email    VARCHAR(64),
    age      INT
);
```

Mapper 接口骨架：

```java
package com.example.mapper;

import com.example.entity.User;
import java.util.List;

public interface UserMapper {
    // 后续示例会在此接口中追加方法
}
```

映射文件骨架：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.UserMapper">
    <!-- 后续示例的 SQL 均写在此 mapper 内 -->
</mapper>
```

## select标签

### 标签使用

`select` 标签用来映射查询语句，是 MyBatis 中最常用的标签之一。

```xml
<select id="selectUserById" parameterType="int" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE id = #{id}
</select>
```

这条语句的 id 为 `selectUserById`，它接收一个 `int`（或 `Integer`）类型的参数，并把结果行封装为一个 `User` 对象，`#{id}` 的值会设置到查询条件 `id` 上。

参数符号 `#{id}` 告诉 MyBatis 创建一个预处理语句参数。通过 JDBC，这样的参数在 SQL 中会由一个 `?` 标识，并被传递到一个新的预处理语句中。上面这条语句在执行时会生成如下 JDBC 代码：

```java
String sql = "SELECT id, username, password, email, age FROM t_user WHERE id=?";
PreparedStatement ps = conn.prepareStatement(sql);
ps.setInt(1, id);
```

### 属性介绍

`select` 标签的属性解释如下：

| 属性 | 描述 |
| -- | -- |
| id | 命名空间中唯一的标识符，可以被用来引用这条语句 |
| parameterType | 将会传入这条语句的参数类的完全限定名或别名。这个属性是可选的，因为 MyBatis 可以通过 TypeHandler 推断出具体传入语句的参数，默认值为 unset |
| resultType | 从这条语句中返回的期望类型的类的完全限定名或别名。注意：如果返回值是集合类型，那应该是集合可以包含的类型，而不能是集合本身的类型。返回时可以使用 resultType 或 resultMap，但不能同时使用 |
| resultMap | 外部 resultMap 的命名引用。结果集的映射是 MyBatis 最强大的特性，许多复杂映射的情形都能通过 resultMap 迎刃而解。返回时可以使用 resultMap 或 resultType，但不能同时使用 |
| flushCache | 如果设置为 true，则任何时候只要语句被调用，都会导致本地缓存和二级缓存都被清空。在 select 标签中默认值为 false |
| useCache | 如果设置为 true，将会导致本条语句的结果被二级缓存。在 select 标签中默认值为 true |
| timeout | 驱动程序等待数据库返回请求结果的等待秒数，超时则抛出异常。默认值为 unset（依赖驱动） |
| fetchSize | 驱动程序每次批量返回的结果行数。默认值为 unset（依赖驱动） |
| statementType | 值为 STATEMENT、PREPARED 或 CALLABLE。这会让 MyBatis 分别使用 JDBC 中的 Statement、PreparedStatement 或 CallableStatement，默认值为 PREPARED |
| resultSetType | 结果集的类型，值为 FORWARD_ONLY、SCROLL_SENSITIVE 或 SCROLL_INSENSITIVE，默认值为 unset（依赖驱动） |
| databaseId | 如果配置了 databaseIdProvider，MyBatis 会加载所有不带 databaseId 或匹配当前 databaseId 的语句。如果带和不带的语句都有，则不带的会被忽略 |
| resultOrdered | 这个设置仅针对嵌套结果 select 语句适用：如果为 true，就是假设包含了嵌套结果集或是分组了，这样的话当返回一个主结果行的时候，就不会发生有对前面结果集的引用的情况。这使得在获取嵌套的结果集的时候不至于导致内存不够用。默认值：false |
| resultSets | 这个设置仅对多结果集的情况适用，它将列出语句执行后返回的结果集并给每个结果集一个名称，名称是逗号分隔的 |

> `#{id}` 除了参数名外，还可以补充 `javaType`、`jdbcType`、`typeHandler`、`numericScale` 等属性，例如 `#{age,javaType=int,jdbcType=NUMERIC}`，用于在推断不准确时显式指定类型。

### 完整示例

映射文件 `UserMapper.xml`：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.UserMapper">

    <!-- 根据 id 查询单个用户 -->
    <select id="selectUserById" parameterType="int" resultType="com.example.entity.User">
        SELECT id, username, password, email, age
        FROM t_user
        WHERE id = #{id}
    </select>

    <!-- 查询全部用户，resultType 写集合元素类型 User，而不是 List<User> -->
    <select id="selectAllUsers" resultType="com.example.entity.User">
        SELECT id, username, password, email, age
        FROM t_user
    </select>

</mapper>
```

Mapper 接口 `UserMapper.java`：

```java
package com.example.mapper;

import com.example.entity.User;
import java.util.List;

public interface UserMapper {

    User selectUserById(Integer id);

    List<User> selectAllUsers();
}
```

Java 调用：

```java
import com.example.entity.User;
import com.example.mapper.UserMapper;
import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import java.io.InputStream;
import java.util.List;

public class MyBatisSelectDemo {
    public static void main(String[] args) throws Exception {
        String resource = "mybatis-config.xml";
        InputStream inputStream = Resources.getResourceAsStream(resource);
        SqlSessionFactory sqlSessionFactory =
                new SqlSessionFactoryBuilder().build(inputStream);

        try (SqlSession session = sqlSessionFactory.openSession()) {
            UserMapper mapper = session.getMapper(UserMapper.class);

            // 等价于执行：SELECT id, username, password, email, age FROM t_user WHERE id = ?
            User user = mapper.selectUserById(1);
            System.out.println(user);

            List<User> users = mapper.selectAllUsers();
            System.out.println(users);
        }
    }
}
```

## #{} 与 ${} 的区别

MyBatis 提供两种参数占位符，二者在底层实现、安全性上有本质区别，是使用中最容易出错的地方。

| 对比项 | `#{}` | `${}` |
| -- | -- | -- |
| 底层实现 | 生成 `PreparedStatement` 的 `?` 占位符，通过 `PreparedStatement.setXxx()` 赋值 | 直接做字符串拼接替换，不经过预编译 |
| 类型处理 | 由 TypeHandler 自动完成类型转换与转义 | 原样拼接，不处理类型与转义 |
| SQL 注入 | 安全，可防 SQL 注入 | 有 SQL 注入风险，不应对用户输入使用 |
| 适用场景 | 绝大多数参数值（WHERE 条件、插入/更新值等） | 表名、列名、排序字段等 SQL 结构部分 |
| 附加属性 | 支持 `javaType`、`jdbcType`、`typeHandler` 等 | 不支持 |

### 正例：使用 `#{}`

```xml
<select id="selectByUsername" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE username = #{username}
</select>
```

生成的 JDBC 代码为预处理语句 `SELECT ... FROM t_user WHERE username = ?`，参数由 `setString` 安全绑定。

### 反例：对用户输入使用 `${}`

```xml
<!-- 危险：直接拼接用户输入 -->
<select id="selectByUsernameUnsafe" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE username = '${username}'
</select>
```

若调用方传入 `username = "' OR '1'='1"`，拼接后的 SQL 会变成：

```sql
SELECT id, username, password, email, age
FROM t_user
WHERE username = '' OR '1'='1'
```

条件被绕过，相当于查询出全表数据，这就是典型的 SQL 注入。

### `${}` 的正确用法：动态排序字段并做白名单校验

`${}` 只能用于无法用预编译参数表达的部分（如表名、列名、排序字段），且必须对取值做白名单校验。

```xml
<select id="selectAllOrderBy" parameterType="map" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    ORDER BY ${column} ${order}
</select>
```

对应的接口方法（`UserMapper`）：

```java
List<User> selectAllOrderBy(Map<String, Object> params);
```

```java
import com.example.entity.User;
import com.example.mapper.UserMapper;
import java.util.Arrays;
import java.util.List;
import java.util.Map;

public class OrderByService {

    // 允许的排序字段与方向白名单
    private static final List<String> ALLOWED_COLUMNS =
            Arrays.asList("id", "username", "age");
    private static final List<String> ALLOWED_ORDERS =
            Arrays.asList("ASC", "DESC");

    public List<User> queryOrderBy(UserMapper mapper, String column, String order) {
        // 白名单校验，非法值直接拒绝，避免 SQL 注入
        if (!ALLOWED_COLUMNS.contains(column)) {
            throw new IllegalArgumentException("非法的排序列：" + column);
        }
        String safeOrder = order.toUpperCase();
        if (!ALLOWED_ORDERS.contains(safeOrder)) {
            safeOrder = "ASC";
        }
        Map<String, Object> params = Map.of("column", column, "order", safeOrder);
        return mapper.selectAllOrderBy(params);
    }
}
```

> 结论：能用 `#{}` 的地方一律用 `#{}`；只有在拼接表名、列名、排序等 SQL 结构时才用 `${}`，并且一定要做白名单校验。

## insert、update、delete标签

`insert`、`update` 和 `delete` 元素用来映射 DML 语句，是 MyBatis 中最常用的元素之一，其配置和 `select` 非常接近。

### 常用属性

三者共有的属性：

| 属性 | 描述 |
| -- | -- |
| id | 命名空间中唯一的标识符，可以被用来引用这条语句 |
| parameterType | 将会传入这条语句的参数类的完全限定名或别名。这个属性是可选的，MyBatis 可以推断参数类型 |
| flushCache | 如果设置为 true，则任何时候只要语句被调用，都会导致本地缓存和二级缓存都被清空。insert、update、delete 默认值为 true |
| timeout | 驱动程序等待数据库返回请求结果的等待秒数，超时则抛出异常。默认值为 unset（依赖驱动） |
| statementType | 值为 STATEMENT、PREPARED 或 CALLABLE，默认值为 PREPARED |
| databaseId | 如果配置了 databaseIdProvider，MyBatis 会加载匹配当前 databaseId 的语句 |

`insert`（`update`、`delete` 也支持 `useGeneratedKeys`、`keyProperty`、`keyColumn`，但通常只用于插入）额外的属性：

| 属性 | 描述 |
| -- | -- |
| useGeneratedKeys | 这会令 MyBatis 使用 JDBC 的 getGeneratedKeys 方法来获取由数据库内部生成的主键（比如 MySQL 和 SQL Server 这类数据库的自增字段），默认值为 false |
| keyProperty | 唯一标记一个属性，MyBatis 会通过 getGeneratedKeys 的返回值或者通过 insert 语句的 selectKey 子元素设置它的键值，默认为 unset。如果希望得到多个生成的列，也可以是逗号分隔的属性名称列表 |
| keyColumn | 通过生成的键值设置表中的列名，这个设置仅对某些数据库（像 PostgreSQL）是必须的，当主键列不是表中的第一列时需要设置。如果希望得到多个生成的列，也可以是逗号分隔的属性名称列表 |

### 返回值

`insert`、`update`、`delete` 语句的返回值是**受影响的行数**。Mapper 接口方法可以声明为 `int` 或 `long` 来接收该行数，也可以声明为 `void` 表示不关心返回值。

### 完整示例

映射文件 `UserMapper.xml`：

```xml
<mapper namespace="com.example.mapper.UserMapper">

    <!-- 插入：parameterType 可省略，MyBatis 会推断参数类型 -->
    <insert id="insertUser" parameterType="com.example.entity.User">
        INSERT INTO t_user (username, password, email, age)
        VALUES (#{username}, #{password}, #{email}, #{age})
    </insert>

    <!-- 更新 -->
    <update id="updateUser" parameterType="com.example.entity.User">
        UPDATE t_user
        SET username = #{username},
            password = #{password},
            email    = #{email},
            age      = #{age}
        WHERE id = #{id}
    </update>

    <!-- 删除 -->
    <delete id="deleteUserById" parameterType="int">
        DELETE FROM t_user WHERE id = #{id}
    </delete>

</mapper>
```

Mapper 接口 `UserMapper.java`：

```java
package com.example.mapper;

import com.example.entity.User;

public interface UserMapper {

    int insertUser(User user);

    int updateUser(User user);

    int deleteUserById(Integer id);
}
```

Java 调用：

```java
import com.example.entity.User;
import com.example.mapper.UserMapper;
import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import java.io.InputStream;

public class MyBatisDmlDemo {
    public static void main(String[] args) throws Exception {
        InputStream inputStream = Resources.getResourceAsStream("mybatis-config.xml");
        SqlSessionFactory sqlSessionFactory =
                new SqlSessionFactoryBuilder().build(inputStream);

        // openSession() 默认不自动提交，需要手动 commit()
        try (SqlSession session = sqlSessionFactory.openSession()) {
            UserMapper mapper = session.getMapper(UserMapper.class);

            User user = new User();
            user.setUsername("tom");
            user.setPassword("123456");
            user.setEmail("tom@example.com");
            user.setAge(20);

            // 插入：返回受影响的行数（此处为 1）
            int insertRows = mapper.insertUser(user);
            System.out.println("插入行数：" + insertRows);

            user.setAge(21);
            // 更新：返回受影响的行数
            int updateRows = mapper.updateUser(user);
            System.out.println("更新行数：" + updateRows);

            // 删除：返回受影响的行数
            int deleteRows = mapper.deleteUserById(user.getId());
            System.out.println("删除行数：" + deleteRows);

            session.commit();
        }
    }
}
```

### 主键回填

插入数据后，往往需要拿到数据库生成的（或自定义的）主键，MyBatis 提供了两种方式：`useGeneratedKeys` 与 `selectKey`。

#### MySQL 自增主键：useGeneratedKeys

适用于支持自增列的数据库（如 MySQL）。配置 `useGeneratedKeys="true"` 与 `keyProperty="id"` 后，插入完成后主键值会被写回传入的 Java 对象。

```xml
<mapper namespace="com.example.mapper.UserMapper">
    <insert id="insertUserWithId" parameterType="com.example.entity.User"
            useGeneratedKeys="true" keyProperty="id">
        INSERT INTO t_user (username, password, email, age)
        VALUES (#{username}, #{password}, #{email}, #{age})
    </insert>
</mapper>
```

```java
import com.example.entity.User;
import com.example.mapper.UserMapper;
import org.apache.ibatis.session.SqlSession;

public class InsertWithGeneratedKeyDemo {
    public static void main(String[] args) {
        // 假设 sqlSessionFactory 已构建
        try (SqlSession session = sqlSessionFactory.openSession()) {
            UserMapper mapper = session.getMapper(UserMapper.class);

            User user = new User();
            user.setUsername("jerry");
            user.setPassword("123456");
            user.setEmail("jerry@example.com");
            user.setAge(18);

            mapper.insertUserWithId(user);
            session.commit();

            // 插入后，数据库生成的 id 已被回填到对象中
            System.out.println("回填的主键 id = " + user.getId());
        }
    }
}
```

接口方法：

```java
int insertUserWithId(User user);
```

#### Oracle 序列：selectKey（order="BEFORE"）

对于不支持自增列的数据库（如 Oracle），可以在插入之前先查询序列值并设置到主键属性上。

```xml
<mapper namespace="com.example.mapper.UserMapper">
    <insert id="insertUserBySequence" parameterType="com.example.entity.User">
        <selectKey keyProperty="id" resultType="int" order="BEFORE">
            SELECT SEQ_T_USER.NEXTVAL AS id FROM dual
        </selectKey>
        INSERT INTO t_user (id, username, password, email, age)
        VALUES (#{id}, #{username}, #{password}, #{email}, #{age})
    </insert>
</mapper>
```

`order="BEFORE"` 表示先执行 `selectKey` 取出序列值并写入 `id` 属性，再执行插入语句，因此插入时 `#{id}` 已经是有值的。

#### MySQL UUID：selectKey 自定义主键

有些业务需要自定义主键（如 UUID），同样可以用 `selectKey` 实现。此时主键列为 `VARCHAR`，非自增。

```xml
<mapper namespace="com.example.mapper.UserMapper">
    <insert id="insertUserByUuid" parameterType="com.example.entity.User">
        <selectKey keyProperty="id" resultType="string" order="BEFORE">
            SELECT uuid()
        </selectKey>
        INSERT INTO t_user (id, username, password, email, age)
        VALUES (#{id}, #{username}, #{password}, #{email}, #{age})
    </insert>
</mapper>
```

## selectKey标签

`selectKey` 用来在 `insert` 或 `update` 语句中处理主键生成，它既可以作为 `insert` 的子元素使用，也可以独立使用。语法如下：

```xml
<selectKey
        keyProperty="id"
        keyColumn="id"
        resultType="int"
        order="BEFORE"
        statementType="PREPARED">
    SELECT SEQ_T_USER.NEXTVAL AS id FROM dual
</selectKey>
```

- keyProperty：selectKey 语句结果应该被设置的目标属性（一般会设置到 id 属性上）。如果希望得到多个生成的列，也可以是逗号分隔的属性名称列表
- keyColumn：匹配属性的返回结果集中的列名称。如果希望得到多个生成的列，也可以是逗号分隔的属性名称列表
- resultType：结果的类型。MyBatis 通常可以推算出来，但是为了更加确定，建议明确写出。MyBatis 允许任何简单类型用作主键的类型，包括字符串。如果希望作用于多个生成的列，则可以使用一个包含期望属性的 Object 或一个 Map
- order：可以被设置为 BEFORE 或 AFTER。如果设置为 BEFORE，那么它会首先选择主键，设置 keyProperty 然后执行插入语句。如果设置为 AFTER，那么先执行插入语句，然后是 selectKey 元素
- statementType：与前面相同，MyBatis 支持 STATEMENT、PREPARED 和 CALLABLE 语句的映射类型，分别代表 Statement、PreparedStatement 和 CallableStatement 类型

完整示例（Oracle 序列，`order="BEFORE"`）：

```xml
<insert id="insertUserBySequence" parameterType="com.example.entity.User">
    <selectKey keyProperty="id" resultType="int" order="BEFORE">
        SELECT SEQ_T_USER.NEXTVAL AS id FROM dual
    </selectKey>
    INSERT INTO t_user (id, username, password, email, age)
    VALUES (#{id}, #{username}, #{password}, #{email}, #{age})
</insert>
```

## 注解方式

除 XML 映射文件外，MyBatis 还支持用注解直接在 Mapper 接口上编写 SQL。注解与 XML 不应同时为同一个方法配置（会导致重复映射异常），二选一即可。

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.Delete;
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Options;
import org.apache.ibatis.annotations.Param;
import org.apache.ibatis.annotations.Select;
import org.apache.ibatis.annotations.SelectKey;
import org.apache.ibatis.annotations.Update;

import java.util.List;

public interface UserAnnotationMapper {

    // 查询
    @Select("SELECT id, username, password, email, age FROM t_user WHERE id = #{id}")
    User selectById(@Param("id") Integer id);

    // 查询全部
    @Select("SELECT id, username, password, email, age FROM t_user")
    List<User> selectAll();

    // 插入，useGeneratedKeys 回填自增主键
    @Insert("INSERT INTO t_user (username, password, email, age) " +
            "VALUES (#{username}, #{password}, #{email}, #{age})")
    @Options(useGeneratedKeys = true, keyProperty = "id")
    int insert(User user);

    // 更新
    @Update("UPDATE t_user SET username = #{username}, password = #{password}, " +
            "email = #{email}, age = #{age} WHERE id = #{id}")
    int update(User user);

    // 删除
    @Delete("DELETE FROM t_user WHERE id = #{id}")
    int deleteById(@Param("id") Integer id);

    // 通过 selectKey + 序列回填主键（Oracle）
    @Insert("INSERT INTO t_user (id, username, password, email, age) " +
            "VALUES (#{id}, #{username}, #{password}, #{email}, #{age})")
    @SelectKey(statement = "SELECT SEQ_T_USER.NEXTVAL FROM dual",
            keyProperty = "id", resultType = int.class, before = true)
    int insertBySequence(User user);
}
```

### @Param

当方法有多个参数时，推荐用 `@Param` 为每个参数命名，SQL 中即可用该名字引用。

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.Param;

public interface UserMapper {

    User selectByUsernameAndPassword(@Param("username") String username,
                                     @Param("password") String password);
}
```

```xml
<select id="selectByUsernameAndPassword" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE username = #{username} AND password = #{password}
</select>
```

### @Options

@Options 注解的 `useGeneratedKeys` 和 `keyProperty` 属性让数据库产生 auto_increment（自增长）列的值，然后将生成的值设置到输入参数对象的属性中。

```java
@Insert("INSERT INTO t_user (username, password, email, age) " +
        "VALUES (#{username}, #{password}, #{email}, #{age})")
@Options(useGeneratedKeys = true, keyProperty = "id")
int insertUser(User user);
```

执行后 `user.getId()` 即为数据库回填的自增主键。

### @SelectKey

@SelectKey 注解的作用域是方法，效果与 `<selectKey>` 标签等同。

@SelectKey 注解用在已经被 @Insert 或 @InsertProvider 或 @Update 或 @UpdateProvider 注解了的方法上。若在未被上述四个注解标注的方法上使用 @SelectKey 注解则视为无效。

如果指定了 @SelectKey 注解，那么 MyBatis 就会忽略掉由 @Options 注解所设置的生成主键。

支持的属性：

- statement：填入将会被执行的 SQL 字符串数组
- keyProperty：填入将会被更新的参数对象的属性的值
- before：填入 true 或 false 以指明 SQL 语句应被在插入语句之前还是之后执行
- resultType：填入 keyProperty 的 Java 类型
- statementType：填入 STATEMENT、PREPARED 或 CALLABLE 中任一值，默认值是 PREPARED

```java
@Insert("INSERT INTO t_user (id, username, password, email, age) " +
        "VALUES (#{id}, #{username}, #{password}, #{email}, #{age})")
@SelectKey(statement = "SELECT SEQ_T_USER.NEXTVAL FROM dual",
        keyProperty = "id", resultType = int.class, before = true)
int insertUserBySequence(User user);
```

## sql标签

`sql` 元素可以被用来定义可重用的 SQL 代码段，可以包含在其他语句中。它可以被静态地（在加载参数时）参数化，不同的属性值通过包含的实例发生变化。

定义一个 sql：

```xml
<sql id="userColumns"> ${alias}.id, ${alias}.username, ${alias}.password </sql>
```

这个 SQL 片段可以被包含在其他语句中，例如：

```xml
<mapper namespace="com.example.mapper.UserMapper">

    <sql id="userColumns"> ${alias}.id, ${alias}.username, ${alias}.password </sql>

    <select id="selectUsers" resultType="map">
        SELECT
        <include refid="userColumns"><property name="alias" value="t1"/></include>
        FROM t_user t1
    </select>

</mapper>
```

生成的 SQL 为：

```sql
SELECT t1.id, t1.username, t1.password FROM t_user t1
```

属性值也可以用于被包含的语句里的 refid，从而选择不同的片段：

```xml
<sql id="sometable">
    ${prefix}Table
</sql>

<sql id="someinclude">
    FROM
    <include refid="${include_target}"/>
</sql>

<select id="select" resultType="map">
    SELECT field1, field2, field3
    <include refid="someinclude">
        <property name="prefix" value="t_user"/>
        <property name="include_target" value="sometable"/>
    </include>
</select>
```

上例中，`<include refid="someinclude">` 传入 `include_target=sometable`，于是 `someinclude` 会包含 `sometable`；同时传入 `prefix=t_user`，因此 `sometable` 展开为 `t_userTable`，最终生成：

```sql
SELECT field1, field2, field3 FROM t_userTable
```

## 参数映射

### 单一基本类型参数

原生的类型或简单数据类型（比如整型和字符串），因为没有相关属性，它会完全用参数值来替代。

```xml
<select id="selectUserById" parameterType="int" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE id = #{id}
</select>
```

此时 `#{}` 中的名字可以是任意占位符（如 `#{value}`、`#{id}` 均可），因为只有一个参数。

### 多个参数

当 Mapper 方法传入多个参数且未使用 `@Param` 时，MyBatis 3.4.1 及以上版本会默认按位置提供名字 `param1`、`param2`……也支持 `arg0`、`arg1`……引用。这种方式可读性差，推荐使用 `@Param` 命名。

```java
// 不推荐：依赖 param1/param2、arg0/arg1
User selectByUsernameAndPassword(String username, String password);
```

```xml
<select id="selectByUsernameAndPassword" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE username = #{param1} AND password = #{param2}
    <!-- 等价写法：username = #{arg0} AND password = #{arg1} -->
</select>
```

推荐使用 `@Param`：

```java
User selectByUsernameAndPassword(@Param("username") String username,
                                 @Param("password") String password);
```

```xml
<select id="selectByUsernameAndPassword" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE username = #{username} AND password = #{password}
</select>
```

### JavaBean 参数

如果传入一个复杂的对象（比如 `User`），`#{id}` 会查找参数对象 `User` 的 `id` 属性，`#{username}`、`#{password}` 也是一样，然后把它们的值传入预处理语句的参数中。

```xml
<insert id="insertUser" parameterType="com.example.entity.User">
    INSERT INTO t_user (username, password, email, age)
    VALUES (#{username}, #{password}, #{email}, #{age})
</insert>
```

```java
int insertUser(User user);
```

### Map 参数

当参数为 `Map` 时，`#{}` 中的名字对应 Map 的 key。

```java
import java.util.Map;

List<User> selectByMap(Map<String, Object> params);
```

```xml
<select id="selectByMap" parameterType="map" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE username = #{username} AND age = #{age}
</select>
```

```java
Map<String, Object> params = new HashMap<>();
params.put("username", "tom");
params.put("age", 20);
List<User> users = mapper.selectByMap(params);
```

### 集合 / 数组参数（配合 foreach）

当参数是 `List` 或数组时，通常配合 `foreach` 标签使用（关于 `foreach` 的完整说明见「动态 sql」一节）。

推荐用 `@Param` 显式命名集合，再在 `foreach` 的 `collection` 属性中引用：

```java
import java.util.List;
import org.apache.ibatis.annotations.Param;

List<User> selectByIds(@Param("ids") List<Integer> ids);
```

```xml
<select id="selectByIds" resultType="com.example.entity.User">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE id IN
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
</select>
```

生成的 SQL 为：

```sql
SELECT id, username, password, email, age FROM t_user WHERE id IN ( ? , ? , ? )
```

### 内置名字

除业务参数名外，MyBatis 还提供一些内置名字可直接在 SQL 中引用：

- `_parameter`：代表传入的整个参数对象。当只传入一个参数时，`_parameter` 即为该参数；结合 `bind` 等标签时常用（见「动态 sql」）
- `_databaseId`：当前 databaseId 的值
- `param1`、`param2`……：多参数时按位置编号的别名
- `arg0`、`arg1`……：多参数时按位置编号的别名

## resultType 与 resultMap

- `resultType`：适用于列名与属性名能对应（自动映射）的简单场景。**当返回值为集合类型（如 `List<User>`）时，`resultType` 应写集合元素类型 `User`，而不是 `List<User>`。**
- `resultMap`：适用于复杂映射（列名与属性名不一致、嵌套对象/集合关联等）。
- 二者不能在同一个 `<select>` 中同时使用，只能二选一。

```xml
<!-- resultType：列名与属性名一致，自动映射 -->
<select id="selectAllUsers" resultType="com.example.entity.User">
    SELECT id, username, password, email, age FROM t_user
</select>
```

关于 `resultMap` 的完整用法（`id`/`result`、`association`、`collection`、嵌套查询与嵌套结果映射等），请参考 [mybatis映射](./mybatis-mapper.md)。
