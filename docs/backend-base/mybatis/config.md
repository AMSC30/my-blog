# 文件配置

MyBatis 的核心配置文件（通常命名为 `mybatis-config.xml`）用于配置影响 MyBatis 全局行为的属性和设置。其顶层结构如下：

```xml
configuration
├── properties
├── settings
├── typeAliases
├── typeHandlers
├── objectFactory
├── plugins
├── environments
│   └── environment
│       ├── transactionManager
│       └── dataSource
├── databaseIdProvider
└── mappers
```

> 注意：以上元素**必须按顺序书写**（`properties` → `settings` → `typeAliases` → `typeHandlers` → `objectFactory` → `plugins` → `environments` → `databaseIdProvider` → `mappers`），否则解析时会报错。

## properties

`properties` 元素用于将配置外置并可动态替换，既可以在典型的 Java 属性文件（`.properties`）中配置，也可以在 `properties` 元素的子元素中设置。

```xml
<properties resource="org/mybatis/example/config.properties">
  <property name="username" value="dev_user"/>
  <property name="password" value="F2Fa3!33TYyg"/>
</properties>
```

属性也可以直接在 `SqlSessionFactoryBuilder.build()` 方法中传入：

```java
import java.io.Reader;
import java.util.Properties;
import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

public class Main {
    public static void main(String[] args) throws Exception {
        Properties props = new Properties();
        props.setProperty("driver", "com.mysql.cj.jdbc.Driver");

        String resource = "mybatis-config.xml";
        Reader reader = Resources.getResourceAsReader(resource);

        SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(reader, props);

        // ... 或者指定环境 ...

        SqlSessionFactory factory2 = new SqlSessionFactoryBuilder().build(reader, "development", props);
    }
}
```

设置好的属性可以在整个配置文件中用来替换需要动态配置的属性值，使用 `${属性名}` 占位符：

```xml
<dataSource type="POOLED">
  <property name="driver" value="${driver}"/>
  <property name="url" value="${url}"/>
  <property name="username" value="${username}"/>
  <property name="password" value="${password}"/>
</dataSource>
```

### 加载顺序与优先级

如果同一个属性在多个位置都出现，MyBatis 按以下顺序加载（**后加载的会覆盖先加载的同名属性**），优先级由低到高：

1. `properties` 元素**子元素**中定义的属性首先被读取；
2. 从 `properties` 元素的 `resource`（类路径）或 `url`（资源定位符）属性加载的外部文件属性第二被读取，并会覆盖已存在的同名属性；
3. 作为 `build()` 方法参数传入的属性最后读取，并会覆盖前面两类中出现的同名属性。

因此，**highest priority（最高优先级）**是作为方法参数传入的属性，其次是 `resource`/`url` 指定的外部文件，最后是 `properties` 子元素中标明的属性。

### 占位符默认值

从 MyBatis 3.4.2 开始，可以为占位符指定默认值。该特性默认关闭，需要通过一个特定属性开启：

```properties
# config.properties 或 properties 子元素
org.apache.ibatis.parsing.PropertyParser.enable-default-value=true
```

```xml
<properties resource="org/mybatis/example/config.properties">
  <!-- 启用默认值特性 -->
  <property name="org.apache.ibatis.parsing.PropertyParser.enable-default-value" value="true"/>
</properties>
```

开启后即可在配置中使用默认值：

```xml
<dataSource type="POOLED">
  <!-- 如果属性 'username' 没有被配置，'username' 的值将为 'ut_user' -->
  <property name="username" value="${username:ut_user}"/>
</dataSource>
```

> 默认值特性会与属性键中的 `:` 字符（如 `db:username`）或 SQL 中的 OGNL 三元运算符（如 `${tableName != null ? tableName : 'global_constants'}`）冲突。此时可通过 `org.apache.ibatis.parsing.PropertyParser.default-value-separator` 修改默认值分隔符：
>
> ```xml
> <property name="org.apache.ibatis.parsing.PropertyParser.default-value-separator" value="?:"/>
> <!-- 之后使用：${db:username?:ut_user} -->
> ```

## settings

`settings` 是 MyBatis 中极重要的调整项，用于修改运行时的行为。下表为官方 3.5.x 常用的完整设置表：

| 设置名 | 描述 | 有效值 | 默认值 |
|---|---|---|---|
| cacheEnabled | 全局性地开启或关闭所有映射器配置文件中已配置的任何缓存。 | true \| false | true |
| lazyLoadingEnabled | 全局性地开启或关闭延迟加载。开启后所有关联对象都会延迟加载，特定关联可通过其 `fetchType` 属性覆盖该设置。 | true \| false | false |
| aggressiveLazyLoading | 开启时，对任意方法的调用都会加载该对象的所有延迟加载属性；否则每个属性按需加载（参见 `lazyLoadTriggerMethods`）。 | true \| false | false（3.4.1 及之前为 true） |
| multipleResultSetsEnabled | 是否允许单个语句返回多个结果集（需要兼容的数据库驱动）。 | true \| false | true |
| useColumnLabel | 使用列标签（label）代替列名（name）。不同驱动表现不同，请参考驱动文档或分别测试。 | true \| false | true |
| useGeneratedKeys | 允许 JDBC 支持自动生成主键，需要数据库驱动支持。设为 true 时强制使用自动生成主键，尽管部分驱动不支持此特性但仍可正常工作（如 Derby）。 | true \| false | false |
| autoMappingBehavior | 指定 MyBatis 应如何自动映射列到字段/属性。`NONE` 关闭自动映射；`PARTIAL` 只自动映射没有定义嵌套结果映射的结果；`FULL` 会映射任意复杂的结果（含嵌套）。 | NONE \| PARTIAL \| FULL | PARTIAL |
| autoMappingUnknownColumnBehavior | 指定自动映射目标中检测到未知列（或未知属性类型）时的行为。`NONE`：不做任何处理；`WARNING`：输出警告日志（需将 `org.apache.ibatis.session.AutoMappingUnknownColumnBehavior` 日志级别设为 WARN）；`FAILING`：映射失败（抛出 `SqlSessionException`）。注意当 `autoMappingBehavior` 为 FULL 时可能出现误报。 | NONE \| WARNING \| FAILING | NONE |
| defaultExecutorType | 配置默认执行器。`SIMPLE` 什么都不做；`REUSE` 重用预处理语句；`BATCH` 重用语句并执行批量更新。 | SIMPLE \| REUSE \| BATCH | SIMPLE |
| defaultStatementTimeout | 设置数据库请求响应的超时时间（单位：秒）。 | 任意正整数 | 未设置（null） |
| defaultFetchSize | 为驱动程序设置获取结果集大小的提示值，可被单条语句的设置覆盖。 | 任意正整数 | 未设置（null） |
| defaultResultSetType | 当语句未单独设置时，指定默认的滚动策略。（新增于 3.5.2） | FORWARD_ONLY \| SCROLL_SENSITIVE \| SCROLL_INSENSITIVE \| DEFAULT | 未设置（null） |
| safeRowBoundsEnabled | 是否允许在嵌套语句中使用分页（RowBounds）。如果允许使用则设置为 false。 | true \| false | false |
| safeResultHandlerEnabled | 是否允许在嵌套语句中使用结果处理器（ResultHandler）。如果允许使用则设置为 false。 | true \| false | true |
| mapUnderscoreToCamelCase | 是否开启驼峰命名自动映射，即从经典数据库列名 `A_COLUMN` 映射到经典 Java 属性名 `aColumn`。 | true \| false | false |
| localCacheScope | MyBatis 利用本地缓存机制（Local Cache）防止循环引用和加速重复的嵌套查询。默认值 `SESSION` 会缓存一个会话中执行的所有查询；若为 `STATEMENT`，本地缓存仅用于语句执行，对同一 SqlSession 的不同查询将不会缓存。 | SESSION \| STATEMENT | SESSION |
| jdbcTypeForNull | 当没有为参数指定具体的 JDBC 类型时，空值使用的默认 JDBC 类型。某些驱动需要指定列的 JDBC 类型，多数情况直接用一般类型即可，如 NULL、VARCHAR 或 OTHER。 | JdbcType 常量，常用值：NULL、VARCHAR 或 OTHER | OTHER |
| lazyLoadTriggerMethods | 指定对象的哪些方法会触发一次延迟加载。 | 用逗号分隔的方法名列表 | equals,clone,hashCode,toString |
| defaultScriptingLanguage | 指定动态 SQL 生成时使用的默认脚本语言。 | 类型别名或全限定类名 | org.apache.ibatis.scripting.xmltags.XMLLanguageDriver |
| defaultEnumTypeHandler | 指定 Enum 默认使用的 TypeHandler。（新增于 3.4.5） | 类型别名或全限定类名 | org.apache.ibatis.type.EnumTypeHandler |
| callSettersOnNulls | 当从结果集取出的值为 null 时，是否调用 setter 方法或 Map 的 put 方法。当依赖 `Map.keySet()` 或依赖 null 值初始化时有用。注意原始类型（int、boolean 等）不会被设为 null。 | true \| false | false |
| returnInstanceForEmptyRow | 当返回行的所有列都是空时，MyBatis 默认返回 null。开启该设置后返回一个空实例。注意它也适用于嵌套的结果集（如集合或关联）。（新增于 3.4.2） | true \| false | false |
| logPrefix | 指定 MyBatis 增加到日志名称的前缀。 | 任何字符串 | 未设置 |
| logImpl | 指定 MyBatis 所用日志的具体实现，未指定时将按顺序自动查找。 | SLF4J \| LOG4J（3.5.9 起废弃） \| LOG4J2 \| JDK_LOGGING \| COMMONS_LOGGING \| STDOUT_LOGGING \| NO_LOGGING | 未设置 |
| proxyFactory | 指定 MyBatis 创建支持延迟加载对象时所用的代理工具。 | CGLIB（3.5.10 起废弃） \| JAVASSIST | JAVASSIST（MyBatis 3.3 及以上） |
| vfsImpl | 指定 VFS 实现。 | 用逗号分隔的全限定类名 | 未设置 |
| useActualParamName | 允许使用方法签名中的实际参数名作为语句参数名。使用该特性要求项目采用 Java 8 编译并加上 `-parameters` 选项。（新增于 3.4.1） | true \| false | true |
| configurationFactory | 指定提供 `Configuration` 实例的工厂类，返回的实例用于加载反序列化对象的延迟加载属性。该类必须有一个签名为 `static Configuration getConfiguration()` 的方法。（新增于 3.2.3） | 类型别名或全限定类名 | 未设置 |
| shrinkWhitespacesInSql | 删除 SQL 中多余的空格字符。注意这也会影响 SQL 中的字符串字面量。（新增于 3.5.5） | true \| false | false |
| defaultSqlProviderType | 指定持有 provider 方法的 SQL provider 类；当 SQL provider 注解（如 `@SelectProvider`）未指定 `type`（或 `value`）属性时会应用该类。（新增于 3.5.6） | 类型别名或全限定类名 | 未设置 |
| nullableOnForEach | 为 `foreach` 标签的 `nullable` 属性指定默认值。（新增于 3.5.9） | true \| false | false |
| argNameBasedConstructorAutoMapping | 应用构造器自动映射时，使用参数名（而非列顺序）去查找要映射的列。（新增于 3.5.10） | true \| false | false |

完整设置项示例：

```xml
<settings>
  <setting name="cacheEnabled" value="true"/>
  <setting name="lazyLoadingEnabled" value="true"/>
  <setting name="aggressiveLazyLoading" value="true"/>
  <setting name="useColumnLabel" value="true"/>
  <setting name="useGeneratedKeys" value="false"/>
  <setting name="autoMappingBehavior" value="PARTIAL"/>
  <setting name="autoMappingUnknownColumnBehavior" value="WARNING"/>
  <setting name="defaultExecutorType" value="SIMPLE"/>
  <setting name="defaultStatementTimeout" value="25"/>
  <setting name="defaultFetchSize" value="100"/>
  <setting name="safeRowBoundsEnabled" value="false"/>
  <setting name="safeResultHandlerEnabled" value="true"/>
  <setting name="mapUnderscoreToCamelCase" value="false"/>
  <setting name="localCacheScope" value="SESSION"/>
  <setting name="jdbcTypeForNull" value="OTHER"/>
  <setting name="lazyLoadTriggerMethods" value="equals,clone,hashCode,toString"/>
  <setting name="defaultScriptingLanguage" value="org.apache.ibatis.scripting.xmltags.XMLLanguageDriver"/>
  <setting name="defaultEnumTypeHandler" value="org.apache.ibatis.type.EnumTypeHandler"/>
  <setting name="callSettersOnNulls" value="false"/>
  <setting name="returnInstanceForEmptyRow" value="false"/>
  <setting name="logPrefix" value="exampleLogPreFix_"/>
  <setting name="logImpl" value="SLF4J"/>
  <setting name="proxyFactory" value="JAVASSIST"/>
  <setting name="vfsImpl" value="org.mybatis.example.YourselfVfsImpl"/>
  <setting name="useActualParamName" value="true"/>
  <setting name="configurationFactory" value="org.mybatis.example.ConfigurationFactory"/>
</settings>
```

## typeAliases

类型别名可为 Java 类型设置一个缩写名字，**仅用于 XML 配置**，意在降低冗余的全限定类名书写。

```xml
<typeAliases>
  <typeAlias alias="User" type="com.example.entity.User"/>
</typeAliases>
```

当这样配置时，`User` 可以用在任何使用 `com.example.entity.User` 的地方。

也可以指定一个包名，MyBatis 会在该包下搜索需要的 Java Bean：

```xml
<typeAliases>
  <package name="com.example.entity"/>
</typeAliases>
```

在没有注解的情况下，会使用 Bean 的首字母小写的非限定类名作为别名，比如 `com.example.entity.User` 的别名为 `user`；若存在 `@Alias` 注解，则别名为其注解值：

```java
import org.apache.ibatis.type.Alias;

@Alias("user")
public class User {
    private Long id;
    private String username;
    private String password;
    private String email;
    private Integer age;
    // getter / setter 省略
}
```

### 内置类型别名

MyBatis 为常见 Java 类型提供了大量内置别名（**全部不区分大小写**，基本类型因重名做了特殊处理）：

| 别名 | 映射的 Java 类型 |
|---|---|
| _byte | byte |
| _char（3.5.10 起） | char |
| _character（3.5.10 起） | char |
| _long | long |
| _short | short |
| _int | int |
| _integer | int |
| _double | double |
| _float | float |
| _boolean | boolean |
| string | String |
| byte | Byte |
| char（3.5.10 起） | Character |
| character（3.5.10 起） | Character |
| long | Long |
| short | Short |
| int | Integer |
| integer | Integer |
| double | Double |
| float | Float |
| boolean | Boolean |
| date | Date |
| decimal | BigDecimal |
| bigdecimal | BigDecimal |
| biginteger | BigInteger |
| object | Object |
| date[] | Date[] |
| decimal[] | BigDecimal[] |
| bigdecimal[] | BigDecimal[] |
| biginteger[] | BigInteger[] |
| object[] | Object[] |
| map | Map |
| hashmap | HashMap |
| list | List |
| arraylist | ArrayList |
| collection | Collection |
| iterator | Iterator |

> 说明：`_byte`、`_long` 等带下划线前缀的是**基本类型**别名（如 `_int` → `int`），而不带下划线的是**包装类型**别名（如 `int` → `Integer`）。这是为了在重名情况下区分基本类型与包装类型。

## typeHandlers

每当 MyBatis 在 `PreparedStatement` 上设置参数或从 `ResultSet` 中取出值时，都会使用一个 **TypeHandler** 来完成 Java 类型与 JDBC 类型之间的转换。MyBatis 内置了大量默认 TypeHandler（如 `StringTypeHandler`、`IntegerTypeHandler`、`DateTypeHandler` 等），也支持自定义。

> 从 3.4.5 起，MyBatis 默认支持 JSR-310（Date and Time API）。

### 自定义 TypeHandler

要实现自定义 TypeHandler，可以继承 `org.apache.ibatis.type.BaseTypeHandler`（推荐）或实现 `org.apache.ibatis.type.TypeHandler` 接口。

**示例一：把 Java 枚举按编码（int）存为数据库整数列。**

先定义一个枚举：

```java
package com.example.entity;

public enum UserStatus {
    ACTIVE(1, "正常"),
    DISABLED(0, "禁用");

    private final int code;
    private final String desc;

    UserStatus(int code, String desc) {
        this.code = code;
        this.desc = desc;
    }

    public int getCode() {
        return code;
    }

    public String getDesc() {
        return desc;
    }

    public static UserStatus ofCode(int code) {
        for (UserStatus status : values()) {
            if (status.code == code) {
                return status;
            }
        }
        throw new IllegalArgumentException("未知的状态码: " + code);
    }
}
```

自定义 TypeHandler：

```java
package com.example.typehandler;

import com.example.entity.UserStatus;
import org.apache.ibatis.type.BaseTypeHandler;
import org.apache.ibatis.type.JdbcType;
import org.apache.ibatis.type.MappedJdbcTypes;
import org.apache.ibatis.type.MappedTypes;

import java.sql.CallableStatement;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

@MappedTypes(UserStatus.class)
@MappedJdbcTypes(JdbcType.INTEGER)
public class UserStatusTypeHandler extends BaseTypeHandler<UserStatus> {

    @Override
    public void setNonNullParameter(PreparedStatement ps, int i,
                                   UserStatus parameter, JdbcType jdbcType) throws SQLException {
        ps.setInt(i, parameter.getCode());
    }

    @Override
    public UserStatus getNullableResult(ResultSet rs, String columnName) throws SQLException {
        return UserStatus.ofCode(rs.getInt(columnName));
    }

    @Override
    public UserStatus getNullableResult(ResultSet rs, int columnIndex) throws SQLException {
        return UserStatus.ofCode(rs.getInt(columnIndex));
    }

    @Override
    public UserStatus getNullableResult(CallableStatement cs, int columnIndex) throws SQLException {
        return UserStatus.ofCode(cs.getInt(columnIndex));
    }
}
```

**示例二：把 `List<String>` 存为逗号分隔的字符串（VARCHAR 列）。**

```java
package com.example.typehandler;

import org.apache.ibatis.type.BaseTypeHandler;
import org.apache.ibatis.type.JdbcType;
import org.apache.ibatis.type.MappedJdbcTypes;
import org.apache.ibatis.type.MappedTypes;

import java.sql.CallableStatement;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

@MappedTypes(List.class)
@MappedJdbcTypes(JdbcType.VARCHAR)
public class StringListTypeHandler extends BaseTypeHandler<List<String>> {

    @Override
    public void setNonNullParameter(PreparedStatement ps, int i,
                                   List<String> parameter, JdbcType jdbcType) throws SQLException {
        ps.setString(i, String.join(",", parameter));
    }

    @Override
    public List<String> getNullableResult(ResultSet rs, String columnName) throws SQLException {
        return parse(rs.getString(columnName));
    }

    @Override
    public List<String> getNullableResult(ResultSet rs, int columnIndex) throws SQLException {
        return parse(rs.getString(columnIndex));
    }

    @Override
    public List<String> getNullableResult(CallableStatement cs, int columnIndex) throws SQLException {
        return parse(cs.getString(columnIndex));
    }

    private List<String> parse(String value) {
        if (value == null || value.isEmpty()) {
            return new ArrayList<>();
        }
        return new ArrayList<>(Arrays.asList(value.split(",")));
    }
}
```

### 注册 TypeHandler

在 `mybatis-config.xml` 中通过 `<typeHandlers>` 注册：

```xml
<typeHandlers>
  <!-- 逐个注册 -->
  <typeHandler handler="com.example.typehandler.UserStatusTypeHandler"/>
  <typeHandler handler="com.example.typehandler.StringListTypeHandler"/>
</typeHandlers>
```

也可以在 `typeHandler` 元素上用 `javaType` / `jdbcType` 属性显式指定（会覆盖类上的注解）：

```xml
<typeHandlers>
  <typeHandler handler="com.example.typehandler.UserStatusTypeHandler"
               javaType="com.example.entity.UserStatus"
               jdbcType="INTEGER"/>
</typeHandlers>
```

还支持包扫描（自动发现）：

```xml
<typeHandlers>
  <package name="com.example.typehandler"/>
</typeHandlers>
```

> 使用包扫描时，JDBC 类型只能通过注解指定。

### @MappedTypes 与 @MappedJdbcTypes

- `@MappedTypes`：声明该 TypeHandler 关联的 Java 类型列表。若同时指定了 `javaType` 属性，则注解被忽略。
- `@MappedJdbcTypes`：声明该 TypeHandler 关联的 JDBC 类型列表。若同时指定了 `jdbcType` 属性，则注解被忽略。

在 `ResultMap` 中决定使用哪个 TypeHandler 时，Java 类型已知而 JDBC 类型未知，MyBatis 使用 `javaType=[JavaType], jdbcType=null` 组合来选择。因此使用 `@MappedJdbcTypes` 会**限制** TypeHandler 的作用范围，除非显式设置，否则在 `ResultMap` 中不可用。若要在 `ResultMap` 中使用，可在注解上设置 `includeNullJdbcType = true`：

```java
@MappedTypes(UserStatus.class)
@MappedJdbcTypes(value = JdbcType.INTEGER, includeNullJdbcType = true)
public class UserStatusTypeHandler extends BaseTypeHandler<UserStatus> {
    // ...
}
```

> 自 MyBatis 3.4.0 起，如果某个 Java 类型只注册了**唯一一个** TypeHandler，则该 TypeHandler 默认会被该 Java 类型的 `ResultMap` 使用（即使没有设置 `includeNullJdbcType = true`）。

## objectFactory

每次 MyBatis 创建结果对象的新实例时，都会用 `ObjectFactory` 来完成。默认的 `ObjectFactory` 只是用默认构造器（或存在参数映射时使用有参构造器）实例化目标类。若要自定义，可继承 `org.apache.ibatis.reflection.factory.DefaultObjectFactory`：

```java
package com.example.factory;

import org.apache.ibatis.reflection.factory.DefaultObjectFactory;

import java.util.Collection;
import java.util.List;
import java.util.Properties;

public class ExampleObjectFactory extends DefaultObjectFactory {

    @Override
    public <T> T create(Class<T> type) {
        return super.create(type);
    }

    @Override
    public <T> T create(Class<T> type, List<Class<?>> constructorArgTypes, List<Object> constructorArgs) {
        return super.create(type, constructorArgTypes, constructorArgs);
    }

    @Override
    public void setProperties(Properties properties) {
        super.setProperties(properties);
    }

    @Override
    public <T> boolean isCollection(Class<T> type) {
        return Collection.class.isAssignableFrom(type);
    }
}
```

在 `mybatis-config.xml` 中注册：

```xml
<objectFactory type="com.example.factory.ExampleObjectFactory">
  <property name="someProperty" value="100"/>
</objectFactory>
```

`objectFactory` 元素体内定义的所有属性会在实例初始化后传递给 `setProperties` 方法。

## plugins

MyBatis 允许在映射语句执行的某些点拦截方法调用。默认允许插件拦截以下四大核心对象的方法：

- `Executor`（update、query、flushStatements、commit、rollback、getTransaction、close、isClosed）
- `ParameterHandler`（getParameterObject、setParameters）
- `ResultSetHandler`（handleResultSets、handleOutputParameters）
- `StatementHandler`（prepare、parameterize、batch、update、query）

自定义插件需要实现 `org.apache.ibatis.plugin.Interceptor` 接口，并通过 `@Intercepts` / `@Signature` 指定要拦截的方法签名：

```java
package com.example.plugin;

import org.apache.ibatis.executor.Executor;
import org.apache.ibatis.mapping.MappedStatement;
import org.apache.ibatis.plugin.Interceptor;
import org.apache.ibatis.plugin.Intercepts;
import org.apache.ibatis.plugin.Invocation;
import org.apache.ibatis.plugin.Signature;

import java.util.Properties;

@Intercepts({
    @Signature(type = Executor.class, method = "update",
        args = {MappedStatement.class, Object.class})
})
public class ExamplePlugin implements Interceptor {

    private Properties properties = new Properties();

    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        // 前置处理（可在此实现增强逻辑）
        Object result = invocation.proceed();
        // 后置处理
        return result;
    }

    @Override
    public void setProperties(Properties properties) {
        this.properties = properties;
    }
}
```

在 `mybatis-config.xml` 中注册：

```xml
<plugins>
  <plugin interceptor="com.example.plugin.ExamplePlugin">
    <property name="someProperty" value="100"/>
  </plugin>
</plugins>
```

实际开发中常见的分页插件 PageHelper 也是通过 `plugins` 配置的：

```xml
<plugins>
  <plugin interceptor="com.github.pagehelper.PageInterceptor">
    <property name="helperDialect" value="mysql"/>
    <property name="reasonable" value="true"/>
  </plugin>
</plugins>
```

> 这些是 MyBatis 的底层类和方法，除非确实清楚其行为，否则随意修改可能破坏 MyBatis 的核心逻辑，请谨慎使用。

## environments

MyBatis 可以配置多种环境，便于将同一套 SQL 映射应用到多个数据库（如开发、测试、生产）。但要记住：

> **每个 SqlSessionFactory 实例只能选择一种环境。** 若要连接多个数据库，就需要创建多个 SqlSessionFactory 实例。

可以在构建时通过参数指定要使用的环境：

```java
SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(reader, environment);
SqlSessionFactory factory2 = new SqlSessionFactoryBuilder().build(reader, environment, properties);
```

如果不传 `environment`，则加载 `default` 指定的默认环境：

```xml
<environments default="development">
  <environment id="development">
    <transactionManager type="JDBC">
      <property name="..." value="..."/>
    </transactionManager>
    <dataSource type="POOLED">
      <property name="driver" value="${driver}"/>
      <property name="url" value="${url}"/>
      <property name="username" value="${username}"/>
      <property name="password" value="${password}"/>
    </dataSource>
  </environment>
</environments>
```

其中：

- `default`：默认环境的 ID，必须与某个 `environment` 的 `id` 一致。
- `id`：当前环境的唯一标识，名称可自定义。

### transactionManager

MyBatis 内置两种事务管理器（`type="[JDBC|MANAGED]"`）：

- **JDBC** – 直接使用 JDBC 的提交和回滚功能，依赖从数据源获得的连接来管理事务作用域。默认情况下，为了与某些驱动兼容，它在关闭连接时启用自动提交。然而对某些驱动而言，启用自动提交不仅不必要，而且是代价高昂的操作。因此从 3.5.10 版本开始，可以将 `skipSetAutoCommitOnClose` 属性设为 `true` 来跳过该步骤：

```xml
<transactionManager type="JDBC">
  <property name="skipSetAutoCommitOnClose" value="true"/>
</transactionManager>
```

- **MANAGED** – 几乎不做任何事情，从不提交或回滚连接，而是让容器来管理事务的整个生命周期（如 JEE 应用服务器上下文）。默认情况下它会关闭连接，若容器不希望连接被关闭，可将 `closeConnection` 属性设为 `false`：

```xml
<transactionManager type="MANAGED">
  <property name="closeConnection" value="false"/>
</transactionManager>
```

`JDBC` 和 `MANAGED` 都是**类型别名**，它们分别对应：

- `JDBC` → `org.apache.ibatis.transaction.jdbc.JdbcTransactionFactory`
- `MANAGED` → `org.apache.ibatis.transaction.managed.ManagedTransactionFactory`

因此也可以直接写全限定类名，或使用自定义的 `TransactionFactory` 实现。

> 如果使用 Spring + MyBatis，则无需配置事务管理器，因为 Spring 模块会使用自带的管理器覆盖此配置。

### dataSource

`dataSource` 元素使用标准的 JDBC 数据源接口来配置 JDBC 连接对象的资源。它有三种内置类型（`type="[UNPOOLED|POOLED|JNDI]"`）。

**1. UNPOOLED**

每次请求时打开和关闭连接。虽然稍慢，但对数据库连接可用性要求不高的简单应用来说是很好的选择。

| 属性 | 说明 |
|---|---|
| driver | JDBC 驱动的 Java 类全限定名（**不是**驱动中可能包含的数据源类） |
| url | 数据库的 JDBC URL 地址 |
| username | 登录数据库的用户名 |
| password | 登录数据库的密码 |
| defaultTransactionIsolationLevel | 默认的连接事务隔离级别 |
| defaultNetworkTimeout | 等待数据库操作完成的默认网络超时时间（单位：毫秒） |

此外，还可以把以 `driver.` 为前缀的属性传给数据库驱动，例如：

```properties
driver.encoding=UTF8
```

它会把 `encoding=UTF8` 通过 `DriverManager.getConnection(url, driverProperties)` 传给驱动。

**2. POOLED**

利用“池”的概念组织 JDBC 连接对象，避免创建新连接实例所需的初始化和认证时间，适合并发 Web 应用。除包含 UNPOOLED 的全部属性外，还有：

| 属性 | 说明 | 默认值 |
|---|---|---|
| poolMaximumActiveConnections | 任意时间可存在的活动（正在使用）连接数量 | 10 |
| poolMaximumIdleConnections | 任意时间可能存在的空闲连接数 | 5 |
| poolMaximumCheckoutTime | 池中连接被检出（checked out）后，被强制返回前的时长 | 20000 毫秒（20 秒） |
| poolTimeToWait | 底层设置。如果获取连接花费了相当长时间，连接池会打印状态日志并重新尝试获取连接（避免误配置时一直失败且不打印日志） | 20000 毫秒（20 秒） |
| poolMaximumLocalBadConnectionTolerance | 关于坏连接容忍度的底层设置，作用于每个尝试从缓存池获取连接的线程。线程拿到坏连接后允许重试新连接，但重试次数不应超过 `poolMaximumIdleConnections` 与 `poolMaximumLocalBadConnectionTolerance` 之和 | 3（新增于 3.4.5） |
| poolPingQuery | 发送到数据库的侦测查询，用于检验连接是否正常工作。默认为 `NO PING QUERY SET`，会导致多数驱动在出错时返回恰当的错误消息 | — |
| poolPingEnabled | 是否启用侦测查询。若开启，需要将 `poolPingQuery` 设置为一条可执行的 SQL 语句（最好非常快） | false |
| poolPingConnectionsNotUsedFor | 配置 `poolPingQuery` 的频率，可设为与数据库连接超时时间一致以避免不必要的侦测 | 0（所有连接每一时刻都被侦测——仅当 `poolPingEnabled` 为 true 时适用） |

**3. JNDI**

该实现用于在 EJB 或应用服务器等容器中使用，容器可以集中或在外部配置数据源，然后放置一个 JNDI 上下文的数据源引用。只需两个属性：

| 属性 | 说明 |
|---|---|
| initial_context | 在 InitialContext 中寻找上下文（即 `initialContext.lookup(initial_context)`）。可选，忽略时直接从 InitialContext 中查找 `data_source` |
| data_source | 引用数据源实例位置的上下文路径。提供 `initial_context` 时在其返回的上下文中查找，否则直接在 InitialContext 中查找 |

同样，可以把以 `env.` 为前缀的属性直接传给 InitialContext，例如 `env.encoding=UTF8`。

也可以通过实现 `org.apache.ibatis.datasource.DataSourceFactory` 接入任意第三方数据源。以 C3P0 为例：

```java
package com.example.datasource;

import com.mchange.v2.c3p0.ComboPooledDataSource;
import org.apache.ibatis.datasource.unpooled.UnpooledDataSourceFactory;

public class C3P0DataSourceFactory extends UnpooledDataSourceFactory {

    public C3P0DataSourceFactory() {
        this.dataSource = new ComboPooledDataSource();
    }
}
```

```xml
<dataSource type="com.example.datasource.C3P0DataSourceFactory">
  <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
  <property name="url" value="jdbc:mysql://localhost:3306/blog"/>
  <property name="username" value="root"/>
  <property name="password" value="root"/>
</dataSource>
```

## databaseIdProvider

MyBatis 可以根据不同的数据库厂商执行不同的语句，这种多厂商支持基于映射语句中的 `databaseId` 属性。MyBatis 会加载所有不带 `databaseId` 的语句，以及 `databaseId` 与当前数据库匹配的语句；如果同一条语句同时存在带与不带 `databaseId` 的版本，则不带的那条会被舍弃。

启用多厂商支持，只需在 `mybatis-config.xml` 中加入：

```xml
<databaseIdProvider type="DB_VENDOR"/>
```

`DB_VENDOR` 实现会把 `DatabaseMetaData#getDatabaseProductName()` 的返回值作为 `databaseId`。由于该字符串通常很长，且同一产品的不同版本可能返回不同值，可以通过添加属性把它转换成更短的值：

```xml
<databaseIdProvider type="DB_VENDOR">
  <property name="SQL Server" value="sqlserver"/>
  <property name="DB2" value="db2"/>
  <property name="Oracle" value="oracle"/>
  <property name="MySQL" value="mysql"/>
  <property name="PostgreSQL" value="postgresql"/>
</databaseIdProvider>
```

**匹配机制**：当提供了属性时，`DB_VENDOR` 会用返回的数据库产品名去逐一匹配属性的 **key**（判断 key 是否为产品名的子串），命中第一个则取对应的 value 作为 `databaseId`；若没有任何匹配，则设置为 `"null"`。例如 `getDatabaseProductName()` 返回 `"Oracle (DataDirect)"`，则 `databaseId` 会被设置为 `"oracle"`。

常用厂商产品名（即 `property` 的 key，取决于具体驱动返回的 `getDatabaseProductName()`）：

| 产品名（key） | 建议值（value） |
|---|---|
| MySQL | mysql |
| MariaDB | mariadb |
| PostgreSQL | postgresql |
| Oracle | oracle |
| SQL Server | sqlserver |
| DB2 | db2 |
| H2 | h2 |
| HSQL Database Engine | hsqldb |
| Apache Derby | derby |
| Informix | informix |
| SQLite | sqlite |
| Sybase | sybase |

> 注意：该匹配并非固定枚举，而是对驱动返回的产品名做子串匹配，实际 key 应以目标数据库驱动返回的 `getDatabaseProductName()` 为准。

也可以实现 `org.apache.ibatis.mapping.DatabaseIdProvider` 接口来自定义，并在 `mybatis-config.xml` 中注册。

## mappers

配置好 MyBatis 的行为后，还需要告诉 MyBatis 到哪里去寻找 SQL 映射语句。可以使用相对于类路径的资源引用、完全限定资源定位符（`file:///` 形式的 URL）、类名或包名。

**1. 使用相对于类路径的资源引用**

```xml
<mappers>
  <mapper resource="com/example/mapper/UserMapper.xml"/>
</mappers>
```

**2. 使用完全限定资源定位符（包括 `file:///` 形式的 URL）**

```xml
<mappers>
  <mapper url="file:///var/mappers/UserMapper.xml"/>
</mappers>
```

**3. 使用映射器接口实现类的完全限定类名**

```xml
<mappers>
  <mapper class="com.example.mapper.UserMapper"/>
</mappers>
```

**4. 将包内的映射器接口全部注册为映射器**

```xml
<mappers>
  <package name="com.example.mapper"/>
</mappers>
```

### 注意事项

- **class 方式**：需要接口与 XML 映射文件**同名且同包**（如 `com.example.mapper.UserMapper` 与 `com/example/mapper/UserMapper.xml` 位于同一类路径包下），MyBatis 才能自动找到对应的 XML。
- **package 方式**：会扫描指定包（含子包）下**所有接口**并注册为映射器，同样要求 XML 与接口同名且同包。
- **重复注册**：同一个映射器接口被重复注册（例如同时用 `class` 和 `package` 注册，或两条相同 `<mapper>`）会抛出异常，典型报错为 `Type ... is already known to the MapperRegistry`。
- **注解方式**：如果接口方法上已使用 `@Select`、`@Insert`、`@Update`、`@Delete` 等注解编写 SQL，则**无需**对应的 XML 映射文件，直接通过 `class` 或 `package` 注册接口即可。

## 完整配置示例

下面是一个汇总了 `properties`、`settings`、`typeAliases`、`typeHandlers`、`environments`、`databaseIdProvider`、`mappers` 的完整 `mybatis-config.xml`（统一示例域：实体 `com.example.entity.User`、表 `t_user`、接口 `com.example.mapper.UserMapper`）：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
    PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
    "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>

  <!-- 1. 属性：加载外部配置，并开启占位符默认值特性 -->
  <properties resource="config.properties">
    <property name="org.apache.ibatis.parsing.PropertyParser.enable-default-value" value="true"/>
  </properties>

  <!-- 2. 设置 -->
  <settings>
    <setting name="cacheEnabled" value="true"/>
    <setting name="lazyLoadingEnabled" value="true"/>
    <setting name="mapUnderscoreToCamelCase" value="true"/>
    <setting name="autoMappingBehavior" value="PARTIAL"/>
    <setting name="defaultExecutorType" value="SIMPLE"/>
    <setting name="logImpl" value="SLF4J"/>
  </settings>

  <!-- 3. 类型别名：扫描整个实体包 -->
  <typeAliases>
    <package name="com.example.entity"/>
  </typeAliases>

  <!-- 4. 类型处理器：扫描自定义处理器包 -->
  <typeHandlers>
    <package name="com.example.typehandler"/>
  </typeHandlers>

  <!-- 5. 环境：每个 SqlSessionFactory 只能选择一个 -->
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="${driver}"/>
        <property name="url" value="${url}"/>
        <property name="username" value="${username}"/>
        <property name="password" value="${password}"/>
        <property name="poolMaximumActiveConnections" value="10"/>
      </dataSource>
    </environment>
  </environments>

  <!-- 6. 数据库厂商标识 -->
  <databaseIdProvider type="DB_VENDOR">
    <property name="MySQL" value="mysql"/>
    <property name="Oracle" value="oracle"/>
    <property name="PostgreSQL" value="postgresql"/>
  </databaseIdProvider>

  <!-- 7. 映射器：扫描 Mapper 接口包 -->
  <mappers>
    <package name="com.example.mapper"/>
  </mappers>

</configuration>
```

对应的 `config.properties`：

```properties
driver=com.mysql.cj.jdbc.Driver
url=jdbc:mysql://localhost:3306/blog?useUnicode=true&characterEncoding=UTF-8
username=root
password=root
```

对应的 Mapper 接口与 XML：

```java
package com.example.mapper;

import com.example.entity.User;
import org.apache.ibatis.annotations.Param;

public interface UserMapper {
    User selectById(@Param("id") Long id);
    int insert(User user);
}
```

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
    PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
    "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.UserMapper">

  <resultMap id="UserResultMap" type="User">
    <id column="id" property="id"/>
    <result column="username" property="username"/>
    <result column="password" property="password"/>
    <result column="email" property="email"/>
    <result column="age" property="age"/>
  </resultMap>

  <select id="selectById" resultMap="UserResultMap">
    SELECT id, username, password, email, age
    FROM t_user
    WHERE id = #{id}
  </select>

  <insert id="insert" parameterType="User" useGeneratedKeys="true" keyProperty="id">
    INSERT INTO t_user (username, password, email, age)
    VALUES (#{username}, #{password}, #{email}, #{age})
  </insert>

</mapper>
```

## 与 Spring / Spring Boot 集成

使用 `mybatis-spring` 时，`mybatis-config.xml` 的 `environments`、`transactionManager`、`dataSource` 通常交由 Spring 管理（如数据源、`SqlSessionFactoryBean`、`DataSourceTransactionManager`），无需在 MyBatis 配置中重复声明。

在 **Spring Boot** 中配合 `mybatis-spring-boot-starter`，大多数配置改为在 `application.yml`（或 `application.properties`）中通过 `mybatis.*` 前缀声明：

```yaml
mybatis:
  # 可选：指定 mybatis-config.xml 的位置（与下面的 configuration 不能同时使用）
  config-location: classpath:mybatis-config.xml
  # Mapper XML 映射文件的位置
  mapper-locations: classpath:mapper/**/*.xml
  # 类型别名包（等价于 <typeAliases><package/></typeAliases>）
  type-aliases-package: com.example.entity
  # 等价于 mybatis-config.xml 中的 <settings>
  configuration:
    map-underscore-to-camel-case: true
    cache-enabled: true
    lazy-loading-enabled: true
    default-executor-type: reuse
    log-impl: org.apache.ibatis.logging.slf4j.Slf4jImpl
```

对应关系说明：

| XML 配置 | Spring Boot 配置 |
|---|---|
| `<settings>` 下的各项 | `mybatis.configuration.*`（名称改为小写连字符，如 `mapUnderscoreToCamelCase` → `map-underscore-to-camel-case`） |
| `<mappers>` | `mybatis.mapper-locations` |
| `<typeAliases><package/>` | `mybatis.type-aliases-package` |
| `<properties resource="...">` | 由 Spring 的 `Environment` / `@PropertySource` 提供，也可用 `mybatis.configuration-properties` |
| `<plugins>` | 需通过 `@Bean` 注册 `Interceptor`（或在 config-location 的 XML 中配置） |
| `<environments>` / `<dataSource>` | 由 Spring 数据源（如 `spring.datasource.*`）自动装配 |

> 注意事项：
> - `mybatis.config-location` 与 `mybatis.configuration.*` **不能同时使用**，否则启动会报错。若需要 xmlns 级别的高级配置（如自定义插件、TypeHandler），推荐用 `config-location` 指向 `mybatis-config.xml`；若只需调整 `settings`，直接用 `configuration.*` 更简洁。
> - Mapper 接口通过 `@MapperScan("com.example.mapper")` 或在接口上使用 `@Mapper` 注册，无需再写 XML 的 `<mappers>`。
