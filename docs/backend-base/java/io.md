# java IO

## 文件操作

File类是java.io包下的类，用于操作文件

### 静态属性

```java
// 字符串形式
public static final String separator：与系统有关的路径名称分隔符（目录层级分隔符），Windows 为 \，Linux/macOS 为 /
public static final String pathSeparator：与系统有关的路径分隔符（多路径分隔符），Windows 为 ;，Linux/macOS 为 :
// 字符形式（Java 1.1+，与上面两个 String 一一对应）
public static final char separatorChar
public static final char pathSeparatorChar
```

**平台差异**：`separator` 用于分隔路径中的目录层级（如 `a/b/c`），`pathSeparator` 用于分隔多个路径（如 `PATH` 环境变量、`-classpath` 中的多个条目）。直接硬编码 `/` 或 `\` 会导致程序无法跨平台，拼接路径时应使用 `File.separator`。

**使用场景**：跨平台拼接路径、按系统规则拆分多个路径。

```java
import java.io.File;

public class SeparatorDemo {
    public static void main(String[] args) {
        // 使用 File.separator 拼接路径，保证跨平台正确
        String path = "data" + File.separator + "logs" + File.separator + "app.log";
        System.out.println(path);
        // Windows 输出: data\logs\app.log
        // Linux/macOS 输出: data/logs/app.log

        // 使用 File.pathSeparator 拆分多个路径
        String classpath = System.getProperty("java.class.path");
        String[] items = classpath.split(File.pathSeparator);
        System.out.println("classpath 条目数: " + items.length);
    }
}
```

### 静态方法

```java
static File createTempFile(String prefix, String suffix)：在默认临时文件目录中创建一个新的空文件，使用给定的前缀和后缀生成其名称。
static File createTempFile(String prefix, String suffix, File directory)：在指定目录中使用给定的前缀和后缀字符串创建一个新的空文件
static File[] listRoots(): 列出可用的文件系统根目录
```

**使用场景**：`createTempFile` 用于需要临时落盘的场景（如下载中转、大文件处理），由系统负责生成唯一文件名，避免并发冲突；`listRoots` 用于枚举磁盘根目录（如 Windows 的各个盘符）。

```java
import java.io.File;
import java.io.IOException;

public class FileStaticDemo {
    public static void main(String[] args) throws IOException {
        // 创建临时文件，prefix 至少 3 个字符，否则抛 IllegalArgumentException
        File tmp = File.createTempFile("demo", ".tmp");
        System.out.println(tmp.getAbsolutePath());
        // 输出形如: /var/folders/.../demo1234567890.tmp
        tmp.deleteOnExit(); // 请求 JVM 退出时删除

        // 枚举文件系统根目录
        for (File root : File.listRoots()) {
            System.out.println(root);
            // Windows 输出: C:\  D:\ ...
            // Linux/macOS 输出: /
        }
    }
}
```

### 构造方法

```java
public File(String pathname): 根据文件路径创建File对象
public File(String parent, String child): 根据父路径和子路径创建File对象
public File(File parent, String child): 根据父File对象和子路径创建File对象
```

**说明**：构造 `File` 对象只是把路径字符串封装成抽象路径名，并不会真正创建文件，也不会检查文件是否存在；文件的实际创建需要调用 `createNewFile()` 等实例方法。

**使用场景**：通过“父路径 + 子路径”的方式构造路径，可避免手动拼接分隔符。

```java
import java.io.File;

public class FileConstructDemo {
    public static void main(String[] args) {
        File f1 = new File("/tmp/demo.txt");               // 直接给定完整路径
        File f2 = new File("/tmp", "demo.txt");            // 父路径 + 子路径
        File f3 = new File(new File("/tmp"), "demo.txt");  // 父 File + 子路径

        System.out.println(f1.getPath());
        System.out.println(f2.getAbsolutePath());
        System.out.println(f3.getName());
        // 输出: /tmp/demo.txt  /tmp/demo.txt  demo.txt

        System.out.println(f1.exists());
        // 输出 false（仅封装路径，不校验存在性）
    }
}
```

### 实例方法

```java
// 检测
boolean canExecute()：测试应用程序是否可以执行由这个抽象路径名表示的文件。
boolean canRead()：测试应用程序是否可以读取由这个抽象路径名表示的文件。
boolean canWrite()：测试应用程序是否可以修改由这个抽象路径名表示的文件
boolean exists()：测试由这个抽象路径名表示的文件或目录是否存在
boolean isAbsolute() 测试这个抽象路径名是否是绝对的。
boolean isDirectory() 测试由这个抽象路径名表示的文件是否是一个目录。
boolean isFile() 测试由这个抽象路径名表示的文件是否是一个普通文件。
boolean isHidden() 测试由这个抽象路径名表示的文件是否是一个隐藏文件

// 增
boolean createNewFile(): 创建文件，创建成功返回true，否则返回false
boolean mkdir(): 创建文件夹，创建成功返回true，否则返回false
boolean mkdirs(): 创建文件夹,可创建多级文件夹，创建成功返回true，否则返回false

// 删
boolean delete(): 删除文件或者文件夹，删除成功返回true，否则返回false，删除的内容不会在回收站中；如果删除的是文件夹，则文件夹必须为空才能删除成功
void deleteOnExit()：请求在虚拟机终止时删除由这个抽象路径名表示的文件或目录

// 改
boolean setExecutable(boolean executable)：一个方便的方法，用于为此抽象路径名设置所有者的执行权限。
boolean setExecutable(boolean executable, boolean ownerOnly)：为此抽象路径名设置所有者或所有人的执行权限。
boolean setLastModified(long time)：设置由此抽象路径名命名的文件或目录的最后修改时间。
boolean setReadable(boolean readable)：一个方便的方法，用于为此抽象路径名设置所有者的读取权限。
boolean setReadable(boolean readable, boolean ownerOnly)：为此抽象路径名设置所有者或所有人的读取权限。
boolean setWritable(boolean writable)：一个方便的方法，用于为此抽象路径名设置所有者的写入权限。
boolean setWritable(boolean writable, boolean ownerOnly)：为此抽象路径名设置所有者或所有人的写入权限
boolean setReadOnly()：标记由此抽象路径名命名的文件或目录，以便只允许读取操作。

// 查
String getName(): 获取文件或文件夹名称
String getPath(): 获取路径，new对象时传入的路径
File getAbsoluteFile()：返回这个抽象路径名的绝对形式
String getAbsolutePath(): 获取绝对路径，如果new对象时传入的路径是绝对路径，则返回该路径，否则返回当前路径+new对象时传入的路径
String getParent()：返回这个抽象路径名的父目录的路径名字符串，如果这个路径名没有命名父目录，则返回null
File getParentFile()：返回这个抽象路径名的父目录的抽象路径名，如果这个路径名没有命名父目录，则返回null
long length(): 获取文件的字节大小
long lastModified()：返回由这个抽象路径名表示的文件的最后修改时间
String[] list(): 获取文件夹下的所有子文件或目录
File[] listFiles(): 获取文件夹下的所有子文件或目录
File[] listFiles(FileFilter filter): 返回文件夹下满足过滤器的子文件或目录（Java 1.2+）
File[] listFiles(FilenameFilter filter): 返回文件夹下文件名满足过滤器的子文件或目录（Java 1.2+）

```

#### 使用场景与示例

**使用场景**：判断文件是否存在、创建文件/多级目录、遍历目录并按条件过滤、删除文件或空目录、获取文件名与大小等。

```java
import java.io.File;
import java.io.IOException;

public class FileOpsDemo {
    public static void main(String[] args) throws IOException {
        File dir = new File("/tmp/demo");
        // mkdirs 可创建多级目录；父目录不存在时 mkdir 会失败
        if (dir.mkdirs()) {
            System.out.println("目录创建成功: " + dir.getAbsolutePath());
        }

        File file = new File(dir, "note.txt");
        // createNewFile 只在文件不存在时创建，已存在则返回 false
        System.out.println(file.createNewFile()); // 输出 true（首次）
        System.out.println(file.createNewFile()); // 输出 false（已存在）

        System.out.println(file.isFile());     // 输出 true
        System.out.println(file.length());     // 输出 0（空文件）
        System.out.println(file.getParent());  // 输出 /tmp/demo

        // listFiles + FilenameFilter 过滤文件名后缀
        File[] txts = dir.listFiles((d, name) -> name.endsWith(".txt"));
        System.out.println("txt 文件数: " + (txts == null ? 0 : txts.length)); // 输出 1

        // delete 删除文件；删除目录时目录必须为空
        System.out.println(file.delete()); // 输出 true
        System.out.println(dir.delete());  // 输出 true（已空）
    }
}
```

递归遍历目录（`FileFilter` 只保留目录，用于递归）：

```java
import java.io.File;

public class WalkDemo {
    public static void main(String[] args) {
        printTree(new File("/tmp/demo"), 0);
    }

    static void printTree(File dir, int depth) {
        if (dir == null || !dir.isDirectory()) {
            return;
        }
        String indent = "  ".repeat(depth);
        File[] files = dir.listFiles();
        if (files == null) {
            return; // 目录不存在或无访问权限时返回 null
        }
        for (File f : files) {
            System.out.println(indent + f.getName());
            if (f.isDirectory()) {
                printTree(f, depth + 1);
            }
        }
    }
}
```

### FileUtils类

FileUtils 类是 Apache Commons IO 库中的一个类，提供了一些更为方便的方法来操作文件或目录

**使用场景**：需要一行代码完成目录递归复制、清空目录、读取文件为字符串等操作时，可引入第三方依赖 `commons-io`。

```java
// Maven 依赖：commons-io:commons-io:2.15.1
import org.apache.commons.io.FileUtils;
import java.io.File;
import java.io.IOException;

public class FileUtilsDemo {
    public static void main(String[] args) throws IOException {
        File src = new File("/tmp/src");
        File dest = new File("/tmp/dest");
        FileUtils.copyDirectory(src, dest); // 递归复制整个目录
        FileUtils.deleteDirectory(dest);    // 递归删除目录（含内容）
        // FileUtils.readFileToString(new File("/tmp/a.txt"), "UTF-8");
    }
}
```

## IO流

流（Stream），是一个抽象的概念，是指一连串的数据（字符或字节），是以先进先出的方式发送信息的通道。

当程序需要读取数据的时候，就会开启一个通向数据源的流，这个数据源可以是文件，内存，或是网络连接。类似的，当程序需要写入数据的时候，就会开启一个通向目的地的流。这时候你就可以想象数据好像在这其中“流”动一样。

字节流用来处理二进制文件，比如说图片啊、MP3 啊、视频

字符流用来处理文本文件，文本文件可以看作是一种特殊的二进制文件，只不过经过了编码，便于人们阅读。

换句话说就是，字节流可以处理一切文件，而字符流只能处理文本

一般来说关于流的特性有下面几点：

1. 先进先出：最先写入输出流的数据最先被输入流读取到。
2. 顺序存取：可以一个接一个地往流中写入一串字节，读出时也将按写入顺序读取一串字节，不能随机访问中间的数据。（RandomAccessFile除外）
3. 只读或只写：每个流只能是输入流或输出流的一种，不能同时具备两个功能，输入流只能进行读操作，对输出流只能进行写操作。在一个数据传输通道中，如果既要写入数据，又要读取数据，则要分别提供两个流。

### 流的分类

可以从三个维度对 IO 流分类：

- 按数据单位：**字节流**（以字节为单位，`InputStream`/`OutputStream` 体系，能处理一切文件）与**字符流**（以字符为单位，`Reader`/`Writer` 体系，只适合文本）。
- 按数据流向：**输入流**（InputStream/Reader，从数据源读到程序）与**输出流**（OutputStream/Writer，从程序写到目的地）。
- 按功能角色：**节点流**（直接连接数据源/目的地，如 `FileInputStream`）与**处理流**（包装已有流以增强功能，如 `BufferedInputStream`、`InputStreamReader`）。

### 输入流与输出流

以程序（内存）为中心：把数据从数据源读入程序的是输入流，把数据从程序写出到目的地的是输出流。常用输入流有 `FileInputStream`、`FileReader`、`BufferedReader`；常用输出流有 `FileOutputStream`、`FileWriter`、`BufferedWriter`。

### 节点流与处理流

- 节点流：直接与数据源/目的地连接的流，如 `FileInputStream`、`FileReader`。
- 处理流：对已有流进行包装、增强功能的流，如 `BufferedInputStream`、`InputStreamReader`、`DataInputStream`。

处理流基于**装饰器模式**，通过层层包装复用底层逻辑，例如 `BufferedReader(InputStreamReader(FileInputStream))`。处理流对外的读写方法与底层流保持一致，这也是它又叫“包装流”的原因。

### try-with-resources 与 AutoCloseable（Java 7+）

所有流都实现了 `java.io.Closeable`（继承自 `AutoCloseable`），使用 try-with-resources 可在代码块结束时自动调用 `close()`，无需手写 `finally`，从而避免资源泄漏。

```java
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;

public class TryWithResourcesDemo {
    public static void main(String[] args) {
        // 括号中声明的资源会在 try 块结束后自动关闭，关闭顺序与声明顺序相反
        try (InputStream in = new FileInputStream("/tmp/demo.txt")) {
            int b;
            while ((b = in.read()) != -1) {
                System.out.print((char) b);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

> 只有实现了 `AutoCloseable` 的对象才能放在 try-with-resources 的括号中；若 `close()` 抛出异常，会被作为“被抑制的异常”（`Throwable#addSuppressed`）记录，而不会覆盖业务异常。

## FileOutputStream

文件输出流，是抽象类OutputStream的子类

构造方法：

- FileOutputStream(File file)：传入一个文件对象
- FileOutputStream(String name)：传入一个文件路径，指定文件如果没有，则会自动创建，如果有，则会创建一个对老的文件进行覆盖
- FileOutputStream(File file, boolean append)：传入一个文件对象，第二个参数表示是否追加，true表示追加，false表示覆盖
- FileOutputStream(String name, boolean append)：传入一个文件路径，第二个参数表示是否追加，true表示追加，false表示覆盖

常用方法：

- void write(byte b)：写入一个字节
- void write(byte[] b)：写入一个字节数组
- void write(byte[] b, int off, int length)：写入一个字节数组的一部分
- void close()：关闭输出流，此时流对象就不能再使用了

> `OutputStream` 是所有字节输出流的抽象父类，核心抽象方法为 `void write(int b)`，并统一提供 `write(byte[])`、`write(byte[], int, int)`、`flush()`、`close()` 等默认实现。`FileOutputStream` 重写的正是 `write`。

**使用场景**：把内存中的字节数据（如图片、压缩包、序列化结果）写入磁盘文件；`append=false`（默认）会覆盖原文件，`append=true` 则在文件末尾追加。

```java
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.OutputStream;

public class FileOutputStreamDemo {
    public static void main(String[] args) {
        byte[] data = "Hello, IO".getBytes();
        // try-with-resources 自动关闭流
        try (OutputStream out = new FileOutputStream("/tmp/out.txt")) {
            out.write(data);        // 写入整个字节数组
            out.write('\n');        // 写入单个字节
            out.write(data, 0, 5);  // 写入数组的一部分
            out.flush();
        } catch (IOException e) {
            e.printStackTrace();
        }
        // /tmp/out.txt 内容: Hello, IO\nHello
    }
}
```

## FileInputStream

文件输入流，是抽象类InputStream的子类

构造方法：

```
FileInputStream(File file)：创建一个输入流，该输入流从指定的File对象表示的文件中读取字节
FileInputStream(String name)：创建一个输入流，该输入流从指定的文件名中读取字节
```

> 如果硬盘中不存在该文件，则抛出FileNotFoundException异常，不会创建文件

常用方法：

```java
int read()：从输入流中读取一个字节
int read(byte[] b)：从输入流中读取字节数组，返回读取的个数，读取完毕后返回-1
int read(byte[] b, int off, int len)：从输入流中读取len字节到数组，返回读取的个数，读取完毕后返回-1
void close()：关闭输入流
long skip(long n)：从输入流中跳过并丢弃 n 字节的数据
```

> `InputStream` 是所有字节输入流的抽象父类，核心抽象方法为 `int read()`，对外统一提供 `read(byte[])`、`read(byte[], int, int)`、`skip(long)`、`available()`、`close()` 等方法。

**使用场景**：从磁盘读取二进制数据（图片、音频、可执行文件等）。`available()` 返回在不阻塞的情况下可读取的字节数估计值，不能用来判断文件是否读完（不一定等于文件大小）。

```java
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;

public class FileInputStreamDemo {
    public static void main(String[] args) throws IOException {
        try (InputStream in = new FileInputStream("/tmp/out.txt")) {
            System.out.println(in.available()); // 可读字节数（估计值）

            in.skip(2);                          // 跳过前 2 个字节
            byte[] buf = new byte[16];
            int len = in.read(buf);              // 返回实际读取的字节数，末尾返回 -1
            System.out.println(new String(buf, 0, len));
            // 若文件为 "Hello, IO\nHello"，跳过 2 字节后输出: llo, IO\nHello
        }
    }
}
```

## FileReader

FileReader类继承Reader类，用于从文件中读取字符。

构造方法：

```java
FileReader(File file)
FileReader(String fileName)
```

常用方法：

```
int read()：一次一个字符，返回读取的字符，如果到达文件末尾，则返回-1
int read(char[] cbuf)：一次一个字符数组，返回读取的字符个数
int read(char[] cbuf, int off, int len)：一次一个字符数组，返回读取的个数
void close()：关闭输入流
```

> `Reader` 是所有字符输入流的抽象父类，核心抽象方法为 `int read(char[], int, int)`，并统一提供 `read()`、`read(char[])`、`skip(long)`、`close()` 等方法。

**使用场景**：按字符读取纯文本文件。`FileReader` 使用平台默认字符集（Java 11 起默认 UTF-8），在跨平台或读取非默认编码文件时可能产生乱码，此时应改用 `InputStreamReader` 显式指定字符集。

```java
import java.io.FileReader;
import java.io.IOException;
import java.io.Reader;

public class FileReaderDemo {
    public static void main(String[] args) {
        try (Reader reader = new FileReader("/tmp/out.txt")) {
            char[] buf = new char[8];
            int len;
            while ((len = reader.read(buf)) != -1) {
                System.out.print(new String(buf, 0, len));
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

## FileWriter

FileWriter类继承Writer类，用于向文件中写入字符。

构造方法：

```java
FileWriter(File file)：创建一个向指定File对象表示的文件中写入数据的FileWriter对象
FileWriter(String fileName)：创建一个向具有指定名称的文件中写入数据的FileWriter对象
FileWriter(File file, boolean append)：创建一个向指定File对象表示的文件中写入数据的
```

FileWriter对象，如果第二个参数为true，则将数据写入文件末尾，而不是写入文件开头

常用方法：

```java
void write(int c)：写入一个字节
void write(char[] cbuf)：写入字符数组
void write(char[] cbuf, int off, int len)：写入字符数组的某一部分
void write(String str)：写入字符串
void write(String str, int off, int len)：写入字符串的某部分
void flush()：刷新该流的缓冲，将缓冲区的数据刷入到文件中
void close()：关闭此流并释放与之关联的所有资源
```

> `Writer` 是所有字符输出流的抽象父类，核心抽象方法为 `void write(char[], int, int)`，并统一提供 `write(int)`、`write(String)`、`flush()`、`close()` 等方法。

**使用场景**：按字符向文本文件写入数据；`append=true` 时追加到文件末尾。

```java
import java.io.FileWriter;
import java.io.IOException;
import java.io.Writer;

public class FileWriterDemo {
    public static void main(String[] args) {
        try (Writer writer = new FileWriter("/tmp/poem.txt", true)) { // 追加模式
            writer.write("静夜思\n");
            writer.write("床前明月光\n".toCharArray());
            writer.flush(); // 及时把缓冲数据刷入文件
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

## 缓冲流

BufferedInputStream 和 BufferedOutputStream 属于字节缓冲流，强化了字节流 InputStream 和 OutputStream

new BufferedInputStream(InputStream in)创建一个字节缓冲流 BufferedInputStream，它将输入数据读入一个缓冲区，缓冲区会自动扩容

newBufferedOutputStream(OutputStream out)创建一个字节缓冲流 BufferedOutputStream，它将输入数据写入一个缓冲区，缓冲区会自动扩容

字节缓冲流解决的就是这个问题：一次多读点多写点，减少读写的频率，用空间换时间。

- 减少系统调用次数：在使用字节缓冲流时，数据不是立即写入磁盘或输出流，而是先写入缓冲区，当缓冲区满时再一次性写入磁盘或输出流。这样可以减少系统调用的次数，从而提高 I/O 操作的效率。
- 减少磁盘读写次数：在使用字节缓冲流时，当需要读取数据时，缓冲流会先从缓冲区中读取数据，如果缓冲区中没有足够的数据，则会一次性从磁盘或输入流中读取一定量的数据。同样地，当需要写入数据时，缓冲流会先将数据写入缓冲区，如果缓冲区满了，则会一次性将缓冲区中的数据写入磁盘或输出流。这样可以减少磁盘读写的次数，从而提高 I/O 操作的效率。
- 提高数据传输效率：在使用字节缓冲流时，由于数据是以块的形式进行传输，因此可以减少数据传输的次数，从而提高数据传输的效率

BufferedReader和BufferedWriter属于字符缓冲流

BufferedReader(Reader in)创建一个字符缓冲流 BufferedReader，它将输入数据读入一个缓冲区，缓冲区会自动扩容

String readLine(): 读一行数据，读取到最后返回 null

BufferedWriter(Writer out)创建一个字符缓冲流 BufferedWriter，它将输入数据写入一个缓冲区，缓冲区会自动扩容

newLine(): 换行，由系统定义换行符

字符缓冲流的基本方法与普通字符流调用方式一致

### 使用场景与示例

**使用场景**：频繁的小批量读写（如逐字节、逐行处理）会带来大量系统调用，缓冲流先把数据攒在内存缓冲区中，待缓冲满或手动刷新时再批量提交，实现“用空间换时间”。处理大文件、逐行解析文本时尤其推荐。

字节缓冲流（大文件复制）：

```java
import java.io.BufferedInputStream;
import java.io.BufferedOutputStream;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class ByteBufferedDemo {
    public static void main(String[] args) {
        // 缓冲流 + 字节数组，一次读写一批数据
        try (BufferedInputStream in = new BufferedInputStream(new FileInputStream("/tmp/src.bin"));
             BufferedOutputStream out = new BufferedOutputStream(new FileOutputStream("/tmp/dest.bin"))) {
            byte[] buf = new byte[8192];
            int len;
            while ((len = in.read(buf)) != -1) {
                out.write(buf, 0, len);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

字符缓冲流（逐行读取并写入）：

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;

public class CharBufferedDemo {
    public static void main(String[] args) {
        try (BufferedReader br = new BufferedReader(new FileReader("/tmp/in.txt"));
             BufferedWriter bw = new BufferedWriter(new FileWriter("/tmp/out.txt"))) {
            String line;
            while ((line = br.readLine()) != null) { // 读到一行返回该行内容，文件结束返回 null
                bw.write(line);
                bw.newLine(); // 写入当前平台的换行符
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

## 转换流

转换流可以将一个字节流包装成字符流，或者将一个字符流包装成字节流。这种转换通常用于处理文本数据，如读取文本文件或将数据从网络传输到应用程序。

转换流主要有两种类型：InputStreamReader 和 OutputStreamWriter。

InputStreamReader 将一个字节输入流转换为一个字符输入流，而 OutputStreamWriter 将一个字节输出流转换为一个字符输出流。它们使用指定的字符集将字节流和字符流之间进行转换。常用的字符集包括 UTF-8、GBK、ISO-8859-1 等

**使用场景**：`InputStreamReader`/`OutputStreamWriter` 用于在字节流与字符流之间桥接，并可显式指定字符集，从而解决因读写两端编码不一致导致的**乱码**问题（例如用 UTF-8 读取以 GBK 保存的文件）。`FileReader`/`FileWriter` 只能使用默认字符集、无法指定，因此涉及多编码的场景应使用转换流。

### InputStreamReader

构造方法

```java
InputStreamReader(InputStream in)：创建一个使用默认字符集的InputStreamReader。
InputStreamReader(InputStream in, String charsetName)：创建一个使用指定名称字符集的InputStreamReader。
InputStreamReader(InputStream in, Charset cs)：创建一个使用给定字符集的InputStreamReader。
InputStreamReader(InputStream in, CharsetDecoder dec)：创建一个使用给定字符集解码器的InputStreamReader
```

实例方法

```java
void close()：关闭流并释放与其关联的任何系统资源
String getEncoding()：返回此流正在使用的字符编码的名称
int read()：读取单个字符
int read(char[] cbuf, int off, int len)：将字符读入数组的一部分
boolean ready()：告知此流是否准备好进行读取
```

### OutputStreamWriter

实例方法

```java
OutputStreamWriter(OutputStream out)：创建一个使用默认字符编码的OutputStreamWriter，或者当out是PrintStream时，使用打印流使用的字符集。
OutputStreamWriter(OutputStream out, String charsetName)：创建一个使用指定字符集的OutputStreamWriter。
OutputStreamWriter(OutputStream out, Charset cs)：创建一个使用给定字符集的OutputStreamWriter。
OutputStreamWriter(OutputStream out, CharsetEncoder enc)：创建一个使用给定字符集编码器的OutputStreamWriter
```

实例方法

```java
void close()：关闭流，首先刷新它。
void flush()：刷新流。
String getEncoding()：返回此流正在使用的字符编码的名称。
void write(char[] cbuf, int off, int len)：写入字符数组的一部分。
void write(int c)：写入单个字符。
void write(String str, int off, int len)：写入字符串的一部分
```

下面是一个复制的实例代码，通常为了提高读写效率，我们会在转换流上再加一层缓冲流

```java
try {
    // 从文件读取字节流，使用UTF-8编码方式
    FileInputStream fis = new FileInputStream("test.txt");
    // 将字节流转换为字符流，使用UTF-8编码方式
    InputStreamReader isr = new InputStreamReader(fis, "UTF-8");
    // 使用缓冲流包装字符流，提高读取效率
    BufferedReader br = new BufferedReader(isr);
    // 创建输出流，使用UTF-8编码方式
    FileOutputStream fos = new FileOutputStream("output.txt");
    // 将输出流包装为转换流，使用UTF-8编码方式
    OutputStreamWriter osw = new OutputStreamWriter(fos, "UTF-8");
    // 使用缓冲流包装转换流，提高写入效率
    BufferedWriter bw = new BufferedWriter(osw);

    // 读取输入文件的每一行，写入到输出文件中
    String line;
    while ((line = br.readLine()) != null) {
        bw.write(line);
        bw.newLine(); // 每行结束后写入一个换行符
    }

    // 关闭流
    br.close();
    bw.close();
} catch (IOException e) {
    e.printStackTrace();
}
```

上述示例是手动 `close()`。更推荐使用 try-with-resources 自动关闭（关闭顺序与声明顺序相反，即先关闭写入流 `bw`，它会顺便刷新缓冲区，再关闭读取流 `br`）：

```java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;
import java.nio.charset.StandardCharsets;

public class ConvertCopyDemo {
    public static void main(String[] args) {
        // 显式指定 UTF-8，避免因平台默认编码不同导致乱码
        try (BufferedReader br = new BufferedReader(
                new InputStreamReader(new FileInputStream("/tmp/in.txt"), StandardCharsets.UTF_8));
             BufferedWriter bw = new BufferedWriter(
                new OutputStreamWriter(new FileOutputStream("/tmp/out.txt"), StandardCharsets.UTF_8))) {
            String line;
            while ((line = br.readLine()) != null) {
                bw.write(line);
                bw.newLine();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

> Java 11+ 也可使用 `Files.newBufferedReader(Path, Charset)` / `Files.newBufferedWriter(Path, Charset)` 直接获得带字符集的缓冲字符流。

## 标准流

Java 通过 `System` 类提供三个标准流，均为 `static` 字段：

```java
public static final InputStream in   // 标准输入流，默认来自键盘
public static final PrintStream out  // 标准输出流，默认输出到控制台
public static final PrintStream err  // 标准错误流，默认输出到控制台
```

**使用场景**：`System.in` 读取命令行输入；`System.out` 打印正常结果；`System.err` 打印错误信息（内容与正常输出分离，便于重定向到不同日志文件）。

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class StandardStreamDemo {
    public static void main(String[] args) throws IOException {
        System.out.println("请输入一行文本：");
        // System.in 是字节流，用转换流包装成字符流以读取整行
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        String line = br.readLine();
        System.out.println("你输入了: " + line);
        System.err.println("这是一条错误信息"); // 输出到标准错误
    }
}
```

> `System.setIn`/`setOut`/`setErr` 可以重定向标准流，常用于测试或日志收集。

## 打印流

打印流是输出流的便捷封装，可将各种数据类型直接以文本形式写出。

`PrintStream`（字节打印流，Java 1.0+）：`System.out`、`System.err` 即其实例。

```java
void print(数据类型 v)      // 输出但不换行
void println(数据类型 v)    // 输出并换行
PrintStream printf(String format, Object... args) // 格式化输出
void write(int b)           // 写入单个字节
```

**使用场景**：控制台输出、把格式化文本写入文件。`printf` 使用类似 C 的格式占位符（如 `%d` 整数、`%s` 字符串、`%.2f` 两位小数、`%n` 平台换行）。

```java
import java.io.FileNotFoundException;
import java.io.PrintStream;

public class PrintStreamDemo {
    public static void main(String[] args) throws FileNotFoundException {
        System.out.print("不换行 ");
        System.out.println("换行");     // 输出: 不换行 换行
        System.out.printf("姓名=%s, 年龄=%d, 分数=%.2f%n", "Tom", 18, 95.5);
        // 输出: 姓名=Tom, 年龄=18, 分数=95.50

        // 将文本打印到文件（默认覆盖原文件）
        try (PrintStream ps = new PrintStream("/tmp/print.txt")) {
            ps.println("hello print stream");
        }
    }
}
```

`PrintWriter`（字符打印流，Java 1.1+）：与 `PrintStream` 用法类似，但面向字符，且可指定字符集；`PrintStream` 会在遇到换行时自动刷新，而 `PrintWriter` 默认不自动刷新（可通过构造参数 `autoFlush` 开启）。常用方法：`print`、`println`、`printf`、`write`。

```java
import java.io.IOException;
import java.io.PrintWriter;
import java.nio.charset.StandardCharsets;

public class PrintWriterDemo {
    public static void main(String[] args) throws IOException {
        try (PrintWriter pw = new PrintWriter("/tmp/printwriter.txt", StandardCharsets.UTF_8)) {
            pw.println("第一行");
            pw.printf("%d 个字符%n", 5);
        }
    }
}
```

## 数据流

数据流用于读写 Java 基本数据类型和 `String`，写出的是二进制格式，需按写入顺序用对应方法读取。

```java
// DataInputStream（继承 FilterInputStream）
boolean readBoolean() / byte readByte() / short readShort()
int readInt() / long readLong() / float readFloat() / double readDouble()
char readChar() / String readUTF()

// DataOutputStream（继承 FilterOutputStream）
void writeBoolean(boolean v) / void writeByte(int v) / void writeShort(int v)
void writeInt(int v) / void writeLong(long v) / void writeFloat(float v)
void writeDouble(double v) / void writeChar(int v) / void writeUTF(String s)
```

**使用场景**：按固定二进制格式保存或传输结构化数据（比文本更紧凑）。写入顺序必须与读取顺序严格一致，否则数据会错乱。

```java
import java.io.DataInputStream;
import java.io.DataOutputStream;
import java.io.EOFException;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class DataStreamDemo {
    public static void main(String[] args) throws IOException {
        // 写入基本类型与 UTF 字符串
        try (DataOutputStream out = new DataOutputStream(new FileOutputStream("/tmp/data.bin"))) {
            out.writeInt(100);
            out.writeDouble(3.14);
            out.writeUTF("你好");
        }
        // 按写入顺序读出
        try (DataInputStream in = new DataInputStream(new FileInputStream("/tmp/data.bin"))) {
            System.out.println(in.readInt());    // 输出 100
            System.out.println(in.readDouble()); // 输出 3.14
            System.out.println(in.readUTF());    // 输出 你好
            in.readInt();                        // 已到文件末尾，抛出 EOFException
        } catch (EOFException e) {
            System.out.println("读取到文件末尾"); // 输出: 读取到文件末尾
        }
    }
}
```

> `writeUTF`/`readUTF` 使用修改版 UTF-8（先写入 2 字节长度，再写内容），仅适合长度不超过 65535 字节的字符串；两者必须配对使用，`readUTF` 不能读取普通的 UTF-8 文件（普通 UTF-8 文件应使用转换流）。读取不到足量字节时会抛出 `EOFException`。

## 对象流与序列化

对象流用于在 Java 对象与字节序列之间相互转换，即**序列化**（对象 → 字节）与**反序列化**（字节 → 对象）。

```java
// ObjectOutputStream（Java 1.1+）
void writeObject(Object obj)  // 序列化对象并写出
// ObjectInputStream（Java 1.1+）
Object readObject()           // 反序列化，返回 Object，需强转
```

**使用场景**：将对象持久化到文件、在网络或进程间传输对象（如 RMI）。

```java
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.io.Serializable;

public class SerialDemo {
    public static void main(String[] args) throws IOException, ClassNotFoundException {
        User user = new User("Tom", 18);
        // 序列化
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("/tmp/user.ser"))) {
            oos.writeObject(user);
        }
        // 反序列化
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("/tmp/user.ser"))) {
            User read = (User) ois.readObject();
            System.out.println(read.name + ", " + read.age); // 输出 Tom, 0
        }
    }
}

// 必须实现 Serializable 接口才能被序列化
class User implements Serializable {
    private static final long serialVersionUID = 1L; // 序列化版本号
    String name;
    transient int age; // transient 修饰的字段不参与序列化

    User(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

关键点：

- **Serializable**：标记接口，不含任何方法，实现它即声明该类的对象可序列化；未实现的类在序列化时抛出 `NotSerializableException`。
- **serialVersionUID**：序列化版本号。反序列化时 JVM 会比较字节流中的值与被加载类的值，不一致时抛出 `InvalidClassException`。显式声明可避免类被修改后编译器生成的默认值变化，从而导致反序列化失败。
- **transient**：被 `transient` 修饰的字段不参与序列化，反序列化后为其类型的默认值（上例中 `age` 会变成 `0`，所以输出 `Tom, 0`）。
- **静态字段**：`static` 字段属于类而非对象，同样不参与序列化。

`Externalizable`（Java 1.1+）：继承自 `Serializable`，可完全自定义序列化过程，需要实现 `writeExternal` 与 `readExternal`，且类必须提供 public 无参构造方法。

```java
import java.io.Externalizable;
import java.io.IOException;
import java.io.ObjectInput;
import java.io.ObjectOutput;

class Point implements Externalizable {
    int x, y;

    public Point() {} // Externalizable 要求 public 无参构造方法

    @Override
    public void writeExternal(ObjectOutput out) throws IOException {
        out.writeInt(x);
        out.writeInt(y);
    }

    @Override
    public void readExternal(ObjectInput in) throws IOException {
        x = in.readInt();
        y = in.readInt();
    }
}
```

> 反序列化存在安全风险（恶意字节流可能触发危险逻辑），不要反序列化不可信来源的数据；Java 9+ 可用序列化过滤器 `ObjectInputFilter` 限制允许反序列化的类型。

## 随机访问文件

`RandomAccessFile` 不继承 `InputStream`/`OutputStream`，而是同时支持读和写，并且可以任意定位读写位置。

```java
RandomAccessFile(String name, String mode) throws FileNotFoundException
RandomAccessFile(File file, String mode)
long getFilePointer()          // 返回当前读写位置
void seek(long pos)            // 将读写位置定位到 pos
int read() / int read(byte[] b) / int readInt() ...
void write(int b) / void write(byte[] b) / void writeInt(int v) ...
long length()                  // 文件长度
void setLength(long newLength) // 设置文件长度（可截断文件）
void close()
```

`mode` 取值（Java 1.0+）：`"r"` 只读（文件不存在则抛 `FileNotFoundException`）；`"rw"` 读写（文件不存在则创建）；此外还有 `"rws"`（内容与元数据同步写盘）、`"rwd"`（内容同步写盘）。

**使用场景**：需要随机定位读写的场景，如大文件的断点续传/断点读取、按固定偏移修改文件内容、多线程分段下载。

```java
import java.io.IOException;
import java.io.RandomAccessFile;

public class RandomAccessDemo {
    public static void main(String[] args) throws IOException {
        try (RandomAccessFile raf = new RandomAccessFile("/tmp/raf.txt", "rw")) {
            raf.write("0123456789".getBytes());
            System.out.println(raf.getFilePointer()); // 输出 10（写完 10 字节后指针在末尾）

            raf.seek(3);                              // 定位到第 4 个字节
            System.out.println((char) raf.read());    // 输出 '3'

            raf.seek(0);
            raf.write("AB".getBytes());               // 覆盖前两个字节为 AB
            raf.seek(0);
            byte[] buf = new byte[10];
            raf.readFully(buf);
            System.out.println(new String(buf));      // 输出 AB23456789
        }
    }
}
```

断点续传思路（记录已下载字节数 = 文件当前长度，从中断位置继续写）：

```java
import java.io.RandomAccessFile;

public class ResumeDownloadDemo {
    public static void main(String[] args) throws Exception {
        try (RandomAccessFile raf = new RandomAccessFile("/tmp/download.bin", "rw")) {
            long offset = raf.length(); // 文件已有长度即已下载字节数
            raf.seek(offset);           // 定位到断点处，后续新数据从该位置追加写入
            System.out.println("从 " + raf.getFilePointer() + " 字节处继续写入");
            // 实际场景中此处在 offset 位置继续 write 网络下载到的数据
        }
    }
}
```

## NIO：Files 与 Paths（Java 7+）

`java.nio.file` 包（NIO.2，Java 7 引入；NIO 本身自 Java 1.4 起提供）提供了比 `java.io.File` 更强大、更简洁的文件操作 API。其中 `Path` 表示路径，`Files` 是操作文件的工具类。

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardCopyOption;
import java.util.List;

public class NioDemo {
    public static void main(String[] args) throws IOException {
        Path path = Paths.get("/tmp/io/note.txt"); // Java 11+ 也可用 Path.of(...)

        Files.createDirectories(path.getParent());          // 创建多级目录
        Files.writeString(path, "hello\nworld\n", StandardCharsets.UTF_8); // 一次写入字符串

        List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8); // 读取所有行
        System.out.println(lines.size());                   // 输出 2

        Files.copy(path, Paths.get("/tmp/io/copy.txt"), StandardCopyOption.REPLACE_EXISTING);
        Files.deleteIfExists(Paths.get("/tmp/io/copy.txt")); // 存在才删除，避免抛异常
    }
}
```

常用方法：`Files.readAllLines`/`Files.readString`、`Files.write`/`Files.writeString`、`Files.copy`、`Files.move`、`Files.delete`/`Files.deleteIfExists`、`Files.createDirectories`、`Files.exists`、`Files.lines`（返回 `Stream<String>`）。

**与 java.io 的区别**：

- `java.io.File` 主要封装路径字符串，很多操作返回 `boolean`，失败时不便定位原因；`java.nio.file` 的 `Path`/`Files` 操作失败时抛出包含具体原因的异常，更易排查。
- NIO 支持符号链接、文件属性、监听目录变化（`WatchService`）、内存映射（`MappedByteBuffer`）等更丰富的能力。
- 简单的文本读写用 `Files` 一行 API 更简洁；需要精细控制（编码、缓冲、随机访问、对象序列化）时，仍常用 `java.io` 的流体系。两者可互相转换，例如 `Files.newInputStream`、`Files.newBufferedReader`。

> 简单总结：新代码优先考虑 `java.nio.file`；但理解 `java.io` 流体系依然是掌握 Java I/O 的基础。

## Stream流

> 此处的“Stream 流”指 Java 8 引入的 Stream API（流式编程），与本章 java.io 的 IO 流不是同一概念，属于集合/函数式编程范畴，另行整理。
