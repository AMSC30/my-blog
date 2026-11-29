# 日期类

Java 中处理日期时间主要有两套 API：

1. java.util 包下的 Date 和 Calendar（早期 API），可变、非线程安全，大部分日期字段相关方法已废弃
2. java.time 包下的 LocalDate、LocalTime、LocalDateTime、Instant、Duration、Period 等（Java 8 新增），不可变、线程安全，是当前推荐的 API

> 建议：新代码优先使用 java.time；只有在与老代码、部分框架或数据库 API 交互时才使用 Date 和 Calendar

## Date类

java.util.Date 表示一个特定的瞬间，精确到毫秒。它本质上只封装了一个 long 值，即自 1970-01-01 00:00:00 GMT（Epoch）起经过的毫秒数，本身不携带时区信息

> 注意：Date 中把日期解释为年、月、日、时、分、秒的方法（getYear、getMonth、getDate、getHours 等）以及格式化/解析字符串的方法（parse、toGMTString、toLocaleString）自 JDK 1.1 起已废弃，应由 Calendar 和 DateFormat（或 java.time）替代

### 构造方法

1. Date()：创建一个 Date 对象，该对象表示当前时间
2. Date(long date)：创建一个 Date 对象，该对象表示自 1970-01-01 00:00:00 GMT 起经过指定毫秒数的时间点

> 说明：Date(int year, int month, int date) 等按年、月、日创建对象的构造方法，以及 Date(String s) 构造方法均已废弃

```java
Date now = new Date();      // 表示当前时间
Date epoch = new Date(0L);  // 表示 1970-01-01 00:00:00 GMT
System.out.println(epoch.getTime()); // 0
```

### 常用方法

1. long getTime()：返回 1970-01-01 00:00:00 GMT 到当前时间之间所经过的毫秒数
2. void setTime(long time)：设置此 Date 对象，表示 1970 起指定毫秒数的时间点
3. boolean before(Date when)：判断此 Date 是否在指定时间之前
4. boolean after(Date when)：判断此 Date 是否在指定时间之后
5. int compareTo(Date anotherDate)：比较两个时间的先后，返回负数、0 或正数
6. boolean equals(Object obj)：判断两个 Date 表示的时间值是否相等
7. Instant toInstant()：转换为 java.time.Instant（Java 8 新增）
8. static Date from(Instant instant)：由 Instant 创建 Date（Java 8 新增）
9. String toString()：返回当前时间对应的字符串，格式为 "EEE MMM dd HH:mm:ss zzz yyyy"，例如 "Thu Jan 01 08:00:00 CST 1970"（东八区）

```java
Date now = new Date();
System.out.println(now.getTime()); // 当前时间的毫秒时间戳
System.out.println(now);           // 例如 Mon Sep 30 10:20:30 CST 2024（取决于默认时区）

Date d1 = new Date(1000L);
Date d2 = new Date(2000L);
System.out.println(d1.before(d2));         // true
System.out.println(d2.after(d1));          // true
System.out.println(d1.compareTo(d2) < 0);  // true，d1 早于 d2
System.out.println(d1.equals(new Date(1000L))); // true

// Date 与 java.time.Instant 互转
Instant instant = Instant.ofEpochMilli(1000L);
System.out.println(instant);               // 1970-01-01T00:00:01Z
System.out.println(d1.toInstant().equals(instant)); // true

Date fromInstant = Date.from(instant);
System.out.println(fromInstant.getTime()); // 1000
```

### 已废弃的方法

1. int getYear()：返回年份减 1900，例如 2024 年返回 124（已废弃）
2. int getMonth()：返回月份，从 0 开始计算，0 表示 1 月（已废弃）
3. int getDate()：返回月中的日期，从 1 开始计算（已废弃）
4. int getDay()：返回星期，从 0 开始计算，0 表示星期日（已废弃）
5. int getHours()、int getMinutes()、int getSeconds()：返回时、分、秒（已废弃）
6. void setYear(int)、setMonth(int)、setDate(int)、setHours(int)、setMinutes(int)、setSeconds(int)：设置对应的日期时间字段（已废弃）
7. String toGMTString()、String toLocaleString()：转换为字符串（已废弃）
8. static long parse(String s)：将字符串解析为毫秒数（已废弃）

> 说明：Date.parse(String s) 是静态方法，识别如 "Sat, 12 Aug 1995 13:30:00 GMT" 这样的格式，返回毫秒数；解析失败时会抛出 IllegalArgumentException，而不是返回 -1。日常解析/格式化日期应使用 SimpleDateFormat 或 DateTimeFormatter

## Calendar类

Calendar 类是一个抽象类，它提供了在特定时刻和一组 calendar fields 之间转换的方法，例如 YEAR 、 MONTH 、 DAY_OF_MONTH 、 HOUR 等，以及用于操作日历字段的方法，例如获取日期下个星期

时间可以用毫秒值表示，该值是从Epoch开始的偏移量，1970 年 1 月 1 日 00:00:00.000 GMT（公历）。

该类还提供了额外的字段和方法，用于在包外实现具体的日历系统。这些字段和方法定义为 protected 。

与其他locale敏感的类一样，Calendar提供了一个类方法getInstance ，用于获取此类型的普遍有用的对象。 Calendar的getInstance方法返回一个Calendar对象，其日历字段已用当前日期和时间初始化

> 注意：Calendar 是可变对象，且不是线程安全的；习惯上 MONTH 从 0 开始（0 表示 1 月），而 DAY_OF_WEEK 中 SUNDAY 的值是 1（1 表示星期日，7 表示星期六）

### 常用静态值

1. YEAR：get 和 set 的字段编号表示年份
2. MONTH：get 和 set 的字段编号表示月份
3. DAY_OF_MONTH：get 和 set 的字段编号指示月份中的日期
4. HOUR_OF_DAY：get 和 set 的字段编号指示一天中的小时数
5. MINUTE：get 和 set 的字段编号表示小时内的分钟
6. SECOND：get 和 set 的字段编号表示分钟内的秒数
7. MILLISECOND：get 和 set 的字段编号表示秒内的毫秒数
8. WEEK_OF_MONTH：get 和 set 的字段编号表示当月的周数
9. WEEK_OF_YEAR：get 和 set 的字段编号表示年的周数
10. DAY_OF_WEEK：get 和 set 的字段编号表示星期几

### 静态方法

1. static Calendar getInstance()：使用默认时区和locale获取日历
2. static Calendar getInstance(Locale aLocale)：获取使用默认时区和指定locale的日历
3. static Calendar getInstance(TimeZone zone)：获取使用指定时区和默认locale的日历
4. static Calendar getInstance(TimeZone zone, Locale aLocale)：获取具有指定时区和locale的日历

```java
Calendar calendar = Calendar.getInstance(); // 使用默认时区和 locale
System.out.println(calendar.getTimeZone().getID()); // 例如 Asia/Shanghai
```

### 判断方法

1. int compareTo(Calendar anotherCalendar)：比较两个日历对象的大小，返回一个整数，如果当前日历对象早于 anotherCalendar，则返回一个负数；如果当前日历对象晚于 anotherCalendar，则返回一个正数；如果两个日历对象相等，则返回 0
2. boolean after(Object when)：返回此 Calendar 是否表示指定 Object 表示的时间之后的时间。
3. boolean before(Object when)： 返回此 Calendar 是否表示指定 Object 表示的时间之前的时间。
4. boolean equals(Object obj)： 将此 Calendar 与指定的 Object 进行比较。

```java
Calendar c1 = Calendar.getInstance();
Calendar c2 = Calendar.getInstance();
c2.add(Calendar.DAY_OF_MONTH, 1);
System.out.println(c1.before(c2));        // true
System.out.println(c2.after(c1));         // true
System.out.println(c1.compareTo(c2) < 0); // true
```

### 获取日历对象相关信息

1. int get(int field)：返回给定日历字段的值。
2. String getCalendarType()：返回此 Calendar 的日历类型
3. int getFirstDayOfWeek()：获取一周的第一天是什么；例如，SUNDAY 在美国，MONDAY 在法国
4. Date getTime()：返回表示此 Calendar 的时间值的Date对象
5. long getTimeInMillis()：以毫秒为单位返回此日历的时间
6. boolean isSet(int field)：确定给定的日历字段是否设置了值，包括值已由 get 方法调用触发的内部字段计算设置的情况
7. TimeZone getTimeZone()：获取时区
8. String getDisplayName(int field, int style, Locale locale)：返回给定 style 和 locale 中日历 field 值的字符串表示形式。
9. Map\<String,Integer> getDisplayNames(int field, int style, Locale locale)：返回一个 Map，其中包含给定 style 和 locale 中日历 field 的所有名称及其对应的字段值
10. int getActualMaximum(int field)：返回给定字段可能的最大值，例如某个月的天数
11. int getActualMinimum(int field)：返回给定字段可能的最小值

```java
Calendar calendar = Calendar.getInstance();
calendar.set(2024, Calendar.JANUARY, 1, 12, 30, 45);
System.out.println(calendar.getTime()); // 取决于默认时区，例如 Mon Jan 01 12:30:45 CST 2024

System.out.println(calendar.get(Calendar.YEAR));  // 2024
System.out.println(calendar.get(Calendar.MONTH) + 1); // 1，MONTH 从 0 开始
System.out.println(calendar.get(Calendar.DAY_OF_MONTH)); // 1
System.out.println(calendar.getActualMaximum(Calendar.DAY_OF_MONTH)); // 31
System.out.println(calendar.getTimeInMillis());
```

### 设置日历对象相关信息

1. void set(int field, int value)：将给定的日历字段设置为给定的值
2. final void set(int year, int month, int date)：设置日历字段 YEAR 、 MONTH 和 DAY_OF_MONTH 的值
3. final void set(int year, int month, int date, int hourOfDay, int minute)：设置日历字段 YEAR、MONTH、DAY_OF_MONTH、HOUR_OF_DAY 和 MINUTE 的值
4. final void set(int year, int month, int date, int hourOfDay, int minute, int second)：设置字段 YEAR、MONTH、DAY_OF_MONTH、HOUR_OF_DAY、MINUTE 和 SECOND 的值。
5. void setFirstDayOfWeek(int value)：设置一周的第一天是什么；例如，SUNDAY 在美国，MONDAY 在法国
6. void setTime(Date date)：使用给定的 Date 设置此 Calendar 的时间
7. void setTimeInMillis(long millis)：用给定的 long 毫秒值设置此 Calendar 的当前时间
8. void clear()：清除所有日历字段的值
9. abstract void add(int field, int amount)：根据日历的规则向给定的日历字段添加或减去指定的时间量。

```java
Calendar calendar = Calendar.getInstance();
calendar.set(2024, Calendar.JANUARY, 1, 12, 30, 45);
System.out.println(calendar.get(Calendar.DAY_OF_MONTH)); // 1

calendar.add(Calendar.DAY_OF_MONTH, 10); // 向后推 10 天
System.out.println(calendar.get(Calendar.DAY_OF_MONTH)); // 11

calendar.setTimeInMillis(0L); // 设置为 1970-01-01 00:00:00 GMT
System.out.println(calendar.getTimeInMillis()); // 0
```

## LocalDate类

LocalDate 是一个不可变且线程安全的日期时间对象，表示日期，通常被视为年月日。还可以访问其他日期字段，例如一年中的某一天、星期几和一年中的一周，没有偏移量或时区等附加信息，它不能代表时间线上的一个瞬间

> 说明：LocalDate 是不可变类，所有修改操作（plus、minus、with 等）都会返回新的对象，原对象保持不变

### 静态变量

1. static final LocalDate EPOCH：纪元年 LocalDate，'1970-01-01'。
2. static final LocalDate MAX：最大支持 LocalDate，'+999999999-12-31'。
3. static final LocalDate MIN：支持的最小值 LocalDate，'-999999999-01-01'

### 静态方法

1. static LocalDate now()：从默认时区的系统时钟获取当前日期。
2. static LocalDate now(Clock clock)：从指定时钟获取当前日期。
3. static LocalDate now(ZoneId zone)：从指定时区的系统时钟获取当前日期
4. static LocalDate of(int year, int month, int dayOfMonth)：从年、月和日中获取 LocalDate 的实例。
5. static LocalDate of(int year, Month month, int dayOfMonth)：从年、月和日中获取 LocalDate 的实例
6. static LocalDate ofYearDay(int year, int dayOfYear)：根据年份和一年中的第几天获取 LocalDate
7. static LocalDate ofEpochDay(long epochDay)：根据 Epoch Day（自 1970-01-01 起的天数）获取 LocalDate
8. static LocalDate parse(CharSequence text)：从 2007-12-03 等文本字符串中获取 LocalDate 的实例
9. static LocalDate parse(CharSequence text, DateTimeFormatter formatter)：使用指定格式化程序解析文本获取 LocalDate

```java
System.out.println(LocalDate.of(2024, 1, 1));      // 2024-01-01
System.out.println(LocalDate.ofYearDay(2024, 32)); // 2024-02-01，2024 年第 32 天
System.out.println(LocalDate.ofEpochDay(19723));   // 2024-01-01
System.out.println(LocalDate.now());               // 当前日期，例如 2024-01-01

System.out.println(LocalDate.parse("2024-01-01")); // 2024-01-01
System.out.println(LocalDate.parse("2024/01/01",
        DateTimeFormatter.ofPattern("yyyy/MM/dd"))); // 2024-01-01
```

### 实例方法

1. LocalDateTime atTime(int hour, int minute)：将此日期与时间结合起来创建一个 LocalDateTime 。
2. LocalDateTime atTime(int hour, int minute, int second)：将此日期与时间结合起来创建一个 LocalDateTime
3. LocalDateTime atTime(LocalTime time)：将此日期与时间结合起来创建一个 LocalDateTime
4. LocalDateTime atStartOfDay()：将此日期与当天午夜（00:00）结合创建一个 LocalDateTime
5. boolean isLeapYear()：根据 ISO proleptic 日历系统规则，检查年份是否为闰年
6. Period until(ChronoLocalDate endDateExclusive)：计算此日期和另一个日期之间的时间为 Period
7. long until(Temporal endExclusive, TemporalUnit unit)：按指定单位计算到另一个日期的间隔
8. long toEpochDay()：将此日期转换为 Epoch Day（自 1970-01-01 起的天数）
9. String format(DateTimeFormatter formatter)：使用指定的格式化程序格式化此日期

```java
LocalDate date = LocalDate.of(2024, 1, 1);
System.out.println(date.isLeapYear());   // true
System.out.println(date.atStartOfDay()); // 2024-01-01T00:00
System.out.println(date.atTime(12, 30)); // 2024-01-01T12:30
System.out.println(date.toEpochDay());   // 19723

System.out.println(date.until(LocalDate.of(2024, 3, 1)).getMonths()); // 2
System.out.println(date.format(DateTimeFormatter.ofPattern("yyyy年MM月dd日"))); // 2024年01月01日
```

### 查询方法

1. int get(TemporalField field)：从此日期获取指定字段的值
2. int getYear()：获取年份字段
3. DayOfWeek getDayOfWeek()：获取星期字段，它是一个枚举 DayOfWeek
4. Month getMonth()：使用 Month 枚举获取月份字段
5. int getMonthValue()：获取从1到12的月份字段
6. int getDayOfMonth()：获取日期字段
7. int getDayOfYear()：获取一年中的第几天
8. int lengthOfMonth()：返回该月有多少天
9. int lengthOfYear()：返回该年有多少天

```java
LocalDate date = LocalDate.of(2024, 1, 1);
System.out.println(date.getYear());       // 2024
System.out.println(date.getMonth());      // JANUARY
System.out.println(date.getMonthValue()); // 1
System.out.println(date.getDayOfMonth()); // 1
System.out.println(date.getDayOfYear());  // 1
System.out.println(date.getDayOfWeek());  // MONDAY
System.out.println(date.lengthOfMonth()); // 31
System.out.println(date.lengthOfYear());  // 366，2024 是闰年
```

### 操作方法

1. LocalDate minus(long amountToSubtract, TemporalUnit unit)：返回此日期的副本，并减去指定单位的时间量
2. LocalDate minus(TemporalAmount amountToSubtract)：返回此日期的副本，并减去指定的时间量
3. LocalDate minusDays(long daysToSubtract)：返回此 LocalDate 的副本，并减去指定的天数
4. LocalDate minusMonths(long monthsToSubtract)：返回此 LocalDate 的副本，并减去指定的月数
5. LocalDate minusWeeks(long weeksToSubtract)：返回此 LocalDate 的副本，并减去指定的周数
6. LocalDate minusYears(long yearsToSubtract)：返回此 LocalDate 的副本，并减去指定的年数
7. LocalDate plus(long amountToAdd, TemporalUnit unit)：返回添加了指定数量的此日期的副本
8. LocalDate plus(TemporalAmount amountToAdd)：返回添加了指定数量的此日期的副本
9. LocalDate plusDays(long daysToAdd)：返回此 LocalDate 的副本，并添加了指定的天数
10. LocalDate plusMonths(long monthsToAdd)：返回此 LocalDate 的副本，并添加了指定的月数
11. LocalDate plusWeeks(long weeksToAdd)：返回此 LocalDate 的副本，并添加了指定的周数
12. LocalDate plusYears(long yearsToAdd)：返回此 LocalDate 的副本，并添加了指定的年数
13. LocalDate withYear(int year)：返回此日期指定年份的副本
14. LocalDate withMonth(int month)：返回此日期指定月份的副本
15. LocalDate withDayOfMonth(int dayOfMonth)：返回此日期指定日期的副本

```java
LocalDate date = LocalDate.of(2024, 1, 1); // 以下操作均返回新对象，原对象不变
System.out.println(date.plusDays(10));       // 2024-01-11
System.out.println(date.plusMonths(1));      // 2024-02-01
System.out.println(date.plusYears(1));       // 2025-01-01
System.out.println(date.minusDays(1));       // 2023-12-31
System.out.println(date.withDayOfMonth(15)); // 2024-01-15
System.out.println(date.withYear(2025));     // 2025-01-01
System.out.println(date);                    // 2024-01-01，原对象未改变
```

### 比较方法

1. int compareTo(ChronoLocalDate other)：将此日期与另一个日期进行比较
2. boolean equals(Object obj)：检查此日期是否等于另一个日期
3. boolean isAfter(ChronoLocalDate other)：检查此日期是否在指定日期之后。
4. boolean isBefore(ChronoLocalDate other)：检查此日期是否早于指定日期。
5. boolean isEqual(ChronoLocalDate other)：检查此日期是否等于指定日期

```java
LocalDate date = LocalDate.of(2024, 1, 1);
System.out.println(date.equals(LocalDate.of(2024, 1, 1)));    // true
System.out.println(date.isAfter(LocalDate.of(2023, 12, 31))); // true
System.out.println(date.isBefore(LocalDate.of(2024, 2, 1)));  // true
System.out.println(date.isEqual(LocalDate.of(2024, 1, 1)));   // true
```

## LocalTime

LocalTime 表示不带时区的时间，例如 10:15:30，精确到纳秒；和 LocalDate 一样不可变且线程安全，所有修改操作都会返回新对象

### 静态常量

1. static final LocalTime MIDNIGHT：当天起始时间 00:00
2. static final LocalTime NOON：当天中午时间 12:00
3. static final LocalTime MIN：支持的最小时间，00:00
4. static final LocalTime MAX：支持的最大时间，23:59:59.999999999

### 静态方法

1. static LocalTime now()：从默认时区的系统时钟获取当前时间
2. static LocalTime now(Clock clock)：从指定时钟获取当前时间
3. static LocalTime now(ZoneId zone)：从指定时区的系统时钟获取当前时间
4. static LocalTime of(int hour, int minute)：从时、分获取 LocalTime
5. static LocalTime of(int hour, int minute, int second)：从时、分、秒获取 LocalTime
6. static LocalTime of(int hour, int minute, int second, int nanoOfSecond)：从时、分、秒、纳秒获取 LocalTime
7. static LocalTime ofSecondOfDay(long secondOfDay)：根据一天中的秒数（0~86399）获取 LocalTime
8. static LocalTime ofNanoOfDay(long nanoOfDay)：根据一天中的纳秒数获取 LocalTime
9. static LocalTime parse(CharSequence text)：从 10:15:30 等文本字符串中获取 LocalTime
10. static LocalTime parse(CharSequence text, DateTimeFormatter formatter)：使用指定格式化程序解析文本获取 LocalTime

```java
System.out.println(LocalTime.of(10, 15, 30));              // 10:15:30
System.out.println(LocalTime.of(10, 15, 30, 500_000_000)); // 10:15:30.500
System.out.println(LocalTime.ofSecondOfDay(3661));         // 01:01:01
System.out.println(LocalTime.NOON);                        // 12:00
System.out.println(LocalTime.now());                       // 当前时间，例如 10:15:30.123
System.out.println(LocalTime.parse("10:15:30"));           // 10:15:30
System.out.println(LocalTime.parse("10-15-30",
        DateTimeFormatter.ofPattern("HH-mm-ss")));         // 10:15:30
```

### 查询方法

1. int getHour()：获取小时字段
2. int getMinute()：获取分钟字段
3. int getSecond()：获取秒字段
4. int getNano()：获取纳秒字段
5. int toSecondOfDay()：转换为一天中的秒数
6. long toNanoOfDay()：转换为一天中的纳秒数
7. int get(TemporalField field)：从此时间获取指定字段的值

```java
LocalTime time = LocalTime.of(10, 15, 30, 500_000_000);
System.out.println(time.getHour());       // 10
System.out.println(time.getMinute());     // 15
System.out.println(time.getSecond());     // 30
System.out.println(time.getNano());       // 500000000
System.out.println(time.toSecondOfDay()); // 36930
```

### 操作方法

1. LocalTime plusHours(long hoursToAdd)：返回加上指定小时数的时间副本
2. LocalTime plusMinutes(long minutesToAdd)：返回加上指定分钟数的时间副本
3. LocalTime plusSeconds(long secondsToAdd)：返回加上指定秒数的时间副本
4. LocalTime plusNanos(long nanosToAdd)：返回加上指定纳秒数的时间副本
5. LocalTime minusHours/minusMinutes/minusSeconds/minusNanos(long)：返回减去指定数量的时间副本
6. LocalTime withHour(int)/withMinute/withSecond/withNano：返回指定字段被修改后的时间副本
7. LocalTime truncatedTo(TemporalUnit unit)：将时间截断到指定单位

```java
LocalTime time = LocalTime.of(10, 15, 30); // 不可变，操作返回新对象
System.out.println(time.plusHours(2));                  // 12:15:30
System.out.println(time.plusMinutes(30));               // 10:45:30
System.out.println(time.minusHours(1));                 // 09:15:30
System.out.println(time.withHour(8));                   // 08:15:30
System.out.println(time.truncatedTo(ChronoUnit.HOURS)); // 10:00
System.out.println(time);                               // 10:15:30，原对象未改变
```

### 比较方法

1. int compareTo(LocalTime other)：将此时间与另一个时间进行比较
2. boolean equals(Object obj)：检查此时间是否等于另一个时间
3. boolean isAfter(LocalTime other)：检查此时间是否在指定时间之后
4. boolean isBefore(LocalTime other)：检查此时间是否在指定时间之前

```java
LocalTime t1 = LocalTime.of(10, 0);
LocalTime t2 = LocalTime.of(12, 0);
System.out.println(t1.isBefore(t2));                // true
System.out.println(t2.isAfter(t1));                 // true
System.out.println(t1.compareTo(t2) < 0);           // true
System.out.println(t1.equals(LocalTime.of(10, 0))); // true
```

## LocalDateTime

LocalDateTime 表示不带时区的日期时间，可以看作 LocalDate 与 LocalTime 的组合，同样不可变且线程安全

### 静态常量

1. static final LocalDateTime MIN：支持的最小日期时间，'-999999999-01-01T00:00'
2. static final LocalDateTime MAX：支持的最大日期时间，'+999999999-12-31T23:59:59.999999999'

### 静态方法

1. static LocalDateTime now()：从默认时区的系统时钟获取当前日期时间
2. static LocalDateTime now(Clock clock)：从指定时钟获取当前日期时间
3. static LocalDateTime now(ZoneId zone)：从指定时区的系统时钟获取当前日期时间
4. static LocalDateTime of(int year, int month, int dayOfMonth, int hour, int minute)：从年、月、日、时、分获取
5. static LocalDateTime of(int year, int month, int dayOfMonth, int hour, int minute, int second)：从年、月、日、时、分、秒获取
6. static LocalDateTime of(int year, int month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond)：精确到纳秒的获取方式
7. static LocalDateTime of(LocalDate date, LocalTime time)：由 LocalDate 和 LocalTime 组合获取
8. static LocalDateTime parse(CharSequence text)：从 2007-12-03T10:15:30 等文本字符串中获取
9. static LocalDateTime parse(CharSequence text, DateTimeFormatter formatter)：使用指定格式化程序解析文本获取

```java
System.out.println(LocalDateTime.of(2024, 1, 1, 12, 30, 45)); // 2024-01-01T12:30:45
System.out.println(LocalDateTime.of(LocalDate.of(2024, 1, 1),
        LocalTime.of(12, 30)));                               // 2024-01-01T12:30
System.out.println(LocalDateTime.now());                      // 当前日期时间
System.out.println(LocalDateTime.parse("2024-01-01T12:30:45")); // 2024-01-01T12:30:45
```

### 查询与转换方法

1. LocalDate toLocalDate()：获取日期部分
2. LocalTime toLocalTime()：获取时间部分
3. int getYear() / Month getMonth() / int getMonthValue() / int getDayOfMonth() / int getDayOfYear() / DayOfWeek getDayOfWeek()：获取日期字段
4. int getHour() / int getMinute() / int getSecond() / int getNano()：获取时间字段

```java
LocalDateTime dateTime = LocalDateTime.of(2024, 1, 1, 12, 30, 45);
System.out.println(dateTime.toLocalDate());  // 2024-01-01
System.out.println(dateTime.toLocalTime());  // 12:30:45
System.out.println(dateTime.getYear());      // 2024
System.out.println(dateTime.getMonth());     // JANUARY
System.out.println(dateTime.getDayOfWeek()); // MONDAY
System.out.println(dateTime.getHour());      // 12
System.out.println(dateTime.getMinute());    // 30
```

### 操作方法

1. LocalDateTime plusYears/plusMonths/plusWeeks/plusDays(long)：返回加上指定日期量的副本
2. LocalDateTime plusHours/plusMinutes/plusSeconds/plusNanos(long)：返回加上指定时间量的副本
3. LocalDateTime minusYears/…/minusNanos(long)：返回减去指定量的副本
4. LocalDateTime withYear/withMonth/withDayOfMonth/withHour/withMinute/withSecond(int)：返回指定字段被修改后的副本

```java
LocalDateTime dateTime = LocalDateTime.of(2024, 1, 1, 12, 30, 45);
System.out.println(dateTime.plusDays(1));    // 2024-01-02T12:30:45
System.out.println(dateTime.plusHours(2));   // 2024-01-01T14:30:45
System.out.println(dateTime.minusMonths(1)); // 2023-12-01T12:30:45
System.out.println(dateTime.withYear(2025)); // 2025-01-01T12:30:45
```

### 与时区相关的方法

1. ZonedDateTime atZone(ZoneId zone)：结合时区获取 ZonedDateTime
2. OffsetDateTime atOffset(ZoneOffset offset)：结合偏移量获取 OffsetDateTime

```java
LocalDateTime dateTime = LocalDateTime.of(2024, 1, 1, 12, 30, 45);
System.out.println(dateTime.atZone(ZoneId.of("Asia/Shanghai"))); // 2024-01-01T12:30:45+08:00[Asia/Shanghai]
System.out.println(dateTime.atOffset(ZoneOffset.ofHours(8)));    // 2024-01-01T12:30:45+08:00
```

### 比较方法

1. int compareTo(ChronoLocalDateTime<?> other)：将此日期时间与另一个日期时间进行比较
2. boolean equals(Object obj)：检查此日期时间是否等于另一个
3. boolean isAfter(ChronoLocalDateTime<?> other)：检查此日期时间是否在指定日期时间之后
4. boolean isBefore(ChronoLocalDateTime<?> other)：检查此日期时间是否在指定日期时间之前
5. boolean isEqual(ChronoLocalDateTime<?> other)：检查此日期时间是否等于指定日期时间（忽略类型）

```java
LocalDateTime dt1 = LocalDateTime.of(2024, 1, 1, 12, 0);
LocalDateTime dt2 = LocalDateTime.of(2024, 1, 2, 12, 0);
System.out.println(dt1.isBefore(dt2)); // true
System.out.println(dt2.isAfter(dt1));  // true
System.out.println(dt1.isEqual(LocalDateTime.of(2024, 1, 1, 12, 0))); // true
```

## Instant、Duration 与 Period

1. Instant：表示时间线上的一个瞬时点，以 UTC 为基准，可视为 java.util.Date 的现代替代
2. Duration：表示基于时间的时间量，内部以秒和纳秒存储，常用于计算两个时间点之间的间隔
3. Period：表示基于日期的时间量（年、月、日），常用于计算两个日期之间的间隔

```java
Instant instant = Instant.now();
System.out.println(instant);                     // 例如 2024-01-01T04:30:45.123Z（UTC 时间）
System.out.println(instant.toEpochMilli());      // 当前毫秒时间戳
System.out.println(Instant.ofEpochMilli(1000L)); // 1970-01-01T00:00:01Z
System.out.println(instant.plusSeconds(60));     // 60 秒之后
```

```java
Duration duration = Duration.between(LocalTime.of(8, 0), LocalTime.of(9, 30));
System.out.println(duration.toMinutes()); // 90
System.out.println(duration.toHours());   // 1，向下取整
System.out.println(Duration.ofDays(1).plusHours(2).toHours()); // 26

Period period = Period.between(LocalDate.of(2024, 1, 1), LocalDate.of(2025, 3, 15));
System.out.println(period);             // P1Y2M14D
System.out.println(period.getYears());  // 1
System.out.println(period.getMonths()); // 2
System.out.println(period.getDays());   // 14

// Period 可直接作为参数参与运算
System.out.println(LocalDate.of(2024, 1, 1).plus(Period.ofMonths(1))); // 2024-02-01
```

> 说明：需要按整单位（如整天、整月）计算间隔时，可配合 ChronoUnit，例如 ChronoUnit.DAYS.between(LocalDate.of(2024, 1, 1), LocalDate.of(2024, 2, 1)) 返回 31

## 相关类型

LocalDate、LocalTime、LocalDateTime 的不少方法会用到 Month、DayOfWeek、TemporalUnit、TemporalAmount、TemporalField 等相关类型，这里统一说明

### Month 与 DayOfWeek

Month 是表示月份的枚举，取值 JANUARY(1) ~ DECEMBER(12)：

1. static Month of(int month)：根据 1~12 获取 Month
2. int getValue()：返回月份值，1 表示 1 月
3. int length(boolean leapYear)：返回该月天数，参数表示是否为闰年
4. int minLength() / int maxLength()：返回该月最小 / 最大天数
5. Month plus(long months) / Month minus(long months)：加上 / 减去指定月数
6. int firstDayOfYear(boolean leapYear)：返回该月第一天在一年中的第几天
7. Month firstMonthOfQuarter()：返回所在季度的第一个月
8. static Month from(TemporalAccessor temporal)：从时间对象获取 Month

DayOfWeek 是表示星期的枚举，取值 MONDAY(1) ~ SUNDAY(7)：

1. static DayOfWeek of(int dayOfWeek)：根据 1~7 获取 DayOfWeek（1 表示 MONDAY）
2. int getValue()：返回值，1 表示 MONDAY，7 表示 SUNDAY
3. DayOfWeek plus(long days) / DayOfWeek minus(long days)：加上 / 减去指定天数
4. static DayOfWeek from(TemporalAccessor temporal)：从时间对象获取 DayOfWeek

```java
Month month = Month.of(2);
System.out.println(month);               // FEBRUARY
System.out.println(month.getValue());    // 2
System.out.println(month.length(false)); // 28
System.out.println(month.length(true));  // 29
System.out.println(month.maxLength());   // 29
System.out.println(Month.FEBRUARY.plus(1)); // MARCH

System.out.println(Month.from(LocalDate.of(2024, 1, 1)));     // JANUARY
System.out.println(DayOfWeek.from(LocalDate.of(2024, 1, 1))); // MONDAY

DayOfWeek dow = DayOfWeek.of(1);
System.out.println(dow);            // MONDAY
System.out.println(dow.getValue()); // 1
System.out.println(dow.plus(1));    // TUESDAY
```

### TemporalUnit 与 ChronoUnit

TemporalUnit 表示时间单位，ChronoUnit 是它的标准实现（枚举），常用常量有 DAYS、WEEKS、MONTHS、YEARS、HOURS、MINUTES、SECONDS 等。LocalDate、LocalTime 的 plus(amount, unit)、until(end, unit) 以及 LocalTime.truncatedTo(unit) 都接收 TemporalUnit

1. long between(Temporal start, Temporal end)：计算两个时间点之间该单位的数量
2. Duration getDuration()：返回该单位对应的 Duration
3. boolean isDateBased() / boolean isTimeBased()：是否为基于日期 / 时间的单位

```java
LocalDate d1 = LocalDate.of(2024, 1, 1);
LocalDate d2 = LocalDate.of(2024, 2, 1);
System.out.println(ChronoUnit.DAYS.between(d1, d2));   // 31
System.out.println(ChronoUnit.MONTHS.between(d1, d2)); // 1

System.out.println(d1.plus(1, ChronoUnit.YEARS));    // 2025-01-01
System.out.println(d1.until(d2, ChronoUnit.DAYS));   // 31
System.out.println(ChronoUnit.HOURS.getDuration());  // PT1H
```

### TemporalAmount

TemporalAmount 表示一段“时间量”，Period（年 / 月 / 日）和 Duration（秒 / 纳秒）都实现了它。LocalDate、LocalTime、LocalDateTime 的 plus(TemporalAmount)、minus(TemporalAmount) 都接收 TemporalAmount

1. long get(TemporalUnit unit)：返回指定单位的值
2. List\<TemporalUnit> getUnits()：返回该时间量支持的单位列表
3. Temporal addTo(Temporal temporal) / Temporal subtractFrom(Temporal temporal)：与时间对象相加 / 相减

```java
TemporalAmount amount = Period.ofMonths(1);
System.out.println(LocalDate.of(2024, 1, 1).plus(amount)); // 2024-02-01
System.out.println(amount.get(ChronoUnit.MONTHS));         // 1
System.out.println(amount.getUnits());                     // [Years, Months, Days]

TemporalAmount duration = Duration.ofHours(2);
System.out.println(LocalTime.of(8, 0).plus(duration)); // 10:00
System.out.println(duration.getUnits());               // [Seconds, Nanos]
```

### TemporalField 与 ChronoField

TemporalField 表示日期时间的字段，ChronoField 是它的标准实现（枚举），常用常量有 YEAR、MONTH_OF_YEAR、DAY_OF_MONTH、DAY_OF_WEEK、EPOCH_DAY 等。Temporal.get(TemporalField) / getLong(TemporalField) 接收 TemporalField

```java
LocalDate date = LocalDate.of(2024, 1, 1);
System.out.println(date.get(ChronoField.YEAR));          // 2024
System.out.println(date.get(ChronoField.MONTH_OF_YEAR)); // 1
System.out.println(date.get(ChronoField.DAY_OF_MONTH));  // 1
System.out.println(date.getLong(ChronoField.EPOCH_DAY)); // 19723
```

### ChronoLocalDate

ChronoLocalDate 是不含时区的日期的抽象接口，LocalDate 实现了它。LocalDate 的 compareTo、isAfter、isBefore、isEqual 等方法的参数类型就是 ChronoLocalDate，因此可以直接传入 LocalDate

```java
ChronoLocalDate cld = LocalDate.of(2024, 1, 1);
System.out.println(cld.isLeapYear());            // true
System.out.println(cld.plus(1, ChronoUnit.DAYS)); // 2024-01-02
```

### Clock 与 ZoneId

Clock 提供对当前时刻的访问，便于替换时钟（例如测试时使用固定时间）：

1. static Clock systemDefaultZone() / static Clock systemUTC()：默认时区 / UTC 时钟
2. static Clock fixed(Instant fixedInstant, ZoneId zone)：返回固定时刻的时钟
3. Instant instant()：获取当前时刻
4. long millis()：获取当前毫秒时间戳
5. ZoneId getZone()：获取时钟使用的时区

ZoneId 表示时区：

1. static ZoneId systemDefault()：获取系统默认时区
2. static ZoneId of(String zoneId)：根据时区 ID 获取时区，例如 "Asia/Shanghai"
3. static Set\<String> getAvailableZoneIds()：获取所有可用时区 ID

```java
System.out.println(ZoneId.systemDefault()); // 例如 Asia/Shanghai

Clock clock = Clock.systemUTC();
System.out.println(clock.instant());      // 当前 UTC 时刻
System.out.println(LocalDate.now(clock)); // 按 clock 的时区取日期

// 固定时钟便于测试
Clock fixed = Clock.fixed(Instant.parse("2024-01-01T00:00:00Z"), ZoneId.of("Asia/Shanghai"));
System.out.println(LocalDate.now(fixed)); // 2024-01-01

System.out.println(LocalDate.now(ZoneId.of("America/New_York"))); // 纽约当前日期
```

### TemporalAccessor

TemporalAccessor 是只读的时间对象视图，LocalDate、LocalDateTime、LocalTime、Instant 等都实现了它。DateTimeFormatter.format(TemporalAccessor) 接收它，parse(CharSequence) 也返回它

```java
TemporalAccessor ta = LocalDate.of(2024, 1, 1);
System.out.println(DateTimeFormatter.ISO_LOCAL_DATE.format(ta)); // 2024-01-01

TemporalAccessor parsed = DateTimeFormatter.ofPattern("yyyy-MM-dd").parse("2024-01-01");
System.out.println(LocalDate.from(parsed)); // 2024-01-01
```

## SimpleDateFormat

SimpleDateFormat 是 java.text 包下以locale敏感的方式格式化和解析日期的具体类，用于格式化日期。它允许格式化（日期→文本）、解析（文本→日期）和规范化。它继承自 DateFormat，只适用于 Date 对象

创建sdf对象，SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

1. String format(Date date)：将给定的Date格式化为日期/时间字符串
2. StringBuffer format(Date date, StringBuffer toAppendTo, FieldPosition pos)：将给定的Date格式化为日期/时间字符串并将结果附加到给定的StringBuffer
3. Date parse(String text)：从字符串解析文本以生成一个Date（继承自 DateFormat）
4. Date parse(String text, ParsePosition pos)：从字符串解析文本以生成一个Date
5. void applyPattern(String pattern)：使用指定的模式重新设置此格式化程序
6. void setLenient(boolean lenient)：设置解析是否宽松，默认宽松

> 注意：SimpleDateFormat 不是线程安全的，多个线程共享同一个实例可能得到错误结果；并发场景下应为每个线程创建独立实例，或使用 ThreadLocal，或直接使用线程安全的 DateTimeFormatter

常用模式字母：

| 字母 | 含义 | 示例 |
| --- | --- | --- |
| y | 年 | yyyy → 2024 |
| M | 月 | MM → 01 |
| d | 月中的天 | dd → 01 |
| H | 小时（0~23） | HH → 12 |
| m | 分钟 | mm → 30 |
| s | 秒 | ss → 45 |
| S | 毫秒 | SSS → 123 |
| E | 星期 | E → Mon |
| a | 上午/下午 | a → AM |

```java
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

// 格式化：Date → 文本
System.out.println(sdf.format(new Date())); // 例如 2024-01-01 12:30:45

// 解析：文本 → Date，解析失败会抛出 ParseException
try {
    Date date = sdf.parse("2024-01-01 12:30:45");
    System.out.println(date.getTime());
} catch (ParseException e) {
    e.printStackTrace();
}
```

## DateTimeFormatter

DateTimeFormatter 是 java.time 包下用于格式化和解析日期时间对象的格式化程序，是与 java.time 配合使用的推荐方式。它是不可变且线程安全的，可创建一次后反复使用，也可作为静态常量复用（这与非线程安全的 SimpleDateFormat 不同）

> 说明：创建格式化程序有三种途径——内置常量、模式字符串（ofPattern）、本地化样式（ofLocalized*）；格式化程序还可通过 with* 方法设置 locale、时区、历法、解析风格等

### 内置常量

1. DateTimeFormatter.ISO_LOCAL_DATE：如 2024-01-01
2. DateTimeFormatter.ISO_LOCAL_TIME：如 12:30:45
3. DateTimeFormatter.ISO_LOCAL_DATE_TIME：如 2024-01-01T12:30:45
4. DateTimeFormatter.ISO_INSTANT：如 2024-01-01T04:30:45.123Z
5. DateTimeFormatter.ISO_DATE：如 2024-01-01（带偏移量时会一并输出）
6. DateTimeFormatter.ISO_TIME：如 12:30:45（带偏移量时会一并输出）
7. DateTimeFormatter.ISO_DATE_TIME：如 2024-01-01T12:30:45（带偏移量/时区时会一并输出）
8. DateTimeFormatter.ISO_OFFSET_DATE：如 2024-01-01+08:00
9. DateTimeFormatter.ISO_OFFSET_TIME：如 12:30:45+08:00
10. DateTimeFormatter.ISO_OFFSET_DATE_TIME：如 2024-01-01T12:30:45+08:00
11. DateTimeFormatter.ISO_ZONED_DATE_TIME：如 2024-01-01T12:30:45+08:00\[Asia/Shanghai]
12. DateTimeFormatter.ISO_ORDINAL_DATE：如 2024-001（一年中的第几天）
13. DateTimeFormatter.ISO_WEEK_DATE：如 2024-W01-1（基于周的年月日）
14. DateTimeFormatter.BASIC_ISO_DATE：如 20240101
15. DateTimeFormatter.RFC_1123_DATE_TIME：如 Mon, 1 Jan 2024 12:30:45 GMT

```java
LocalDateTime dateTime = LocalDateTime.of(2024, 1, 1, 12, 30, 45);
System.out.println(DateTimeFormatter.ISO_LOCAL_DATE.format(dateTime));      // 2024-01-01
System.out.println(DateTimeFormatter.ISO_LOCAL_TIME.format(dateTime));      // 12:30:45
System.out.println(DateTimeFormatter.ISO_LOCAL_DATE_TIME.format(dateTime)); // 2024-01-01T12:30:45
System.out.println(DateTimeFormatter.BASIC_ISO_DATE.format(dateTime));      // 20240101
System.out.println(DateTimeFormatter.ISO_ORDINAL_DATE.format(dateTime));    // 2024-001

System.out.println(DateTimeFormatter.ISO_INSTANT.format(Instant.ofEpochMilli(1000L))); // 1970-01-01T00:00:01Z
System.out.println(DateTimeFormatter.RFC_1123_DATE_TIME.format(
        ZonedDateTime.of(2024, 1, 1, 12, 30, 45, 0, ZoneOffset.UTC)));                 // Mon, 1 Jan 2024 12:30:45 GMT
```

### 静态方法（创建格式化程序）

1. static DateTimeFormatter ofPattern(String pattern)：使用指定模式创建，使用默认 FORMAT locale
2. static DateTimeFormatter ofPattern(String pattern, Locale locale)：使用指定模式和 locale 创建
3. static DateTimeFormatter ofLocalizedDate(FormatStyle dateStyle)：使用 locale 的日期样式创建
4. static DateTimeFormatter ofLocalizedTime(FormatStyle timeStyle)：使用 locale 的时间样式创建
5. static DateTimeFormatter ofLocalizedDateTime(FormatStyle dateTimeStyle)：使用 locale 的日期时间样式创建
6. static DateTimeFormatter ofLocalizedDateTime(FormatStyle dateStyle, FormatStyle timeStyle)：日期、时间分别指定样式
7. static DateTimeFormatter ofLocalizedPattern(String requestedTemplate)：根据 locale 模板创建（Java 19 新增）
8. static TemporalQuery\<Period> parsedExcessDays()：查询解析时多出的天数
9. static TemporalQuery\<Boolean> parsedLeapSecond()：查询是否解析到闰秒

其中 FormatStyle 是表示样式的枚举，取值为 FULL、LONG、MEDIUM、SHORT

```java
// 模式字符串
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
System.out.println(formatter.format(LocalDateTime.of(2024, 1, 1, 12, 30, 45))); // 2024-01-01 12:30:45

// 指定 locale，MMM 输出月份简称
DateTimeFormatter en = DateTimeFormatter.ofPattern("d MMM uuuu", Locale.ENGLISH);
System.out.println(en.format(LocalDate.of(2024, 1, 1))); // 1 Jan 2024

// 本地化样式（具体输出随 Locale 与 JDK 内置 CLDR 数据版本可能略有差异）
System.out.println(DateTimeFormatter.ofLocalizedDate(FormatStyle.FULL)
        .withLocale(Locale.ENGLISH).format(LocalDate.of(2024, 1, 1)));  // Monday, January 1, 2024
System.out.println(DateTimeFormatter.ofLocalizedDate(FormatStyle.SHORT)
        .withLocale(Locale.ENGLISH).format(LocalDate.of(2024, 1, 1)));  // 1/1/24
```

### 格式化方法

1. String format(TemporalAccessor temporal)：将日期时间对象格式化为字符串
2. void formatTo(TemporalAccessor temporal, Appendable appendable)：将结果写出到 Appendable（如 StringBuilder）
3. java.text.Format toFormat()：转换为传统的 java.text.Format

```java
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd");

StringBuilder sb = new StringBuilder();
formatter.formatTo(LocalDate.of(2024, 1, 1), sb);
System.out.println(sb); // 2024-01-01

java.text.Format legacy = formatter.toFormat();
System.out.println(legacy.format(LocalDate.of(2024, 1, 1))); // 2024-01-01
```

### 解析方法

1. TemporalAccessor parse(CharSequence text)：完全解析文本，生成一个时间对象
2. TemporalAccessor parse(CharSequence text, ParsePosition position)：从指定位置开始解析
3. \<T> T parse(CharSequence text, TemporalQuery\<T> query)：解析并用指定查询转换结果
4. TemporalAccessor parseBest(CharSequence text, TemporalQuery\<?>... queries)：按顺序尝试查询，返回第一个可成功转换的结果（用于含可选元素的模式）
5. TemporalAccessor parseUnresolved(CharSequence text, ParsePosition position)：只执行解析阶段，返回未解析结果

```java
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

// parse(CharSequence)
TemporalAccessor parsed = formatter.parse("2024-01-01 12:30:45");
System.out.println(LocalDateTime.from(parsed)); // 2024-01-01T12:30:45

// parse(CharSequence, TemporalQuery)
LocalDate date = formatter.parse("2024-01-01 12:30:45", LocalDate::from);
System.out.println(date); // 2024-01-01

// parseBest：模式含可选部分时按顺序尝试
DateTimeFormatter optional = DateTimeFormatter.ofPattern("uuuu-MM-dd['T'HH:mm]");
System.out.println(optional.parseBest("2024-01-01T12:30", LocalDateTime::from, LocalDate::from)); // 2024-01-01T12:30
System.out.println(optional.parseBest("2024-01-01", LocalDateTime::from, LocalDate::from));      // 2024-01-01
```

### 配置方法（返回新副本）

1. DateTimeFormatter withLocale(Locale locale)：设置 locale
2. DateTimeFormatter withZone(ZoneId zone)：设置时区
3. DateTimeFormatter withChronology(Chronology chrono)：设置历法
4. DateTimeFormatter withDecimalStyle(DecimalStyle decimalStyle)：设置十进制符号
5. DateTimeFormatter withResolverStyle(ResolverStyle resolverStyle)：设置解析风格，默认 SMART
6. DateTimeFormatter withResolverFields(TemporalField... resolverFields)：设置解析时保留的字段
7. DateTimeFormatter localizedBy(Locale locale)：结合 locale 的扩展信息（日历、区域、时区等）覆盖当前设置

其中 ResolverStyle 是表示解析风格的枚举，取值为 STRICT、SMART（默认）、LENIENT

```java
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm")
        .withLocale(Locale.US)
        .withZone(ZoneId.of("Asia/Shanghai"));
System.out.println(formatter.getLocale()); // en_US
System.out.println(formatter.getZone());   // Asia/Shanghai
```

> 注意：在 ResolverStyle.STRICT 下，模式中的 y（year-of-era）必须配合纪元（era）字段，否则解析会抛异常，此时应使用 u（proleptic year）。这也是官方示例使用 "uuuu-MM-dd" 的原因

```java
// SMART（默认）：yyyy-MM-dd 可正常解析
System.out.println(LocalDate.parse("2024-01-01",
        DateTimeFormatter.ofPattern("yyyy-MM-dd"))); // 2024-01-01

// STRICT 下 yyyy 会解析失败，需改用 uuuu
System.out.println(LocalDate.parse("2024-01-01",
        DateTimeFormatter.ofPattern("uuuu-MM-dd").withResolverStyle(ResolverStyle.STRICT))); // 2024-01-01
```

### 获取方法

1. Locale getLocale()：获取 locale
2. ZoneId getZone()：获取时区
3. Chronology getChronology()：获取历法
4. DecimalStyle getDecimalStyle()：获取十进制符号
5. ResolverStyle getResolverStyle()：获取解析风格
6. Set\<TemporalField> getResolverFields()：获取解析字段集
