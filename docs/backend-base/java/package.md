# 包装类

基本类型对应的类就是包装类，例如 int 对应的包装类是 Integer。Java 为 8 种基本类型都提供了对应的包装类，让基本类型也能以对象的形式参与编程（放入集合、作为泛型参数、参与反射等）

## 基本类型与包装类的对应关系

| 基本类型 | 包装类 | 父类 | 可空 |
| --- | --- | --- | --- |
| byte | Byte | Number | 是 |
| short | Short | Number | 是 |
| int | Integer | Number | 是 |
| long | Long | Number | 是 |
| float | Float | Number | 是 |
| double | Double | Number | 是 |
| char | Character | Object | 是 |
| boolean | Boolean | Object | 是 |

> 说明：Byte、Short、Integer、Long、Float、Double 都继承自抽象类 java.lang.Number，都具有 byteValue、shortValue、intValue、longValue、floatValue、doubleValue 这组转换方法；Character 和 Boolean 不继承 Number。除 Boolean 外，其余包装类都实现了 Comparable 接口，可直接比较大小

## 装箱与拆箱

装箱：将基本类型转换为对应的包装类，如 Integer 提供了 valueOf() 方法。Integer i = Integer.valueOf(100);

拆箱：将包装类转换为对应的基本类型，如 Integer 提供了 intValue() 方法。int a = i.intValue();

```java
Integer chenmo = new Integer(10); // 手动装箱（new 构造方法已弃用，见后文）
int wanger = chenmo.intValue();   // 手动拆箱
```

这是显式（手动）装箱与拆箱。Java 5 起引入了自动装箱与自动拆箱，编译器会在需要时自动插入 valueOf / xxxValue 调用

```java
Integer chenmo = 10;  // 自动装箱，等价于 Integer.valueOf(10)
int wanger = chenmo;  // 自动拆箱，等价于 chenmo.intValue()
System.out.println(wanger); // 10
```

### 自动装箱的缓存

当进行自动装箱时，如果数字在 -128 至 127 之间时，会直接使用缓存中的对象，而不是重新创建一个对象

```java
Integer x = 127, y = 127;
System.out.println(x == y); // true，取自缓存的同一个对象

Integer m = 128, n = 128;
System.out.println(m == n); // false，超出缓存范围，各自 new 一个对象

Integer p = 100, q = 100;
System.out.println(p.equals(q)); // true，比较值应使用 equals
```

> 注意：各包装类的缓存范围——Byte、Short、Integer、Long 缓存 -128 ~ 127（Integer/Long 可用 `-XX:AutoBoxCacheMax` 调整上限）；Character 缓存 '\u0000' ~ '\u007F'；Boolean 始终只缓存 TRUE 和 FALSE 两个实例；Float、Double 不缓存。因此**判断包装类的值是否相等时应使用 equals，而不是 ==**

### 常见的装箱拆箱陷阱

1. 自动拆箱抛出 NullPointerException

```java
Map\<String, Integer> map = new HashMap<>();
Integer count = map.get("key"); // 不存在的键返回 null
// int n = count;               // 抛 NullPointerException，自动拆箱遇到 null
int safe = count == null ? 0 : count;
System.out.println(safe);       // 0
```

2. `==` 比较的是对象地址，而不是数值（见上文缓存示例）

3. 三元运算符的隐式拆箱：`boolean ? Integer : int` 时，结果会被统一提升为基本类型，可能触发拆箱

```java
Integer a = null;
// Integer r = true ? a : 0; // 抛 NullPointerException，因为分支被统一为 int
```

### 已弃用的构造方法

各包装类通过 new 创建对象的构造方法（如 new Integer(10)）自 JDK 9 起已标记为 @Deprecated，并标注为“for removal”。官方推荐使用 valueOf 等静态工厂方法，它们可以复用缓存、效率更高

```java
Integer deprecated = new Integer(10); // 已弃用，编译会有警告
Integer recommended = Integer.valueOf(10); // 推荐，可能返回缓存对象
```

## 包装类的常用方法

### 常量

1. MAX_VALUE：该类型能表示的最大值
2. MIN_VALUE：该类型能表示的最小值
3. SIZE：以二进制补码形式表示该类型值所需的位数（Java 8 新增）
4. BYTES：以二进制补码形式表示该类型值所需的字节数，等于 SIZE / 8（Java 8 新增）
5. TYPE：表示该基本类型的 Class 对象

```java
System.out.println(Integer.MIN_VALUE); // -2147483648
System.out.println(Integer.MAX_VALUE); // 2147483647
System.out.println(Integer.SIZE);      // 32
System.out.println(Integer.BYTES);     // 4
System.out.println(Integer.TYPE);      // int
System.out.println(Character.MIN_VALUE); // \u0000（空字符）
System.out.println(Character.MAX_VALUE); // \uffff
System.out.println(Character.SIZE);      // 16
System.out.println(Character.BYTES);     // 2
System.out.println(Double.MAX_VALUE);    // 1.7976931348623157E308
```

> 补充：Character 还提供了 MIN_RADIX（2）和 MAX_RADIX（36），用于表示进制的最小/最大基数（即 2 进制到 36 进制）

### 与基本类型互转

1. static 包装类 valueOf(xxx value)：将基本类型装箱为包装类对象
2. xxx xxxValue()：将包装类拆箱为基本类型，如 intValue()、doubleValue()、booleanValue()、charValue()
3. static 包装类 valueOf(String s)：将字符串解析并装箱（String 无此重载的为 Character 等）

```java
Integer i = Integer.valueOf(100); // 装箱
int a = i.intValue();             // 拆箱
double d = Double.valueOf(3.14).doubleValue(); // 3.14
Character c = Character.valueOf('A');
char ch = c.charValue();
System.out.println(a + ", " + d + ", " + ch); // 100, 3.14, A
```

### 字符串解析

在包装类中，都有一个类似 parseXXX 的静态方法，用于将字符串转换为对应的基本类型。如 Integer 提供了 parseInt() 方法

1. static int parseInt(String s)：将字符串按十进制解析为 int
2. static int parseInt(String s, int radix)：按指定进制解析
3. static int parseInt(CharSequence s, int beginIndex, int endIndex, int radix)：解析子串，适用于 CharSequence（Java 9 新增）
4. static Integer valueOf(String s)：解析字符串并装箱（返回包装类对象）
5. static Integer decode(String nm)：解析十进制、十六进制（0x/0X/#）或八进制（0）字符串

```java
int i = Integer.parseInt("100");             // 100
int hex = Integer.parseInt("FF", 16);        // 255，按 16 进制解析
long l = Long.parseLong("123456789012");     // 123456789012
double d = Double.parseDouble("3.14");       // 3.14
boolean flag = Boolean.parseBoolean("true"); // true
Integer boxed = Integer.valueOf("100");      // 100（包装类对象）
Integer decoded = Integer.decode("0xFF");    // 255
System.out.println(i + ", " + hex + ", " + decoded); // 100, 255, 255
```

> 注意：parseXXX 在字符串格式非法时会抛出 NumberFormatException（受检之外的运行时异常）。Character 没有 parseChar，字符可直接用 `char c = 'A';` 或 `"A".charAt(0)` 获取

### 转换为字符串

在包装类中，还有一个类似 toString() 的方法，用于将基本类型转换为字符串。如 Integer 提供了 toString() 方法

1. static String toString(xxx value)：将基本类型转为十进制字符串
2. static String toString(int i, int radix)：按指定进制转为字符串
3. String toString()：实例方法，返回该对象表示的值的字符串
4. static String toHexString(int i)：转为十六进制字符串（Integer/Long 提供）
5. static String toOctalString(int i)：转为八进制字符串
6. static String toBinaryString(int i)：转为二进制字符串
7. static String toUnsignedString(int i)：转为无符号十进制字符串（Java 8 新增）

```java
System.out.println(Integer.toString(255));         // 255
System.out.println(Integer.toString(255, 16));     // ff
System.out.println(Integer.toHexString(255));      // ff
System.out.println(Integer.toOctalString(8));      // 10
System.out.println(Integer.toBinaryString(5));     // 101
System.out.println(Integer.toUnsignedString(-1));  // 4294967295
```

### 比较与哈希

1. static int compare(xxx x, xxx y)：按数值比较，返回负数、0 或正数（数值型包装类）
2. int compareTo(包装类 another)：实例方法，按数值比较
3. boolean equals(Object obj)：比较两个包装类的值是否相等
4. static int hashCode(xxx value)：返回该值的哈希码（Java 8 新增）
5. int hashCode()：实例方法，返回哈希码
6. static boolean compareUnsigned(int x, int y)：按无符号值比较（Java 8 新增）

```java
System.out.println(Integer.compare(3, 5));    // -1
System.out.println(Integer.compare(5, 5));    // 0
System.out.println(Integer.compareUnsigned(-1, 1)); // 1，-1 视为 4294967295
System.out.println(Integer.valueOf(100).compareTo(200)); // -1
System.out.println(Integer.valueOf(100).equals(100));    // true
System.out.println(Integer.hashCode(100));    // 100
```

### 数值运算

1. static int max(int a, int b)、min(int a, int b)：求最大值 / 最小值（Java 8 新增）
2. static int sum(int a, int b)：求和（Java 8 新增）
3. static int signum(int i)：返回符号，负数返回 -1、0 返回 0、正数返回 1

```java
System.out.println(Integer.max(3, 8)); // 8
System.out.println(Integer.min(3, 8)); // 3
System.out.println(Integer.sum(3, 8)); // 11
System.out.println(Integer.signum(-5)); // -1
```

### 无符号运算

Java 的 int/long 是有符号的，但 Integer/Long 提供了把二进制位当作无符号数处理的方法（Java 8 新增）

1. static long toUnsignedLong(int x)：把 int 按无符号解释后转为 long
2. static int parseUnsignedInt(String s)：把字符串按无符号十进制解析为 int
3. static int divideUnsigned(int dividend, int divisor)：无符号除法
4. static int remainderUnsigned(int dividend, int divisor)：无符号取余
5. static int compareUnsigned(int x, int y)：无符号比较

```java
System.out.println(Integer.toUnsignedLong(-1));        // 4294967295
System.out.println(Integer.parseUnsignedInt("4294967295")); // -1（按位解释）
System.out.println(Integer.divideUnsigned(-2, 2));     // 2147483647，4294967294 / 2
System.out.println(Integer.remainderUnsigned(-2, 3));  // 2，4294967294 % 3
```

### 位运算

Integer/Long 提供了常用的位操作方法（均为静态方法）

1. static int bitCount(int i)：统计二进制中 1 的个数
2. static int highestOneBit(int i)：返回最高位 1 对应的值
3. static int lowestOneBit(int i)：返回最低位 1 对应的值
4. static int numberOfLeadingZeros(int i)：最高位 1 之前的 0 的个数
5. static int numberOfTrailingZeros(int i)：最低位 1 之后的 0 的个数
6. static int rotateLeft(int i, int distance)、rotateRight(int i, int distance)：循环左移 / 右移
7. static int reverse(int i)、reverseBytes(int i)：按位反转 / 按字节反转

```java
System.out.println(Integer.bitCount(7));              // 3，二进制 111
System.out.println(Integer.highestOneBit(10));        // 8，10 = 1010，最高位 1 对应 8
System.out.println(Integer.lowestOneBit(10));         // 2
System.out.println(Integer.numberOfLeadingZeros(1));  // 31
System.out.println(Integer.numberOfTrailingZeros(8)); // 3
System.out.println(Integer.rotateLeft(1, 1));         // 2
System.out.println(Integer.rotateRight(2, 1));        // 1
```

### Character 的常用方法

Character 针对单个字符提供了大量判断与转换方法（Java 21 还新增了一组 Emoji 判断方法）

1. static boolean isLetter(char c)：是否为字母
2. static boolean isDigit(char c)：是否为数字
3. static boolean isLetterOrDigit(char c)：是否为字母或数字
4. static boolean isWhitespace(char c)：是否为空白字符
5. static boolean isUpperCase(char c)、isLowerCase(char c)：是否为大写 / 小写
6. static char toUpperCase(char c)、toLowerCase(char c)：转为大写 / 小写
7. static int digit(char ch, int radix)：返回字符在指定进制下的数值，非法返回 -1
8. static char forDigit(int digit, int radix)：返回指定进制下该数值对应的字符
9. static int getNumericValue(char ch)：返回字符表示的整数值
10. static boolean isJavaIdentifierStart(char c)、isJavaIdentifierPart(char c)：是否可作为 Java 标识符的首字符 / 组成部分
11. static boolean isEmoji(int codePoint)、isEmojiPresentation、isEmojiModifier、isEmojiModifierBase：判断是否为 Emoji 及其相关属性（Java 21 新增）

```java
System.out.println(Character.isLetter('A'));   // true
System.out.println(Character.isDigit('7'));    // true
System.out.println(Character.isWhitespace(' ')); // true
System.out.println(Character.toUpperCase('a')); // A
System.out.println(Character.toLowerCase('A')); // a
System.out.println(Character.digit('F', 16));   // 15
System.out.println(Character.forDigit(15, 16)); // f
System.out.println(Character.getNumericValue('7')); // 7
System.out.println(Character.isJavaIdentifierStart('$')); // true

System.out.println(Character.isEmoji(0x1F600)); // true，😀（Java 21 新增）
```

> 说明：isLetter、isDigit 等方法操作的是 Unicode 字符，且方法名有 char 与 int 两种重载；处理码点大于 0xFFFF 的字符（如部分 Emoji、生僻字）时应使用 int（码点）版本

### Boolean 的常用方法

1. static Boolean valueOf(boolean b)：装箱（始终返回 TRUE 或 FALSE 两个缓存实例之一）
2. static Boolean valueOf(String s)：解析字符串并装箱
3. static boolean parseBoolean(String s)：将字符串解析为 boolean，忽略大小写
4. boolean booleanValue()：拆箱
5. static boolean logicalAnd(boolean a, boolean b)：逻辑与
6. static boolean logicalOr(boolean a, boolean b)：逻辑或
7. static boolean logicalXor(boolean a, boolean b)：逻辑异或
8. static int compare(boolean x, boolean y)：比较，false 小于 true
9. static String toString(boolean b)：转为字符串

```java
System.out.println(Boolean.parseBoolean("TRUE")); // true，忽略大小写
System.out.println(Boolean.parseBoolean("yes"));  // false，非 "true" 一律为 false
System.out.println(Boolean.logicalAnd(true, false)); // false
System.out.println(Boolean.logicalOr(true, false));  // true
System.out.println(Boolean.logicalXor(true, false)); // true
System.out.println(Boolean.compare(false, true));    // -1
System.out.println(Boolean.TRUE.booleanValue());     // true
```

## 包装类型与基本类型的区别

1. 包装类型可以为null，基本类型不可以

在POJO中，这点区别尤为重要，数据库的查询结果可能是null，如果使用基本类型，当自动拆箱时就是抛出`NullPointerException`异常

2. 基本类型比包装类型更高效

作为局部变量时，基本数据类型在栈中直接存储的具体数值，而包装类型则存储的是堆中的引用。相比较于基本类型而言，包装类型需要占用更多的内存空间，占用的内存空间要大得多，因为它们是对象，并且要存储对象的元数据，并且不仅要存储对象，还要存储引用

3. 包装类型是 value-based 的不可变对象

自 Java 8 起，包装类被标注为“基于值（value-based）”：相等实例应视为可互换，不应把它们当作锁（synchronized）使用，否则可能产生不可预期的行为。因此需要加锁时应使用专门的锁对象，而不是包装类实例

## 数据存储区域

1. 寄存器。这是最快的存储区，因为它位于 CPU 内部，用来暂时存放参与运算的数据和运算结果。

2. 栈：位于 RAM（Random Access Memory，也叫主存，与 CPU
直接交换数据的内部存储器）中，速度仅次于寄存器。但是，在分配内存的时候，存放在栈中的数据大小与生存周期必须在编译时是确定的，缺乏灵活性。基本数据类型的值和对象的引用通常存储在这块区域。

3. 堆：也位于 RAM 区，可以动态分配内存大小，编译器不必知道要从堆里分配多少存储空间，生存周期也不必事先告诉编译器，Java
的垃圾收集器会自动收走不再使用的数据，因此可以得到更大的灵活性。但是，运行时动态分配内存和销毁对象都需要占用时间，所以效率比栈低一些。new 创建的对象都会存储在这块区域。

4. 磁盘：如果数据完全存储在程序之外，就可以不受程序的限制，在程序没有运行时也可以存在。像文件、数据库，就是通过持久化的方式，让对象存放在磁盘上。当需要的时候，再反序列化成程序可以识别的对象。
