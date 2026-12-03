# Stream流

Stream就像一个高级的迭代器，只能遍历一次，要想操作流，首先需要有一个数据源，可以是数组或者集合。每次操作都会返回一个新的流对象，方便进行链式操作，但原有的流对象会保持不变

流的操作可以分为两种类型：

- 中间操作，可以有多个，每次返回一个新的流，可进行链式操作。
- 终端操作，只能有一个，每次执行完，这个流也就用光光了，无法执行下一个操作，因此只能放在最后

**核心特征**

- **惰性求值**：中间操作只记录处理逻辑，并不会立即执行；只有当遇到终端操作时，整条流水线才会被真正触发执行。
- **一次性**：一个流只能被消费一次，终端操作执行后流即关闭，再次使用会抛出 `IllegalStateException`（stream has already been operated upon or closed）。
- **不可复用**：如需再次遍历，必须重新从数据源获取一个新的流。
- **流水线（pipeline）**：若干个中间操作加上一个终端操作构成一条流水线；中间操作返回新流，因此可以链式调用。
- **中间操作 vs 终端操作**：`filter`/`map` 等是中间操作，返回 `Stream`；`forEach`/`collect`/`count` 等是终端操作，返回具体结果。

> 版本说明：`java.util.stream.Stream` 及其核心 API 自 **Java 8** 引入。

## 创建流

```java
static <T> Stream<T> concat(Stream<? extends T> a, Stream<? extends T> b)：建一个延迟连接的流，其元素是第一个流的所有元素，后跟第二个流的所有元素
static <T> Stream<T> empty()：返回一个空的顺序Stream
static <T> Stream<T> of(T t)：返回包含单个元素的顺序Stream。
static <T> Stream<T> of(T... values)：返回元素为指定值的顺序有序流。
static <T> Stream<T> ofNullable(T t)：返回包含单个元素的顺序Stream；如果传入的值为 null，则返回一个空的Stream
```

除了上面的工厂方法，Stream 还提供了用于生成无限流的工厂方法（通常需配合 `limit` 使用）：

```java
static <T> Stream<T> iterate(T seed, UnaryOperator<T> f)：返回一个无限顺序有序流，第0个元素是seed，后续元素由f依次作用于前一个元素生成
static <T> Stream<T> iterate(T seed, Predicate<? super T> hasNext, UnaryOperator<T> next)：返回一个顺序有序流，从seed开始，在hasNext为true时不断产生元素（Java 9+）
static <T> Stream<T> generate(Supplier<? extends T> s)：返回一个无限顺序无序流，其中每个元素由提供的Supplier生成
```

如果是数组的话，可以使用Arrays提供的静态方法

```java
static <T> Stream<T> stream(T[] array)：返回一个以指定数组为源的顺序Stream。
static <T> Stream<T> stream(T[] array, int startInclusive, int endExclusive)：返回一个以指定对象数组的指定范围为源的顺序Stream
```

集合可以通过 `stream()` / `parallelStream()` 获取流；基本类型流可以使用 `IntStream.range` / `rangeClosed` 快速生成一段整数序列：

```java
default Stream<E> stream()：返回以此集合为源的顺序流
default Stream<E> parallelStream()：返回可能并行的以此集合为源的流
static IntStream range(int startInclusive, int endExclusive)：返回以1为步长从startInclusive（含）到endExclusive（不含）的顺序IntStream
static IntStream rangeClosed(int startInclusive, int endInclusive)：返回以1为步长从startInclusive（含）到endInclusive（含）的顺序IntStream
```

**使用场景**：从数组、集合、具体值、无限流等不同数据源构造流，是使用 Stream 的第一步。

```java
import java.util.*;
import java.util.stream.*;

public class CreateStreamDemo {
    public static void main(String[] args) {
        // 工厂方法
        Stream<String> of = Stream.of("a", "b", "c");
        Stream<String> empty = Stream.empty();
        Stream<String> ofNullable = Stream.ofNullable(null); // 空流
        Stream<String> concat = Stream.concat(Stream.of("a"), Stream.of("b"));

        // 无限流（配合 limit 截断）
        Stream<Integer> iterate = Stream.iterate(0, n -> n + 1).limit(5); // 0 1 2 3 4
        Stream<Integer> iterate9 = Stream.iterate(0, n -> n < 3, n -> n + 1); // 0 1 2（Java 9+）
        Stream<Double> generate = Stream.generate(Math::random).limit(2);

        // 数组
        Stream<String> fromArray = Arrays.stream(new String[]{"a", "b"});

        // 集合
        List<Integer> list = Arrays.asList(1, 2, 3);
        Stream<Integer> serial = list.stream();
        Stream<Integer> parallel = list.parallelStream();

        // 基本类型流
        IntStream.range(1, 4).forEach(System.out::print);       // 输出 123
        System.out.println();
        IntStream.rangeClosed(1, 4).forEach(System.out::print); // 输出 1234
    }
}
```

## 操作流

### 遍历

```java
// 过滤
Stream<T> filter(Predicate<? super T> predicate)：返回由与给定断言匹配的此流的元素组成的流
// 映射
<R> Stream<R> map(Function<? super T,? extends R> mapper)：返回由将给定函数应用于此流的元素的结果组成的流
// 迭代
void forEach(Consumer<? super T> action)：对此流的每个元素执行一个操作

Stream<T> peek(Consumer<? super T> action)：返回由此流的元素组成的流，同时在从生成的流中消耗元素时对每个元素执行提供的操作
```

补充映射与遍历相关 API：

```java
<R> Stream<R> flatMap(Function<? super T,? extends Stream<? extends R>> mapper)：将每个元素映射为一个流，再把所有流连接成一个流返回
IntStream mapToInt(ToIntFunction<? super T> mapper)：返回由将给定函数应用于此流元素的结果组成的IntStream
LongStream mapToLong(ToLongFunction<? super T> mapper)：返回由将给定函数应用于此流元素的结果组成的LongStream
DoubleStream mapToDouble(ToDoubleFunction<? super T> mapper)：返回由将给定函数应用于此流元素的结果组成的DoubleStream
void forEachOrdered(Consumer<? super T> action)：对此流的每个元素执行一个操作，如果流具有定义的遇到顺序，则按该顺序执行
```

基本类型流可通过 `boxed()` 重新装箱为引用类型流：

```java
Stream<Integer> boxed()：将 IntStream/LongStream/DoubleStream 的元素装箱为对应包装类型后返回 Stream
```

**使用场景**：`filter` 用于筛选；`map` 用于一对一转换；`flatMap` 用于一对多转换（如把“嵌套集合”拍平为单层）；`mapToInt` 等用于转换为基本类型流以避免装箱开销；`peek` 常用于调试观察流水线中间状态；`forEach` 用于终端遍历，在并行流中若要求顺序则使用 `forEachOrdered`。

```java
import java.util.*;
import java.util.stream.*;

public class MapDemo {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("a", "bb", "cc");

        // filter + map
        list.stream().filter(s -> s.length() > 1).map(String::toUpperCase)
                .forEach(System.out::println); // 输出 BB、CC

        // flatMap：把嵌套集合拍平
        List<List<Integer>> nested = Arrays.asList(Arrays.asList(1, 2), Arrays.asList(3, 4));
        List<Integer> flat = nested.stream()
                .flatMap(List::stream)
                .collect(Collectors.toList()); // [1, 2, 3, 4]

        // mapToInt + boxed
        int sum = list.stream().mapToInt(String::length).sum(); // 1 + 2 + 2 = 5
        Stream<Integer> boxed = IntStream.range(1, 4).boxed();  // Stream<Integer>[1, 2, 3]

        // peek 观察中间状态
        list.stream().peek(s -> System.out.println("peek: " + s))
                .map(String::toUpperCase).forEach(System.out::println);
    }
}
```

### 匹配

```java
boolean allMatch(Predicate<? super T> predicate)：返回此流的所有元素是否都与提供的断言匹配。
boolean anyMatch(Predicate<? super T> predicate)：返回此流的任何元素是否与提供的断言匹配
boolean noneMatch(Predicate<? super T> predicate)：返回此流的元素是否没有一个与提供的谓词匹配
```

**使用场景**：用于判断流中元素是否满足某种条件（短路操作，一旦能确定结果即停止处理）。

```java
List<Integer> list = Arrays.asList(1, 2, 3);
boolean all = list.stream().allMatch(n -> n > 0);   // true
boolean any = list.stream().anyMatch(n -> n > 2);   // true
boolean none = list.stream().noneMatch(n -> n > 3); // true
```

### 累积

```java
Optional<T> reduce(BinaryOperator<T> accumulator)：对此流的元素执行reduction，使用关联累积函数，并返回描述减少值（如果有）的Optional。
T reduce(T identity, BinaryOperator<T> accumulator)：对此流的元素执行reduction，使用提供的身份值和关联累积函数，并返回减少值
<U> U reduce(U identity, BiFunction<U,? super T,U> accumulator, BinaryOperator<U> combiner)：对此流的元素执行reduction，使用提供的身份、累积和组合函数
```

**使用场景**：把流中元素反复结合起来得到单个结果，如求和、求最大值、拼接字符串等。两参 `reduce(identity, ...)` 在空流时返回 `identity`，而单参 `reduce(...)` 返回 `Optional`。

代码示例：

```java
public class ReduceStreamDemo {
    public static void main(String[] args) {
        Integer[] ints = {0, 1, 2, 3};
        List<Integer> list = Arrays.asList(ints);

        Optional<Integer> optional = list.stream().reduce((a, b) -> a + b);
        Optional<Integer> optional1 = list.stream().reduce(Integer::sum);
        System.out.println(optional.orElse(0)); // 输出6
        System.out.println(optional1.orElse(0)); // 输出6

        int reduce = list.stream().reduce(6, (a, b) -> a + b);
        System.out.println(reduce);// 输出12
        int reduce1 = list.stream().reduce(6, Integer::sum);
        System.out.println(reduce1);// 输出12
    }
}
```

三参重载的额外示例（`U` 为结果类型，`combiner` 用于并行归约时合并各分片结果）：

```java
// 把 String 累加成长度总和（结果类型为 Integer）
int length = Stream.of("a", "bb", "ccc")
        .reduce(0, (acc, s) -> acc + s.length(), Integer::sum); // 6
```

### 转换

```java
<R> R collect(Supplier<R> supplier, BiConsumer<R,? super T> accumulator, BiConsumer<R,R> combiner)：对此流的元素执行一个 可变归约 操作。
<R, A> R collect(Collector<? super T,A,R> collector)：对此流的元素使用 Collector 执行一个 可变归约操作
default List<T> toList()：将此流的元素累积为List
Object[] toArray()：返回包含此流的元素的数组。
<A> A[] toArray(IntFunction<A[]> generator)：返回包含此流的元素的数组，使用提供的generator函数来分配返回的数组，以及可能需要用于分区执行或调整大小的其他数组
```

> 版本说明：`Stream.toList()` 为 **Java 16+**；早于该版本请使用 `collect(Collectors.toList())`。注意 `toList()` 返回的是不可变列表。

**使用场景**：把流转换为集合或数组，是流水线结尾最常用的终端操作。

```java
import java.util.*;
import java.util.stream.*;

public class CollectToDemo {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("a", "b", "c");

        List<String> collected = list.stream().collect(Collectors.toList()); // [a, b, c]
        List<String> toList = list.stream().toList();                        // Java 16+，不可变

        Object[] arr = list.stream().toArray();                 // Object[]{a, b, c}
        String[] strArr = list.stream().toArray(String[]::new); // String[]{a, b, c}
    }
}
```

### Collectors 常用收集器

`java.util.stream.Collectors` 提供了大量开箱即用的收集器，供 `collect(Collector)` 使用：

```java
static <T> Collector<T,?,List<T>> toList()：将元素累积到List
static <T> Collector<T,?,Set<T>> toSet()：将元素累积到Set
static <T,K,U> Collector<T,?,Map<K,U>> toMap(Function<? super T,? extends K> keyMapper, Function<? super T,? extends U> valueMapper)：累积到Map，遇到重复key时抛出IllegalStateException
static <T,K,U> Collector<T,?,Map<K,U>> toMap(Function keyMapper, Function valueMapper, BinaryOperator<U> mergeFunction)：累积到Map，重复key由mergeFunction合并
static <T,K> Collector<T,?,Map<K,List<T>>> groupingBy(Function<? super T,? extends K> classifier)：按分类函数对元素分组
static <T,K,A,D> Collector<T,?,Map<K,D>> groupingBy(Function classifier, Collector<? super T,A,D> downstream)：分组后对每组执行下游归约
static <T> Collector<T,?,Map<Boolean,List<T>>> partitioningBy(Predicate<? super T> predicate)：按键（true/false）分区
static Collector<CharSequence,?,String> joining()：将元素连接成一个String
static Collector<CharSequence,?,String> joining(CharSequence delimiter)：按分隔符连接
static <T> Collector<T,?,Long> counting()：统计元素个数
static <T> Collector<T,?,Integer> summingInt(ToIntFunction<? super T> mapper)：对映射后的int值求和
static <T> Collector<T,?,Double> averagingInt(ToIntFunction<? super T> mapper)：对映射后的int值求平均
static <T> Collector<T,?,IntSummaryStatistics> summarizingInt(ToIntFunction<? super T> mapper)：对映射后的int值做汇总统计
static <T,U,A,R> Collector<T,?,R> mapping(Function<? super T,? extends U> mapper, Collector<? super U,A,R> downstream)：先映射再交给下游收集器归约
```

**使用场景**：`groupingBy` 做分组统计、`partitioningBy` 做二分类、`toMap` 做键值映射、`joining` 拼接字符串、`summingInt`/`averagingInt`/`summarizingInt` 做数值统计。

```java
import java.util.*;
import java.util.stream.*;

public class CollectorsDemo {
    public static void main(String[] args) {
        List<String> list = Arrays.asList("a", "bb", "cc", "dd");

        // toList / toSet
        List<String> toList = list.stream().collect(Collectors.toList()); // [a, bb, cc, dd]
        Set<String> toSet = list.stream().collect(Collectors.toSet());

        // toMap（三参重载处理 key 冲突）：key=长度，value=原字符串，冲突则合并
        Map<Integer, String> toMap = list.stream()
                .collect(Collectors.toMap(String::length, s -> s, (a, b) -> a + b)); // {1=a, 2=bbccdd}

        // groupingBy 分组
        Map<Integer, List<String>> grouped = list.stream()
                .collect(Collectors.groupingBy(String::length)); // {1=[a], 2=[bb, cc, dd]}

        // groupingBy + 下游收集器 counting
        Map<Integer, Long> groupedCount = list.stream()
                .collect(Collectors.groupingBy(String::length, Collectors.counting())); // {1=1, 2=3}

        // partitioningBy 分区
        Map<Boolean, List<Integer>> part = Stream.of(1, 2, 3, 4)
                .collect(Collectors.partitioningBy(n -> n % 2 == 0)); // {false=[1, 3], true=[2, 4]}

        // joining 连接
        String joined = list.stream().collect(Collectors.joining(",", "[", "]")); // [a,bb,cc,dd]

        // summarizingInt 汇总统计
        IntSummaryStatistics stat = Stream.of(1, 2, 3, 4)
                .collect(Collectors.summarizingInt(Integer::intValue)); // count=4, sum=10, min=1, max=4, average=2.5

        // mapping：先映射再归约
        Map<Integer, Set<Character>> mapped = list.stream()
                .collect(Collectors.groupingBy(String::length,
                        Collectors.mapping(s -> s.charAt(0), Collectors.toSet())));
    }
}
```

### 其他api

```java
// 排序
Stream<T> sorted()：返回根据自然顺序排序的此流的元素组成的流。
Stream<T> sorted(Comparator<? super T> comparator)：返回根据提供的Comparator排序的此流的元素组成的流

Stream<T> limit(long maxSize)：返回由此流的元素组成的流，截断长度不超过maxSize
Stream<T> skip(long n)：返回丢弃流的前n个元素后剩余元素组成的流
Optional<T> max(Comparator<? super T> comparator)：根据提供的Comparator返回此流的最大元素。
Optional<T> min(Comparator<? super T> comparator)：根据提供的Comparator返回此流的最小元素
long count()：返回此流中元素的计数。
Stream<T> distinct()：返回此流的不同元素（根据 Object.equals(Object)）组成的流
Optional<T> findAny()：返回一个描述流中某个元素的 Optional，如果流为空则返回一个空的 Optional。
Optional<T> findFirst()：返回描述此流的第一个元素的 Optional，如果流为空则返回一个空的 Optional
```

补充截取相关操作（均为 **Java 9+**）：

```java
default Stream<T> takeWhile(Predicate<? super T> predicate)：返回一个流，包含从流开头开始尽可能长的满足predicate的元素
default Stream<T> dropWhile(Predicate<? super T> predicate)：返回丢弃开头尽可能长的满足predicate的元素后，剩余元素组成的流
```

**使用场景**：`sorted` 排序、`distinct` 去重、`limit`/`skip` 分页或截断、`takeWhile`/`dropWhile` 按条件头尾截取、`min`/`max`/`count` 聚合、`findFirst`/`findAny` 查找。

```java
import java.util.*;
import java.util.stream.*;

public class OtherApiDemo {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(3, 1, 2, 3, 4);

        list.stream().distinct().forEach(System.out::print);        // 输出 3124
        System.out.println();
        list.stream().sorted().forEach(System.out::print);          // 输出 12334
        System.out.println();
        list.stream().sorted(Comparator.reverseOrder()).forEach(System.out::print); // 输出 43321
        System.out.println();
        list.stream().limit(2).forEach(System.out::print);          // 输出 31
        System.out.println();
        list.stream().skip(2).forEach(System.out::print);           // 输出 234

        Optional<Integer> max = list.stream().max(Integer::compareTo); // Optional[4]
        Optional<Integer> min = list.stream().min(Integer::compareTo); // Optional[1]
        long count = list.stream().count();                            // 5
        Optional<Integer> first = list.stream().findFirst();           // Optional[3]

        // takeWhile / dropWhile（Java 9+），通常作用于有序流
        Stream.of(1, 2, 3, 4, 1).takeWhile(n -> n < 3).forEach(System.out::print); // 输出 12
        System.out.println();
        Stream.of(1, 2, 3, 4, 1).dropWhile(n -> n < 3).forEach(System.out::print); // 输出 341
    }
}
```

### Stream 与 Optional 的关系

当终端操作可能“没有结果”时（例如空流），Stream 使用 `Optional<T>` 来包装返回值，从而避免返回 `null`：

```java
Optional<T> findFirst()、Optional<T> findAny()：返回描述元素（或空）的 Optional
Optional<T> max(Comparator)、min(Comparator)：返回描述最值（或空）的 Optional
Optional<T> reduce(BinaryOperator<T> accumulator)：返回描述归约结果（或空）的 Optional
```

**使用场景**：对可能为空的查询结果做安全取值，配合 `orElse`/`orElseGet`/`ifPresent` 等方法使用。

```java
Optional<Integer> found = Stream.<Integer>empty().findFirst();
System.out.println(found.isPresent()); // false
System.out.println(found.orElse(-1));  // -1
found.ifPresent(System.out::println);  // 空流，无输出
```

### 并行流与线程安全

`parallelStream()` 与 `parallel()` 可以获得并行流，底层基于 `ForkJoinPool.commonPool()` 执行：

```java
default Stream<E> parallelStream()：返回可能并行的以此集合为源的流
S parallel()：返回一个等效的并行流（作用于已有流）
```

**使用场景**：数据量大且每个元素处理相互独立、计算密集时，可用并行流提升吞吐量。

并行流注意事项：

- 避免在并行流中修改共享可变状态（如外部集合、计数器），否则结果不确定，应使用 `collect`/`reduce` 等线程安全的归约方式。
- `forEach` 在并行流中不保证遇到顺序，若需顺序应使用 `forEachOrdered`。
- 数据量小或操作存在阻塞时，并行流可能反而更慢，需谨慎评估。

```java
import java.util.*;
import java.util.stream.*;

public class ParallelDemo {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

        // 使用 collect 归约，避免共享可变状态
        List<Integer> doubled = list.parallelStream()
                .map(n -> n * 2)
                .collect(Collectors.toList()); // [2, 4, 6, 8, 10]

        // 或对已有流调用 parallel()
        long count = list.stream().parallel().filter(n -> n % 2 == 0).count(); // 2
    }
}
```

### 基本类型流

`IntStream`/`LongStream`/`DoubleStream` 是 `Stream<Integer>`/`Stream<Long>`/`Stream<Double>` 的基本类型版本，内部直接存储 `int`/`long`/`double`，避免频繁的自动装箱与拆箱，适合数值计算场景。

- 通过 `mapToInt`/`mapToLong`/`mapToDouble` 从引用类型流转入。
- 通过 `boxed()`（或 `mapToObj`）再转回引用类型流。
- 常用终端操作：`sum()`、`average()`、`summaryStatistics()`、`min()`/`max()` 等。

```java
IntStream intStream = IntStream.of(1, 2, 3);
int sum = intStream.sum();                          // 6
OptionalDouble avg = IntStream.of(1, 2, 3).average(); // OptionalDouble[2.0]
```
