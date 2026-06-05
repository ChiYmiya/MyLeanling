# sql在java中批量执行的方法

[TOC]

## sql有参但语句相同时的批量方法

```java
// 1. 创建PreparedStatement对象
PreparedStatement pstmt = connection.
    prepareStatement("INSERT INTO my_table (col1, col2) VALUES (?, ?)");

// 2. 执行多次SQL语句
pstmt.setString(1, "value1");
pstmt.setString(2, "value2");
pstmt.addBatch();

pstmt.setString(1, "value3");
pstmt.setString(2, "value4");
pstmt.addBatch();

// 3. 提交批处理
pstmt.executeBatch();
```

**注：connection.prepareStatement("sql")如果在for循环里的话。会被重置，进而只执行最后一条。**

## sql有参且语句不同时的方法

```java
// 1. 创建第一个PreparedStatement对象
PreparedStatement pstmt1 = connection.
    prepareStatement("INSERT INTO my_table (col1, col2) VALUES (?, ?)");

pstmt1.setString(1, "value1");
pstmt1.setString(2, "value2");
pstmt1.executeUpdate();

// 2. 创建第二个PreparedStatement对象
PreparedStatement pstmt2 = connection.prepareStatement("UPDATE my_table SET col1 = ? WHERE col2 = ?");

pstmt2.setString(1, "new_value");
pstmt2.setString(2, "value2");
pstmt2.executeUpdate();
```

## sql无参且语句不同时的preparStatement方法（较麻烦不推荐）

```java
// 1. 创建第一个PreparedStatement对象
PreparedStatement pstmt1 = connection.
    prepareStatement("SET @auto_id = 0");

pstmt1.addBatch();

// 2. 创建第二个PreparedStatement对象
PreparedStatement pstmt2 = connection.
    prepareStatement("UPDATE tb_brand SET id = (@auto_id := @auto_id + 1)");

pstmt2.addBatch();

// 3. 创建第三个PreparedStatement对象
PreparedStatement pstmt3 = connection.
    prepareStatement("ALTER TABLE tb_brand AUTO_INCREMENT = 1");

pstmt3.addBatch();

// 4. 执行批处理
pstmt1.executeBatch();
pstmt2.executeBatch();
pstmt3.executeBatch();
```

## sql无参且语句不同的Statement最佳方案

```java
Statement stmt = connection.createStatement();

// 2. 添加要批处理的SQL语句
stmt.addBatch("SET @auto_id = 0");
stmt.addBatch("UPDATE tb_brand SET id = (@auto_id := @auto_id + 1)");
stmt.addBatch("ALTER TABLE tb_brand AUTO_INCREMENT = 1");

// 3. 执行批处理
stmt.executeBatch();
```

**注：在使用Statement后注意关闭流**

