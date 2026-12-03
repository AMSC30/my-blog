# 泛型

泛型（Generics）是 Java 5 引入的特性。在定义时无法确定具体的类型，需要等到使用的时候才能确定类型，为了避免数据类型转换异常，可以使用泛型，泛型可以理解为参数化的类型（parameterized type），即把类型当作参数来使用。泛型可以用在集合、数组、方法、类、接口等地方。

泛型的本质是编译期的类型检查机制，其价值主要体现在：

- **编译期类型检查**：类型不匹配会在编译阶段直接报错，把问题提前暴露，而不是等到运行期抛 `ClassCastException`。
- **避免强制类型转换**：从容器中取出元素时无需再强转，代码更简洁、更安全。
- **类型安全**：只要不使用原始类型（raw type）且不产生堆污染，编译器即可保证取出元素的类型正确。
- **编译后擦除**：泛型信息只在编译期存在，编译后被擦除（type erasure），因此基本不带来运行时开销（详见"类型擦除"）。

## 定义泛型

### 泛型类

在类名后声明类型参数，就可以在类的成员中使用它：

```java
public class GenericClass<T> {
    private T t;

    public void set(T t) {
        this.t = t;
    }

    public T get() {
        return t;
    }
}
```

**使用场景**：需要让同一个类在多种类型上复用时（如容器、包装器）。

```java
GenericClass<String> gc = new GenericClass<>(); // Java 7 起支持菱形运算符 <>
gc.set("hello");
String s = gc.get(); // 无需强制类型转换
System.out.println(s); // 输出 hello
```

### 泛型方法

泛型方法在返回值类型前声明自己的类型参数，类型在调用时确定：

```java
修饰符 <T> 返回值类型 方法名(参数列表){}
修饰符 <T> 返回值类型 方法名(T t){}            // 在调用时确定类型
修饰符 <T> 返回值类型 方法名(ArrayList<T> list,T...t){}
```

**使用场景**：方法本身需要处理任意类型，且该类型与所在类的类型参数无关（尤其是静态工具方法）。

```java
public class Util {
    // 静态方法：无法使用类上声明的类型参数，必须自己声明 <T>
    public static <T> T first(T[] arr) {
        return arr[0];
    }
}

String first = Util.first(new String[]{"a", "b"}); // 推断 T = String
System.out.println(first); // 输出 a
```

> 注意：静态方法、静态变量、静态初始化块不能使用类上声明的泛型参数。因为静态成员不属于某个对象，而类的类型参数要等到创建对象（`new`）时才确定。静态方法若要使用泛型，必须像上面那样自己声明类型参数。

### 泛型接口

```java
public interface GenericInterface<T> {
    T get();
}

class GenericClass<T> implements GenericInterface<T> { // 继续使用类型参数 T
    @Override
    public T get() { return null; }
}

class StringClass implements GenericInterface<String> { // 指定具体类型
    @Override
    public String get() { return "hello"; }
}
```

**使用场景**：定义行为契约（如 `Comparable<T>`、`List<E>`）而不限定具体类型。

泛型类、泛型方法、泛型接口的泛型参数可以有多个，多个参数之间用逗号隔开，如：\<T1,T2,T3\>

### 类型参数命名约定

为提高可读性，约定使用单个大写字母表示类型参数（源自 JLS 与官方教程）：

| 名称 | 含义 | 名称 | 含义 |
| --- | --- | --- | --- |
| `T` | Type（通用类型） | `K` | Key（键） |
| `E` | Element（集合元素） | `V` | Value（值） |
| `N` | Number（数值） | `S`、`U`、`V` | 第 2、3、4 个通用类型 |

如 `Map<K, V>`、`List<E>`、`Comparable<T>`。

## 类型限定

类型限定规定在使用泛型类、泛型方法、泛型接口时，只能使用限定的参数类型及其继承的子类。

**单限定**：使用 `extends` 指定上界（对泛型而言，`extends` 表示"是……的子类型"，用于接口时同样写 `extends`）：

```java
public class NumBox<T extends Number> {
    private T value;
    public void set(T value) { this.value = value; }
    public double asDouble() { return value.doubleValue(); } // 上界 Number 保证有 doubleValue()
}

NumBox<Integer> box = new NumBox<>(); // 正确，Integer extends Number
// NumBox<String> bad;                // 编译错误：String 不是 Number 的子类型
```

**多重限定**：用 `&` 连接多个上界，写作 `T extends A & B`。其中**类必须放在第一个位置，且最多只能有一个类**，其余只能是接口：

```java
class A {}
interface B {}
interface C {}

// 正确：类 A 在最前，接口可多个
class Impl<T extends A & B & C> {}

// 错误示例（编译不通过）：
// class X<T extends B & A> {}   // A 是类却不在第一位
// class Y<T extends A & B & A> {} // 出现多个类
```

**使用场景**：需要在方法体内调用上界类型的方法时（如 `T extends Comparable<T>` 以便排序比较）。

```java
public static <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
System.out.println(max(3, 5)); // 输出 5
```

## 通配符

通配符用 `?` 表示"未知类型"，只能出现在使用位置（声明变量、方法参数等），不能用于定义泛型类/方法本身。

1. 泛型通配符：\<?\>

泛型通配符 ? 可以表示任意类型，如：

```java
List<?> list = new ArrayList<String>();
```

**使用场景**：只关心"某种未知类型"、不依赖具体类型时（如只读遍历）。

读取时元素类型为 `Object`；**不能向其 `add` 任何元素（`null` 除外）**，因为编译器无法确定真实的类型参数：

```java
List<?> list = new ArrayList<String>();
Object o = list.get(0); // 可以读，类型为 Object
// list.add("x");      // 编译错误：无法添加元素
list.add(null);         // 唯一允许的“写入”
```

2. 泛型上限：\<? extends 类型\>

问号只能接收 extends 类型的本类类型及其子类类型，如：

```java
List<? extends Number> list = new ArrayList<Integer>();
```

**使用场景**：作为"生产者（Producer）"只读取数据时（方法参数类型收窄）。

```java
// 只能读，读出来是上界 Number
Number n = list.get(0);
// list.add(1); // 编译错误：无法向 <? extends Number> 写入
```

3. 泛型下限：\<? super 类型\>

问号只能接收 super 类型的本类类型及其父类类型，如：

```java
List<? super Number> list = new ArrayList<Object>();
```

**使用场景**：作为"消费者（Consumer）"只写入数据时。

```java
list.add(1);            // 可以写入 Number 及其子类
list.add(3.14);
Object o = list.get(0); // 可以读，但类型退化为 Object
```

### PECS 原则

**PECS**（Producer Extends, Consumer Super）：泛型容器用于**产出/读取（Producer）**元素时用 `? extends T`；用于**消费/写入（Consumer）**元素时用 `? super T`。若既要读又要写，则不应使用通配符。

| 通配符 | 能否读 | 读出的类型 | 能否写 | 可写入的类型 |
| --- | --- | --- | --- | --- |
| \<?\> | 能 | `Object` | 否（`null` 除外） | — |
| \<? extends T\> | 能 | `T`（上界） | 否 | 仅 `null` |
| \<? super T\> | 能 | `Object` | 能 | `T` 及其子类 |

**使用场景**：设计同时接收"生产者"与"消费者"的通用 API，典型如 JDK 的 `Collections.copy(List<? super T> dest, List<? extends T> src)`。

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src) {
    for (int i = 0; i < src.size(); i++) {
        dest.set(i, src.get(i)); // src 读取（extends）、dest 写入（super）
    }
}
```

## 类型擦除

**类型擦除（Type Erasure）** 是 Java 泛型的实现方式：泛型信息只存在于编译期，编译完成后被擦除、运行时不保留（这也是为了向后兼容 Java 5 之前的代码）。

擦除规则：

- 无界类型参数擦除为其上界，默认是 `Object`；有界参数 `T extends Number` 擦除为第一个上界 `Number`。
- 编译器在必要处自动插入**类型转换**，保证取出元素后可直接赋给声明类型。
- 为保持多态，编译器会生成**桥接方法（bridge method）**。

擦除后 `List<String>` 与 `List<Integer>` 在运行期是同一个类：

```java
List<String> a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass()); // 输出 true
```

**桥接方法**示例：

```java
class Node<T> {
    private T data;
    public void setData(T data) { this.data = data; }
}

class StringNode extends Node<String> {
    @Override
    public void setData(String data) { super.setData(data); }
}
```

擦除后 `Node.setData` 变为 `setData(Object)`，而 `StringNode.setData(String)` 并未真正重写它。编译器会在 `StringNode` 中生成一个桥接方法：

```java
// 编译器生成的桥接方法（示意）
public void setData(Object data) {
    setData((String) data); // 先强转，再调用 String 版本
}
```

**使用场景**：理解"为什么运行时拿不到泛型类型"以及反射、可变参数中的相关问题。

## 泛型的限制

由于类型擦除，泛型存在若干编译期限制：

- **不能用基本类型作为类型实参**：`List<int>` 编译错误，必须使用包装类 `List<Integer>`（自动装箱/拆箱）。
- **不能创建泛型数组**：`new List<String>[10]`、`new T[10]` 均编译错误。需要时可退化为 `(T[]) new Object[n]`（会产生 unchecked 警告），或使用反射 `Array.newInstance`。
- **静态成员不能使用类声明的类型参数**：静态变量、静态方法（除非自己声明类型参数）、静态初始化块都不能引用类上的 `T`。
- **不能用 instanceof 判断参数化类型**：`obj instanceof List<String>` 非法，只能写成 `obj instanceof List<?>` 或 `obj instanceof List`（原始类型）。
- **不能实例化类型参数**：`new T()`、`new T(...)` 非法（运行时不知道具体类型）。
- **不能定义泛型异常类**：泛型类不能继承 `Throwable`，如 `class MyException<T> extends Exception {}` 编译错误；也不能在 `catch` 中捕获带类型参数的异常。
- **不能重载仅类型参数不同的方法**：擦除后签名相同会冲突，如 `void m(List<String>)` 与 `void m(List<Integer>)` 无法共存。

```java
// 以下均编译错误，仅作说明
// List<int> list = new ArrayList<>();        // 不能使用基本类型
// List<String>[] arr = new List[10];         // 不能创建泛型数组
// class MyException<T> extends Exception {}  // 不能定义泛型异常类
```

**使用场景**：编写泛型代码时避开这些限制（例如用包装类、用 `List<?>` 做类型判断）。

## 泛型的继承与协变

泛型是**不变（invariant）**的：即使 `String` 是 `Object` 的子类型，`List<String>` 也**不是** `List<Object>` 的子类型。

```java
List<String> ls = new ArrayList<>();
// List<Object> lo = ls; // 编译错误：不兼容的类型
```

这其实是一种保护：若能这样赋值，就可以通过 `lo.add(1)` 往原本只放 `String` 的列表塞入 `Integer`，破坏类型安全。因此需要通配符来表达"某种子类型的列表"，即协变：

```java
List<String> ls = new ArrayList<>();
List<? extends Object> lo = ls; // 正确：List<String> 是 List<? extends Object> 的子类型
```

对比数组：数组是**协变**的，`Object[] arr = new String[1];` 可以编译通过，但运行期 `arr[0] = 1;` 会抛 `ArrayStoreException`。泛型通过"不变 + 通配符"把这类错误提前到编译期发现。

## 泛型与可变参数

泛型可变参数 `T...` 会被擦除为 `Object[]`，可能造成**堆污染（heap pollution）**——即把类型不匹配的对象放进数组，从而在后续读取时抛出 `ClassCastException`。编译器会给出 unchecked 警告。

**堆污染**示例：

```java
static void heapPollution(List<String>... lists) { // 警告：possible heap pollution
    Object[] array = lists;
    array[0] = List.of(1, 2, 3); // 运行时实际存入了 List<Integer>
    String s = lists[0].get(0);  // ClassCastException
}
```

使用 `@SafeVarargs` 可以抑制这类 unchecked 警告，向编译器"承诺"方法体内不会对可变参数数组做不安全操作。

```java
@SafeVarargs
static <T> List<T> asList(T... items) {
    List<T> list = new ArrayList<>();
    Collections.addAll(list, items);
    return list;
}

System.out.println(asList("a", "b")); // 输出 [a, b]
```

`@SafeVarargs` 的使用限制：

- **Java 7 引入**，只能标注 `static` 方法、`final` 实例方法和构造器。
- **Java 9 起**，也可标注 `private` 实例方法（因为 private 方法不会被重写）。
- 只能用于可变参数为泛型（或参数化）类型的方法；普通方法标注会产生编译错误。

## 泛型与反射

由于类型擦除，运行时无法直接获得对象实例的类型实参；但对于"在签名/声明中显式写出的泛型"，可以通过 `java.lang.reflect` 拿到。

核心类型 `java.lang.reflect.Type`（Java 5 引入）是所有类型的公共父接口，常见子接口/实现：

- `Class`：普通类。
- `ParameterizedType`：参数化类型，如 `List<String>`；可用 `getRawType()`、`getActualTypeArguments()` 获取原始类型与实参。
- `GenericArrayType`：泛型数组，如 `T[]`。
- `TypeVariable`：类型变量，如 `T`。
- `WildcardType`：通配符类型，如 `? extends Number`。

常用 API：

- `Class<?> getGenericSuperclass()`：获取带泛型的直接父类。
- `Class<?>[] getGenericInterfaces()`：获取带泛型的直接接口。
- `Method#getGenericReturnType()`、`getGenericParameterTypes()`：获取方法返回/参数类型的泛型信息。
- `Field#getGenericType()`：获取字段的泛型类型。

**使用场景**：框架/工具中需要在运行时还原声明的泛型类型（如 JSON 反序列化 `TypeReference`、依赖注入的泛型解析）。

```java
import java.lang.reflect.ParameterizedType;
import java.lang.reflect.Type;
import java.util.ArrayList;
import java.util.List;

public class TypeReflectDemo extends ArrayList<String> {

    public List<String> getList() { return null; }

    public static void main(String[] args) throws Exception {
        // 1) getGenericSuperclass()：拿到父类 ArrayList<String>
        Type superType = TypeReflectDemo.class.getGenericSuperclass();
        ParameterizedType pt = (ParameterizedType) superType;
        System.out.println(pt.getRawType());                // 输出 class java.util.ArrayList
        System.out.println(pt.getActualTypeArguments()[0]); // 输出 class java.lang.String

        // 2) getGenericReturnType()：拿到方法返回类型 List<String>
        Type retType = TypeReflectDemo.class
                .getMethod("getList").getGenericReturnType();
        ParameterizedType pt2 = (ParameterizedType) retType;
        System.out.println(pt2.getActualTypeArguments()[0]); // 输出 class java.lang.String
    }
}
```

**限制**：只有"声明中显式写出泛型"的地方才能反射得到；运行时新建对象的类型实参（`new ArrayList<String>()` 里的 `String`）因擦除无法获取：

```java
List<String> list = new ArrayList<>();
System.out.println(list.getClass()); // 输出 class java.util.ArrayList，拿不到 <String>
```

若确需在运行期捕获类型实参，可使用匿名子类技巧（把类型信息固化进"父类签名"）：

```java
Type type = new ArrayList<String>() {}.getClass().getGenericSuperclass();
System.out.println(((ParameterizedType) type).getActualTypeArguments()[0]);
// 输出 class java.lang.String
```

## 显式类型实参

当类型推断无法满足需求时，可以显式指定类型实参，语法为 `类名.<类型>方法名(...)` 或 `对象名.<类型>方法名(...)`。

**使用场景**：推断结果不符合预期，或需要指定无法从参数推断出的类型（如作为 `var`/赋值目标时）。

```java
public class TypeWitness {
    static <T> T pick(T a, T b) { return a; }
    <T> T pickInstance(T a) { return a; }

    public static void main(String[] args) {
        // 依赖类型推断
        String s1 = pick("a", "b");

        // 显式指定类型实参：类名.<类型>方法(...)
        String s2 = TypeWitness.<String>pick("a", "b");

        // 实例方法：对象名.<类型>方法(...)，this.<String>method() 同理
        String s3 = new TypeWitness().<String>pickInstance("a");

        System.out.println(s1 + s2 + s3); // 输出 aaa
    }
}
```

常见于无法从参数推断类型的方法，如：

```java
List<String> list = Collections.<String>emptyList();
```
