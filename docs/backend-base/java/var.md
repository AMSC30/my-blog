# 变量

变量是程序运行过程中其值可以发生改变的量，它是内存中一块被命名的存储空间。Java 是一种强类型语言，变量在使用前必须先声明其数据类型，编译器会进行类型检查。

变量声明的语法格式如下：

```java
数据类型 变量名 [= 初始值];
```

例如：

```java
int age = 18;          // 整型变量
double price = 9.9;    // 浮点型变量
String name = "Tom";   // 引用类型变量
```

变量由数据类型、变量名和值三要素组成。

## 变量的数据类型

Java 中的数据类型分为两大类：基本数据类型（共 8 种）和引用数据类型。

### 基本数据类型

基本数据类型分为四类八种

1. 整型：

byte：字节型，占用一个字节（8 位），取值范围 -128 ~ 127，基本不用

short：短整型，占用两个字节（16 位），取值范围 -32768 ~ 32767

int：整型，数字的默认类型，占用4个字节（32 位），取值范围 -2147483648 ~ 2147483647

long：长整型，占用8个字节（64 位），取值范围 -2^63 ~ 2^63-1，字面量需要加后缀 L（或 l）

2. 浮点型：

float：单精度浮点型，占用4个字节（32 位），字面量需要加后缀 F（或 f）

double：双精度浮点型，占用8个字节（64 位），是浮点型的默认类型
> float与double的区别
>
> float:小数位只有23位二进制，能表示的最大的十进制位2的23次方，即8388608，是七位数
>
> double:小数位只有52位二进制，能表示的最大的十进制位2的52次方，即4503599627370496，是16位

3. 布尔型：

boolean：布尔型，只有两个值true和false（Java 语言规范未明确规定 boolean 占用的字节数，由虚拟机实现决定，HotSpot 中每个 boolean 数组元素占 1 个字节）

4. 字符型：

char：占用2个字节（16 位），取值范围 0 ~ 65535（无符号），表示单个字符，用单引号包裹

八种基本数据类型的字节数、取值范围和默认值汇总：

| 数据类型 | 字节数 | 取值范围 | 默认值 |
| --- | --- | --- | --- |
| byte | 1 | -128 ~ 127 | 0 |
| short | 2 | -32768 ~ 32767 | 0 |
| int | 4 | -2147483648 ~ 2147483647 | 0 |
| long | 8 | -2^63 ~ 2^63-1 | 0 |
| float | 4 | 约 ±3.4E38，有效数字 6~7 位 | 0.0 |
| double | 8 | 约 ±1.8E308，有效数字 15 位 | 0.0 |
| char | 2 | 0 ~ 65535 | '\u0000'（空字符） |
| boolean | 未明确规定 | true / false | false |

> 默认值只针对成员变量（静态变量和实例变量）；局部变量没有默认值，必须先赋值才能使用。

代码示例：

```java
public class PrimitiveDemo {
    // 成员变量：未显式赋值时使用默认值
    int i;
    double d;
    boolean bool;
    char c;

    public static void main(String[] args) {
        PrimitiveDemo demo = new PrimitiveDemo();
        System.out.println(demo.i);        // 0
        System.out.println(demo.d);        // 0.0
        System.out.println(demo.bool);     // false
        System.out.println((int) demo.c);  // 0

        // 不同数据类型字面量的写法
        long num = 100L;    // long 字面量加后缀 L
        float pi = 3.14F;   // float 字面量加后缀 F
        double e = 2.718;   // 浮点型默认是 double
        char ch = 'A';
        System.out.println(num + ", " + pi + ", " + e + ", " + ch);
    }
}
```

### 引用数据类型

类、数组、接口、枚举、注解

引用数据类型的变量中存放的是对象在堆内存中的地址（引用），而不是数据本身；所有引用数据类型的默认值都是 null。

```java
String s = "hello";                            // 类
int[] arr = {1, 2, 3};                         // 数组
Runnable r = () -> System.out.println("run");  // 接口
```

### 数组

定义一个数组

数组是一个固定长度的容器，既可以存储基本数据类型也可以存储引用数据类型，数组存储的数据类型必须一致。数组属于引用数据类型，数组对象在堆内存中分配空间，长度在创建后不可改变。

动态声明数组：通过指定数组长度而不对数组进行初始化来声明一个数组，例如：int[] a = new int[10];

静态声明数组：通过指定数组内容来声明一个数组，例如：int[] a = {1,2,3,4,5};

```java
int[] a = new int[10];         // 动态声明，元素为默认值 0
int[] b = {1, 2, 3, 4, 5};     // 静态声明
int[] c = new int[]{1, 2, 3};  // 静态声明的完整写法
```

数组操作：

1. 获取数组长度：a.length
2. 获取数组元素：a[i]
3. 赋值：a[i] = 1
4. 创建静态数组：int[] a = {1,2,3,4,5};
5. 创建动态数组：int[] a = new int[10];

```java
int[] a = new int[5];
System.out.println(a.length); // 5，length 是数组的属性，不是方法
a[0] = 100;                   // 赋值
System.out.println(a[0]);     // 100

// 下标从 0 开始，最大下标为 length - 1，越界会抛出异常
// a[5] = 1; // 运行时抛出 ArrayIndexOutOfBoundsException（数组下标越界）
```

补充：数组支持二维及多维数组，二维数组可以看作是"数组的数组"。

```java
int[][] matrix = new int[2][3];          // 2 行 3 列
int[][] irregular = {{1, 2}, {3, 4, 5}}; // 每行的长度可以不同
System.out.println(irregular[1][2]);     // 5
```

## 变量使用注意事项

1. 变量未声明或未赋值不能直接使用
2. 同一作用域不能重复声明变量
3. 静态变量和实例变量不能有相同的名称
4. 变量声明不能使用数字开头，变量名可以包含字母、数字、下划线_、$符号

补充：变量名区分大小写，不能使用 Java 关键字（如 int、class）和字面量（如 true、false、null）；命名建议使用"驼峰命名法"，做到见名知义。

```java
public class VarRule {
    static int count = 0;  // 静态变量
    int total = 0;         // 实例变量（与静态变量同名会编译报错）

    public static void main(String[] args) {
        // 1. 局部变量必须先赋值才能使用
        // int a; System.out.println(a); // 编译报错：可能尚未初始化变量 a

        // 2. 同一作用域不能重复声明
        int num = 10;
        // int num = 20; // 编译报错：变量 num 已在作用域中定义

        // 4. 命名规则
        int $price = 1;  // 合法，可以以 $ 开头
        int _count = 2;  // 合法，可以以 _ 开头
        // int 1st = 3;   // 编译报错：不能以数字开头
        // int class = 4; // 编译报错：class 是关键字

        System.out.println(num + $price + _count); // 13
    }
}
```

## 数据类型转换

当等号两边的数据类型不一致时，数据类型转换；当不同的数据类型进行运算时，数据类型转换。数据类型转换分为自动类型转换和强制类型转换两种。

### 自动类型转换

自动类型转换也叫隐式转换、自动类型提升，遵循"小转大"的规则。

1. 当取值范围小的数据类型赋值到取值范围大的数据类型时，数据类型小转大
2. 当取值范围小的数据类型与取值范围大的数据类型进行运算时，数据类型小转大

```java
int i = 100;
long l = i;    // int -> long，自动转换
double d = i;  // int -> double，自动转换

int a = 10;
double b = 3.5;
double result = a + b; // int 与 double 运算，a 自动提升为 double，结果为 13.5
System.out.println(l + ", " + d + ", " + result);
```

基本数据类型自动转换的规则如下（箭头方向可以自动转换）：

byte → short → int → long → float → double

char → int → long → float → double

### 强制类型转换

当取值范围的大的数据类型赋值给取值范围小的数据类型时，用强制类型转换（也叫显式转换），语法是在值前加上 (目标类型)。

```java
double d = 9.9;
int i = (int) d;      // 9，直接截断小数部分，不是四舍五入

long l = 1000L;
short s = (short) l;  // 大转小，需要强制转换
System.out.println(i + ", " + s);
```

### 数据转换的注意事项

1. 不应随意转换数据类型，会有精度丢失或者数据溢出的情况
2. byte，short类型定义时，如果等号右边是整数字面量且没有超出范围，不需要手动转换
3. char类型如果参与运算，会提升为int型，值为ASCII码，如果码表中没有，则在unicode码表中找

```java
// 2. 常量在目标类型范围内时，可以自动赋值给 byte / short
byte b = 100;      // 合法，100 在 byte 范围内
// byte b2 = 200;  // 编译报错：200 超出 byte 的范围
short s = 1000;    // 合法

// 1. 数据溢出与精度丢失
int big = 300;
byte bb = (byte) big;   // 44，超出 byte 范围发生溢出（按二进制截断）
double pi = 3.14159;
int piInt = (int) pi;   // 3，精度丢失

// 3. char 参与运算时提升为 int
char c = 'A';
int code = c + 1;             // 66，'A' 的 ASCII 码是 65
char next = (char) (c + 1);   // 'B'，运算结果需要强制转换回 char
System.out.println(bb + ", " + piInt + ", " + code + ", " + next);
```

### 数据类型取值范围比较

byte \< short,char \< int \< long \< float \< double

说明：以上表示取值范围由小到大。

- char 与 short 都占 2 个字节，但 char 是无符号（0 ~ 65535），short 是有符号（-32768 ~ 32767），二者互不包含，因此 short 与 char 之间不能自动转换，必须强制转换。
- long 占 8 个字节，float 只占 4 个字节，但 float 能表示的范围比 long 大（浮点数用阶码表示），因此 long 可以自动转换为 float，不过可能会丢失精度。

## 内存图

在java程序中，内存分为5大块

### 栈内存

存放基本数据类型，对象引用，方法参数，局部变量，方法的运行也在栈内存中进行。栈属于线程私有，每个方法执行时都会创建一个栈帧（Stack Frame）用于存放局部变量表、操作数栈等信息，方法执行结束后栈帧出栈。

### 堆内存

存放引用类型的数据，每个数据在堆内存中开辟一个空间，并在栈内存中保存这块空间的地址，堆内存是动态分配的，并且堆内存的数据都是有默认值的，比如int型变量，默认值为0；堆属于线程共享，由垃圾回收器（GC）回收不再使用的对象。

### 方法区

方法区存放类和方法的信息，class文件也是被加载到方法区中，方法区是静态分配的，方法区中的数据没有默认值。方法区属于线程共享。（JDK 8 之前方法区的实现是"永久代"，JDK 8 开始改为"元空间 Metaspace"）

### 本地方法栈

专门运行本地方法，即被 native 关键字修饰的方法（底层由 C/C++ 实现）；作用与虚拟机栈类似，同样属于线程私有。

### 寄存器

程序计数器（Program Counter Register，也常被称为"寄存器"），记录当前线程正在执行的字节码的行号指示器，属于线程私有的内存区域，也是 JVM 运行时数据区中唯一不会抛出 OutOfMemoryError 的区域。

代码示例（栈与堆的关系）：

```java
public class MemoryDemo {
    public static void main(String[] args) {
        int a = 10;              // a 的值 10 直接存放在栈中
        int[] arr = new int[3];  // arr 是栈中的引用，指向堆中创建的数组对象
        arr[0] = 1;

        System.out.println(a);      // 10
        System.out.println(arr);    // 数组对象的地址，如 [I@1b6d3586
        System.out.println(arr[0]); // 1
    }
}
```
