# 缓存

## 概述

MyBatis 提供了两级缓存：

- **一级缓存**：也叫本地缓存（Local Cache），作用域为 `SqlSession`，默认开启，无法关闭（只能通过 `localCacheScope=STATEMENT` 使其等价于关闭）。
- **二级缓存**：也叫 namespace 级缓存，作用域为一个 namespace（通常对应一个 Mapper），需要显式开启。

一次查询的缓存查找顺序为：

```text
二级缓存 → 一级缓存 → 数据库
```

如果某一级缓存命中，则直接返回缓存中的结果，不再继续向下查找；如果都未命中，则查询数据库，并按照相同的顺序回填缓存。

> 缓存只针对查询语句（`select`）生效，`insert`、`update`、`delete` 会清空缓存。

## 一级缓存（本地缓存）

一级缓存是 MyBatis 内置的、作用域为 `SqlSession` 的缓存。同一个 `SqlSession` 中，相同的查询（相同的 `statement id`、参数、`RowBounds`、SQL 等）第二次执行时，会直接从一级缓存返回结果，不再向数据库发送 SQL。

### 作用域与 localCacheScope

一级缓存的默认行为由全局 `settings` 中的 `localCacheScope` 控制：

| 取值 | 行为 |
| --- | --- |
| `SESSION`（默认） | 一个 `SqlSession` 内执行的所有查询共享该缓存 |
| `STATEMENT` | 本地缓存仅作用于当前语句，每次语句执行完成后即清空，等价于关闭一级缓存 |

```xml
<settings>
  <!-- 开启二级缓存总开关（默认即为 true） -->
  <setting name="cacheEnabled" value="true"/>
  <!-- 一级缓存作用域：SESSION（默认）或 STATEMENT -->
  <setting name="localCacheScope" value="SESSION"/>
</settings>
```

### 清空时机

以下操作都会清空（或使其失效）一级缓存：

- 调用 `sqlSession.clearCache()`
- 执行 `insert`、`update`、`delete` 语句（这类语句默认 `flushCache=true`，会清空当前 `SqlSession` 的一级缓存）
- 事务提交（`commit`）或回滚（`rollback`）
- `SqlSession` 关闭（`close`）

### 示例

实体类 `com.example.entity.User`：

```java
package com.example.entity;

import java.io.Serializable;

public class User implements Serializable {

    private static final long serialVersionUID = 1L;

    private Integer id;
    private String username;
    private String password;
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

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }
}
```

Mapper 接口 `com.example.mapper.UserMapper`：

```java
package com.example.mapper;

import com.example.entity.User;

public interface UserMapper {

    User selectById(Integer id);

    int insert(User user);
}
```

表结构 `t_user`：

```sql
CREATE TABLE t_user (
    id       INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50),
    password VARCHAR(50),
    age      INT
);
```

一级缓存验证：

```java
import java.io.IOException;
import java.io.InputStream;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import com.example.entity.User;
import com.example.mapper.UserMapper;

public class LocalCacheDemo {

    public static void main(String[] args) throws IOException {
        String resource = "mybatis-config.xml";
        InputStream inputStream = Resources.getResourceAsStream(resource);
        SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);

        try (SqlSession session = sqlSessionFactory.openSession()) {
            UserMapper mapper = session.getMapper(UserMapper.class);

            // 第一次查询：未命中一级缓存，向数据库发送一条 SQL
            User user1 = mapper.selectById(1);
            // 第二次查询：命中一级缓存，不再向数据库发送 SQL
            User user2 = mapper.selectById(1);

            // true：两次查询返回的是同一个对象实例（缓存命中）
            System.out.println("两次查询是否为同一对象: " + (user1 == user2));

            // 清空一级缓存后再次查询：重新向数据库发送一条 SQL
            session.clearCache();
            User user3 = mapper.selectById(1);

            // false：clearCache 后缓存已失效，返回了新的对象实例
            System.out.println("clearCache 后是否为同一对象: " + (user1 == user3));
        }
    }
}
```

对应的日志输出（开启 SQL 日志后）可以看到只发送了两条相同的查询 SQL：

```text
==>  Preparing: SELECT id, username, password, age FROM t_user WHERE id = ?
==> Parameters: 1(Integer)
<==      Total: 1
两次查询是否为同一对象: true
==>  Preparing: SELECT id, username, password, age FROM t_user WHERE id = ?
==> Parameters: 1(Integer)
<==      Total: 1
clearCache 后是否为同一对象: false
```

## 二级缓存（namespace 级缓存）

二级缓存的作用域是一个 namespace。不同的 `SqlSession` 只要使用同一个 Mapper（同一个 namespace），就可以共享二级缓存。

### 开启前提

要使用二级缓存，需要同时满足以下条件：

- 全局 `settings` 中 `cacheEnabled=true`（默认即为 `true`）。
- 在 Mapper XML 中声明 `<cache/>` 或 `<cache-ref/>` 标签。
- 查询语句的 `useCache=true`（`select` 语句默认即为 `true`）。
- 被缓存的 POJO 需要实现 `java.io.Serializable` 接口。
- 二级缓存只在**事务提交后**才会真正写入；同一个 namespace 内才能命中。

### cache 元素属性

| 属性 | 说明 |
| --- | --- |
| `eviction` | 回收策略，可选 `LRU`（默认）、`FIFO`、`SOFT`、`WEAK` |
| `flushInterval` | 刷新间隔，单位毫秒，默认不主动刷新（仅在语句执行时刷新） |
| `size` | 最多缓存的对象个数，默认 `1024` |
| `readOnly` | `true` 时返回缓存中的同一实例，性能高但不安全；`false` 时返回副本（通过序列化），安全但性能略低，默认 `false` |
| `type` | 自定义缓存实现类的全限定名，可用于集成 Redis 等第三方缓存，默认为 `PERPETUAL` 的包装实现 |
| `blocking` | 是否使用阻塞式缓存，默认 `false` |

```xml
<cache
    eviction="LRU"
    flushInterval="60000"
    size="512"
    readOnly="false"/>
```

### cache-ref 与语句级粒度控制

如果两个 namespace 需要共享同一份缓存，可以使用 `<cache-ref>` 引用另一个 namespace 的缓存：

```xml
<cache-ref namespace="com.example.mapper.UserMapper"/>
```

还可以按语句粒度控制缓存行为：

- `<select useCache="false"/>`：该查询语句不使用二级缓存。
- `<insert flushCache="false"/>`：该写操作不清空一、二级缓存。

> `select` 的 `useCache` 默认为 `true`，`flushCache` 默认为 `false`；`insert`、`update`、`delete` 的 `flushCache` 默认为 `true`。

### 示例

UserMapper.xml 中声明 `<cache/>`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.UserMapper">

    <!-- 开启该 namespace 的二级缓存 -->
    <cache
        eviction="LRU"
        flushInterval="60000"
        size="512"
        readOnly="false"/>

    <select id="selectById" parameterType="int" resultType="com.example.entity.User" useCache="true">
        SELECT id, username, password, age FROM t_user WHERE id = #{id}
    </select>

    <insert id="insert" parameterType="com.example.entity.User" flushCache="true">
        INSERT INTO t_user (username, password, age) VALUES (#{username}, #{password}, #{age})
    </insert>

</mapper>
```

跨 SqlSession 命中二级缓存：

```java
import java.io.IOException;
import java.io.InputStream;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import com.example.entity.User;
import com.example.mapper.UserMapper;

public class SecondCacheDemo {

    public static void main(String[] args) throws IOException {
        String resource = "mybatis-config.xml";
        InputStream inputStream = Resources.getResourceAsStream(resource);
        SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);

        // session1：查询并提交，数据在提交后写入二级缓存
        SqlSession session1 = sqlSessionFactory.openSession();
        UserMapper mapper1 = session1.getMapper(UserMapper.class);
        User user1 = mapper1.selectById(1); // 未命中，查询数据库
        session1.commit();                  // 事务提交后，结果才写入二级缓存
        session1.close();

        // session2：再次查询，命中二级缓存
        SqlSession session2 = sqlSessionFactory.openSession();
        UserMapper mapper2 = session2.getMapper(UserMapper.class);
        User user2 = mapper2.selectById(1); // 命中二级缓存，不再查询数据库
        session2.close();

        // readOnly=false 时返回的是反序列化后的副本，因此地址不同
        System.out.println("二级缓存命中，两次查询对象是否相同: " + (user1 == user2));
    }
}
```

日志输出只看到一条 SQL：

```text
==>  Preparing: SELECT id, username, password, age FROM t_user WHERE id = ?
==> Parameters: 1(Integer)
<==      Total: 1
二级缓存命中，两次查询对象是否相同: false
```

> 注意：如果 `session1` 没有调用 `commit()`，其查询结果不会写入二级缓存，`session2` 仍会查询数据库。另外由于 `readOnly="false"`，`user2` 是缓存数据反序列化出的副本，因此 `user1 == user2` 为 `false`。

## 自定义与分布式缓存

要实现自定义缓存，只需实现 `org.apache.ibatis.cache.Cache` 接口，并通过 `<cache type="..."/>` 指定实现类。自定义实现类必须提供一个接收 `String id` 的构造方法。

```java
package com.example.cache;

import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.locks.ReadWriteLock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

import org.apache.ibatis.cache.Cache;

public class MyCustomCache implements Cache {

    private final String id;
    private final ConcurrentHashMap<Object, Object> cache = new ConcurrentHashMap<>();
    private final ReadWriteLock readWriteLock = new ReentrantReadWriteLock();

    public MyCustomCache(String id) {
        this.id = id;
    }

    @Override
    public String getId() {
        return id;
    }

    @Override
    public void putObject(Object key, Object value) {
        cache.put(key, value);
    }

    @Override
    public Object getObject(Object key) {
        return cache.get(key);
    }

    @Override
    public Object removeObject(Object key) {
        return cache.remove(key);
    }

    @Override
    public void clear() {
        cache.clear();
    }

    @Override
    public int getSize() {
        return cache.size();
    }

    @Override
    public ReadWriteLock getReadWriteLock() {
        return readWriteLock;
    }
}
```

在 Mapper XML 中引用：

```xml
<cache type="com.example.cache.MyCustomCache"/>
```

如果使用 Redis 等集中式缓存，可以引入现成的实现（例如 `mybatis-redis` 提供的 `RedisCache`），只需通过 `type` 指向对应实现类：

```xml
<!-- 需要引入 mybatis-redis 依赖并配置 redis.properties -->
<cache type="org.mybatis.caches.redis.RedisCache"/>
```

> 在多节点（集群）场景下，MyBatis 默认的二级缓存是**进程内**的，各节点之间不会同步，容易出现数据不一致。此时应使用 Redis 等集中式缓存作为二级缓存的 `type`，让所有节点共享同一份缓存。

## 注意事项与坑

- **多表关联时的脏读**：二级缓存以 namespace 为单位，一个 namespace 的写操作只会清空它自己的缓存。如果 `UserMapper` 的查询联查了其它表，而这些表由另一个 namespace 维护，那么其它 namespace 的写入不会自动清空 `UserMapper` 的缓存，可能读到过期数据。建议使用 `<cache-ref>` 让相关 namespace 共享缓存，或直接关闭二级缓存。
- **必须序列化**：使用二级缓存（尤其 `readOnly=false`）时，被缓存的实体必须实现 `Serializable`，否则序列化会失败。
- **事务回滚**：事务回滚会清空当前 namespace 的二级缓存，避免写入未提交的数据。
- **回填时机**：二级缓存只在事务**提交后**才真正写入，未提交前其它 `SqlSession` 无法命中。
- **环境/事务隔离**：同一个 namespace 中的缓存是共享的，不会因为环境或事务隔离级别不同而自动区分。
- **集群一致性**：单机进程内缓存无法跨节点同步，集群下应改用 Redis 等集中式缓存。

## 与 Spring 事务结合

在 Spring 中，`SqlSession` 的生命周期由 Spring 管理：同一个事务（同一个 `SqlSession`）内共享同一个一级缓存，因此一级缓存的作用范围可以理解为“当前 Spring 事务内”。

- 在没有开启事务时，每次 Mapper 调用可能对应不同的 `SqlSession`，一级缓存基本不生效。
- 事务提交/回滚后，Spring 会关闭对应的 `SqlSession`，一级缓存随之清空。
- 二级缓存不受此影响，仍然在 namespace 与事务提交的维度上生效。
