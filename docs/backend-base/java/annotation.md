# 注解

注解（Annotation）是一种元数据，为代码提供说明、检查与分析能力，可在编译期、加载期与运行期被编译器、工具或程序读取。注解本质是一个特殊接口，所有注解类型都隐式继承 `java.lang.annotation.Annotation` 接口。

## 注解的作用

说明：对代码进行说明，生成api文档

检查：检查代码是否符合条件，如@Override检查方式是否为重写方法，@FunctionalInterface检查是否为函数式接口

分析：对代码进行分析，起到代替配置文件的作用

**注解的本质**：注解是一个特殊接口，编译后同样生成 `.class` 文件，并隐式继承 `java.lang.annotation.Annotation` 接口。因此注解不能被继承、也不能定义构造方法，其"属性"本质上是一组无参抽象方法。

## 注解的原理

**注解本身不包含任何业务逻辑，它只是一段元数据**：单独声明并使用一个注解，并不会让程序产生任何行为；注解必须被"消费者"读取并解释后才真正生效。消费者有两类：编译期的注解处理器（Annotation Processor，APT）与运行期的反射（内部借助动态代理）。

从源码到运行，注解大致经历三个阶段：

1. **编译期——注解被编译成接口**：`@interface` 会被编译器编译为一个接口，该接口隐式继承 `java.lang.annotation.Annotation`；注解里声明的每个属性，对应接口中一个无参抽象方法（如 `String value()`）；`default` 默认值会被写入 class 文件的 `AnnotationDefault` 属性。
2. **写回 class 文件——作为属性存储**：注解信息不会进入方法体，而是作为 class 文件的**属性（Attribute）**附加到对应的类、字段、方法等元素上。写入哪个属性由保留策略决定：
   - `RUNTIME` → 写入 `RuntimeVisibleAnnotations`，运行期可被反射读取；
   - `CLASS` → 写入 `RuntimeInvisibleAnnotations`，存在于 class 文件但反射不可见；
   - `SOURCE` → 不写入 class 文件，编译后即被丢弃。

   类似地，方法参数注解与类型注解分别存放在 `RuntimeVisibleParameterAnnotations`、`RuntimeVisibleTypeAnnotations` 等属性中。
3. **读取期——反射 + 动态代理**：`Class`/`Method`/`Field` 等 `AnnotatedElement` 的 `getAnnotation`，最终由 JDK 内部的注解解析器读取 class 文件中的注解属性，并**通过 `java.lang.reflect.Proxy` 动态生成一个实现了该注解接口的代理对象**；调用其属性方法（如 `name()`）即返回存储的属性值。因此注解实例并非普通 `new` 出来的对象，其 `equals`/`hashCode`/`toString` 也遵循 `Annotation` 规范（基于全部属性值比较）。

**使用场景**：理解这一机制有助于解释三个常见现象——为什么注解必须声明 `@Retention(RUNTIME)` 才能被反射读取、为什么"只写注解不写处理逻辑"没有任何效果、为什么自定义注解能在反射中像接口一样拿到属性值。

```java
import java.lang.annotation.Annotation;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
@interface Book {
    String name();
}

@Book(name = "Java编程思想")
class Demo {
}

public class AnnotationPrincipleDemo {
    public static void main(String[] args) {
        Book book = Demo.class.getAnnotation(Book.class);

        System.out.println(Book.class.isInterface());                     // 输出 true：注解编译后就是接口
        System.out.println(book instanceof Annotation);                   // 输出 true：注解实例实现了 Annotation
        System.out.println(book.annotationType());                        // 输出 interface Book
        System.out.println(book.getClass().getName().contains("$Proxy")); // 输出 true：实例由动态代理生成
        System.out.println(book.name());                                  // 输出 Java编程思想
    }
}
```

> 补充：判断两个注解是否相等应使用 `equals`（`Annotation` 规范要求按全部属性值比较），不要用 `==`；此外，编译期注解处理器（APT）在编译阶段读取 `SOURCE`/`CLASS` 注解，可生成源码或做静态校验，与运行期反射是两条独立的处理路径。

## 注解的生命周期

1. SOURCE：@Retention(RetentionPolicy.SOURCE)，在源文件中有效，被编译器丢弃
2. CLASS：@Retention(RetentionPolicy.CLASS)，在class文件中有效，被JVM加载，但JVM退出时丢弃
3. RUNTIME：@Retention(RetentionPolicy.RUNTIME)，在JVM加载时有效，可以通过反射获取注解信息，并根据注解的定义执行相应的代码

`RetentionPolicy` 是一个枚举，用于 `@Retention` 指定被标注注解的保留阶段，共 3 种取值。三者的保留范围依次增大，默认值为 `CLASS`。

需要特别注意：**只有 `RUNTIME` 保留策略的注解才能在运行时通过反射（`AnnotatedElement`）读取**；`SOURCE`、`CLASS` 阶段的注解无法被反射获取，因此凡是要在运行期解析的注解，其保留策略必须声明为 `RUNTIME`。

## 注解的作用目标

注解的目标定义了注解将适用于哪一种级别的 Java 代码上，有些注解只适用于方法，有些只适用于成员变量，有些只适用于类，有些则都适用。截止到 Java 9，注解的类型一共有 11 种，定义在 ElementType 枚举中。

- TYPE：用于类、接口、注解、枚举
- FIELD：用于字段（类的成员变量），或者枚举常量
- METHOD：用于方法
- PARAMETER：用于普通方法或者构造方法的参数
- CONSTRUCTOR：用于构造方法
- LOCAL_VARIABLE：用于变量
- ANNOTATION_TYPE：用于注解
- PACKAGE：用于包
- TYPE_PARAMETER：用于泛型参数（Java 8+）
- TYPE_USE：用于声明语句、泛型或者强制转换语句中的类型（Java 8+）
- MODULE：用于模块（Java 9+）

各目标含义补充：

- TYPE_PARAMETER：可标注在泛型类型参数上，如 `class Box<@MyAnno T> {}`。
- TYPE_USE：可标注在任意使用类型的位置（类型声明、泛型参数、强制转换、`new` 表达式、`throws` 的类型等），是最宽泛的类型级目标。
- MODULE：可标注在 `module-info.java` 的模块声明上，如 `@MyAnno module com.example {}`。

## 注解的定义

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface 注解名称 {
    数据类型 属性名();
    数据类型 属性名() default 默认值;
}
```

数据类型可以是 8 种基本类型、String、Class、enum、注解以及以上的一维数组组合

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.FIELD)
public @interface Book{
    String name();
    double price() default 12.34;
}
```

**属性类型限制**：注解属性的返回值类型只能为以下之一（否则编译报错）：

- 八种基本数据类型（`byte`、`short`、`int`、`long`、`float`、`double`、`char`、`boolean`）
- `String`
- `Class`（或其泛型形式，如 `Class<?>`）
- `enum` 枚举类型
- 注解类型
- 以上类型的一维数组

**属性的默认值**：使用 `default` 关键字为属性指定默认值。有默认值的属性在使用时可省略；没有默认值的属性则必须赋值。

**`value` 属性的特殊用法**：当注解中有且仅有名为 `value` 且需要赋值的属性时，使用时可省略 `value=`，直接写 `@注解名(值)`。

**其他约束**：注解不能被继承（不能使用 `extends`），也不能定义构造方法、普通方法体；注解中的每个"属性"实际上都是一个无参抽象方法。

## 元注解

元注解（meta-annotation）是用于标注其他注解的注解，定义在 `java.lang.annotation` 包中。常用的元注解有 6 个。

### @Retention

`@Retention(RetentionPolicy.RUNTIME)`：指定被标注注解的保留策略，取值为 `RetentionPolicy` 枚举（SOURCE/CLASS/RUNTIME），默认 `CLASS`。

**使用场景**：需要运行时通过反射读取注解时，必须声明为 `RUNTIME`。

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
public @interface RuntimeAnno {
}
```

### @Target

`@Target(ElementType.TYPE)`：指定被标注注解可作用的目标，取值为 `ElementType` 数组；不写 `@Target` 时表示可用于任意目标。

**使用场景**：限定注解只能用在类、方法或字段等特定位置，防止误用。

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Target;

@Target({ElementType.TYPE, ElementType.METHOD})
public @interface TargetAnno {
}
```

### @Documented

`@Documented`：标记该注解会被 javadoc 等文档工具提取到生成的 API 文档中；默认情况下注解不会出现在文档里。

**使用场景**：希望注解信息出现在对外 API 文档中，方便使用者查阅。

```java
import java.lang.annotation.Documented;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Documented
@Retention(RetentionPolicy.RUNTIME)
public @interface Api {
    String value();
}
```

### @Inherited

`@Inherited`：标记该注解具有继承性，即子类可以继承父类（被该注解标注的类）上的注解。仅对类级注解有效，且只体现在 `Class.getAnnotation` 查询时，`getDeclaredAnnotations` 不体现。

**使用场景**：让子类自动拥有父类的类级注解，无需重复标注。

```java
import java.lang.annotation.Inherited;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Inherited
@Retention(RetentionPolicy.RUNTIME)
@interface InheritedAnno {
}
```

### @Repeatable

`@Repeatable(Container.class)`：使注解可以在同一目标上重复使用（Java 8+）。其属性值是"容器注解"，容器注解必须有一个返回被标注注解数组的 `value` 属性。

**使用场景**：同一位置需要配置多个相同语义的注解，详见下文"可重复注解"一节。

```java
import java.lang.annotation.Repeatable;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;

@Retention(RetentionPolicy.RUNTIME)
@Repeatable(Tags.class)
public @interface Tag {
    String value();
}

@Retention(RetentionPolicy.RUNTIME)
@interface Tags {
    Tag[] value();
}
```

### @Native

`@Native`：用于修饰被 native 代码引用的字段常量，提示 javadoc 工具对该常量生成文档（Java 8+），保留策略为 `SOURCE`。

**使用场景**：配合 JNI 声明 native 方法时，标注其引用的常量字段。

```java
public class NativeDemo {
    @java.lang.annotation.Native
    public static final int FLAG = 1;

    public native void doWork();
}
```

## 注解的使用

注解的使用本质上是给注解的属性赋值，注解可以在类、方法、属性、参数、局部变量上使用

使用格式：

- @注解名(属性名=值,属性名=值)
- @注解名(属性名={a,b,c},属性名=属性值)
- @注解名(value=值)，这种情况可以省略value使用`@注解名(值)`的形式

```java
@Book(name = "Java编程思想", price = 108.0)
public class Demo {
    @Book(name = "算法导论")
    private String a;               // price 使用默认值 12.34

    @Book(name = "计算机网络", price = 66.0)
    private String b;
}
```

当注解只有 `value` 一个需赋值属性时，可以省略 `value=`：

```java
@Tag("hot")
@Tag("new")           // 配合 @Repeatable 可重复标注
public class Article {
}
```

## 可重复注解

可重复注解指同一个注解能在同一目标上出现多次。要自定义可重复注解，需要两步：定义业务注解并用 `@Repeatable` 指向容器注解，再定义容器注解（其 `value` 属性为业务注解的数组）。**`@Repeatable` 为 Java 8+ 引入。**

**使用场景**：同一元素需要配置多条相同语义的规则，如一个类上标注多个标签。

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Repeatable(Tags.class)
@interface Tag {
    String value();
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@interface Tags {
    Tag[] value();
}

@Tag("hot")
@Tag("new")
class Article {
}

public class RepeatableDemo {
    public static void main(String[] args) {
        // 方式一：getAnnotationsByType 直接获取多个注解（推荐）
        Tag[] tags = Article.class.getAnnotationsByType(Tag.class);
        for (Tag t : tags) {
            System.out.println(t.value()); // 输出 hot，再输出 new
        }
        // 方式二：先取容器注解，再遍历其 value()
        Tags container = Article.class.getAnnotation(Tags.class);
        System.out.println(container.value().length); // 输出 2
    }
}
```

## Java 内置常用注解

### @Override

`@Override`：告知编译器该方法是重写/实现父类或接口的方法，若签名不匹配则编译报错，保留策略为 `SOURCE`。

**使用场景**：重写（实现）方法时防止方法名拼写错误或因签名不一致而变成新增方法。

```java
class Parent {
    void run() {}
}

class Child extends Parent {
    @Override
    void run() {
        System.out.println("override"); // 输出 override
    }
}
```

### @Deprecated

`@Deprecated`：标记程序元素已过时，编译器会在使用处产生警告，保留策略为 `RUNTIME`。**Java 9 起新增两个属性**：`since()`（`String`，标记从哪个版本开始过时，默认空串）和 `forRemoval()`（`boolean`，标记未来是否会被移除，默认 `false`）。

**使用场景**：API 演进中提示调用方改用新接口。

```java
public class Api {
    @Deprecated(since = "1.2", forRemoval = true)
    public void oldMethod() {
    }
}
```

### @SuppressWarnings

`@SuppressWarnings("unchecked")`：抑制指定类型的编译警告，属性 `value` 为 `String` 数组，保留策略为 `SOURCE`。

**使用场景**：对确知类型安全的泛型强转、未使用变量等代码抑制编译告警。

```java
import java.util.List;

public class Demo {
    @SuppressWarnings({"unchecked", "rawtypes"})
    public List<String> cast(List list) {
        return (List<String>) list;
    }
}
```

### @FunctionalInterface

`@FunctionalInterface`：标记接口为函数式接口（有且仅有一个抽象方法），由编译器校验，不满足则编译报错，保留策略为 `RUNTIME`。**为 Java 8+ 引入。**

**使用场景**：声明可用 Lambda 表达式或方法引用表示的接口。

```java
@FunctionalInterface
public interface Calculator {
    int add(int a, int b);
    // 编译通过：Calculator c = (a, b) -> a + b;
}
```

### @SafeVarargs

`@SafeVarargs`：用于构造方法或 `static`/`final` 方法，抑制泛型可变参数引起的"堆污染（heap pollution）"unchecked 警告，保留策略为 `RUNTIME`。**为 Java 7+ 引入。** 标注者需自行保证可变参数的使用是类型安全的。

**使用场景**：泛型可变参数方法，如 `static <T> List<T> of(T... items)`。

```java
import java.util.Arrays;
import java.util.List;

public class Demo {
    @SafeVarargs
    static <T> List<T> of(T... items) {
        return Arrays.asList(items);
    }
}
```

## 注解的解析

注解的解析，本质上是将注解中的属性值获取出来。

解析需要使用反射：`Class`、`Method`、`Field`、`Constructor`、`Parameter` 等 `AnnotatedElement` 的实现类都提供了读取注解的方法，常用方法如下：

- `getAnnotation(Class<T>)`：获取指定类型的注解，不存在返回 `null`。
- `getAnnotations()`：获取该元素上的所有注解，返回数组。
- `getAnnotationsByType(Class<T>)`：获取可重复注解的多个实例（Java 8+）。
- `isAnnotationPresent(Class<? extends Annotation>)`：判断是否存在指定注解。

下面给出一个完整的自定义注解 + 反射解析示例：定义 `@Book` 注解，并分别通过 `Field.getAnnotation` 与 `Class.getAnnotation` 读取属性值并输出。

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Field;

@Retention(RetentionPolicy.RUNTIME)   // 必须为 RUNTIME 才能被反射读取
@Target({ElementType.FIELD, ElementType.TYPE})
@interface Book {
    String name();
    double price() default 12.34;
}

@Book(name = "Java核心技术")
class BookInfo {
    @Book(name = "Java编程思想", price = 108.0)
    private String book;
}

public class AnnotationParser {
    public static void main(String[] args) throws Exception {
        // 1. 解析字段上的注解
        Field field = BookInfo.class.getDeclaredField("book");
        Book fieldBook = field.getAnnotation(Book.class);
        if (fieldBook != null) {
            System.out.println(fieldBook.name());  // 输出 Java编程思想
            System.out.println(fieldBook.price()); // 输出 108.0
        }

        // 2. 解析类上的注解（price 未赋值，取默认值）
        Book classBook = BookInfo.class.getAnnotation(Book.class);
        System.out.println(classBook.name());  // 输出 Java核心技术
        System.out.println(classBook.price()); // 输出 12.34
    }
}
```

## 注解的典型使用场景

- **替代配置文件**：用注解描述配置，替代 `web.xml`、XML 等外部文件，例如 Servlet 3.0 的 `@WebServlet`、Spring 的 `@Component`/`@RequestMapping`、JUnit 的 `@Test`。
- **运行期处理（反射）**：程序运行时通过反射读取 `RUNTIME` 注解的属性值，动态执行逻辑，如上述 `@Book` 的解析、依赖注入、权限校验。
- **编译期处理（注解处理器）**：定义 `javax.annotation.processing.Processor`（APT），在编译期读取 `SOURCE`/`CLASS` 注解并生成源码或校验代码，如 Lombok、Dagger 等框架。
- **代码检查与文档**：如 `@Override`、`@FunctionalInterface` 由编译器做静态检查，`@Documented` 配合 javadoc 生成 API 文档。
