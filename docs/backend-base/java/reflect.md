# 反射

反射（Reflection）是 Java 提供的在运行期动态获取类信息、创建对象、调用方法与访问字段的机制。核心入口是 `java.lang.Class`，它是所有反射操作的起点，配合 `java.lang.reflect` 包下的 `Constructor`、`Method`、`Field`、`Array` 等类完成具体操作。

## 获取Class对象

`Class` 对象代表一个被 JVM 加载的类（或接口、数组、基本类型、枚举、注解、`void`）。同一个类在同一个类加载器中只有一个 `Class` 实例。常用的三种获取方式如下。

`static Class<?> forName(String className)`：根据全限定类名加载并返回对应的 `Class` 对象，会触发类的初始化，找不到类时抛出 `ClassNotFoundException`。

**使用场景**：类名以字符串形式存在（如配置文件、数据库驱动名）时动态加载。

```java
// 需处理 ClassNotFoundException
Class<?> clazz = Class.forName("java.lang.String"); // 输出 class java.lang.String
// 也可指定是否初始化（init=false 不触发静态代码块）与类加载器
Class<?> clazz2 = Class.forName("java.lang.String", false, ClassLoader.getSystemClassLoader());
```

`Class<?> getClass()`：`Object` 的方法，返回对象运行时的真实类型。

**使用场景**：已有对象实例，想获取它的运行时类。

```java
String s = "hello";
Class<?> clazz = s.getClass(); // 输出 class java.lang.String
```

`类名.class`：编译期就能确定类型，不触发类初始化，性能最好。

**使用场景**：编译期已知具体类型，作为方法参数或类型标记。

```java
Class<?> clazz = String.class; // 输出 class java.lang.String
```

除引用类型外，基本类型、数组与包装类也有对应的 `Class` 对象。

**使用场景**：需要基本类型或数组类型的 `Class` 时使用类型字面量，包装类的 `TYPE` 字段可用于运行时区分基本类型。

```java
Class<?> intClass = int.class;          // 输出 int
Class<?> intArrayClass = int[].class;   // 输出 class [I
Class<?> stringArrayClass = String[].class; // 输出 class [Ljava.lang.String;

// 包装类的 TYPE 常量等同于对应基本类型的 class 对象
System.out.println(Integer.TYPE == int.class);   // 输出 true
System.out.println(Integer.TYPE.getName());      // 输出 int
```

## 获取构造方法

反射操作构造方法使用 `java.lang.reflect.Constructor<T>`。`getConstructors`/`getConstructor` 只返回 `public` 构造方法；`getDeclaredConstructors`/`getDeclaredConstructor` 返回本类声明的全部构造方法（含 `private`，但不含继承而来的）。

后续示例统一使用如下示例类 `Person`：

```java
public class Person {
    private String name;
    private int age;
    public static String species = "human";

    public Person() {}

    public Person(String name) {
        this.name = name;
    }

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    private void secret() {
        System.out.println("private method");
    }

    public static void staticHello() {
        System.out.println("hello");
    }

    @Override
    public String toString() {
        return "Person{name='" + name + "', age=" + age + "}";
    }
}
```

`Constructor<?>[] getConstructors()`：返回本类所有 `public` 构造方法（构造方法不被继承，故仅为本类声明的公开构造）。

**使用场景**：需要枚举一个类所有对外可用的公开构造方法。

```java
Class<?> aClass = Person.class;
Constructor<?>[] constructors = aClass.getConstructors();
for (Constructor<?> constructor : constructors) {
    System.out.println(constructor);
}
// 输出 public Person() / public Person(java.lang.String) / public Person(java.lang.String,int)
```

`Constructor<T> getConstructor(Class<?>... parameterTypes)`：返回指定的 `public` 构造方法，参数类型需精确匹配，找不到时抛出 `NoSuchMethodException`。

**使用场景**：按参数类型定位某个公开构造方法并创建对象。

```java
Class<?> bClass = Person.class;
Constructor<?> constructor = bClass.getConstructor(); // 无参 public 构造
// 使用构造方法创建对象
Object obj = constructor.newInstance(); // 输出 Person{name='null', age=0}
```

```java
Class<?> cClass = Person.class;
// 注意：基本类型参数须用 int.class，而不是 Integer.class
Constructor<?> constructor = cClass.getConstructor(String.class, int.class);
// 使用构造方法创建对象
Object obj = constructor.newInstance("张三", 18); // 输出 Person{name='张三', age=18}
```

`Constructor<?>[] getDeclaredConstructors()`：返回本类声明的所有构造方法（含 `private`）。

**使用场景**：需要遍历包括私有构造方法在内的全部构造方法。

```java
Class<?> dClass = Person.class;
Constructor<?>[] constructors = dClass.getDeclaredConstructors();
System.out.println(constructors.length); // 输出本类构造方法个数
```

`Constructor<T> getDeclaredConstructor(Class<?>... parameterTypes)`：返回指定的构造方法（含 `private`）。

**使用场景**：需要调用私有构造方法（如单例模式的私有构造、工具类的无参私有构造）时。

```java
Class<?> eClass = Person.class;
Constructor<?> constructor = eClass.getDeclaredConstructor(String.class);
constructor.setAccessible(true);                 // 解除私有构造访问限制
Object obj = constructor.newInstance("李四");     // 输出 Person{name='李四', age=0}
```

`void setAccessible(boolean flag)`：来自 `java.lang.reflect.AccessibleObject`（Java 1.2 起），设为 `true` 可关闭 Java 语言的访问权限检查，从而访问 `private` 成员。

**使用场景**：反射访问私有构造方法、方法或字段前调用。

```java
constructor.setAccessible(true); // 允许访问私有构造
```

> 补充：`Class.newInstance()`（已废弃）只能调用 `public` 无参构造，且会把构造方法抛出的受检异常原样抛出。自 Java 9 起标记为 `@Deprecated`，推荐统一改用 `getDeclaredConstructor().newInstance()`，它能明确选择构造方法、支持私有构造并包装异常为 `InvocationTargetException`。

```java
// 不推荐
// Person p = (Person) Person.class.newInstance();

// 推荐写法
Person p = Person.class.getDeclaredConstructor().newInstance(); // 输出 Person{name='null', age=0}
```

## 获取成员方法

反射操作成员方法使用 `java.lang.reflect.Method`。`getMethods`/`getMethod` 返回 `public` 方法（含从父类、接口继承的方法）；`getDeclaredMethods`/`getDeclaredMethod` 只返回本类声明的方法（含 `private`，不含继承）。

`Method[] getMethods()`：返回所有 `public` 方法，包括继承而来的方法。

**使用场景**：需要调用或列举对象对外暴露的所有公开方法。

```java
Class<?> clazz = Person.class;
Method[] methods = clazz.getMethods();
for (Method method : methods) {
    System.out.println(method.getName());
}
// 输出包含 getName、setName、wait、equals、hashCode 等（含继承自 Object 的方法）
```

`Method getMethod(String name, Class<?>... parameterTypes)`：返回指定的 `public` 方法，方法名与参数类型需精确匹配。

**使用场景**：按名称和参数类型定位公开方法。

```java
Class<?> clazz = Person.class;
Method method = clazz.getMethod("setName", String.class);
System.out.println(method); // 输出 public void Person.setName(java.lang.String)
```

`Object invoke(Object obj, Object... args)`：在指定对象上调用该方法并返回结果；静态方法时 `obj` 传 `null`；方法抛出的异常会被包装成 `InvocationTargetException`。

**使用场景**：动态执行某个已知方法，如通用调用框架。

```java
Class<?> clazz = Person.class;
Person person = (Person) clazz.getDeclaredConstructor().newInstance();

Method setName = clazz.getMethod("setName", String.class);
setName.invoke(person, "王五");              // 调用实例方法

Method getName = clazz.getMethod("getName");
Object name = getName.invoke(person);        // 输出 王五

Method staticMethod = clazz.getMethod("staticHello");
staticMethod.invoke(null);                   // 静态方法：obj 传 null，输出 hello
```

> 注意事项：
> 1. `getMethod`/`invoke` 的参数类型必须精确匹配。例如方法签名是 `void setName(String)`，则 `getMethod("setName", String.class)` 正确；若传 `Integer.class` 会抛 `NoSuchMethodException`。
> 2. 调用可变参数方法时，若实参本身是 `Object[]`，需要显式再包一层或强转为 `(Object[])`，否则会被展开为多个参数。例如 `method.invoke(obj, new Object[]{arg1, arg2})` 与 `method.invoke(obj, (Object) new Object[]{arg1, arg2})` 语义不同；后者把整个数组当作单个可变参数。

`Method[] getDeclaredMethods()`：返回本类声明的所有方法（含 `private`，不含继承）。

**使用场景**：需要遍历自己声明的全部方法（如框架扫描 `@RequestMapping` 等方法级注解）。

```java
Class<?> clazz = Person.class;
Method[] methods = clazz.getDeclaredMethods();
for (Method method : methods) {
    System.out.println(method.getName());
}
// 输出包含 getName、setName、secret（私有方法）
```

`Method getDeclaredMethod(String name, Class<?>... parameterTypes)`：返回指定的本类方法（含 `private`）。

**使用场景**：需要反射调用某个私有方法。

```java
Class<?> clazz = Person.class;
Method method = clazz.getDeclaredMethod("secret");
method.setAccessible(true);                 // 解除私有方法访问限制
method.invoke(clazz.getDeclaredConstructor().newInstance()); // 输出 private method
```

## 获取成员变量

反射操作成员变量使用 `java.lang.reflect.Field`。`getFields`/`getField` 返回 `public` 字段（含继承，但不含 `private`/`protected`/默认）；`getDeclaredFields`/`getDeclaredField` 只返回本类声明的字段（含 `private`，不含继承）。

`Field[] getFields()`：返回所有 `public` 字段（包括继承的 `public` 字段）。

**使用场景**：列举对外可见的公开字段。

```java
Class<?> clazz = Person.class;
Field[] fields = clazz.getFields();
for (Field field : fields) {
    System.out.println(field.getName());
}
// 输出 species（Person 中 public static 字段）
```

`Field getField(String name)`：返回指定的 `public` 字段。

**使用场景**：按名称定位公开字段。

```java
Class<?> clazz = Person.class;
Field field = clazz.getField("species");
System.out.println(field); // 输出 public static java.lang.String Person.species
```

`Field[] getDeclaredFields()`：返回本类声明的所有字段（含 `private`）。

**使用场景**：需要遍历本类全部字段（如依赖注入、ORM 映射）。

```java
Class<?> clazz = Person.class;
Field[] fields = clazz.getDeclaredFields();
for (Field field : fields) {
    System.out.println(field.getName());
}
// 输出 name、age、species
```

`Field getDeclaredField(String name)`：返回指定的本类字段（含 `private`）。

**使用场景**：需要读写某个私有字段。

```java
Class<?> clazz = Person.class;
Field field = clazz.getDeclaredField("name");
field.setAccessible(true);                 // 解除私有字段访问限制
System.out.println(field.getName());       // 输出 name
```

`Object get(Object obj)` / `void set(Object obj, Object value)`：读取/设置指定对象上的字段值。字段为 `static` 时 `obj` 传 `null`。

**使用场景**：通用地读写对象字段。

```java
Class<?> clazz = Person.class;
Person person = (Person) clazz.getDeclaredConstructor(String.class, int.class)
        .newInstance("张三", 18);

Field nameField = clazz.getDeclaredField("name");
nameField.setAccessible(true);
Object name = nameField.get(person);        // 读取私有字段，输出 张三
nameField.set(person, "赵六");               // 修改私有字段
System.out.println(nameField.get(person));  // 输出 赵六

// static 字段：obj 传 null
Field speciesField = clazz.getField("species");
speciesField.set(null, "animal");           // 修改静态字段
System.out.println(speciesField.get(null)); // 输出 animal
```

`getInt`/`setInt`/`getLong`/`setLong` 等基本类型特化方法：直接返回/接收基本类型，避免装箱。

**使用场景**：字段为基本类型且追求性能时。

```java
Class<?> clazz = Person.class;
Person person = (Person) clazz.getDeclaredConstructor().newInstance();

Field ageField = clazz.getDeclaredField("age");
ageField.setAccessible(true);
ageField.setInt(person, 20);                // 等价于 ageField.set(person, 20) 但无装箱
int age = ageField.getInt(person);          // 输出 20
System.out.println(age);
```

## 获取注解

注解只有 `@Retention(RetentionPolicy.RUNTIME)` 才能被 JVM 在运行时保留，也才能通过反射读取；`SOURCE` 会被编译器丢弃，`CLASS` 在 JVM 加载时不保留（详见[注解](annotation.md)文档）。获取注解的 API 均在 `java.lang.Class`、`Method`、`Field`、`Constructor` 等 `AnnotatedElement` 接口实现类上。

`<A extends Annotation> A getAnnotation(Class<A> annotationClass)`：返回该元素上指定类型的注解，不存在返回 `null`。

**使用场景**：读取类/方法/字段上的某个运行时注解实例。

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)   // 必须为 RUNTIME，否则反射读不到
@Target({ElementType.TYPE, ElementType.METHOD, ElementType.FIELD})
@interface MyAnnotation {
    String value() default "";
}

@MyAnnotation("demo")
public class Demo {
    @MyAnnotation("field")
    private String field;
}

// 反射读取
MyAnnotation anno = Demo.class.getAnnotation(MyAnnotation.class);
System.out.println(anno.value());     // 输出 demo
```

`Annotation[] getAnnotations()`：返回该元素上的所有注解（含继承的注解，如 `@Inherited` 注解）。

**使用场景**：需要一次性拿到全部运行时注解。

```java
Annotation[] annotations = Demo.class.getAnnotations();
for (Annotation a : annotations) {
    System.out.println(a.annotationType().getName());
}
// 输出 MyAnnotation（全限定名）
```

`Annotation[] getDeclaredAnnotations()`：只返回本元素直接声明的注解（不含继承的注解）。

**使用场景**：需要区分注解是自身声明还是继承而来。

```java
Annotation[] declared = Demo.class.getDeclaredAnnotations();
System.out.println(declared.length); // 输出 1
```

`boolean isAnnotationPresent(Class<? extends Annotation> annotationClass)`：判断元素上是否存在指定注解，等价于 `getAnnotation(...) != null`。

**使用场景**：条件判断，如“是否有 `@Override`/自定义注解”再决定处理逻辑。

```java
if (Demo.class.isAnnotationPresent(MyAnnotation.class)) {
    System.out.println("存在 MyAnnotation"); // 输出 存在 MyAnnotation
}

Field field = Demo.class.getDeclaredField("field");
MyAnnotation fieldAnno = field.getAnnotation(MyAnnotation.class);
System.out.println(fieldAnno.value());     // 输出 field
```

## 获取继承关系与父类泛型

反射可以读取类的父类、实现的接口以及泛型信息。由于类型擦除，`getSuperclass`/`getInterfaces` 返回的是擦除后的原始类型，而 `getGenericSuperclass`/`getGenericInterfaces` 会保留泛型实参，用于还原类型参数。

`Class<? super T> getSuperclass()`：返回父类的 `Class` 对象，`Object` 的父类为 `null`。

**使用场景**：需要沿继承链向上查找父类。

```java
Class<?> superClass = Person.class.getSuperclass();
System.out.println(superClass);           // 输出 class java.lang.Object
```

`Class<?>[] getInterfaces()`：返回该类直接实现的全部接口的 `Class` 对象。

**使用场景**：判断类实现了哪些接口。

```java
Class<?>[] interfaces = String.class.getInterfaces();
for (Class<?> i : interfaces) {
    System.out.println(i.getName());
}
// 输出 java.io.Serializable、java.lang.Comparable、java.lang.CharSequence 等
```

`Type getGenericSuperclass()`：返回带泛型的父类类型，通常为 `java.lang.reflect.ParameterizedType`。

**使用场景**：还原父类上的泛型实参（如自定义 `BaseDao<T>` 的子类拿到 `T` 的实际类型）。

```java
import java.lang.reflect.ParameterizedType;
import java.lang.reflect.Type;
import java.util.ArrayList;

public class StringList extends ArrayList<String> {}

// 反射读取
Type genericSuper = StringList.class.getGenericSuperclass();
if (genericSuper instanceof ParameterizedType type) {
    System.out.println(type.getRawType());                 // 输出 class java.util.ArrayList
    for (Type arg : type.getActualTypeArguments()) {
        System.out.println(arg);                           // 输出 class java.lang.String
    }
}
```

`Type[] getGenericInterfaces()`：返回带泛型的接口类型数组。

**使用场景**：还原类实现接口时提供的泛型实参。

```java
import java.lang.reflect.ParameterizedType;
import java.lang.reflect.Type;

public interface Repository<T> {}

public class UserRepository implements Repository<String> {}

// 反射读取
Type[] genericInterfaces = UserRepository.class.getGenericInterfaces();
for (Type t : genericInterfaces) {
    if (t instanceof ParameterizedType type) {
        System.out.println(type.getRawType());             // 输出 interface Repository
        System.out.println(type.getActualTypeArguments()[0]); // 输出 class java.lang.String
    }
}
```

> 说明：`Type` 是 Java 反射中表示类型的接口（Java 1.5 起），`ParameterizedType`、`GenericArrayType`、`TypeVariable`、`WildcardType`、`Class<?>` 是其子接口。`ParameterizedType#getActualTypeArguments()` 返回泛型实参数组，`getRawType()` 返回擦除后的原始类型。

## 数组反射

`java.lang.reflect.Array` 提供动态创建与访问数组的能力，适合在运行时才确定数组元素类型和长度的场景。

`static Object newInstance(Class<?> componentType, int length)`：创建指定元素类型和长度的新数组。

**使用场景**：运行时动态创建数组，如不确定具体数组类型时统一处理。

```java
import java.lang.reflect.Array;

int[] arr = (int[]) Array.newInstance(int.class, 3);      // 创建 int[3]
Object strArr = Array.newInstance(String.class, 2);       // 创建 String[2]，返回 Object
```

`static int getLength(Object array)`：返回数组长度。

**使用场景**：按索引遍历时先获取长度。

```java
int[] arr = (int[]) Array.newInstance(int.class, 3);
System.out.println(Array.getLength(arr));                 // 输出 3
```

`static Object get(Object array, int index)` / `static void set(Object array, int index, Object value)`：读取/设置指定下标元素，返回 Object。

**使用场景**：索引访问数组元素，无需知道数组的具体类型。

```java
Object arr = Array.newInstance(String.class, 2);
Array.set(arr, 0, "a");
Array.set(arr, 1, "b");
System.out.println(Array.get(arr, 0));                    // 输出 a
System.out.println(Array.getLength(arr));                 // 输出 2
```

`static int getInt(Object array, int index)` / `static void setInt(Object array, int index, int value)`：针对基本类型的特化读写方法，避免装箱。

**使用场景**：对基本类型数组做高性能读写。

```java
Object arr = Array.newInstance(int.class, 2);
Array.setInt(arr, 0, 10);
System.out.println(Array.getInt(arr, 0));                 // 输出 10
System.out.println(arr.getClass().getName());             // 输出 [I
```

## 使用场景与性能

**使用场景**

- 框架的依赖注入与对象映射：Spring 通过反射读取 `@Autowired`/`@Value` 并注入依赖，MyBatis 通过反射读写实体属性完成结果集映射。
- 动态代理与 AOP：`java.lang.reflect.Proxy` + `InvocationHandler` 在运行时生成代理类，实现事务、日志、权限等横切逻辑。
- 通用工具与序列化/反序列化：Jackson、Gson 等通过反射读写字段完成 JSON 与对象互转。
- 注解驱动的配置替代 XML：扫描运行时注解并据此执行逻辑。

**性能开销**

- 反射调用比直接调用慢（方法解析、访问权限检查、装箱等），高频场景应缓存 `Method`/`Field`/`Constructor` 对象，避免在循环内重复 `getMethod`、`getDeclaredField`。
- 更快的替代方案：`java.lang.invoke.MethodHandle`（Java 7 起）、`LambdaMetafactory` 生成函数式接口等。
- `setAccessible(true)` 会关闭访问权限检查，可能破坏封装，应仅用于框架等确有必要且可信的代码。

**模块化限制（Java 9+）**

- Java 9 引入模块系统后，对 JDK 内部类型（如 `java.base` 中未导出的包）调用 `setAccessible(true)` 会抛出 `InaccessibleObjectException`，需要通过 `--add-opens` 显式开放。
- Java 9 起可使用 `canAccess(Object obj)` 判断当前是否能访问某成员，替代先尝试 `setAccessible` 再捕获异常的方式。

```java
import java.lang.reflect.Field;

Person person = new Person();
Field nameField = Person.class.getDeclaredField("name");
System.out.println(nameField.canAccess(person)); // 输出 false（私有字段默认不可访问）
nameField.setAccessible(true);
System.out.println(nameField.canAccess(person)); // 输出 true
```

> 注意：`getMethods`/`getFields` 会返回继承而来的成员，而 `getDeclaredXxx` 只返回本类声明的成员；使用 `setAccessible` 访问私有成员属于突破语言访问控制，务必谨慎，避免破坏封装与安全性。
