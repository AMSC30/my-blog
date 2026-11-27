# 异常

代码的编写出现非正常现象，称为异常，异常分为编译时异常和运行时异常，编译时异常必须处理，运行时异常可以不处理，但是建议处理

异常都是一个一个的类型，都继承自Throwable类。Throwable下分为两个分支：Error（错误，一般由虚拟机层面产生，程序不应捕获处理）和Exception（异常）。其中RuntimeException及其子类属于运行时异常（非受检异常，unchecked），Error及其子类也是非受检异常；除它们之外，其他Exception的子类都是编译时异常（受检异常，checked），必须处理

层级关系如下：

```text
Throwable
├── Error（非受检）
└── Exception
    ├── RuntimeException 及其子类（非受检）
    └── 其他子类（受检，即编译时异常，必须处理）
```

异常处理常用的两种方式：try-catch和throws

## 常用api

以下构造方法和实例方法定义在Throwable中，Exception及其子类均可使用

### 构造方法

- Exception()：构造一个详细消息为null的新异常，之后可通过initCause(Throwable cause)设置该异常的原因
- Exception(String message)：用指定的详细消息构造一个新异常。
- Exception(String message, Throwable cause)：用指定的详细消息和原因构造一个新异常。
- protected Exception(String message, Throwable cause, boolean enableSuppression, boolean writableStackTrace)：用指定的详细消息、原因、启用或禁用抑制以及启用或禁用可写堆栈跟踪构造一个新异常

### 实例方法

- Throwable getCause()：返回此throwable的原因，如果原因不存在或未知，则返回null
- String getMessage()：返回此throwable的详细消息字符串
- StackTraceElement[] getStackTrace()：提供对由printStackTrace()打印的堆栈跟踪信息的编程访问
- Throwable initCause(Throwable cause)：将此throwable的cause初始化为指定值
- void printStackTrace()：将此throwable及其回溯打印到标准错误流
- void setStackTrace(StackTraceElement[] stackTrace)：设置将由getStackTrace()返回并由printStackTrace()及相关方法打印的堆栈跟踪元素
- String toString()：返回此throwable的简短描述（异常类型 + 详细消息）
- Throwable fillInStackTrace()：填充执行堆栈跟踪信息

```java
public class ApiDemo {
    public static void main(String[] args) {
        Exception e = new Exception("出错了", new RuntimeException("根本原因"));

        System.out.println(e.getMessage());  // 出错了
        System.out.println(e.getCause());    // java.lang.RuntimeException: 根本原因
        System.out.println(e.toString());    // java.lang.Exception: 出错了
    }
}
```

## try-catch

try-catch使用代码块包裹语句，可以使用多个catch处理不同的异常类型，语法格式如下：

```java
try {
    // 代码块1
} catch(exceptionType1 e) {
    // 代码块2
} catch(exceptionType2 e) {
    // 代码块3
}
```

如果 try 语句块中发生异常，那么一个相应的异常对象就会被抛出，然后 catch 语句就会依据所抛出异常对象的类型进行捕获并处理。处理之后，程序会跳过 try 语句块中剩余的语句，转到 catch 语句块内部的第一条语句开始执行

如果 try 语句块中没有异常发生，那么 try 块正常结束，后面的 catch 语句块被跳过，程序将从 catch 语句块后的第一条语句开始执行

catch处理异常，可以使用以下三种方式对异常信息进行输出

- e.printStackTrace()：指出异常的类型、性质、栈层次及出现在程序中的位置
- e.getMessage()：返回异常的性质
- e.toString()：返回异常的性质和类型

finally用于指定无论try和catch中的代码是否执行完，都会执行的代码

补充：

- 多个catch的匹配顺序：异常类型必须是子类在前、父类在后，否则子类的catch永远匹配不到，编译不通过
- Java 7 之后支持在一个catch中同时捕获多种异常（多异常捕获），写法为 catch(异常类1 | 异常类2 e)
- finally常用于释放资源；即使try或catch中执行了return，finally中的代码也会执行

```java
public class TryCatchDemo {
    public static void main(String[] args) {
        try {
            int[] arr = new int[3];
            arr[3] = 1;                               // 抛出 ArrayIndexOutOfBoundsException
        } catch (ArrayIndexOutOfBoundsException e) {  // 子类异常写在前面
            System.out.println("数组越界：" + e.getMessage());
        } catch (RuntimeException e) {                // 父类异常写在后面
            System.out.println("运行时异常：" + e);
        } finally {
            System.out.println("finally 一定会执行");
        }

        // 多异常捕获（Java 7+）
        try {
            String s = null;
            s.length();
        } catch (NullPointerException | ArithmeticException e) {
            System.out.println("捕获到异常：" + e.toString());
        }
    }
}
```

## throws

throws用于指定方法中可能发生的异常，编译器检查方法调用时是否处理了异常，如果处理了，则编译通过；如果未处理，则编译不通过

一般用于在该方法中不处理异常，交给方法的调用者

格式如下：

```java
returnType methodName() throws 异常类1, 异常类2 {}
```

补充：

- throws后可以声明多个异常，用逗号分隔；一旦方法声明了受检异常，调用方就必须处理（用try-catch捕获，或继续向上throws）
- 子类重写父类方法时，重写方法抛出的受检异常不能比父类方法声明的更宽（不能抛出父类方法未声明的新异常或更宽的类型）
- 运行时异常（非受检异常）即使不写进throws也能抛出并编译通过，编译器的强制检查只针对受检异常

```java
import java.io.FileNotFoundException;
import java.io.FileReader;

public class ThrowsDemo {
    // 声明抛出受检异常，交给调用者处理
    static void readFile(String path) throws FileNotFoundException {
        new FileReader(path);
    }

    public static void main(String[] args) {
        try {
            readFile("不存在的文件.txt");   // 调用者必须处理受检异常
        } catch (FileNotFoundException e) {
            System.out.println("文件未找到：" + e.getMessage());
        }
    }
}
```

补充：throw与throws的区别，以及自定义异常

- throw：在方法体内手动抛出一个异常对象，如 throw new RuntimeException("...")
- throws：在方法签名上声明该方法可能抛出的异常
- 自定义异常：通过继承Exception定义受检异常，或继承RuntimeException定义运行时异常

```java
// 自定义运行时异常
class AgeException extends RuntimeException {
    public AgeException(String message) {
        super(message);
    }
}

public class ThrowDemo {
    static void checkAge(int age) {
        if (age < 0) {
            throw new AgeException("年龄不能为负数");  // throw 抛出异常对象
        }
    }

    public static void main(String[] args) {
        checkAge(-1);   // 运行时抛出 AgeException
    }
}
```
