# mybatis概述

## 什么是 MyBatis

MyBatis 是一款优秀的持久层框架（半自动 ORM 框架），它支持自定义 SQL、存储过程以及高级映射。MyBatis 几乎消除了所有的 JDBC 代码以及手动设置参数和手动获取结果集的工作，开发者只需要关注 SQL 本身。

与全自动 ORM 框架不同，MyBatis 的核心思想是**把 SQL 语句与 Java 方法进行映射**：

- 开发者自己编写 SQL，放在 XML 映射文件或注解中；
- MyBatis 负责把 Java 方法的参数映射到 SQL 的占位符（入参映射）；
- MyBatis 负责把查询结果映射成 Java 对象（结果映射）。

因此 MyBatis 保留了 SQL 的完全控制权，又屏蔽了 JDBC 的样板代码。常见的关键词如下：

- **SqlSession**：MyBatis 与数据库交互的核心会话对象；
- **Mapper**：Java 接口与 SQL 语句的桥梁，接口方法对应的 SQL 由 `namespace + id` 唯一定位；
- **映射文件（Mapper XML）**：存放 SQL 与结果映射规则。

## 与 JPA/Hibernate 的对比

MyBatis 属于**半自动 ORM**，JPA / Hibernate 属于**全自动 ORM**。二者的核心差异是"SQL 由谁生成"。

| 维度 | MyBatis（半自动） | JPA / Hibernate（全自动） |
| --- | --- | --- |
| SQL 控制 | 开发者手写 SQL，完全可控，可深度优化 | 框架根据实体自动生成 SQL，开发者一般不直接控制 |
| 学习成本 | 较低，会 SQL 即可上手 | 较高，需理解实体状态、缓存、懒加载、N+1 等概念 |
| 对象映射 | 需手写映射（或半自动） | 自动映射实体与表 |
| 数据库移植 | 换数据库时 SQL 可能要改 | 屏蔽方言，移植性更好 |
| 复杂查询 | 适合复杂 SQL、多表连接、报表统计 | 复杂 SQL 编写不如直接写 SQL 灵活 |
| 缓存 | 提供一级/二级缓存，需手动配置 | 提供更完善的一级/二级缓存与状态管理 |

优点与缺点：

- **MyBatis 优点**：SQL 与代码解耦、可控性强、便于优化、易与现有 SQL / DBA 体系结合；缺点是需要自己写 SQL 与映射，跨数据库移植成本较高。
- **JPA / Hibernate 优点**：开发效率高、面向对象、移植性好；缺点是 SQL 不透明，出现性能问题（如 N+1）时定位与优化较困难。

**何时选用**：

- 业务对 SQL 性能、复杂查询要求高，或团队 SQL 能力强、需要精细控制 SQL 时，优先选 **MyBatis**（这也是国内互联网项目的主流选择）；
- 以简单 CRUD 为主、追求开发效率、希望数据库无关时，可选 **JPA / Hibernate**。

## 核心组件与作用域

| 组件 | 作用 | 作用域 |
| --- | --- | --- |
| SqlSessionFactoryBuilder | 读取配置并构建 SqlSessionFactory | 方法级（一次性），构建完成即可丢弃 |
| SqlSessionFactory | 创建 SqlSession 的工厂，持有整个 MyBatis 配置 | 应用级单例，与整个应用生命周期一致 |
| SqlSession | 一次数据库会话，执行 SQL、获取 Mapper | 请求级/方法级；**线程不安全**，用后必须关闭 |
| Mapper 接口实例 | 由 SqlSession 生成的代理对象，调用即执行对应 SQL | 方法级/请求级，随 SqlSession 一起销毁 |

要点说明：

- **SqlSessionFactoryBuilder**：只在启动时用来构建 `SqlSessionFactory`，用完即弃，不要保存为成员变量。
- **SqlSessionFactory**：是重量级对象，一个应用只需一个实例（单例），通常做成静态或交给 Spring 容器管理。
- **SqlSession**：每个线程持有自己的 `SqlSession`，**绝不能跨线程共享**，使用完必须 `close()`；推荐用 try-with-resources。
- **Mapper 接口实例**：线程安全与否取决于其背后的 `SqlSession`，因此也属于方法级/请求级，不要缓存为全局变量。

> 与 Spring / Spring Boot 集成后，以上对象的创建、注入与生命周期都由容器统一管理，开发者只需注入 Mapper 接口即可。

## 执行流程

以"读取配置文件并执行一条查询"为例，MyBatis 的执行流程如下：

1. 通过 `Resources` 加载 `mybatis-config.xml`（全局配置文件），得到输入流；
2. `SqlSessionFactoryBuilder` 解析配置，构建出全局唯一的 `Configuration` 对象；
3. `SqlSessionFactoryBuilder` 基于 `Configuration` 构建 `SqlSessionFactory`；
4. 通过 `SqlSessionFactory.openSession()` 打开一个 `SqlSession`；
5. 调用 `sqlSession.getMapper(UserMapper.class)` 获得 Mapper 接口的代理对象；
6. 调用 Mapper 方法，代理对象根据 `namespace + 方法名` 找到对应的 `MappedStatement`；
7. `Executor`（执行器）负责执行该 `MappedStatement`，完成**参数映射**（Java 参数 → SQL 占位符）；
8. 将 JDBC 结果集通过**结果映射**（ResultSet → Java 对象）转换后返回；
9. 调用 `sqlSession.close()` 释放资源（若为写操作需先 `commit()`）。

## 快速入门（最小可运行示例）

下面示例统一使用如下领域模型：

- 实体类 `com.example.entity.User`（字段：`id`、`username`、`password`、`email`、`age`）；
- 数据表 `t_user`（列：`id`、`username`、`password`、`email`、`age`）；
- Mapper 接口 `com.example.mapper.UserMapper`；
- 映射文件 `UserMapper.xml`，其 `namespace` 为 `com.example.mapper.UserMapper`。

### 1. 引入依赖

在 Maven 项目的 `pom.xml` 中引入 MyBatis 与 MySQL 驱动：

```xml
<dependencies>
    <!-- MyBatis 核心 -->
    <dependency>
        <groupId>org.mybatis</groupId>
        <artifactId>mybatis</artifactId>
        <version>3.5.16</version>
    </dependency>

    <!-- MySQL 驱动（8.x 起坐标改为 com.mysql:mysql-connector-j） -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <version>8.0.33</version>
    </dependency>
</dependencies>
```

### 2. 核心配置文件 mybatis-config.xml

放在 `src/main/resources/mybatis-config.xml`：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <!-- 引入外部属性文件，便于替换数据源参数 -->
    <properties resource="db.properties"/>

    <!-- 为 com.example.entity 包下的类取别名，别名默认是类名首字母小写（User -> user） -->
    <typeAliases>
        <package name="com.example.entity"/>
    </typeAliases>

    <environments default="development">
        <environment id="development">
            <!-- 事务管理器：JDBC 直接使用 JDBC 的提交与回滚 -->
            <transactionManager type="JDBC"/>
            <!-- 数据源：POOLED 使用连接池 -->
            <dataSource type="POOLED">
                <property name="driver" value="${driver}"/>
                <property name="url" value="${url}"/>
                <property name="username" value="${username}"/>
                <property name="password" value="${password}"/>
            </dataSource>
        </environment>
    </environments>

    <!-- 注册映射文件 -->
    <mappers>
        <mapper resource="com/example/mapper/UserMapper.xml"/>
    </mappers>
</configuration>
```

同目录下新增 `db.properties`：

```properties
driver=com.mysql.cj.jdbc.Driver
url=jdbc:mysql://localhost:3306/mybatis_demo?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8
username=root
password=123456
```

### 3. 实体类 User

```java
package com.example.entity;

public class User {

    private Integer id;
    private String username;
    private String password;
    private String email;
    private Integer age;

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

    @Override
    public String toString() {
        return "User{" +
                "id=" + id +
                ", username='" + username + '\'' +
                ", password='" + password + '\'' +
                ", email='" + email + '\'' +
                ", age=" + age +
                '}';
    }
}
```

> 也可以使用 Lombok：在类上加 `@Data` 即可省略以上 getter/setter 与 `toString`。

### 4. UserMapper 接口

```java
package com.example.mapper;

import com.example.entity.User;

import java.util.List;

public interface UserMapper {

    /** 根据主键查询单个用户 */
    User selectById(Integer id);

    /** 查询全部用户 */
    List<User> selectAll();

    /** 新增用户，返回受影响行数 */
    int insert(User user);

    /** 更新用户，返回受影响行数 */
    int update(User user);

    /** 根据主键删除用户，返回受影响行数 */
    int delete(Integer id);
}
```

### 5. UserMapper.xml 映射文件

放在 `src/main/resources/com/example/mapper/UserMapper.xml`，注意 `namespace` 必须与 Mapper 接口的全限定名一致：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.UserMapper">

    <!-- 根据主键查询。resultType 使用别名 user（等价于 com.example.entity.User） -->
    <select id="selectById" parameterType="int" resultType="user">
        SELECT id, username, password, email, age
        FROM t_user
        WHERE id = #{id}
    </select>

    <!-- 查询全部 -->
    <select id="selectAll" resultType="user">
        SELECT id, username, password, email, age
        FROM t_user
    </select>

    <!-- 新增。useGeneratedKeys + keyProperty 用于回写自增主键到实体的 id -->
    <insert id="insert" parameterType="user" useGeneratedKeys="true" keyProperty="id">
        INSERT INTO t_user (username, password, email, age)
        VALUES (#{username}, #{password}, #{email}, #{age})
    </insert>

    <!-- 更新 -->
    <update id="update" parameterType="user">
        UPDATE t_user
        SET username = #{username},
            password = #{password},
            email    = #{email},
            age      = #{age}
        WHERE id = #{id}
    </update>

    <!-- 删除 -->
    <delete id="delete" parameterType="int">
        DELETE FROM t_user
        WHERE id = #{id}
    </delete>
</mapper>
```

### 6. 运行测试类

```java
package com.example;

import com.example.entity.User;
import com.example.mapper.UserMapper;
import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import java.io.InputStream;
import java.util.List;

public class MyBatisDemo {

    public static void main(String[] args) throws Exception {
        // 1. 读取全局配置文件
        String resource = "mybatis-config.xml";
        InputStream inputStream = Resources.getResourceAsStream(resource);

        // 2. 构建 SqlSessionFactory（应用级单例，这里仅演示）
        SqlSessionFactory sqlSessionFactory =
                new SqlSessionFactoryBuilder().build(inputStream);

        // 3. 打开 SqlSession，使用 try-with-resources 保证自动 close
        try (SqlSession session = sqlSessionFactory.openSession()) {
            // 4. 获取 Mapper 代理对象
            UserMapper userMapper = session.getMapper(UserMapper.class);

            // 5. 新增
            User user = new User();
            user.setUsername("tom");
            user.setPassword("123456");
            user.setEmail("tom@example.com");
            user.setAge(18);

            int insertRows = userMapper.insert(user);
            System.out.println("insert affected rows: " + insertRows); // insert affected rows: 1
            System.out.println("generated id: " + user.getId());       // generated id: 1

            // 6. 写操作需手动提交事务（openSession() 默认不自动提交）
            session.commit();

            // 7. 查询单条
            User dbUser = userMapper.selectById(user.getId());
            System.out.println(dbUser); // User{id=1, username='tom', password='123456', email='tom@example.com', age=18}

            // 8. 查询全部
            List<User> users = userMapper.selectAll();
            System.out.println("total: " + users.size()); // total: 1
        }
    }
}
```

> 若希望自动提交，可用 `sqlSessionFactory.openSession(true)`；生产环境通常交给 Spring 管理事务。

## 与 Spring Boot 集成

在实际项目中，几乎不会手写上面这套样板代码，而是通过 **mybatis-spring-boot-starter** 让 Spring Boot 自动完成配置。

### 1. 引入 starter 依赖

```xml
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
    <version>3.0.3</version>
</dependency>

<!-- 数据库驱动 -->
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.0.33</version>
</dependency>
```

### 2. application.yml 配置

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/mybatis_demo?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=utf8
    username: root
    password: 123456

mybatis:
  # Mapper XML 位置
  mapper-locations: classpath:mapper/*.xml
  # 类型别名包
  type-aliases-package: com.example.entity
  configuration:
    # 开启下划线列名到驼峰属性名的自动映射：t_user.user_name -> userName
    map-underscore-to-camel-case: true
```

### 3. 使用 @Mapper 或 @MapperScan

方式一：在 Mapper 接口上直接加 `@Mapper`。

方式二：在启动类上使用 `@MapperScan` 一次扫描整个包（推荐）。

```java
package com.example;

import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
@MapperScan("com.example.mapper")
public class MyBatisApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyBatisApplication.class, args);
    }
}
```

### 4. 注入并使用 Mapper

```java
package com.example.service;

import com.example.entity.User;
import com.example.mapper.UserMapper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    @Autowired
    private UserMapper userMapper;

    public User getById(Integer id) {
        return userMapper.selectById(id);
    }
}
```

说明：

- starter 会**自动配置 SqlSessionFactory** 和 **SqlSessionTemplate**，无需再手写 `mybatis-config.xml` 的 `environments`；
- `SqlSessionTemplate` 是线程安全的，Spring 会为每次调用管理 SqlSession 的获取与释放，开发者无需手动 `openSession()` / `close()`；
- 事务由 Spring 的 `@Transactional` 统一管理，也无需手动 `commit()`。
- 也可以使用 `SqlSessionFactory` / `SqlSessionTemplate` 组合，或使用 `SqlSessionDaoSupport` 等较低层的 API，但通常不需要。

## MyBatis 与 MyBatis-Plus

**MyBatis-Plus**（简称 MP）是在 MyBatis 基础上做的增强工具包，只做增强不做改变：它在保留 MyBatis 全部能力的同时，提供了通用 CRUD、条件构造器、分页插件、代码生成器等开箱即用的功能。
