# mybatis映射

从本质上来说，MyBatis 就是一个映射器，它分为两部分映射：SQL 语句映射和查询结果的映射。本文聚焦**查询结果的映射**，即如何把 JDBC `ResultSet` 中的列映射到 Java 对象的属性（或字段）上。

映射方式主要分为两类：

- **自动映射**：列名与属性名一致（或开启驼峰映射后一致）时，MyBatis 自动完成映射。
- **显式映射（resultMap）**：当列名与属性名不一致，或需要映射嵌套对象（关联）与集合时，使用 `resultMap` 精确描述映射关系。

> 本文所有示例统一使用如下领域模型，便于对照阅读：
>
> - 实体类 `com.example.entity.User`（字段：`Integer id; String username; String password; String email; Integer age`）
> - 关联实体 `com.example.entity.Blog`、`com.example.entity.Post`、`com.example.entity.Author`、`com.example.entity.Tag`
> - 数据表 `t_user`、`t_blog`、`t_post`、`t_author`、`t_tag`、`t_post_tag` 等
> - Mapper 接口形如 `com.example.mapper.UserMapper`，映射文件 `UserMapper.xml`（`namespace` 与接口全限定名一致）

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
}
```

本文会用到的主要关联实体（均省略 getter/setter）：

```java
package com.example.entity;

import java.util.List;

public class Blog {
    private Integer id;
    private String title;
    private Author author;      // 多对一/一对一：博客的作者
    private List<Post> posts;   // 一对多：博客下的文章
}
```

```java
package com.example.entity;

import java.util.List;

public class Post {
    private Integer id;
    private Integer blogId;
    private String subject;
    private String body;
    private List<Tag> tags;     // 多对多：文章所属的标签
}
```

```java
package com.example.entity;

public class Author {
    private Integer id;
    private String username;
    private String password;
    private String email;
    private String bio;
}
```

```java
package com.example.entity;

public class Tag {
    private Integer id;
    private String name;
}
```

建表语句（MySQL）：

```sql
CREATE TABLE t_user (
    id         INT PRIMARY KEY AUTO_INCREMENT,
    username   VARCHAR(32),
    password   VARCHAR(32),
    email      VARCHAR(64),
    age        INT,
    -- 以下三列仅用于「鉴别器」示例（单表继承）：user_type 为鉴别列，permission/level 为子类属性
    user_type  INT,
    permission VARCHAR(64),
    level      INT
);

CREATE TABLE t_author (
    id       INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(32),
    password VARCHAR(32),
    email    VARCHAR(64),
    bio      VARCHAR(255)
);

CREATE TABLE t_blog (
    id        INT PRIMARY KEY AUTO_INCREMENT,
    title     VARCHAR(128),
    author_id INT,
    FOREIGN KEY (author_id) REFERENCES t_author (id)
);

CREATE TABLE t_post (
    id      INT PRIMARY KEY AUTO_INCREMENT,
    blog_id INT,
    subject VARCHAR(128),
    body    TEXT,
    FOREIGN KEY (blog_id) REFERENCES t_blog (id)
);

CREATE TABLE t_tag (
    id   INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(32)
);

CREATE TABLE t_post_tag (
    post_id INT,
    tag_id  INT,
    PRIMARY KEY (post_id, tag_id),
    FOREIGN KEY (post_id) REFERENCES t_post (id),
    FOREIGN KEY (tag_id) REFERENCES t_tag (id)
);
```

## 简单字段映射

`resultMap` 元素是 MyBatis 中最重要最强大的元素，它能让我们从 JDBC `ResultSet` 的数据提取代码中解放出来。对于简单的映射语句，其实并不需要显式指定 `resultMap`。

下面的语句只是简单地将所有的列映射到 `HashMap` 的键上，这由 `resultType` 属性指定（注意 `resultType="map"` 时列名即键名）：

```xml
<select id="selectUsers" resultType="map">
    select id, username, password, email, age
    from t_user
    where id = #{id}
</select>
```

虽然在大部分情况下都够用，但是 `HashMap` 并不是一个很好的领域模型。我们的程序更可能会使用 JavaBean 或 POJO（Plain Old Java Objects，普通老式 Java 对象）作为领域模型：

```xml
<select id="selectUsers" resultType="com.example.entity.User">
    select id, username, password, email, age
    from t_user
    where id = #{id}
</select>
```

使用类型别名，就可以不用输入类的完全限定名称了：

```xml
<!-- mybatis-config.xml 中 -->
<typeAlias type="com.example.entity.User" alias="User"/>

<!-- SQL 映射 XML 中 -->
<select id="selectUsers" resultType="User">
    select id, username, password, email, age
    from t_user
    where id = #{id}
</select>
```

MyBatis 会在幕后自动创建一个 `resultMap`，再基于属性名来映射列到 JavaBean 的属性上。如果列名和属性名没有精确匹配，可以在 SELECT 语句中对列使用别名（这是一个基本的 SQL 特性）来匹配标签：

```xml
<select id="selectUsers" resultType="User">
    select
        user_id       as "id",
        user_name     as "username",
        user_password as "password",
        user_email    as "email",
        user_age      as "age"
    from t_user
    where user_id = #{id}
</select>
```

或者使用显式的 `resultMap` 形式：

```xml
<resultMap id="userResultMap" type="User">
    <id property="id" column="user_id"/>
    <result property="username" column="user_name"/>
    <result property="password" column="user_password"/>
    <result property="email" column="user_email"/>
    <result property="age" column="user_age"/>
</resultMap>

<select id="selectUsers" resultMap="userResultMap">
    select user_id, user_name, user_password, user_email, user_age
    from t_user
    where user_id = #{id}
</select>
```

## 自动映射

当自动映射查询结果时，MyBatis 会获取结果中返回的列名并在 Java 类中查找相同名字的属性（忽略大小写）。这意味着如果发现了 `ID` 列和 `id` 属性，MyBatis 会将列 `ID` 的值赋给 `id` 属性。

通常数据库列使用大写字母组成的单词命名，单词间用下划线分隔，而 Java 属性一般遵循驼峰命名法约定。为了在这两种命名方式之间启用自动映射，需要将 `mapUnderscoreToCamelCase` 设置为 `true`。

**自动映射与手动映射的先后顺序**：MyBatis 会**先进行自动映射，再应用显式（手动）映射**。对于每一个结果映射，在 `ResultSet` 中出现的列，如果没有被显式映射，就会被自动映射；已经被显式映射的列，自动映射阶段会跳过它。

在下面的例子中，`id` 和 `username` 列会被自动映射，`password` 列则根据 `resultMap` 的显式映射进行映射：

```xml
<select id="selectUsers" resultMap="userResultMap">
    select
        user_id       as "id",
        user_name     as "username",
        user_password
    from t_user
    where user_id = #{id}
</select>

<resultMap id="userResultMap" type="User">
    <result property="password" column="user_password"/>
</resultMap>
```

### autoMappingBehavior

自动映射的行为由全局设置 `autoMappingBehavior` 控制（在 `mybatis-config.xml` 的 `<settings>` 中配置）：

| 取值 | 行为 |
| -- | -- |
| `NONE` | 禁用自动映射，只使用显式定义的映射 |
| `PARTIAL`（默认） | 只自动映射**没有定义嵌套结果映射**的结果（即不会对嵌套结果映射内部的列做自动映射） |
| `FULL` | 自动映射任意复杂的结果集（包括嵌套结果映射内部的列） |

### mapUnderscoreToCamelCase

当设置为 `true` 时，开启驼峰命名自动映射，即经典数据库列名 `A_COLUMN` 会映射到 Java 属性名 `aColumn`，默认值为 `false`。

### autoMappingUnknownColumnBehavior

指定自动映射无法识别的列（即在结果集中出现、但没有任何属性与之匹配的列）时的行为：

| 取值 | 行为 |
| -- | -- |
| `NONE`（默认） | 不做任何操作 |
| `WARNING` | 输出提醒日志（`org.apache.ibatis.session.AutoMappingUnknownColumnBehavior` 的日志级别须设置为 `WARN`） |
| `FAILING` | 映射失败，抛出 `SqlSessionException` |

全局配置示例：

```xml
<settings>
    <setting name="autoMappingBehavior" value="PARTIAL"/>
    <setting name="mapUnderscoreToCamelCase" value="true"/>
    <setting name="autoMappingUnknownColumnBehavior" value="WARNING"/>
</settings>
```

## 复杂字段映射

### resultMap 元素

`resultMap` 用于描述复杂的结果映射。它既可以独立定义一个结果映射，也可以嵌套在其它映射中。

#### resultMap 属性

| 属性 | 描述 |
| -- | -- |
| `id` | 当前命名空间中的一个唯一标识，用于标识一个结果映射 |
| `type` | 类的完全限定名，或者一个类型别名 |
| `extends` | 继承自另一个 `resultMap`，用于复用其已定义的属性与子元素 |
| `autoMapping` | 为本结果映射开启或关闭自动映射，会覆盖全局的 `autoMappingBehavior`。默认值：未设置（unset） |

#### resultMap 子元素

`resultMap` 的子元素如下（DTD 要求按此顺序书写）：

1. `constructor`：用于在实例化类时，注入结果到构造方法中
   - `idArg`：ID 参数；标记出作为 ID 的结果可以帮助提高整体性能
   - `arg`：将被注入到构造方法的一个普通结果
2. `id`：一个 ID 结果；标记出作为 ID 的结果可以帮助提高整体性能
3. `result`：注入到字段或 JavaBean 属性的普通结果
4. `association`：一个复杂类型的关联；许多结果将包装成这种类型
   - 嵌套结果映射：关联本身可以是一个 `resultMap` 元素，或者从别处引用一个
5. `collection`：一个复杂类型的集合
   - 嵌套结果映射：集合本身可以是一个 `resultMap` 元素，或者从别处引用一个
6. `discriminator`：使用结果值来决定使用哪个 `resultMap`

#### id & result

这些是结果映射最基本的内容。`id` 和 `result` 元素都将一个 `ResultSet` 中的列的值映射到一个简单数据类型（`String`、`int`、`double`、`Date` 等）的属性或字段。

这两者之间的唯一不同是：`id` 元素表示的结果将是对象的标识属性，这会在比较对象实例时用到，并且在进行缓存和嵌套结果映射（也就是连接映射）时可以大幅提升性能。因此对于复杂映射，建议显式声明 `<id>`。

两者都支持以下属性：

| 属性 | 描述 |
| -- | -- |
| `property` | 映射到列结果的字段或属性。如果用来匹配的 JavaBean 存在给定名字的属性，那么它将会被使用；否则 MyBatis 会寻找给定名称的字段。无论哪种情形，都可以使用通常的点式分隔形式进行复杂属性导航，比如 `username`，或者 `address.street.number` |
| `column` | 数据库中的列名，或者是列的别名。一般情况下，这和传递给 `resultSet.getString(columnName)` 方法的参数一样 |
| `javaType` | 一个 Java 类的完全限定名，或一个类型别名。映射到 JavaBean 时 MyBatis 通常可以推断类型；如果映射到的是 `HashMap`，则应明确指定 `javaType` 以保证行为与期望一致 |
| `jdbcType` | JDBC 类型。只需要在可能执行插入、更新和删除且允许空值的列上指定。这是 JDBC 的要求而非 MyBatis 的要求 |
| `typeHandler` | 类型处理器。使用这个属性可以覆盖默认的类型处理器，值为类型处理器实现类的完全限定名，或者是类型别名 |

完整示例：

```xml
<resultMap id="userResultMap" type="com.example.entity.User">
    <id property="id" column="user_id"/>
    <result property="username" column="user_name"/>
    <result property="password" column="user_password"/>
    <result property="email" column="user_email"/>
    <result property="age" column="user_age"/>
</resultMap>

<select id="selectUserById" resultMap="userResultMap">
    select user_id, user_name, user_password, user_email, user_age
    from t_user
    where user_id = #{id}
</select>
```

#### 构造方法注入（constructor）

构造方法注入允许你在初始化时为类设置属性的值，而不用暴露出公有方法。

对于下面的构造方法：

```java
package com.example.entity;

public class User {

    private Integer id;
    private String username;
    private String password;
    private String email;
    private Integer age;

    public User(Integer id, String username, String password, String email, Integer age) {
        this.id = id;
        this.username = username;
        this.password = password;
        this.email = email;
        this.age = age;
    }

    // 省略 getter/setter
}
```

在 `resultMap` 中定义 `constructor` 元素：

```xml
<resultMap id="userConstructorMap" type="com.example.entity.User">
    <constructor>
        <idArg column="id"       javaType="int"    name="id"/>
        <arg   column="username" javaType="String" name="username"/>
        <arg   column="password" javaType="String" name="password"/>
        <arg   column="email"    javaType="String" name="email"/>
        <arg   column="age"      javaType="int"    name="age"/>
    </constructor>
</resultMap>

<select id="selectUserById" resultMap="userConstructorMap">
    select id, username, password, email, age
    from t_user
    where id = #{id}
</select>
```

`idArg` 与 `arg` 都支持以下属性：

| 属性 | 描述 |
| -- | -- |
| `name` | 构造方法参数的名称，用于按参数名匹配（见下方说明） |
| `column` | 数据库中的列名，或者是列的别名 |
| `javaType` | 一个 Java 类的完全限定名，或一个类型别名 |
| `jdbcType` | JDBC 类型 |
| `typeHandler` | 类型处理器 |

**按参数名匹配**：从 MyBatis 3.4.3 起，可以通过 `name` 属性按构造方法的**参数名**匹配结果，因此 `<idArg>`/`<arg>` 的书写顺序可以与构造方法签名的顺序不同。要启用该特性，项目必须采用 Java 8 编译并且加上 `-parameters` 编译选项（或在 Mapper 方法参数上使用 `@Param`）。在更早的版本中，`name` 属性不可用，只能使用 `javaType` 按**声明顺序**依次匹配构造方法参数，此时 `<idArg>`/`<arg>` 的顺序必须与构造方法签名严格一致。

#### association（关联）

`association` 元素处理「有一个类型（has-a）」的关系。比如，一个博客有一个作者。关联结果映射和其它类型的映射工作方式差不多，不同之处是：需要告诉 MyBatis 如何加载这个关联。MyBatis 有两种不同的方式加载关联：

1. **嵌套 Select 查询**：通过执行另外一个 SQL 映射语句来加载期望的复杂类型。
2. **嵌套结果映射**：使用嵌套的结果映射来处理连接结果的重复子集。

`association` 支持的属性：

| 属性 | 描述 |
| -- | -- |
| `property` | 映射到列结果的字段或属性 |
| `javaType` | 一个 Java 类的完全限定名，或一个类型别名。映射到 JavaBean 时 MyBatis 通常可以推断出来 |
| `jdbcType` | JDBC 类型 |
| `column` | 数据库中的列名，或者是列的别名。在嵌套 Select 中，其值会作为参数传递给目标 `select` 语句 |
| `select` | 用于加载关联对象的映射语句的 ID，它会从 `column` 属性指定的列中检索数据，作为参数传递给目标 `select` 语句 |
| `fetchType` | 可选的。有效值为 `lazy` 和 `eager`。指定后将覆盖全局配置 `lazyLoadingEnabled`，单独控制该关联的加载时机 |
| `resultMap` | 对另一个 `resultMap` 的引用，用于嵌套结果映射（与 `select` 二选一） |
| `columnPrefix` | 当连接多个表时，为映射到外部 `resultMap` 的列指定列名前缀，避免 `ResultSet` 中列名重复 |
| `notNullColumn` | 默认情况下，只有当至少一个被映射到属性的列不为空时才会创建子对象。可以通过指定必须非空的列（逗号分隔）来改变这一行为 |
| `foreignColumn` | 使用多结果集（multiple resultset）映射时，指定要与 `column` 关联的列（逗号分隔），用于标识关系的父与子 |
| `typeHandler` | 类型处理器 |

**方式一：嵌套 Select 查询**

```xml
<!-- AuthorMapper.xml -->
<mapper namespace="com.example.mapper.AuthorMapper">
    <select id="selectById" resultType="com.example.entity.Author">
        select id, username, password, email, bio
        from t_author
        where id = #{id}
    </select>
</mapper>
```

```xml
<!-- BlogMapper.xml -->
<mapper namespace="com.example.mapper.BlogMapper">
    <resultMap id="blogResultMap" type="com.example.entity.Blog">
        <id property="id" column="id"/>
        <result property="title" column="title"/>
        <association property="author"
                     column="author_id"
                     javaType="com.example.entity.Author"
                     select="com.example.mapper.AuthorMapper.selectById"/>
    </resultMap>

    <select id="selectById" resultMap="blogResultMap">
        select id, title, author_id
        from t_blog
        where id = #{id}
    </select>
</mapper>
```

上面有两个 select 查询语句：一个用来加载博客（`Blog`），另外一个用来加载作者（`Author`）。博客的结果映射描述了应该使用 `AuthorMapper.selectById` 语句加载它的 `author` 属性。其它所有属性将会被自动加载，只要它们的列名和属性名相匹配。

> **N+1 查询问题**：嵌套 Select 虽然简单，但在大型数据集或大型数据表上会出现 N+1 查询问题——先执行一个单独的 SQL 语句获取结果列表（就是「+1」），然后对列表返回的每条记录，再执行一个 select 语句来为每条记录加载详细信息（就是「N」）。此时建议改用下面的嵌套结果映射，或开启延迟加载。

> 当需要向嵌套 `select` 传递多个参数时，`column` 可以使用 `{属性名=列名,...}` 的格式，例如 `column="{blogId=id,type=blog_type}"`，目标 `select` 中即可用 `#{blogId}`、`#{type}` 引用。

**方式二：嵌套结果映射（引用外部 resultMap）**

```xml
<!-- BlogMapper.xml -->
<mapper namespace="com.example.mapper.BlogMapper">
    <resultMap id="blogResultMap" type="com.example.entity.Blog">
        <id property="id" column="blog_id"/>
        <result property="title" column="blog_title"/>
        <association property="author"
                     javaType="com.example.entity.Author"
                     resultMap="authorResultMap"/>
    </resultMap>

    <resultMap id="authorResultMap" type="com.example.entity.Author">
        <id property="id" column="author_id"/>
        <result property="username" column="author_username"/>
        <result property="password" column="author_password"/>
        <result property="email" column="author_email"/>
        <result property="bio" column="author_bio"/>
    </resultMap>

    <select id="selectBlogWithAuthor" resultMap="blogResultMap">
        select
            b.id       as blog_id,
            b.title    as blog_title,
            a.id       as author_id,
            a.username as author_username,
            a.password as author_password,
            a.email    as author_email,
            a.bio      as author_bio
        from t_blog b
        left outer join t_author a on b.author_id = a.id
        where b.id = #{id}
    </select>
</mapper>
```

**方式三：嵌套结果映射（内联，不定义外部 resultMap）**

如果你不打算重用该映射，也可以直接将结果映射嵌套在 `association` 内：

```xml
<resultMap id="blogResultMap" type="com.example.entity.Blog">
    <id property="id" column="blog_id"/>
    <result property="title" column="blog_title"/>
    <association property="author" javaType="com.example.entity.Author">
        <id property="id" column="author_id"/>
        <result property="username" column="author_username"/>
        <result property="email" column="author_email"/>
        <result property="bio" column="author_bio"/>
    </association>
</resultMap>
```

#### collection（集合）

`collection` 元素处理「有一个集合（has-many）」的关系，用于把结果映射到一个 `List`（或其它集合）中。和 `association` 一样，既可以使用嵌套 Select 查询，也可以基于连接的嵌套结果映射。

`collection` 支持的属性：

| 属性 | 描述 |
| -- | -- |
| `property` | 映射到列结果的字段或属性（集合属性名） |
| `ofType` | 集合中元素的类型（Java 类的完全限定名，或一个类型别名） |
| `javaType` | 集合本身的类型（如 `java.util.ArrayList`），MyBatis 通常可以推断出来 |
| `jdbcType` | JDBC 类型 |
| `column` | 数据库中的列名，或者是列的别名。在嵌套 Select 中，其值会作为参数传递给目标 `select` 语句 |
| `select` | 用于加载集合元素的映射语句的 ID |
| `fetchType` | 可选的。有效值为 `lazy` 和 `eager`，指定后将覆盖全局配置 `lazyLoadingEnabled` |
| `resultMap` | 对另一个 `resultMap` 的引用，用于嵌套结果映射（与 `select` 二选一） |
| `columnPrefix` | 列名前缀，用于复用外部 `resultMap` 时避免列名冲突 |
| `notNullColumn` | 默认情况下，只有当至少一个被映射到属性的列不为空时才会创建子对象；可通过指定必须非空的列（逗号分隔）来改变这一行为 |
| `foreignColumn` | 使用多结果集（multiple resultset）映射时，指定要与 `column` 关联的列（逗号分隔），用于标识关系的父与子 |

**`ofType` 与 `javaType` 的区别**：`javaType` 描述的是**集合本身**的类型（例如 `java.util.ArrayList`），而 `ofType` 描述的是**集合中元素**的类型（例如 `com.example.entity.Post`）。因为集合类与集合存储的元素类型是两种不同的类型，所以需要用 `ofType` 把它们区分开来。

**方式一：嵌套 Select 查询**

```xml
<!-- BlogMapper.xml -->
<mapper namespace="com.example.mapper.BlogMapper">
    <resultMap id="blogWithPostsMap" type="com.example.entity.Blog">
        <id property="id" column="id"/>
        <result property="title" column="title"/>
        <collection property="posts"
                    javaType="java.util.ArrayList"
                    ofType="com.example.entity.Post"
                    column="id"
                    select="com.example.mapper.PostMapper.selectByBlogId"/>
    </resultMap>

    <select id="selectBlogWithPosts" resultMap="blogWithPostsMap">
        select id, title
        from t_blog
        where id = #{id}
    </select>
</mapper>
```

```xml
<!-- PostMapper.xml -->
<mapper namespace="com.example.mapper.PostMapper">
    <select id="selectByBlogId" resultType="com.example.entity.Post">
        select id, blog_id, subject, body
        from t_post
        where blog_id = #{id}
    </select>
</mapper>
```

**方式二：嵌套结果映射（内联）**

```xml
<!-- BlogMapper.xml -->
<mapper namespace="com.example.mapper.BlogMapper">
    <resultMap id="blogWithPostsMap" type="com.example.entity.Blog">
        <id property="id" column="blog_id"/>
        <result property="title" column="blog_title"/>
        <collection property="posts" ofType="com.example.entity.Post">
            <id property="id" column="post_id"/>
            <result property="subject" column="post_subject"/>
            <result property="body" column="post_body"/>
        </collection>
    </resultMap>

    <select id="selectBlogWithPosts" resultMap="blogWithPostsMap">
        select
            b.id      as blog_id,
            b.title   as blog_title,
            p.id      as post_id,
            p.subject as post_subject,
            p.body    as post_body
        from t_blog b
        left outer join t_post p on b.id = p.blog_id
        where b.id = #{id}
    </select>
</mapper>
```

**方式三：嵌套结果映射（复用外部 resultMap + columnPrefix）**

更详略、可重用的方式是把文章映射单独定义成一个 `resultMap`，再用 `columnPrefix` 复用：

```xml
<resultMap id="blogWithPostsMap" type="com.example.entity.Blog">
    <id property="id" column="blog_id"/>
    <result property="title" column="blog_title"/>
    <collection property="posts"
                ofType="com.example.entity.Post"
                resultMap="postResultMap"
                columnPrefix="post_"/>
</resultMap>

<resultMap id="postResultMap" type="com.example.entity.Post">
    <id property="id" column="id"/>
    <result property="subject" column="subject"/>
    <result property="body" column="body"/>
</resultMap>
```

上例中，连接查询结果的列使用 `post_` 前缀，MyBatis 会去掉该前缀后再套用 `postResultMap`。

#### 延迟加载

延迟加载（懒加载）指关联对象或集合在真正被访问时才发送 SQL 去加载，从而避免不必要的查询。

控制延迟加载的开关有两个层面：

- **映射级别**：`association` / `collection` 的 `fetchType` 属性，取值 `lazy`（延迟加载）或 `eager`（立即加载）。一旦指定，将覆盖该映射的全局设置。
- **全局级别**：`mybatis-config.xml` 中的 `settings`：

| 设置 | 说明 | 默认值 |
| -- | -- | -- |
| `lazyLoadingEnabled` | 全局开关，是否启用延迟加载 | `false` |
| `aggressiveLazyLoading` | 是否采用「积极」的延迟加载。为 `true` 时，调用对象的任意方法都会加载该对象的所有延迟加载属性；为 `false` 时，则按需加载每个属性 | `false`（3.4.1 起） |
| `lazyLoadTriggerMethods` | 触发加载的 Object 方法名，用逗号分隔，指定调用这些方法时会触发延迟加载 | `equals,clone,hashCode,toString` |

```xml
<settings>
    <!-- 全局开启延迟加载 -->
    <setting name="lazyLoadingEnabled" value="true"/>
    <!-- 按需加载每个属性，而不是加载整个对象的所有延迟属性 -->
    <setting name="aggressiveLazyLoading" value="false"/>
    <setting name="lazyLoadTriggerMethods" value="equals,clone,hashCode,toString"/>
</settings>
```

**配置建议**：

- 一对多（`collection`）关联的集合对象，通常设置为 `lazy`，避免在只需要主对象信息时浪费资源加载整个集合。
- 多对一（`association`）关联的对象，若几乎每次都会用到，可设置为 `eager` 以避免额外的延迟加载开销。
- 使用 `fetchType` 可以只为某个具体映射单独控制加载时机，优先级高于全局的 `lazyLoadingEnabled`。

#### discriminator（鉴别器）

一个数据库查询可能会返回多个不同的结果集（但总体上还是有一定的联系）。鉴别器（`discriminator`）元素就是被设计来应对这种情况的，另外也能处理其它情况，例如类的继承层次结构。鉴别器的概念很好理解——它很像 Java 语言中的 `switch` 语句。

`discriminator` 支持的属性：

| 属性 | 描述 |
| -- | -- |
| `column` | 指定 MyBatis 查找比较值的地方（鉴别的依据列） |
| `javaType` | 用来确保使用正确的相等测试（虽然很多情况下字符串的相等测试都可以工作） |
| `jdbcType` | JDBC 类型 |
| `typeHandler` | 类型处理器 |

`discriminator` 的子元素是 `case`：

| 属性 | 描述 |
| -- | -- |
| `value` | 匹配值，当 `column` 列的值等于该值时使用这个 `case` |
| `resultMap` | 引用一个外部 `resultMap`（与 `resultType` 二选一） |
| `resultType` | 直接指定结果类型（与 `resultMap` 二选一），此时可在 `case` 内联结果映射 |

完整示例（按 `user_type` 列的取值映射到不同的子类）：

```java
package com.example.entity;

// 子类 Admin、Member 继承自 User，各自多一个属性
public class Admin extends User {
    private String permission;   // 省略 getter/setter
}
```

```java
package com.example.entity;

public class Member extends User {
    private Integer level;       // 省略 getter/setter
}
```

```xml
<resultMap id="userResultMap" type="com.example.entity.User">
    <id property="id" column="id"/>
    <result property="username" column="username"/>
    <result property="password" column="password"/>
    <result property="email" column="email"/>
    <result property="age" column="age"/>
    <discriminator javaType="int" column="user_type">
        <case value="1" resultMap="adminResultMap"/>
        <case value="2" resultMap="memberResultMap"/>
    </discriminator>
</resultMap>

<resultMap id="adminResultMap" type="com.example.entity.Admin" extends="userResultMap">
    <result property="permission" column="permission"/>
</resultMap>

<resultMap id="memberResultMap" type="com.example.entity.Member" extends="userResultMap">
    <result property="level" column="level"/>
</resultMap>

<select id="selectUserById" resultMap="userResultMap">
    select id, username, password, email, age, user_type, permission, level
    from t_user
    where id = #{id}
</select>
```

在这个示例中，MyBatis 会从结果集中取出每条记录，然后比较它的 `user_type` 值：

- 如果匹配某个 `case`，就会使用该 `case` 指定的结果映射；这个过程是互斥的，其它结果映射将被忽略（除非它们是扩展的）。
- 如果不能匹配任何一个 `case`，MyBatis 就只会使用鉴别器块外定义的结果映射。

> 注意：`case` 引用的子 `resultMap` 通常通过 `extends` 继承父映射，这样才既能映射子类特有属性，又能复用父类属性。若不使用 `extends`，则 `case` 中被引用映射里没有定义的列将不会被映射。

#### resultMap 复用

MyBatis 提供了多种复用 `resultMap` 的方式：

- **通过 `extends` 继承**：一个 `resultMap` 可以继承另一个 `resultMap`，复用其属性定义。常见于鉴别器子映射，或对同一张表的不同查询结果做增量映射。

```xml
<resultMap id="baseUserMap" type="com.example.entity.User">
    <id property="id" column="id"/>
    <result property="username" column="username"/>
    <result property="password" column="password"/>
</resultMap>

<!-- 复用 baseUserMap，并追加 email、age 的映射 -->
<resultMap id="userDetailMap" type="com.example.entity.User" extends="baseUserMap">
    <result property="email" column="email"/>
    <result property="age" column="age"/>
</resultMap>
```

- **通过 `association resultMap=...` 引用**：

```xml
<association property="author"
             javaType="com.example.entity.Author"
             resultMap="authorResultMap"/>
```

- **通过 `collection resultMap=...` 引用**（常配合 `columnPrefix`）：

```xml
<collection property="posts"
            ofType="com.example.entity.Post"
            resultMap="postResultMap"
            columnPrefix="post_"/>
```

## 一对一映射（XML 完整示例）

「一对一」指两张表的数据一一对应，例如一个博客（`t_blog`）对应一个作者（`t_author`），在 `t_blog` 中通过外键 `author_id` 关联 `t_author`。使用 `association` 完成映射，通过嵌套 Select 查询加载关联对象：

```xml
<!-- AuthorMapper.xml -->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.AuthorMapper">

    <!-- 根据 id 查询作者 -->
    <select id="selectById" resultType="com.example.entity.Author">
        select id, username, password, email, bio
        from t_author
        where id = #{id}
    </select>

</mapper>
```

```xml
<!-- BlogMapper.xml -->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.BlogMapper">

    <!-- 根据 id 查询博客，返回 resultMap -->
    <select id="selectById" parameterType="int" resultMap="blogResultMap">
        select id, title, author_id
        from t_blog
        where id = #{id}
    </select>

    <!-- 映射 Blog 对象的 resultMap -->
    <resultMap id="blogResultMap" type="com.example.entity.Blog">
        <id property="id" column="id"/>
        <result property="title" column="title"/>
        <!-- 一对一关联映射：association -->
        <association property="author"
                     column="author_id"
                     javaType="com.example.entity.Author"
                     select="com.example.mapper.AuthorMapper.selectById"
                     fetchType="eager"/>
    </resultMap>

</mapper>
```

`BlogMapper.xml` 中定义了一个 `<select>`，根据 id 查询博客信息。由于 `Blog` 类除了简单属性 `id`、`title` 之外，还有一个关联对象 `author`，所以返回的是名为 `blogResultMap` 的 `resultMap`。其中 `association` 元素的 `select` 属性表示：使用 `column` 属性的 `author_id` 值作为参数，执行 `AuthorMapper` 中定义的 `selectById` 语句，查询对应的作者数据，并把查询结果封装到 `property` 表示的 `author` 对象中。

## 一对多映射（XML 完整示例）

「一对多」指一个对象对应多个对象，例如一个博客（`t_blog`）可以有多篇文章（`t_post`），而一篇文章只属于一个博客。外键 `blog_id` 放在「多」的一方（`t_post`）。使用 `collection` 完成映射：

```xml
<!-- BlogMapper.xml -->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.BlogMapper">

    <!-- 根据 id 查询博客（含文章集合），返回 resultMap -->
    <select id="selectBlogWithPosts" parameterType="int" resultMap="blogWithPostsMap">
        select id, title
        from t_blog
        where id = #{id}
    </select>

    <!-- 映射 Blog 对象的 resultMap -->
    <resultMap id="blogWithPostsMap" type="com.example.entity.Blog">
        <id property="id" column="id"/>
        <result property="title" column="title"/>
        <!-- 一对多关联映射：collection，fetchType="lazy" 表示懒加载 -->
        <collection property="posts"
                    javaType="java.util.ArrayList"
                    ofType="com.example.entity.Post"
                    column="id"
                    select="com.example.mapper.PostMapper.selectByBlogId"
                    fetchType="lazy"/>
    </resultMap>

</mapper>
```

```xml
<!-- PostMapper.xml -->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.PostMapper">

    <!-- 根据博客 id 查询该博客的所有文章 -->
    <select id="selectByBlogId" resultType="com.example.entity.Post">
        select id, blog_id, subject, body
        from t_post
        where blog_id = #{id}
    </select>

</mapper>
```

`BlogMapper.xml` 中定义了一个 `<select>`，根据 id 查询博客信息。由于 `Blog` 类除了简单属性 `id`、`title` 之外，还有一个关联集合 `posts`，所以返回的是名为 `blogWithPostsMap` 的 `resultMap`。由于 `posts` 是一个 `List` 集合，因此使用 `collection` 元素映射一对多关系：`select` 属性表示使用 `column` 属性的 `id` 值作为参数，执行 `PostMapper` 中定义的 `selectByBlogId`，查询该博客对应的所有文章，并封装到 `property` 表示的 `posts` 集合中。

`fetchType` 属性的取值为 `eager` 和 `lazy`：

- `eager`：立即加载，查询 `Blog` 时会立即执行 `selectByBlogId` 的 SQL，查询博客的所有文章。
- `lazy`：懒加载，不会立即发送 SQL，而是等到真正访问 `posts` 属性时才发送 SQL。

`fetchType` 主要为了性能考虑：如果查询博客时确定会访问其所有文章，应设为 `eager`；如果只查询博客信息、可能不会访问文章集合，应设为 `lazy`。**一对多所关联的集合对象，正常情况下都应被设置为 `lazy`。**

## 多对多映射（XML 完整示例）

「多对多」指双方互相持有多个对方，例如一篇文章（`t_post`）可以有多个标签（`t_tag`），一个标签也可以属于多篇文章。数据库中多对多关系通常借助一张中间表来维护，中间表 `t_post_tag` 的 `post_id` 引用 `t_post.id`，`tag_id` 引用 `t_tag.id`。多对多本质上可以拆成「一对多 + 多对一」，在映射层面同样使用 `collection`：

```xml
<!-- PostMapper.xml -->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.PostMapper">

    <!-- 根据 id 查询文章（含标签集合），返回 resultMap -->
    <select id="selectPostWithTags" parameterType="int" resultMap="postWithTagsMap">
        select id, subject, body
        from t_post
        where id = #{id}
    </select>

    <!-- 映射 Post 对象的 resultMap -->
    <resultMap id="postWithTagsMap" type="com.example.entity.Post">
        <id property="id" column="id"/>
        <result property="subject" column="subject"/>
        <result property="body" column="body"/>
        <!-- 多对多关联映射：collection -->
        <collection property="tags"
                    javaType="java.util.ArrayList"
                    ofType="com.example.entity.Tag"
                    column="id"
                    select="com.example.mapper.TagMapper.selectByPostId"
                    fetchType="lazy"/>
    </resultMap>

</mapper>
```

```xml
<!-- TagMapper.xml -->
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.TagMapper">

    <!-- 通过中间表查询某篇文章的所有标签 -->
    <select id="selectByPostId" resultType="com.example.entity.Tag">
        select t.id, t.name
        from t_tag t
        inner join t_post_tag pt on t.id = pt.tag_id
        where pt.post_id = #{id}
    </select>

</mapper>
```

`PostMapper.xml` 中定义了一个 `<select>`，根据 id 查询文章信息。由于 `Post` 类除了简单属性 `id`、`subject`、`body` 之外，还有一个关联集合 `tags`，所以返回的是名为 `postWithTagsMap` 的 `resultMap`。由于 `tags` 是一个 `List` 集合，因此使用 `collection` 元素映射：`select` 属性表示使用 `column` 属性的 `id` 值作为参数，执行 `TagMapper` 中定义的 `selectByPostId`（通过中间表 `t_post_tag` 关联查询），把查出的标签封装到 `property` 表示的 `tags` 集合中。多对多关联的集合同样建议使用 `lazy` 懒加载。

## 注解映射

除 XML 映射文件外，MyBatis 还支持用注解直接在 Mapper 接口上编写映射。注解映射的常用注解有：

- `@Results`：一组结果映射，等价于 `<resultMap>`。其 `id` 属性可以为该结果映射命名，命名后即可被其它方法通过 `@ResultMap` 复用；`value` 是 `@Result` 数组。
- `@Result`：单个结果映射，等价于 `<id>` / `<result>`。常用属性：`id`（是否为标识列）、`column`、`property`、`javaType`、`jdbcType`、`typeHandler`，以及用于关联的 `one` 和 `many`。
- `@One`：一对一/多对一关联，等价于 `<association>`。常用属性：`select`（嵌套查询的语句 ID）、`fetchType`。
- `@Many`：一对多/多对多关联，等价于 `<collection>`。常用属性：`select`、`fetchType`。
- `@ResultMap`：引用一个已命名的 `@Results`（或 XML 中定义的 `resultMap`），等价于 `<select resultMap="...">`。

### @Results 命名与 @ResultMap 复用

给 `@Results` 指定 `id` 后，其它方法可以用 `@ResultMap` 复用同一份映射定义（`@ResultMap` 也可以引用 XML 中 `namespace.id` 形式的 `resultMap`）：

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.Result;
import org.apache.ibatis.annotations.ResultMap;
import org.apache.ibatis.annotations.Results;
import org.apache.ibatis.annotations.Select;

import java.util.List;

public interface UserMapper {

    @Select("SELECT id, username, password, email, age FROM t_user WHERE id = #{id}")
    @Results(id = "userResultMap", value = {
            @Result(column = "id", property = "id", id = true),
            @Result(column = "username", property = "username"),
            @Result(column = "password", property = "password"),
            @Result(column = "email", property = "email"),
            @Result(column = "age", property = "age")
    })
    User selectById(Integer id);

    // 复用上面 id = "userResultMap" 的 @Results 定义
    @Select("SELECT id, username, password, email, age FROM t_user")
    @ResultMap("userResultMap")
    List<User> selectAll();
}
```

### 一对一注解

以「博客 → 作者」为例，`@One` 的 `select` 指向加载关联对象的语句，`column` 指定传给该语句的参数列：

```java
package com.example.mapper;

import com.example.entity.Author;
import org.apache.ibatis.annotations.Select;

public interface AuthorMapper {

    @Select("SELECT id, username, password, email, bio FROM t_author WHERE id = #{id}")
    Author selectById(Integer id);
}
```

```java
package com.example.mapper;

import com.example.entity.Blog;
import org.apache.ibatis.annotations.One;
import org.apache.ibatis.annotations.Result;
import org.apache.ibatis.annotations.Results;
import org.apache.ibatis.annotations.Select;
import org.apache.ibatis.mapping.FetchType;

public interface BlogMapper {

    @Select("SELECT id, title, author_id FROM t_blog WHERE id = #{id}")
    @Results(id = "blogResultMap", value = {
            @Result(column = "id", property = "id", id = true),
            @Result(column = "title", property = "title"),
            @Result(column = "author_id", property = "author",
                    one = @One(select = "com.example.mapper.AuthorMapper.selectById",
                            fetchType = FetchType.EAGER))
    })
    Blog selectById(Integer id);
}
```

### 一对多注解

以「博客 → 文章集合」为例，`@Many` 的 `select` 指向加载集合元素的语句：

```java
package com.example.mapper;

import com.example.entity.Post;
import org.apache.ibatis.annotations.Select;

import java.util.List;

public interface PostMapper {

    // 根据博客 id 查询该博客的所有文章
    @Select("SELECT id, blog_id, subject, body FROM t_post WHERE blog_id = #{id}")
    List<Post> selectByBlogId(Integer blogId);
}
```

```java
package com.example.mapper;

import com.example.entity.Blog;
import org.apache.ibatis.annotations.Many;
import org.apache.ibatis.annotations.Result;
import org.apache.ibatis.annotations.Results;
import org.apache.ibatis.annotations.Select;
import org.apache.ibatis.mapping.FetchType;

public interface BlogMapper {

    @Select("SELECT id, title FROM t_blog WHERE id = #{id}")
    @Results(id = "blogWithPostsMap", value = {
            @Result(column = "id", property = "id", id = true),
            @Result(column = "title", property = "title"),
            @Result(column = "id", property = "posts",
                    many = @Many(select = "com.example.mapper.PostMapper.selectByBlogId",
                            fetchType = FetchType.LAZY))
    })
    Blog selectBlogWithPosts(Integer id);
}
```

### 多对多注解

以「文章 ↔ 标签」为例，多对多同样用 `@Many` 映射集合，`select` 指向通过中间表查询的语句：

```java
package com.example.mapper;

import com.example.entity.Tag;
import org.apache.ibatis.annotations.Select;

import java.util.List;

public interface TagMapper {

    // 通过中间表 t_post_tag 查询某篇文章的所有标签
    @Select("SELECT t.id, t.name FROM t_tag t " +
            "INNER JOIN t_post_tag pt ON t.id = pt.tag_id " +
            "WHERE pt.post_id = #{id}")
    List<Tag> selectByPostId(Integer postId);
}
```

```java
package com.example.mapper;

import com.example.entity.Post;
import org.apache.ibatis.annotations.Many;
import org.apache.ibatis.annotations.Result;
import org.apache.ibatis.annotations.Results;
import org.apache.ibatis.annotations.Select;
import org.apache.ibatis.mapping.FetchType;

public interface PostMapper {

    @Select("SELECT id, subject, body FROM t_post WHERE id = #{id}")
    @Results(id = "postWithTagsMap", value = {
            @Result(column = "id", property = "id", id = true),
            @Result(column = "subject", property = "subject"),
            @Result(column = "body", property = "body"),
            @Result(column = "id", property = "tags",
                    many = @Many(select = "com.example.mapper.TagMapper.selectByPostId",
                            fetchType = FetchType.LAZY))
    })
    Post selectWithTags(Integer id);
}
```

> 注解与 XML 不应同时为同一个方法配置映射（会导致重复映射异常），二选一即可。关于 `@Select`、`@Insert`、`@Update`、`@Delete` 等基本语句注解，可参考 [sql映射](./mapper.md)。

## 缓存（简述）

映射结果会被 MyBatis 的一、二级缓存缓存，因此 `<id>` 元素标识的对象标识在二级缓存和嵌套结果映射中尤为重要。

- `<cache>`：开启当前 namespace 的二级缓存。
- `<cache-ref namespace="..."/>`：引用另一个 namespace 的缓存，使两个 namespace 共享同一份缓存。

```xml
<mapper namespace="com.example.mapper.UserMapper">

    <!-- 开启本 namespace 的二级缓存 -->
    <cache eviction="LRU" flushInterval="60000" size="512" readOnly="false"/>

    <resultMap id="userResultMap" type="com.example.entity.User">
        <id property="id" column="user_id"/>
        <result property="username" column="user_name"/>
        <result property="password" column="user_password"/>
        <result property="email" column="user_email"/>
        <result property="age" column="user_age"/>
    </resultMap>

</mapper>
```

```xml
<!-- 复用其它 namespace 的缓存 -->
<cache-ref namespace="com.example.mapper.UserMapper"/>
```

> 关于一级缓存 / 二级缓存、`<cache>` / `<cache-ref>` 的完整属性、自定义缓存与分布式缓存等内容，请参阅 [缓存](./cache.md)。
