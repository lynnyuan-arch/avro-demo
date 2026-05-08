# avro-demo

Apache Avro 示例项目，演示如何根据 Avro schema 文件动态生成 AVRO 格式的消息。

## 项目简介

本项目展示了 Apache Avro 的几种使用方式：
- 通过 `.avsc` schema 文件直接解析并创建 `GenericRecord`
- 通过 Maven 插件生成特定 Java 类进行序列化/反序列化
- 动态构建嵌套结构的 Avro 消息

## 技术栈

- **Java**: 1.8
- **Apache Avro**: 1.8.2
- **构建工具**: Maven

## 项目结构

```
avro-demo/
├── pom.xml                          # Maven 配置文件
├── users.avro                       # Avro 数据文件示例
├── src/main/
│   ├── avro/                        # Avro schema 定义文件
│   │   ├── user.avsc               # 用户信息 schema
│   │   ├── sensor.avsc             # 传感器数据 schema（嵌套结构）
│   │   └── products.avsc           # 产品信息 schema（数组类型）
│   ├── java/com/inspur/avro/       # Java 源代码
│   │   ├── AvscMain.java           # 直接使用 schema 创建 GenericRecord
│   │   ├── SourceMain.java         # 使用生成的特定类进行序列化/反序列化
│   │   └── SensorAvscMain.java     # 动态构建嵌套结构消息
│   └── resources/
│       └── sensor.avsc             # 资源目录中的 schema 副本
```

## Schema 说明

### 1. user.avsc - 用户信息

定义了一个简单的用户记录，包含：
- `name`: 字符串类型（必填）
- `favorite_number`: 整数或 null
- `favorite_color`: 字符串或 null

### 2. sensor.avsc - 传感器数据

定义了嵌套结构的传感器数据：
- `client`: 客户端标识
- `timestamp`: 时间戳
- `state`: 嵌套记录，包含 `reported` 字段
  - `reported`: 包含 `temperature`（温度）和 `humity`（湿度）

### 3. products.avsc - 产品信息

定义了数组类型的产品列表：
- 产品数组，每个产品包含：
  - `product_seris`: 产品系列
  - `product_name`: 产品名称
  - `prices`: 价格数组（包含型号和价格）

## 示例程序

### AvscMain

演示如何直接解析 `.avsc` 文件并使用 `GenericData.Record` 创建 Avro 记录：

```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.inspur.avro.AvscMain"
```

### SourceMain

演示如何使用 Maven 生成的特定 Java 类进行序列化和反序列化：

```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.inspur.avro.SourceMain"
```

该示例会：
1. 创建 User 对象（三种方式：默认构造、带参构造、Builder 模式）
2. 将用户数据序列化到 `users.avro` 文件
3. 从文件反序列化并打印用户信息

### SensorAvscMain

演示如何动态构建嵌套结构的 Avro 消息：

```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.inspur.avro.SensorAvscMain"
```

## 构建与运行

### 编译项目

```bash
mvn clean compile
```

Maven 会自动执行以下操作：
1. 读取 `src/main/avro/` 目录下的 `.avsc` 文件
2. 生成对应的 Java 类到 `target/generated-sources/avro/`
3. 编译 Java 源代码

### 运行示例

确保先执行 `mvn compile` 生成必要的类文件，然后运行对应的 main 方法。

## Avro 特点

与 Thrift、Protocol Buffers 相比，Avro 的主要特点：

1. **动态类型**: 不需要生成代码（生成代码只是优化选项）
2. **无标签数据**: 因为 schema 已存在，数据中只需较少类型信息
3. **无需手动分配字段 ID**: schema 按字段名称描述，而非字段 ID

## 参考链接

- [Apache Avro 官方文档](https://avro.apache.org/docs/current/)
- [原文博客](https://blog.csdn.net/jollyjumper/article/details/19775635)

## 作者

yuanxiaolong (2018)
