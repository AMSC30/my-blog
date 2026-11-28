# 数学类

## Math类

java.lang.Math 类包含用于执行基本数值运算的方法，如初等指数、对数、平方根和三角函数。该类所有的属性和方法都是 static 的，无需创建对象，直接通过类名调用即可

### 静态属性

1. static final double E：比任何其他值都更接近e, 自然对数的底数
2. static final double PI：比任何其他值都更接近pi，圆的周长与其直径之比
3. static final double TAU：比任何其他值都更接近tau（τ），圆的周长与其半径之比，值为 2 * PI（Java 19 新增）

```java
System.out.println(Math.E);   // 2.718281828459045
System.out.println(Math.PI);  // 3.141592653589793
System.out.println(Math.TAU); // 6.283185307179586，等于 2 * PI
```

### 静态方法

#### 绝对值与最值

1. int abs(int a)、long abs(long a)、double abs(double a)、float abs(float a)：求绝对值
2. int absExact(int a)、long absExact(long a)：求绝对值，结果溢出正数范围时抛出 ArithmeticException（Java 15 新增）
3. int max(int a, int b)、long max(long a, long b)、double max(double a, double b)、float max(float a, float b)：求最大值
4. int min(int a, int b)、long min(long a, long b)、double min(double a, double b)、float min(float a, float b)：求最小值
5. double signum(double d)、float signum(float f)：返回符号函数值，参数为 0 返回 0，大于 0 返回 1，小于 0 返回 -1
6. double copySign(double magnitude, double sign)、float copySign(float magnitude, float sign)：返回带有第二个参数符号的第一个参数

```java
System.out.println(Math.abs(-5));              // 5
System.out.println(Math.max(3, 8));            // 8
System.out.println(Math.min(3.5, 2.1));        // 2.1
System.out.println(Math.signum(-2.5));         // -1.0
System.out.println(Math.copySign(3.0, -1.0));  // -3.0，取 3.0 的绝对值，符号取 -1.0 的负号
```

> 说明：abs(Integer.MIN_VALUE) 会发生溢出，返回值仍为负数（Integer.MIN_VALUE）；若需要严格校验溢出，应使用 absExact

```java
System.out.println(Math.abs(Integer.MIN_VALUE));       // -2147483648，溢出后仍为负数
System.out.println(Math.absExact(Integer.MIN_VALUE));  // 抛 ArithmeticException
```

#### 取整与舍入

1. double floor(double a)：向下取整，返回小于等于参数的最大整数
2. double ceil(double a)：向上取整，返回大于等于参数的最小整数
3. long round(double a)：四舍五入，返回最接近参数的 long，遇 .5 时向正无穷舍入
4. int round(float a)：四舍五入，返回最接近参数的 int，遇 .5 时向正无穷舍入
5. double rint(double a)：返回最接近参数的整数，遇 .5 时舍入到偶数（银行家舍入）
6. int floorDiv(int x, int y)、long floorDiv(long x, long y)：向负无穷取整的除法
7. int floorMod(int x, int y)、long floorMod(long x, long y)：取模，结果符号与除数相同
8. int ceilDiv(int x, int y)、long ceilDiv(long x, long y)：向正无穷取整的除法（Java 18 新增）
9. int ceilMod(int x, int y)、long ceilMod(long x, long y)：向上取模（Java 18 新增）

```java
System.out.println(Math.floor(3.7));   // 3.0，向下取整
System.out.println(Math.ceil(3.2));    // 4.0，向上取整
System.out.println(Math.round(3.5));   // 4，.5 向正无穷舍入
System.out.println(Math.round(-3.5));  // -3，.5 向正无穷舍入
System.out.println(Math.rint(2.5));    // 2.0，.5 舍入到最近的偶数
System.out.println(Math.rint(3.5));    // 4.0
```

```java
System.out.println(-7 / 2);               // -3，整除向零取整
System.out.println(Math.floorDiv(-7, 2)); // -4，向负无穷取整
System.out.println(-7 % 2);               // -1，余数符号与被除数相同
System.out.println(Math.floorMod(-7, 2)); // 1，余数符号与除数相同
```

#### 幂、开方与数值运算

1. double pow(double a, double b)：返回 a 的 b 次幂
2. double sqrt(double a)：返回平方根
3. double cbrt(double a)：返回立方根
4. double hypot(double x, double y)：返回 sqrt(x² + y²)，且避免中间结果溢出或下溢
5. double fma(double a, double b, double c)、float fma(float a, float b, float c)：融合乘加，返回 a * b + c 且只舍入一次（Java 9 新增）
6. double IEEEremainder(double f1, double f2)：按 IEEE 754 标准计算余数
7. long multiplyFull(int x, int y)：返回两个 int 精确乘积的 long 值（Java 9 新增）
8. long multiplyHigh(long x, long y)：返回两个 long 乘积的高 64 位（Java 9 新增）

```java
System.out.println(Math.pow(2, 10));   // 1024.0
System.out.println(Math.sqrt(16));     // 4.0
System.out.println(Math.cbrt(27));     // 3.0
System.out.println(Math.hypot(3, 4));  // 5.0
```

#### 指数与对数

1. double exp(double a)：返回自然底数 e 的 a 次幂
2. double expm1(double x)：返回 e^x - 1，x 很小时结果更精确
3. double log(double a)：返回自然对数（以 e 为底）
4. double log10(double a)：返回以 10 为底的对数
5. double log1p(double x)：返回 ln(1 + x)，x 很小时结果更精确

```java
System.out.println(Math.exp(1));       // 2.718281828459045
System.out.println(Math.log(Math.E));  // 1.0
System.out.println(Math.log10(1000));  // 3.0
System.out.println(Math.log1p(0.0));   // 0.0
```

#### 三角函数与角度转换

1. double sin(double a)、double cos(double a)、double tan(double a)：返回正弦、余弦、正切，参数为弧度
2. double asin(double a)、double acos(double a)、double atan(double a)：返回反正弦、反余弦、反正切
3. double atan2(double y, double x)：返回从直角坐标 (x, y) 转换到极坐标的角度
4. double sinh(double x)、double cosh(double x)、double tanh(double x)：返回双曲正弦、双曲余弦、双曲正切
5. double toRadians(double angdeg)：将角度转换为弧度
6. double toDegrees(double angrad)：将弧度转换为角度

```java
System.out.println(Math.sin(Math.PI / 2));   // 1.0
System.out.println(Math.cos(0));             // 1.0
System.out.println(Math.atan2(1, 1));        // 0.7853981633974483，即 π/4
System.out.println(Math.toRadians(180));     // 3.141592653589793，角度转弧度
System.out.println(Math.toDegrees(Math.PI)); // 180.0，弧度转角度
```

#### 随机数

1. double random()：返回带正号、大于等于 0.0 且小于 1.0 的伪随机 double

```java
double r = Math.random();                  // [0.0, 1.0) 之间的随机数
int dice = (int) (Math.random() * 6) + 1;  // 1~6 的随机整数
System.out.println(r);
System.out.println(dice);
```

> 说明：Math.random() 底层使用同一个 Random 实例，多线程下存在竞争；对随机性、性能有更高要求时，应使用 java.util.Random、ThreadLocalRandom 或 SecureRandom

#### 溢出安全的整数运算

1. int addExact(int x, int y)、long addExact(long x, long y)：求和，溢出时抛出 ArithmeticException
2. int subtractExact(int x, int y)、long subtractExact(long x, long y)：求差，溢出时抛出 ArithmeticException
3. int multiplyExact(int x, int y)、long multiplyExact(long x, long y)：求积，溢出时抛出 ArithmeticException
4. int incrementExact(int a)、long incrementExact(long a)：加 1，溢出时抛出 ArithmeticException
5. int decrementExact(int a)、long decrementExact(long a)：减 1，溢出时抛出 ArithmeticException
6. int negateExact(int a)、long negateExact(long a)：取负，溢出时抛出 ArithmeticException
7. int toIntExact(long value)：将 long 转换为 int，溢出时抛出 ArithmeticException

```java
System.out.println(Math.addExact(1, 2));    // 3
System.out.println(Math.toIntExact(100L));  // 100
System.out.println(Math.multiplyExact(Integer.MAX_VALUE, 2)); // 抛 ArithmeticException
```

#### 区间限制

1. int clamp(long value, int min, int max)：将 value 限制在 \[min, max] 区间内，返回 int（Java 21 新增）
2. long clamp(long value, long min, long max)：将 value 限制在 \[min, max] 区间内，返回 long（Java 21 新增）
3. double clamp(double value, double min, double max)、float clamp(float value, float min, float max)：将 value 限制在 \[min, max] 区间内（Java 21 新增）

```java
System.out.println(Math.clamp(15, 0, 10));     // 10，超过上限取上限
System.out.println(Math.clamp(-3L, 0L, 10L));  // 0，低于下限取下限
System.out.println(Math.clamp(0.5, 0.0, 1.0)); // 0.5，区间内保持不变
```

## BigInteger类

BigInteger类用于表示任意大小的整数，可以进行加减乘除运算，并且可以解决除不尽的问题。BigInteger 是不可变类，每次运算都会返回新的对象

### 静态常量

1. static final BigInteger ONE：BigInteger常量1
2. static final BigInteger TEN：BigInteger常量10
3. static final BigInteger TWO：BigInteger常量2
4. static final BigInteger ZERO：BigInteger常量0

### 构造方法

1. BigInteger(String val)：将十进制字符串解析为 BigInteger
2. BigInteger(String val, int radix)：将指定进制的字符串解析为 BigInteger
3. static BigInteger valueOf(long val)：返回一个 BigInteger，其值等于指定的 long 的值
4. static BigInteger probablePrime(int bitLength, Random rnd)：返回一个可能是质数的正 BigInteger，具有指定的 bitLength

```java
BigInteger a = new BigInteger("123456789012345678901234567890"); // 十进制字符串
BigInteger b = BigInteger.valueOf(100L);                         // 由 long 创建
BigInteger c = new BigInteger("ff", 16);                         // 按 16 进制解析，值为 255
System.out.println(a);
System.out.println(b);
System.out.println(c); // 255
```

### 实例方法

#### 算术运算

1. BigInteger add(BigInteger val)：求和
2. BigInteger subtract(BigInteger val)：求差
3. BigInteger multiply(BigInteger val)：求积
4. BigInteger divide(BigInteger val)：求商
5. BigInteger mod(BigInteger m)：求余，结果非负
6. BigInteger remainder(BigInteger val)：求余，结果符号与被除数相同（等价于 % 运算符）
7. BigInteger\[] divideAndRemainder(BigInteger val)：返回包含 (this / val) 后跟 (this % val) 的两个 BigInteger 的数组
8. BigInteger pow(int n)：求幂
9. BigInteger negate()：取负
10. BigInteger abs()：返回一个 BigInteger，其值是此 BigInteger 的绝对值
11. BigInteger sqrt()：返回此 BigInteger 的整数平方根（向下取整，Java 9 新增）
12. BigInteger gcd(BigInteger val)：返回两个数的最大公约数
13. BigInteger max(BigInteger val)：返回此 BigInteger 和 val 的最大值
14. BigInteger min(BigInteger val)：返回此 BigInteger 和 val 的最小值

```java
BigInteger x = new BigInteger("100000000000000000000"); // 10^20
BigInteger y = BigInteger.valueOf(7);
System.out.println(x.add(y));       // 100000000000000000007
System.out.println(x.subtract(y));  // 99999999999999999993
System.out.println(x.multiply(y));  // 700000000000000000000
System.out.println(x.divide(y));    // 14285714285714285714，除不尽时截断
System.out.println(x.mod(y));       // 2，非负余数
```

```java
BigInteger[] result = new BigInteger("100").divideAndRemainder(BigInteger.valueOf(7));
System.out.println(result[0]); // 14，商
System.out.println(result[1]); // 2，余数

System.out.println(BigInteger.valueOf(2).pow(100));  // 1267650600228229401496703205376
System.out.println(new BigInteger("1000000").sqrt()); // 1000
System.out.println(BigInteger.valueOf(12).gcd(BigInteger.valueOf(18))); // 6
```

#### 模运算与素性

1. BigInteger modPow(BigInteger exponent, BigInteger m)：返回 (this^exponent mod m)
2. BigInteger modInverse(BigInteger m)：返回 this 模 m 的乘法逆元
3. boolean isProbablePrime(int certainty)：判断是否可能为质数，certainty 为不确定度（越大越可靠）
4. BigInteger nextProbablePrime()：返回大于此 BigInteger 的下一个可能为质数的数

```java
BigInteger base = BigInteger.valueOf(2);
BigInteger exponent = BigInteger.valueOf(10);
BigInteger modulus = BigInteger.valueOf(1000);
System.out.println(base.modPow(exponent, modulus)); // 24，2^10 mod 1000

System.out.println(BigInteger.valueOf(97).isProbablePrime(1));    // true
System.out.println(BigInteger.valueOf(100).nextProbablePrime());  // 101
```

#### 位运算与移位

1. BigInteger and(BigInteger val)、BigInteger or(BigInteger val)、BigInteger xor(BigInteger val)：按位与、或、异或
2. BigInteger not()：按位取反
3. BigInteger shiftLeft(int n)：左移 n 位，n 为负时相当于右移
4. BigInteger shiftRight(int n)：右移 n 位，n 为负时相当于左移
5. boolean testBit(int n)：判断第 n 位是否为 1
6. BigInteger setBit(int n)、BigInteger clearBit(int n)、BigInteger flipBit(int n)：设置、清除、翻转第 n 位
7. int bitLength()：返回不包含符号位的最小补码位数
8. int bitCount()：返回二进制补码表示中与符号位不同的位数

```java
BigInteger v = BigInteger.valueOf(1);
System.out.println(v.shiftLeft(10)); // 1024，左移 10 位相当于乘以 2^10
System.out.println(BigInteger.valueOf(12).and(BigInteger.valueOf(10))); // 8
System.out.println(BigInteger.valueOf(8).testBit(3)); // true，第 3 位为 1
```

#### 比较与符号

1. int compareTo(BigInteger val)：比较大小，返回负数、0 或正数
2. boolean equals(Object x)：判断值是否相等
3. int signum()：返回符号函数值，即 -1、0 或 1

```java
System.out.println(BigInteger.valueOf(10).compareTo(BigInteger.valueOf(20)) < 0); // true
System.out.println(BigInteger.valueOf(10).equals(BigInteger.valueOf(10)));        // true
System.out.println(BigInteger.valueOf(-5).signum());                              // -1
```

### 取值方法

1. int intValue()：将此 BigInteger 转换为 int，超出范围会截断
2. long longValue()：将此 BigInteger 转换为 long，超出范围会截断
3. float floatValue()：将此 BigInteger 转换为 float
4. double doubleValue()：将此 BigInteger 转换为 double
5. int intValueExact()：精确转换为 int，溢出时抛出 ArithmeticException
6. long longValueExact()：精确转换为 long，溢出时抛出 ArithmeticException
7. byte byteValueExact()：精确转换为 byte，溢出时抛出 ArithmeticException
8. short shortValueExact()：精确转换为 short，溢出时抛出 ArithmeticException
9. byte\[] toByteArray()：返回包含此 BigInteger 的二进制补码表示的字节数组
10. String toString()：返回此 BigInteger 的十进制字符串表示形式
11. String toString(int radix)：返回给定基数中此 BigInteger 的字符串表示形式

```java
BigInteger big = new BigInteger("9223372036854775807"); // Long.MAX_VALUE
System.out.println(big.longValue()); // 9223372036854775807
System.out.println(big.intValue());  // -1，超出 int 范围被截断
System.out.println(big.toString(16)); // 7fffffffffffffff，16 进制表示
System.out.println(big.bitLength());  // 63
System.out.println(big.longValueExact()); // 9223372036854775807，可精确转换
```

> 说明：intValue()、longValue() 在超出目标类型范围时会静默截断，存在数据错误风险；当明确要求数值必须落在目标类型范围内时，应使用 intValueExact()、longValueExact() 等方法，它们在溢出时抛出 ArithmeticException

## BigDecimal类

BigDecimal 类用于表示任意精度的十进制数，由一个任意精度的整数 unscaledValue（无标度值）和一个 32 位整数 scale（标度）组成，其值为 unscaledValue × 10^(-scale)。该类常被用于需要精确表示的金额、费率等场景

> 注意：double 采用二进制浮点表示，无法精确表示 0.1、0.2 等十进制小数，参与运算会产生误差，涉及货币等精确计算时应使用 BigDecimal

```java
System.out.println(0.1 + 0.2); // 0.30000000000000004，double 存在精度误差
System.out.println(new BigDecimal("0.1").add(new BigDecimal("0.2"))); // 0.3，精确计算
```

### 静态常量

1. static final BigDecimal ZERO：值为 0，scale 为 0
2. static final BigDecimal ONE：值为 1，scale 为 0
3. static final BigDecimal TWO：值为 2，scale 为 0
4. static final BigDecimal TEN：值为 10，scale 为 0

### 构造方法

1. BigDecimal(String val)：将字符串解析为 BigDecimal，推荐使用
2. BigDecimal(int val)、BigDecimal(long val)：由 int、long 创建
3. BigDecimal(BigInteger val)：由 BigInteger 创建
4. BigDecimal(BigInteger unscaledVal, int scale)：由无标度值和标度创建
5. static BigDecimal valueOf(long val)：由 long 创建，scale 为 0
6. static BigDecimal valueOf(long unscaledVal, int scale)：由无标度值和标度创建
7. static BigDecimal valueOf(double val)：由 double 创建，使用 Double.toString 的规范字符串表示

```java
BigDecimal bd1 = new BigDecimal("0.1");   // 推荐：字符串构造，结果精确
BigDecimal bd2 = BigDecimal.valueOf(0.1); // 推荐：使用 double 的规范字符串表示
System.out.println(bd1.toString()); // 0.1
System.out.println(bd2.toString()); // 0.1

// 不推荐：new BigDecimal(double) 会得到该 double 二进制值的精确十进制展开
System.out.println(new BigDecimal(0.1));
// 0.1000000000000000055511151231257827021181583404541015625
```

### 运算方法

1. BigDecimal add(BigDecimal val)：求和
2. BigDecimal subtract(BigDecimal val)：求差
3. BigDecimal multiply(BigDecimal val)：求积
4. BigDecimal divide(BigDecimal val)：求商，除不尽（非终止小数）时抛出 ArithmeticException
5. BigDecimal divide(BigDecimal val, int scale, RoundingMode roundingMode)：求商，scale 表示精度，roundingMode 表示舍入模式，可以解决除不尽的问题
6. BigDecimal divide(BigDecimal val, MathContext mc)：求商，按 MathContext 的精度和舍入模式处理
7. BigDecimal pow(int n)：求幂
8. BigDecimal pow(int n, MathContext mc)：求幂，按 MathContext 处理
9. BigDecimal sqrt(MathContext mc)：返回按 MathContext 舍入的平方根近似值（Java 9 新增）
10. BigDecimal negate()：取负
11. BigDecimal abs()：求绝对值
12. BigDecimal remainder(BigDecimal val)：求余
13. BigDecimal\[] divideAndRemainder(BigDecimal val)：返回商和余数组成的数组
14. BigDecimal min(BigDecimal val)、BigDecimal max(BigDecimal val)：求最小值、最大值

```java
BigDecimal a = new BigDecimal("1.23");
BigDecimal b = new BigDecimal("4.56");
System.out.println(a.add(b));      // 5.79
System.out.println(a.subtract(b)); // -3.33
System.out.println(a.multiply(b)); // 5.6088
System.out.println(a.divide(b, 2, RoundingMode.HALF_UP)); // 0.27，保留 2 位小数
```

```java
// 除不尽时必须指定精度或舍入模式，否则抛出 ArithmeticException
System.out.println(new BigDecimal("1").divide(new BigDecimal("3"), 4, RoundingMode.HALF_UP)); // 0.3333
System.out.println(new BigDecimal("2").sqrt(MathContext.DECIMAL64)); // 1.414213562373095
BigDecimal[] qr = new BigDecimal("7").divideAndRemainder(new BigDecimal("2"));
System.out.println(qr[0] + " / " + qr[1]); // 3 / 1
```

> 说明：divide(BigDecimal, int, int) 这一早期重载已废弃，应使用接收 RoundingMode 枚举的重载；直接调用 divide(BigDecimal) 在结果为非终止小数时会抛出 ArithmeticException

### 舍入与精度控制

1. BigDecimal setScale(int newScale)：设置标度，若会丢失精度则抛出 ArithmeticException
2. BigDecimal setScale(int newScale, RoundingMode roundingMode)：设置标度并指定舍入模式
3. BigDecimal round(MathContext mc)：按 MathContext 舍入
4. static final MathContext MathContext.UNLIMITED：精度为 0，表示无限精度、不舍入
5. static final MathContext MathContext.DECIMAL32：精度 7 位有效数字，舍入模式为 HALF_EVEN
6. static final MathContext MathContext.DECIMAL64：精度 16 位有效数字，舍入模式为 HALF_EVEN
7. static final MathContext MathContext.DECIMAL128：精度 34 位有效数字，舍入模式为 HALF_EVEN

RoundingMode 枚举的常用舍入模式：

1. RoundingMode.UP：远离零方向舍入
2. RoundingMode.DOWN：向零方向舍入（截断）
3. RoundingMode.CEILING：向正无穷方向舍入
4. RoundingMode.FLOOR：向负无穷方向舍入
5. RoundingMode.HALF_UP：四舍五入
6. RoundingMode.HALF_DOWN：五舍六入
7. RoundingMode.HALF_EVEN：银行家舍入，遇到 .5 时向最近的偶数舍入
8. RoundingMode.UNNECESSARY：不需要舍入，若存在舍入则抛出 ArithmeticException

```java
BigDecimal price = new BigDecimal("12.3456");
System.out.println(price.setScale(2, RoundingMode.HALF_UP)); // 12.35
System.out.println(price.setScale(2, RoundingMode.DOWN));    // 12.34
System.out.println(price.setScale(2));                       // 抛 ArithmeticException，会丢失精度

MathContext mc = new MathContext(2, RoundingMode.HALF_UP); // 保留 2 位有效数字
System.out.println(new BigDecimal("123.456").round(mc).toPlainString()); // 120
```

### 比较方法

1. int compareTo(BigDecimal val)：仅比较数值大小，忽略 scale，返回负数、0 或正数
2. boolean equals(Object x)：同时比较数值和 scale
3. int signum()：返回符号函数值，即 -1、0 或 1

```java
BigDecimal x = new BigDecimal("1.0");
BigDecimal y = new BigDecimal("1.00");
System.out.println(x.equals(y));    // false，equals 会同时比较 scale
System.out.println(x.compareTo(y)); // 0，compareTo 只比较数值大小
System.out.println(x.compareTo(new BigDecimal("1.5")) < 0); // true，判断 x 是否小于 1.5
```

> 说明：判断两个 BigDecimal 是否数值相等，应使用 compareTo(...) == 0，而不是 equals()，因为 equals() 受 scale 影响

### 取值与转换方法

1. int intValue()、long longValue()：转换为 int、long，直接截断小数部分
2. int intValueExact()、long longValueExact()：精确转换，存在小数部分或溢出时抛出 ArithmeticException
3. double doubleValue()、float floatValue()：转换为 double、float
4. BigInteger toBigInteger()：转换为 BigInteger，丢弃小数部分
5. BigInteger toBigIntegerExact()：精确转换，存在小数部分时抛出 ArithmeticException
6. int scale()：返回标度，即小数位数
7. int precision()：返回精度，即有效数字位数
8. BigInteger unscaledValue()：返回无标度值
9. BigDecimal movePointLeft(int n)：小数点左移 n 位
10. BigDecimal movePointRight(int n)：小数点右移 n 位
11. BigDecimal scaleByPowerOfTen(int n)：返回值为 this × 10^n 的 BigDecimal
12. BigDecimal stripTrailingZeros()：去除表示中的末尾零
13. BigDecimal ulp()：返回此 BigDecimal 的最小单位（最后一位的单位）

```java
BigDecimal d = new BigDecimal("3.1415");
System.out.println(d.intValue());              // 3，直接截断
System.out.println(d.doubleValue());           // 3.1415
System.out.println(d.scale());                 // 4，小数位数
System.out.println(d.precision());             // 5，有效数字位数
System.out.println(d.unscaledValue());         // 31415
System.out.println(d.movePointRight(2));       // 314.15
System.out.println(d.intValueExact());         // 抛 ArithmeticException，存在小数部分
```

### 字符串输出

1. String toString()：返回此 BigDecimal 的字符串表示，需要时使用科学计数法
2. String toPlainString()：返回不带指数部分的字符串表示
3. String toEngineeringString()：使用工程计数法（指数为 3 的倍数）的字符串表示

```java
BigDecimal v = new BigDecimal("1E+3");
System.out.println(v.toString());      // 1E+3，必要时使用科学计数法
System.out.println(v.toPlainString()); // 1000，不使用指数
System.out.println(new BigDecimal("12.3400").stripTrailingZeros().toPlainString()); // 12.34

// 金额计算：先乘再统一舍入，避免出现科学计数法，便于展示
BigDecimal unitPrice = new BigDecimal("19.99");
BigDecimal count = new BigDecimal("3");
BigDecimal total = unitPrice.multiply(count).setScale(2, RoundingMode.HALF_UP);
System.out.println(total.toPlainString()); // 59.97
```
