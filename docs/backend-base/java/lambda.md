# Lambda表达式

Lambda 表达式描述了一个代码块（或者叫匿名方法），可以将其作为参数传递给构造方法或者普通方法以便后续执行

使用Lambda的依据是必须有相应的函数接口，即内部只有一个抽象方法的接口

## 语法

每个 Lambda 表达式都遵循以下语法

```java
( parameter-list ) -> { expression-or-statements }
```

- () 中的 parameter-list 是以逗号分隔的参数，可以指定参数的类型，也可以不指定
- -> 相当于 Lambda 的标识符
- {} 中的 expression-or-statements 是 Lambda 函数的实现，可以是一个表达式，也可以是多条语句

### 省略规则

在函数式接口的抽象方法签名已知（编译期可推断）的前提下，Lambda 可以做若干简化：

- **省略参数类型**：编译器根据函数式接口的方法签名推断参数类型，`(Integer x, Integer y) -> ...` 可写成 `(x, y) -> ...`。
- **单参数省略圆括号**：仅有一个参数时括号可省略，如 `s -> ...`；无参数或多参数时括号不可省略。
- **单语句省略花括号与 return**：Lambda 体只有一条表达式语句时，可省略 `{}` 与 `return`，该表达式的值即为返回值；若为多条语句或需要显式 `return`，则必须使用 `{}`。

```java
// 完整写法
Comparator<Integer> c1 = (Integer x, Integer y) -> { return Integer.compare(x, y); };

// 省略参数类型
Comparator<Integer> c2 = (x, y) -> { return Integer.compare(x, y); };

// 单参数省略括号、单语句省略花括号与 return
Function<String, Integer> f = s -> s.length();
System.out.println(f.apply("hello")); // 输出 5
```

### 类型推断

Lambda 本身没有类型，其目标类型由上下文（函数式接口）决定，这一过程称为目标类型推断（target typing）。编译器会依据赋值目标、方法参数、强制转换等上下文推断参数类型与表达式类型，因此同一个 Lambda 可适配不同函数式接口，只要方法签名兼容：

```java
// 目标类型推断为 Runnable：无参、无返回值
Runnable r = () -> System.out.println("run");

// 目标类型推断为 Supplier：无参、有返回值
Supplier<String> s = () -> "supply";
```

## 使用场景

1. 为变量赋值

```java
Runnable r = () -> { System.out.println("沉默王二"); };
r.run();
```

2. 作为 return 结果

```java
static FileFilter getFilter(String ext){
    return (pathname) -> pathname.toString().endsWith(ext);
}
```

3. 作为数组元素

```java
final PathMatcher matchers[] ={
        (path) -> path.toString().endsWith("txt"),
        (path) -> path.toString().endsWith("java")
};
```

4. 作为普通方法或者构造方法的参数

```java
new Thread(() -> System.out.println("沉默王二")).start();
```

## 作用域

不要在 Lambda 表达式主体内对方法内的局部变量进行修改，Lambda 表达式中要用到的，但又未在 Lambda 表达式中声明的变量，必须声明为 final 或者是 effectively final，否则就会出现编译错误

Lambda 捕获的是变量的**值**。它捕获的自由变量（非 Lambda 参数、也非 Lambda 内部声明的变量）必须是 final 或 effectively final（即声明后不再被重新赋值）。因为 Lambda 底层由匿名内部类或 `invokedynamic` 实现，捕获的是变量的副本，若允许修改会与外部变量产生不一致。

Lambda 中的 `this` 指向**创建该 Lambda 的外部实例**，与匿名内部类不同：匿名内部类会创建一个新的 `this`，而 Lambda 不会，因此 Lambda 内调用外部实例方法无需像匿名内部类那样写成 `Outer.this`。

```java
public class ScopeDemo {
    private int count = 0;

    public void test() {
        int base = 100;          // effectively final：声明后未再赋值

        Supplier<Integer> sup = () -> {
            // base = 200;       // 编译错误：捕获的变量必须是 final 或 effectively final
            count++;             // 访问并修改外部实例字段是允许的
            return base + count;
        };
        System.out.println(sup.get()); // 输出 101

        Runnable r = () -> System.out.println(this.toString()); // this 指向外部的 ScopeDemo 实例
        r.run();
    }
}
```

## 方法引用

当要传递给Lambda体内的操作，已经有实现的方法了，就可以使用方法引用了，使用操作符 “::” 将方法名和对象或类的名字分隔开来

方法引用使用的前提条件：

1. 方法引用所引用的方法的参数列表必须要和函数式接口中抽象方法的参数列表相同（完全一致）。
2. 方法引用所引用的方法的的返回值必须要和函数式接口中抽象方法的返回值相同（完全一致）

方法引用共有四种形式：

| 形式 | 语法 | 等价的 Lambda |
|---|---|---|
| 对象::实例方法 | `obj::method` | `x -> obj.method(x)` |
| 类::静态方法 | `Class::staticMethod` | `x -> Class.staticMethod(x)` |
| 类::实例方法 | `Class::instanceMethod` | `(o, x) -> o.method(x)` |
| 类::构造方法 | `Class::new` | `x -> new Class(x)` |

### 对象::实例方法

**使用场景**：Lambda 体只是调用某个已存在对象的实例方法时，如 `System.out::println`。

```java
@Test
  public void test1(){
      PrintStream ps = System.out;
      Consumer<String> con = (str) -> ps.println(str);
      con.accept("Hello World！");

      System.out.println("--------------------------------");

      Consumer<String> con2 = ps::println;
      con2.accept("Hello Java8！");

      Consumer<String> con3 = System.out::println;
  }
  @Test
  public void test2(){
      Employee emp = new Employee(1, "张三", 18, 5112.99);

      Supplier<String> sup = () -> emp.getName();
      System.out.println(sup.get());

      System.out.println("----------------------------------");

      Employee emp1 = new Employee(2, "李四", 18, 5112.99);
      Supplier<String> sup2 = emp1::getName;
      System.out.println(sup2.get());
  }
```

### 类::静态方法

**使用场景**：Lambda 体只是调用某个类的静态方法时，如 `Math::max`、`Integer::compare`。

```java
@Test
  public void test3(){
      BiFunction<Double, Double, Double> fun = (x, y) -> Math.max(x, y);
      System.out.println(fun.apply(1.5, 22.2));

      System.out.println("--------------------------------------------------");
      BiFunction<Double, Double, Double> fun2 = Math::max;
      System.out.println(fun2.apply(1.2, 1.5));
  }

  @Test
  public void test4(){
      Comparator<Integer> com = (x, y) -> Integer.compare(x, y);
      System.out.println(com.compare(3,9));

      System.out.println("-------------------------------------");
      Comparator<Integer> com2 = Integer::compare;
      System.out.println(com2.compare(3,9));
  }
```

### 类::实例方法

**使用场景**：Lambda 的第一个参数作为方法调用者、其余参数作为方法参数时，如 `String::equals`、`Employee::show`。

```java
@Test
  public void test5(){
      BiPredicate<String, String> bp = (x, y) -> x.equals(y);
      System.out.println(bp.test("abcde", "abcde"));

      System.out.println("-----------------------------------------");
      BiPredicate<String, String> bp2 = String::equals;
      System.out.println(bp2.test("abc", "abc"));

      System.out.println("-----------------------------------------");
      Function<Employee, String> fun = (e) -> e.show();
      System.out.println(fun.apply(new Employee()));

      System.out.println("-----------------------------------------");
      Function<Employee, String> fun2 = Employee::show;
      System.out.println(fun2.apply(new Employee()));
  }
```

## 构造器引用

构造器使用的前提是构造器参数列表要与接口中抽象方法的参数列表一致

**使用场景**：Lambda 体只是 `new` 一个对象时，如 `Employee::new`、`int[]::new`。

语法格式为`类名 :: new`

```java
// Employee类中必须有一个 Employee(String name, int age) 的构造器
BiConsumer<String, Integer> biConsumer = Employee :: new;
biConsumer.accept("王五", 19)
```

数组引用和构造引用基本相同

```java
@Test
  public void test10(){
      //传统Lambda实现
      Function<Integer,int[]> function = (i) -> new int[i];
      int[] apply = function.apply(10);
      System.out.println(apply.length); // 10

      //数组类型引用实现
      function = int[] ::new;
      apply = function.apply(100);
      System.out.println(apply.length); // 100
  }
```

## 函数式接口

函数式接口的抽象方法的签名，基本就是lambda表达式的签名，这种抽象方法称为函数描述符

**函数式接口**：只包含**一个抽象方法**的接口，可以有任意多个默认方法和静态方法（以及从 `Object` 继承的 public 方法）。Lambda 只能赋值给函数式接口类型的变量。

Java 8 提供了 `@FunctionalInterface` 注解（`java.lang.FunctionalInterface`）用于编译期校验：若接口违反“只有一个抽象方法”的约定则编译报错。该注解可选，但推荐使用。

```java
@FunctionalInterface
public interface MyFunc<T> {
    void handle(T t);                             // 唯一的抽象方法

    default MyFunc<T> andThen(MyFunc<T> after) {  // 默认方法，不影响函数式接口
        return t -> { handle(t); after.handle(t); };
    }

    static <T> MyFunc<T> noop() {                 // 静态方法，不影响函数式接口
        return t -> {};
    }
}
```

`java.util.function` 包（Java 8+）提供了常用的内置函数式接口：

| 接口 | 抽象方法 | 说明 |
|---|---|---|
| `Supplier<T>` | `T get()` | 无参，返回一个 T |
| `Consumer<T>` | `void accept(T t)` | 消费一个 T，无返回 |
| `Predicate<T>` | `boolean test(T t)` | 判断，返回 boolean |
| `Function<T,R>` | `R apply(T t)` | 转换：T → R |
| `UnaryOperator<T>` | `T apply(T t)` | 一元运算，T → T，继承 `Function<T,T>` |
| `BinaryOperator<T>` | `T apply(T t, T u)` | 二元运算，两参一果同为 T，继承 `BiFunction<T,T,T>` |
| `BiFunction<T,U,R>` | `R apply(T t, U u)` | 双参转换 |
| `BiConsumer<T,U>` | `void accept(T t, U u)` | 消费两个参数 |
| `BiPredicate<T,U>` | `boolean test(T t, U u)` | 双参判断 |

### Supplier接口

接口仅包含一个无参的方法T get()，用来获取一个泛型参数指定类型的对象数据

由于这是一个函数式接口，对应的Lambda表达式需要“对外提供”一个符合泛型类型的对象数据

**使用场景**：延迟计算，或需要“生产”数据但不接收任何参数时，如提供默认值、生成随机数、计算集合中的最大值等。

```java
public class use_Supplier_Max_Value {
    private static int getMax(Supplier<Integer> suply) {
        return suply.get();
    }
    public static void main(String[] args) {
        Integer [] data=new Integer[] {6,5,4,3,2,1};
        int reslut=getMax(()->{
            int max=0;
            for (int i = 0; i < data.length; i++) {
                max=Math.max(max, data[i]);
            }
            return max;
        });
        System.out.println(reslut);
    }
}
```

### Consumer接口

与Supplier接口相反，它不是生产一个数据，而是消费一个数据，其数据类型由泛型决定

Consumer 接口中包含抽象方法 void accept(T t) ，意为消费一个指定泛型的数据

**使用场景**：遍历并逐项处理数据（如 `forEach`）、输出/打印、消费回调。与 `Supplier` 相反，它只“消费”数据而不产生返回值。

```java
public class Test_Comsumer {
    public static void generateX(Consumer<String> consumer) {
        consumer.accept("hello consumer");
    }
    public static void main(String[] args) {
        generateX(s->System.out.println(s));
    }
}
```

如果一个方法的参数和返回值全都是 Consumer 类型，那么就可以实现效果：消费数据的时候，首先做一个操作，然后再做一个操作，实现组合，默认方法andThen的实现：

```java
default Consumer<T> andThen(Consumer<? super T> after) {
    Objects.requireNonNull(after);
    return (T t) ‐> { accept(t); after.accept(t); }; 
    //1:  返回值为Consumer 那么需要 ()-> 表示函数式接口
    //2:  accept(t);为生产一个数据供应给 (T t)中的t
    //3:  after.accept(t);为利用这个t再次生成新的函数式接口 实现类始于builder的设计模式
}
```

一个实际使用的例子

```java
public class use_Consumer_FormattorName {
    public static void formattorPersonMsg(Consumer<String[]> con1, Consumer<String[]> con2) {
        // con1.accept(new String[]{ "迪丽热巴,女", "古力娜扎,女", "马尔扎哈,男" });
        // con2.accept(new String[]{ "迪丽热巴,女", "古力娜扎,女", "马尔扎哈,男" });
        // 一句代码搞定
        con1.andThen(con2).accept(new String[] { "迪丽热巴,女", "古力娜扎,女", "马尔扎哈,男" });
    }
    public static void main(String[] args) {
        formattorPersonMsg((s1) -> {
            for (int i = 0; i < s1.length; i++) {
                System.out.print(s1[i].split("\\,")[0] + " ");
            }
        }, (s2) -> {
            System.out.println();
            for (int i = 0; i < s2.length; i++) {
                System.out.print(s2[i].split("\\,")[1] + " ");
            }
        });
        System.out.println();
        printInfo(s->System.out.print(s.split("\\,")[0]),
                  s->System.out.println(","+s.split("\\,")[1]),datas);
    }
    // 自身自销 有意思
    private static void printInfo(Consumer<String> one, Consumer<String> two, String[] array) {
        for (String info : array) { // 这里每次产生 {迪丽热巴。性别：女 } String 数据 逻辑那边顺序处理就行
            one.andThen(two).accept(info); // 姓名：迪丽热巴。性别：女。 } }
        }
    }
}
```

### Predicate接口

Predicate 接口中包含一个抽象方法:boolean test(T t)，用于条件判断的场景

**使用场景**：条件过滤（如 `Stream.filter`、`Collection.removeIf`）、复合条件判断。除了 `and`/`or`/`negate`，它还提供静态方法 `isEqual(Object targetRef)`，用于判断是否与目标对象相等（内部基于 `Objects.equals`）。

既然是条件判断，就会存在与、或、非三种常见的逻辑关系，对应and or nagte (取反)三个默认方法

其中将两个 Predicate 条件使用“与”逻辑连接起来实现“并且”的效果时,类始于 Consumer接口 andThen()函数

```java
default Predicate<T> and(Predicate<? super T> other) {
    Objects.requireNonNull(other); 
    return (t) ‐> test(t) && other.test(t);
}
```

下面是一个实际使用的例子：

```java
public class Use_Predicate {
    // 判断字符串是否存在o  即使生产者 又是消费者接口
    private static void method_test(Predicate<String> predicate) {
         boolean b = predicate.test("OOM SOF");
         System.out.println(b);
    }
    // 判断字符串是否同时存在o h 同时
    private static void method_and(Predicate<String> predicate1,Predicate<String> predicate2) {
        boolean b = predicate1.and(predicate2).test("OOM SOF");
        System.out.println(b);
    }
    //判断字符串是否一方存在o h 
    private static void method_or(Predicate<String> predicate1,Predicate<String> predicate2) {
        boolean b = predicate1.or(predicate2).test("OOM SOF");
        System.out.println(b);
    }
    // 判断字符串不存在o 为真   相反结果
    private static void method_negate(Predicate<String> predicate) {
         boolean b = predicate.negate().test("OOM SOF");
         System.out.println(b);
    }
    public static void main(String[] args) {
        method_test((s)->s.contains("O"));
        method_and(s->s.contains("O"), s->s.contains("h"));
        method_or(s->s.contains("O"), s->s.contains("h"));
        method_negate(s->s.contains("O"));
    }
}
```

### Function接口

`Function<T, R>` 表示接受一个参数并产生结果的函数，主要成员：

- `R apply(T t)`：把 T 类型参数转换为 R 类型结果。
- `default <V> Function<T, V> andThen(Function<? super R, ? extends V> after)`：先执行当前函数，再把结果传给 `after`。
- `default <V> Function<V, R> compose(Function<? super V, ? extends T> before)`：先执行 `before`，再把结果传给当前函数（顺序与 `andThen` 相反）。
- `static <T> Function<T, T> identity()`：返回“原样返回输入”的函数。

**使用场景**：数据转换（对象 → 字段、字符串 → 长度等）、函数组合（把多个转换串联成管道）。

```java
import java.util.function.Function;

public class UseFunction {
    public static void main(String[] args) {
        Function<String, Integer> length = String::length;
        Function<Integer, Integer> square = x -> x * x;

        System.out.println(length.apply("hello"));               // 输出 5
        System.out.println(length.andThen(square).apply("abc")); // 先取长度再平方，输出 9
        System.out.println(square.compose(length).apply("abc")); // 先取长度再平方，输出 9
        System.out.println(Function.identity().apply("same"));   // 输出 same
    }
}
```

### UnaryOperator 与 BinaryOperator

- `UnaryOperator<T>`：继承自 `Function<T, T>`，抽象方法 `T apply(T t)`，输入与输出类型相同。
- `BinaryOperator<T>`：继承自 `BiFunction<T, T, T>`，抽象方法 `T apply(T t, T u)`，两个参数与返回值类型相同。
- 静态方法 `BinaryOperator.minBy(Comparator<? super T>)` / `maxBy(Comparator<? super T>)`：返回取最小 / 最大值的二元运算符。

**使用场景**：同类对象之间的运算，如数值取反、累加求和、取较大 / 较小值。

```java
import java.util.Comparator;
import java.util.function.BinaryOperator;
import java.util.function.UnaryOperator;

public class UseOperator {
    public static void main(String[] args) {
        UnaryOperator<Integer> negate = x -> -x;
        System.out.println(negate.apply(5)); // 输出 -5

        BinaryOperator<Integer> add = Integer::sum;
        System.out.println(add.apply(3, 4)); // 输出 7

        BinaryOperator<Integer> max = BinaryOperator.maxBy(Comparator.naturalOrder());
        System.out.println(max.apply(3, 4)); // 输出 4
    }
}
```

### BiFunction、BiConsumer、BiPredicate

带两个参数的对应版本：

- `BiFunction<T, U, R>`：`R apply(T t, U u)`，双参转换，另有 `andThen` 默认方法。
- `BiConsumer<T, U>`：`void accept(T t, U u)`，消费两个参数，另有 `andThen` 默认方法。
- `BiPredicate<T, U>`：`boolean test(T t, U u)`，双参判断，另有 `and`、`or`、`negate` 默认方法。

**使用场景**：需要两个输入参与的计算，如两数运算、键值对（Map.Entry）处理、双字段校验。

```java
import java.util.function.BiConsumer;
import java.util.function.BiFunction;
import java.util.function.BiPredicate;

public class UseBi {
    public static void main(String[] args) {
        BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
        System.out.println(add.apply(2, 3)); // 输出 5

        BiConsumer<String, Integer> print = (name, age) -> System.out.println(name + " " + age);
        print.accept("张三", 18); // 输出 张三 18

        BiPredicate<String, String> equal = String::equals;
        System.out.println(equal.test("a", "a")); // 输出 true
    }
}
```

### 基本类型特化接口

为避免频繁的自动装箱 / 拆箱带来的对象创建与 GC 开销，`java.util.function` 为常用基本类型提供了特化接口（均引入于 Java 8）：

- `IntSupplier`（`int getAsInt()`）、`LongSupplier`、`DoubleSupplier`、`BooleanSupplier`
- `IntConsumer`（`void accept(int value)`）、`LongConsumer`、`DoubleConsumer`
- `IntPredicate`（`boolean test(int value)`）、`LongPredicate`、`DoublePredicate`
- `IntFunction<R>`（`R apply(int value)`）、`ToIntFunction<T>`（`int applyAsInt(T value)`）、`IntToDoubleFunction` 等
- `IntUnaryOperator`（`int applyAsInt(int operand)`）、`IntBinaryOperator`（`int applyAsInt(int left, int right)`）
- 组合特化：`ToIntBiFunction`、`IntToLongFunction`、`LongToIntFunction` 等

命名规律：`XxxSupplier` / `XxxConsumer` / `XxxPredicate` 表示参数为基本类型 `xxx`；`ToXxxFunction` 表示返回值为 `xxx`；`XxxToYyyFunction` 表示入参 `xxx`、返回 `yyy`。

**使用场景**：对性能敏感、数据量大的数值计算（如 `IntStream` 的求和 / 过滤 / 映射），避免装箱开销。

```java
import java.util.function.IntBinaryOperator;
import java.util.function.IntPredicate;
import java.util.function.IntUnaryOperator;
import java.util.function.ToIntFunction;

public class UsePrimitiveFunc {
    public static void main(String[] args) {
        IntUnaryOperator inc = x -> x + 1;
        System.out.println(inc.applyAsInt(1)); // 输出 2

        IntBinaryOperator mul = (a, b) -> a * b;
        System.out.println(mul.applyAsInt(3, 4)); // 输出 12

        IntPredicate isEven = x -> x % 2 == 0;
        System.out.println(isEven.test(4)); // 输出 true

        ToIntFunction<String> length = String::length;
        System.out.println(length.applyAsInt("java")); // 输出 4
    }
}
```

## 常见使用场景

### 集合排序（Comparator）

`List.sort` / `Collections.sort` 接收 `Comparator`，可用 Lambda 简化排序逻辑。

```java
import java.util.ArrayList;
import java.util.List;

public class SortDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("banana", "apple", "cherry"));
        list.sort((a, b) -> a.length() - b.length()); // 按字符串长度升序
        System.out.println(list); // 输出 [apple, banana, cherry]
    }
}
```

### Runnable 与 Thread

`Runnable` 是函数式接口，可直接用 Lambda 作为线程任务。

```java
new Thread(() -> System.out.println("线程任务")).start(); // 输出 线程任务
```

### Stream 的 filter / map

`Stream.filter` 接收 `Predicate`，`Stream.map` 接收 `Function`。

```java
import java.util.List;

public class StreamDemo {
    public static void main(String[] args) {
        List<Integer> result = List.of(1, 2, 3, 4, 5).stream()
                .filter(n -> n % 2 == 0)   // 保留偶数
                .map(n -> n * 10)          // 每个元素放大 10 倍
                .toList();                 // Java 16+
        System.out.println(result); // 输出 [20, 40]
    }
}
```

### 事件监听

GUI 事件监听接口通常只有一个抽象方法，属于函数式接口，可用 Lambda 替代匿名内部类：

```java
// ActionListener 只有一个 actionPerformed(ActionEvent e) 抽象方法（需 Swing 上下文）
button.addActionListener(e -> System.out.println("按钮被点击")); // 输出 按钮被点击
```

### Optional 的 orElseGet

`Optional.orElseGet(Supplier)` 接收 `Supplier`，仅在值为空（empty）时才会调用，可用于延迟计算默认值。

```java
import java.util.Optional;

public class OptionalDemo {
    public static void main(String[] args) {
        Optional<String> empty = Optional.empty();
        System.out.println(empty.orElseGet(() -> "默认值")); // 输出 默认值

        Optional<String> present = Optional.of("有值");
        System.out.println(present.orElseGet(() -> "默认值")); // 输出 有值
    }
}
```
