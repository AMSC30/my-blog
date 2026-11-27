# 面向对象

面向对象（Object-Oriented Programming，OOP）是一种以"对象"为核心的编程思想，把数据和对数据的操作封装在一起。面向对象有三大特征：封装、继承、多态，抽象则是贯穿其中的重要手段。

类是创建对象的模板，对象是类的实例。

## 类

类是对一类事物的抽象表示，由属性(成员变量)和行为(成员方法)组成

测试类：带main方法的类，主要用于运行代码

实体类：无main方法的类，主要用来表示对象

抽象类：抽象类不能实例化，只能被继承，抽象类中可以有抽象方法，抽象方法没有方法体，抽象方法必须被继承类实现

抽象类和实体类区别：抽象类不能实例化，只能被继承

```java
public class Student {
    // 成员变量（属性）
    String name;
    int age;

    // 成员方法（行为）
    void study() {
        System.out.println(name + " 正在学习");
    }

    public static void main(String[] args) {
        Student s = new Student(); // 创建对象（实例化）
        s.name = "Tom";
        s.age = 18;
        s.study();
    }
}
```

## 抽象

抽象是指不具体实现，抽象方法不能有方法体并且一定要在抽象类（或接口）中，抽象类中可以有抽象方法，也可以没有抽象方法

抽象类不能实例化，只能被继承；非抽象子类的继承必须重写父类的所有抽象方法

抽象类可以看做是一个事物的标准模板，属于这个父类的子类，所有抽象方法都必须得到具体实现

定义一个抽象类：abstract class 类名{}

定义抽象方法：abstract 返回值类型 方法名(参数列表);

```java
// 抽象类
abstract class Animal {
    String name;

    // 抽象方法：只有声明，没有方法体
    public abstract void eat();

    // 抽象类中也可以有具体方法
    public void sleep() {
        System.out.println(name + " 正在睡觉");
    }
}

// 非抽象子类必须重写父类中所有的抽象方法
class Dog extends Animal {
    @Override
    public void eat() {
        System.out.println("狗在啃骨头");
    }
}
```

## 封装

将实现的细节封装起来，对外提供接口

使用private修饰的成员变量，外部类不能直接访问，只能通过getter和setter方法访问

如果成员变量和局部变量重名时，优先访问局部变量，也就是就近原则，使用this关键字可以访问成员变量，this代表调用this所在方法的对象

```java
public class Person {
    private String name;   // 私有成员变量，外部不能直接访问
    private int age;

    public String getName() {   // getter
        return name;
    }

    public void setName(String name) {
        this.name = name;       // this 用于区分成员变量和局部变量
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

构造方法：构造方法名与类型相同，没有返回值，并且不使用void，分为有参构造和无参构造

定义一个类时，如果没有定义任何构造方法，编译器会自动为该类生成一个默认的无参构造方法

```java
public class Person {
    public Person(){
        System.out.println("我是无参构造方法");
    }
}
```

有参构造方法可以在new的时候为对象的成员变量进行赋值，当定义了一个有参构造方法后，编译器不再自动生成默认的无参构造方法，我们可以自己定义一个无参构造方法，此时实例化对象时既可以传参也可以不传参

```java
public class Person {
    String name;
    public Person(){
        System.out.println("我是无参构造方法");
    }
    public Person(String name){
        this.name = name;
    }
}
```

### javabean

javabean是一种编码规范，类必须是具体的和公共的，不能是抽象类；类中包含无参构造和有参构造方法；成员的变量私有化，提供getter和setter方法

```java
// 符合 JavaBean 规范的类
public class User {
    private String username;
    private String password;

    public User() {          // 无参构造
    }

    public User(String username, String password) {  // 有参构造
        this.username = username;
        this.password = password;
    }

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }
}
```

### static

静态关键字，用于修饰成员变量和成员方法，通过static修饰的变量和方法属于类的属性和方法，加载时随着类的加载而加载

使用包含静态成员的类创建出来的所有对象共享静态成员

静态成员访问特点：

1. 静态成员访问非静态成员：需要通过new创建对象后调用

2. 静态成员访问静态成员：本类可以直接访问，也可以通过类名访问，他类需要通过类名访问

3. 非静态成员访问非静态成员：本类可以直接访问，他类需要通过new创建对象访问

4. 非静态成员访问静态成员：本类可以直接访问，他类需要通过类名访问

```java
public class StaticDemo {
    static int count = 0;  // 静态变量，被所有对象共享
    int id;                // 实例变量，每个对象独有

    public StaticDemo() {
        count++;
        id = count;
    }

    static void printCount() {   // 静态方法
        System.out.println("对象总数：" + count);
        // System.out.println(id); // 编译报错：静态方法不能直接访问非静态成员
    }

    public static void main(String[] args) {
        new StaticDemo();
        new StaticDemo();
        StaticDemo.printCount(); // 对象总数：2，通过类名访问静态方法
    }
}
```

### final关键字

final修饰符用于修饰类，类中的成员变量、成员方法、局部变量

1. 修饰类

使用final修饰符修饰类时，类不能被继承，类中的成员方法不能被重写

2. 修饰方法

使用final修饰符修饰父类方法时，子类继承父类不能重写父类被final修饰的方法（被final修饰的静态方法不能被子类隐藏）；final不能修饰构造方法（构造方法本身不能被重写），并且不能与abstract同时使用

3. 修饰成员变量

final修饰的成员变量必须显式赋值且只能赋值一次，可以在声明处、初始化块或构造方法中赋值

4. 修饰局部变量

使用final修饰符修饰局部变量时，局部变量只能赋值一次，赋值后不能再次赋值；如果局部变量是引用类型，引用不能重新指向其他对象，但可以修改引用类型中的值（对象内部状态）

```java
public class FinalDemo {
    final int MAX = 100;   // 声明处赋值
    final int MIN;         // 在构造方法中赋值

    public FinalDemo() {
        MIN = 0;           // final 成员变量可以在构造方法中赋值
    }

    public static void main(String[] args) {
        final int x = 10;
        // x = 20;                 // 编译报错：不能再次为 final 变量赋值

        final int[] arr = {1, 2, 3};
        arr[0] = 100;              // 合法：修改引用对象内部的值
        // arr = new int[5];       // 编译报错：引用不能重新指向其他对象
    }
}
```

### 访问修饰符

权限修饰符用于修饰类和类中的成员。修饰顶层类（外部类）时只有public和default（不使用任何修饰符，也叫包私有/友好型）两种情况；而类的成员（成员变量、成员方法、构造方法、内部类等）可以使用public、protected、default、private四种

1. public：如果一个类或者类的成员被public访问控制符修饰，那么这个类或者类的成员能被所有的类访问，不管访问类与被访问类是否在同一个包中
2. protected：如果一个类的成员被protected访问控制符修饰，那么这个成员既能被同一包下的其他类访问，也能被不同包下该类的子类访问
3. default：如果一个类或者类的成员不使用任何访问控制符修饰，则称它为默认访问控制级别，这个类或者类的成员只能被本包中的其他类访问
4. private：如果类的成员被private访问控制符来修饰，则这个成员只能被该类的其他成员访问，其他类无法直接访问。类的良好封装就是通过private关键字来实现的；使用private
   修饰的方法不能被子类重写

表格总结：

| 形式 | public | protected | default | private |
|---|:---:|---:|:---:|---:|
| 同包同类 | yes | yes |yes | yes |
| 同包不同类 | yes | yes |yes | no |
| 不同包继承 | yes | yes |no | no |
| 不同包非继承 | yes | no |no | no |

## 继承

继承是子类可以继承父类中的属性和方法，是java中实现复用的重要手段，在java中继承是单一的，即一个子类只能有一个父类，但是一个父类可以有多个子类

继承通过extends实现一个子类继承一个父类，子类有自己的构造方法，子类会继承父类中非私有的成员（父类的私有成员不会被子类继承，但仍随对象存在于内存中，只是子类不能直接访问），并且不能继承父类的构造方法

java中所有的类都继承自Object类，所以除了Object类，所有的类都有一个父类

```java
class Animal {
    String name = "动物";
    private int age = 3;   // 私有成员，子类不能直接访问

    public void eat() {
        System.out.println("吃东西");
    }
}

class Dog extends Animal {   // extends 实现继承
    String color;

    public void show() {
        System.out.println(name);   // 动物，子类可访问父类非私有成员
        // System.out.println(age); // 编译报错：私有成员不能直接访问
    }
}
```

### 成员变量访问

当子类和父类有相同的成员变量时，父类的成员变量会被子类的成员变量隐藏，此时使用子类引用访问成员变量时，会优先使用子类成员变量；如果使用父类引用访问成员变量，则优先使用父类成员变量

当子类和父类的成员变量不重名时，如果引用类型是父类，只能访问父类中的成员变量；如果引用类型是子类，优先访问子类成员变量，子类没有，再访问父类的非私有成员变量

### 成员方法访问

在继承中，访问成员方法采用"编译看左边，运行看右边"的规则：编译时看引用变量的类型，运行时看实际创建出来的对象类型

如果是父类引用，编译期只能调用父类中声明的方法；如果是子类引用，优先调用子类重写后的方法，子类没有，再调用父类的非私有成员方法

> 总结：访问变量由"="左边的引用类型确定；访问方法时，能否调用由引用类型（编译期）决定，实际执行哪个方法由实际对象类型（运行期）决定。子类可以访问父类非私有成员，父类不能访问子类特有成员

### 方法重写

在继承关系中，当父类和子类拥有相同的方法名和参数列表时，此时父类的方法被子类重写，方法的调用符合继承中成员方法的访问特点

- 子类重写父类方法后，访问权限必须大于等于父类
- 父类中的构造方法、私有方法(private)、静态方法(static)不能被重写（静态方法是被隐藏而非重写）
- 子类方法抛出的异常应该是父类方法抛出异常的子类类型

```java
class Animal {
    public void eat() {
        System.out.println("动物吃东西");
    }
}

class Dog extends Animal {
    @Override
    public void eat() {          // 重写父类方法
        System.out.println("狗啃骨头");
    }
}
```

### Super

Super代表父类的引用，可以调用父类中的成员

1. 调用父类构造函数：在子类的构造函数中第一行调用Super()或者Super(参数)
2. 调用父类的成员变量：在子类中成员方法中使用Super.a
3. 调用父类的成员方法：在子类中成员方法中使用Super.a()

```java
class Animal {
    String name;

    Animal(String name) {
        this.name = name;
    }

    public void eat() {
        System.out.println("动物吃东西");
    }
}

class Dog extends Animal {
    String color;

    Dog(String name, String color) {
        super(name);       // 必须在第一行调用父类构造方法
        this.color = color;
    }

    public void show() {
        System.out.println(super.name); // 调用父类的成员变量
        super.eat();                    // 调用父类的成员方法
    }
}
```

### this

表示调用this所在方法的调用对象

1. 用与区分成员变量和局部变量
2. 调用对象的成员

除了指向对象，this还可以单独调用，即this()，这种使用方式可以调用当前对象的构造方法

```java
class Student {
    private String name;

    public Student() {
        this("未知");      // this() 调用本类另一个构造方法，必须放在第一行
    }

    public Student(String name) {
        this.name = name;  // this 区分成员变量和局部变量
    }
}
```

> 注意：this() 和 super() 都要求放在构造方法的第一行，因此二者不能同时出现。

## 接口

接口是一种抽象的类型，不能实例化对象，只能通过implements关键字被类实现，一个类可以实现一个或多个接口；一个接口可以通过extends继承一个或多个接口

定义接口：public interface 接口名{}

实现接口:public class 类名 implements 接口名{}

接口中的成员变量默认是public static final的，如果不加public static，编译器会自动为我们加上，所以在接口中，只能使用静态变量，并且必须初始化，按照规范，变量名最好使用大写。接口中的成员方法默认是public abstract的，如果不加public abstract，编译器会自动加上

> jdk8以后新增了默认方法和静态方法，jdk9以后新增了私有方法

一个类实现的多个接口有相同名称和参数的抽象方法，实现类需要且只需要重写一次；

一个类实现的多个接口有相同名称和参数的默认方法，实现类需要且必须重写该方法

```java
public interface Flyable {
    int MAX_SPEED = 100;   // 等价于 public static final int MAX_SPEED = 100;

    void fly();            // 等价于 public abstract void fly();

    default void info() {  // JDK 8 默认方法
        System.out.println("我能飞");
    }

    static void show() {   // JDK 8 静态方法，通过接口名调用
        System.out.println("Flyable 接口");
    }
}

class Bird implements Flyable {
    @Override
    public void fly() {
        System.out.println("鸟在飞");
    }
}
```

### 抽象类与接口

接口比抽象类更抽象：接口中的成员变量只能是public static final常量，方法只能是抽象方法、默认方法、静态方法或私有方法，且接口没有构造方法；抽象类中可以有普通成员变量、构造方法和具体方法

一个接口可以继承多个接口，如public interface 接口名 extends 接口名1,接口名2{}

一个实现类可以实现多个接口，如public class 类名 implements 接口名1,接口名2{}

当多个接口有相同的抽象方法且参数相同时，实现类只需要重写一次即可

当多个接口有相同的默认方法且参数相同时，实现类必须重写一次默认方法

## 多态

多态是指在面向对象编程中，同一个类的对象在不同情况下表现出来的不同行为和状态。 多态的目的是为了提高代码的灵活性和可扩展性，使得代码更容易维护和扩展。

多态的前提：

1. 必须和一个类有继承关系或者和一个接口有实现关系
2. 必须有方法的重写，多态的意义主要就是方法的重写
3. 必须有父类引用指向子类对象

多态的实现：父类可以接收子类对象

```java
class Animal {
    public void eat() {
        System.out.println("动物吃东西");
    }
}

class Dog extends Animal {
    @Override
    public void eat() {
        System.out.println("狗啃骨头");
    }
}

public class Test {
    public static void main(String[] args) {
        Animal animal = new Dog(); // 父类引用指向子类对象
        animal.eat();              // 狗啃骨头：编译看左边，运行看右边
    }
}
```

### 转型

多态中的父类引用变量指向子类对象，这种方式是一种向上转型，只能使用父类已声明的方法，但方法如果被重写会执行子类的方法，如果方法未被重写那么将执行父类的方法,例如：

```java
    Animal animal = new Dog();
```

向下转型是指，将指向子类对象的父类引用转回子类类型，在书写上需要加括号()强制转换。但父类引用变量实际引用必须是子类对象才能成功转型，就可以调用一些子类特有而父类没有的方法 例如：

```java
    Animal animal = new Dog();
    Dog dog = (Dog) animal;
```

转型过程中，可能会转成错误类型，这时会抛出ClassCastException异常，通过instanceof关键字判断对象类型，然后再进行转型。

```java
    if (animal instanceof Dog) {
        Dog dog = (Dog) animal;  // 判断通过后再向下转型，避免 ClassCastException
        dog.eat();
    }
```
