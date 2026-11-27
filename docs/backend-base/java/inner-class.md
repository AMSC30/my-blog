# 内部类

当一个类中，对事物的描述过于复杂时，可以使用内部类，内部类是对事物一部分的描述，内部类分为成员内部类、静态内部类、局部内部类和匿名内部类

补充说明：按照 Java 语言规范，定义在另一个类（或接口）内部的类统称为嵌套类（Nested Class），嵌套类分为成员类、局部类和匿名类三种；成员类使用 static 修饰时叫静态内部类（静态嵌套类），不使用 static 修饰时叫成员内部类。编译后每个内部类都会生成独立的字节码文件，文件名形如 `Outer$Inner.class`。

## 成员内部类

在类的内部定义，不使用static修饰

定义方式：Java 16 之前，成员内部类不能定义静态成员（使用 static final 修饰的编译期常量除外）；从 Java 16（JEP 395）开始，允许定义静态成员

访问权限：成员内部类可以访问外部类的所有成员变量和方法（包括 private 成员），因为它持有外部类对象的引用

被访问权限：在外部类的实例方法中访问，可以直接使用new Inner()的方式；在外部类的静态方法和外部类的外部，需要使用new Outer().new Inner()

在成员内部类中，可以通过「外部类名.this」（如 Outer.this）访问外部类对象

```java
public class Outer {
    private int num = 10;      // 外部类私有成员
    static int staticNum = 20;

    // 成员内部类
    class Inner {
        void show() {
            System.out.println(num);            // 直接访问外部类实例成员
            System.out.println(staticNum);      // 访问外部类静态成员
            System.out.println(Outer.this.num); // 通过 Outer.this 访问外部类对象
        }
    }

    void createInner() {
        Inner inner = new Inner();   // 外部类实例方法中可直接 new
        inner.show();
    }

    public static void main(String[] args) {
        // 在静态方法（或外部类外部）中创建成员内部类对象
        Outer outer = new Outer();
        Outer.Inner inner = outer.new Inner();   // 等价于 new Outer().new Inner()
        inner.show();
    }
}
```

## 静态内部类

在类的内部定义，使用static修饰

访问权限：可以直接访问外部类的静态变量和静态方法；要访问外部类的实例变量和实例方法，需要先通过new Outer()的方式创建外部类对象

被访问权限：静态内部类不持有外部类对象的引用，因此可以在其他类中通过完整路径访问，即new Outer.Inner()，无需先创建外部类对象

```java
public class Outer {
    private int num = 10;
    static int staticNum = 20;

    // 静态内部类
    static class Inner {
        void show() {
            System.out.println(staticNum);   // 直接访问外部类静态成员

            Outer outer = new Outer();
            System.out.println(outer.num);   // 访问外部类实例成员，需先创建外部类对象
        }

        static void print() {
            System.out.println("静态内部类的静态方法");
        }
    }

    public static void main(String[] args) {
        Outer.Inner inner = new Outer.Inner();   // 无需先创建外部类对象
        inner.show();

        Outer.Inner.print();                     // 通过 Outer.Inner 访问静态方法
    }
}
```

## 局部内部类

在方法的内部定义，不能定义静态成员（Java 16 之前 static final 常量除外，Java 16 起允许定义静态成员），不能使用static进行修饰

作用范围仅限定义它的方法（或代码块）内部，出了范围就无法再使用

局部内部类可以访问外部类的成员，也可以访问所在方法中的局部变量，但该局部变量必须是有效 final（effectively final）的，即赋值后不再改变

```java
public class Outer {
    private int num = 10;

    void method() {
        int localVar = 100;   // 有效 final，可被局部内部类访问
        // localVar = 200;    // 若再次赋值，则不能在局部内部类中使用

        class Inner {         // 局部内部类
            void show() {
                System.out.println(num);       // 访问外部类成员
                System.out.println(localVar);  // 访问所在方法中的局部变量
            }
        }

        Inner inner = new Inner();   // 只能在方法内部使用
        inner.show();
    }

    public static void main(String[] args) {
        new Outer().method();
    }
}
```

## 匿名内部类

匿名内部类是没有名字的内部类，它在创建对象的同时定义类的实现，常用于只需要使用一次的场景（如接口或抽象类的临时实现）

特点：

- 不能使用static修饰，没有类名，因此不能定义构造方法（可用实例初始化块代替）
- 小括号内可以传参，实参会传递给父类的构造方法；实现的若是接口（接口没有构造方法），小括号内为空
- 格式：new 父类或接口(参数) { 重写的方法 }

```java
public class Test {
    public static void main(String[] args) {
        // 匿名内部类实现 Runnable 接口
        Runnable r = new Runnable() {
            @Override
            public void run() {
                System.out.println("匿名内部类实现接口");
            }
        };
        r.run();

        // 匿名内部类继承抽象类
        Animal animal = new Animal() {
            @Override
            public void eat() {
                System.out.println("匿名内部类重写抽象方法");
            }
        };
        animal.eat();
    }
}

abstract class Animal {
    public abstract void eat();
}
```
