# 图书馆管理系统

### 概述
基于Spring + Spring MVC + MyBatis的图书馆管理系统，使用Maven进行包管理。主要功能包括：图书查询、图书管理、图书编辑、读者管理、图书的借阅与归还以及借还日志记录等。

### 环境配置
#### 开发环境：Windows 10，IntelliJ IDEA 2018.3
#### 运行配置
1. 首先安装Mysql5.7，设置用户名为root，密码为123456，并保证其在运行状态，并执行library.sql文件导入数据。
2. 然后再配置Maven到环境变量中，在源代码目录下运行
```sh
# mvn jetty:run
```
3. 使用浏览器访问http://localhost:8080即可进入系统。

### 概念设计
用户分为两类：读者、图书馆管理员。图书馆管理员可以修改读者信息，修改书目信息，查看所有借还日志等；读者仅可以修改个人信息、借阅或归还书籍和查看自己的借还日志。
<img src="./preview/1.png" style="width: 50%"><img src="./preview/2.png" style="width: 50%;float: right">

#### 数据库E-R图
<img src="./preview/3.png">

### 逻辑设计
共有6个表：

#### 1. 图书书目表book_info
| 名           | 类型    | 长度 | 小数点 | NULL | 用途     | 键   |
| :----------- | :------ | ---- | ------ | ---- | -------- | ---- |
| book_id      | bigint  | 20   | 0      | 否   | 图书号   | ✔    |
| name         | varchar | 20   | 0      | 否   | 书名     |      |
| author       | varchar | 15   | 0      | 否   | 作者     |      |
| publish      | varchar | 20   | 0      | 否   | 出版社   |      |
| ISBN         | varchar | 15   | 0      | 否   | 标准书号 |      |
| introduction | text    | 0    | 0      | 是   | 简介     |      |
| language     | varchar | 4    | 0      | 否   | 语言     |      |
| price        | decimal | 10   | 2      | 否   | 价格     |      |
| pub_date     | date    | 0    | 0      | 否   | 出版时间 |      |
| class_id     | int     | 11   | 0      | 是   | 分类号   |      |
| number       | int     | 11   | 0      | 是   | 剩余数量 |      |

#### 2. 数据库管理员表admin
| 名       | 类型    | 长度 | 小数点 | NULL | 用途   | 键   |
| :------- | :------ | ---- | ------ | ---- | ------ | ---- |
| admin_id | bigint  | 20   | 0      | 否   | 账号   | ✔    |
| password | varchar | 15   | 0      | 否   | 密码   |      |
| username | varchar | 15   | 0      | 是   | 用户名 |      |

#### 3. 图书分类表class_info
| 名         | 类型    | 长度 | 小数点 | NULL | 用途   | 键   |
| :--------- | :------ | ---- | ------ | ---- | ------ | ---- |
| class_id   | int     | 11   | 0      | 否   | 类别号 | ✔    |
| class_name | varchar | 15   | 0      | 否   | 类别名 |      |

#### 4. 借阅信息表lend_list
| 名        | 类型   | 长度 | 小数点 | NULL | 用途     | 键   |
| :-------- | :----- | ---- | ------ | ---- | -------- | ---- |
| ser_num   | bigint | 20   | 0      | 否   | 流水号   | ✔    |
| book_id   | bigint | 20   | 0      | 否   | 图书号   |      |
| reader_id | bigint | 20   | 0      | 否   | 读者证号 |      |
| lend_date | date   | 0    | 0      | 是   | 借出日期 |      |
| back_date | date   | 0    | 0      | 是   | 归还日期 |      |

#### 5. 借阅卡信息表reader_card
| 名        | 类型    | 长度 | 小数点 | NULL | 用途     | 键   |
| :-------- | :------ | ---- | ------ | ---- | -------- | ---- |
| reader_id | bigint  | 20   | 0      | 否   | 读者证号 | ✔    |
| password  | varchar | 15   | 0      | 否   | 密码     |      |
| username  | varchar | 15   | 0      | 是   | 用户名   |      |

#### 6. 读者信息表reader_info
| 名        | 类型    | 长度 | 小数点 | NULL | 用途     | 键   |
| :-------- | :------ | ---- | ------ | ---- | -------- | ---- |
| reader_id | bigint  | 20   | 0      | 否   | 读者证号 | ✔    |
| name      | varchar | 10   | 0      | 否   | 姓名     |      |
| sex       | varchar | 2    | 0      | 否   | 性别     |      |
| birth     | date    | 0    | 0      | 否   | 生日     |      |
| address   | varchar | 50   | 0      | 否   | 地址     |      |
| phone     | varchar | 15   | 0      | 否   | 电话     |      |

### 功能展示
#### 1.	首页登陆
管理者账号：123456/123456
读者账号：10000/123456
<img src="./preview/5.png">

#### 2.	管理员系统
用登陆进入
##### 2.1 图书管理
<img src="./preview/6.png">

##### 2.2 图书详情
<img src="./preview/7.png">

##### 2.3 读者管理
<img src="./preview/8.png">

##### 2.4 借还管理
<img src="./preview/9.png">

#### 3.	读者系统
##### 3.1 查看全部图书
<img src="./preview/10.png">

##### 3.2 个人信息查看，可以修个个人信息
<img src="./preview/11.png">

##### 3.3 个人借阅情况查看
<img src="./preview/12.png">

---

### 项目说明（2026-12 整理补充）

#### 来源与许可
本项目为个人学习 / 课程实践作品，维护者为 ranpin，以 [MIT License](./LICENSE) 开源。
仓库地址：https://github.com/ranpin/LibrarySystem

#### 运行提示
- 数据库：MySQL 5.7，导入 `library.sql`（脚本会创建 `library` 库并写入演示数据）。`src/main/resources/db.properties` 中的 `root` 账号与密码只是**本地演示配置**，本机 MySQL 不一致时请改成自己的；若要部署到公网请务必更换。
- 演示账号：管理员、读者账号见上文「功能展示」，均来自 `library.sql` 的种子数据（明文密码，仅用于演示）。
- 启动：`mvn jetty:run`（Jetty 插件版本较旧，建议 JDK 8 + Maven 3）；也可以 `mvn package` 生成 `target/library.war` 后放入 Tomcat 9 部署。
- 访问：http://localhost:8080

#### 整理时所做的改动
1. `LendController.bookLend` 借阅失败分支原先提示「图书借阅成功！」，已改为「图书借阅失败！」。
2. `ReaderCardDao.addReaderCard` 对应的映射是 `<insert>`，原先调用了 `sqlSessionTemplate.update(...)`，已改为 `insert(...)`。
3. 删除 `com.library.controller.WebConfig`：它与 `book-servlet.xml` 重复注册视图解析器和静态资源映射（且缺少 `/WEB-INF/jsp/` 前缀），属于冗余冲突配置。
4. `pom.xml` 中 `maven-war-plugin` 移除写死的 `outputDirectory=/var/lib/tomcat9/webapps` 与错误的 `webappDirectory=src/main/webapp`，`mvn package` 现在输出到默认的 `target/library.war`。
5. 删除 `target/` 编译产物并新增 `.gitignore`；新增 `LICENSE`（MIT）。

#### 已知限制（本次未改动）
- 借书 / 还书各自包含两步 DAO 操作，`LendService` 未加事务，极端情况下可能出现库存数量与借还记录不一致。
- 多个 JSP 直接以 `${...}` 输出内容、未用 `<c:out>` 转义，存在存储型 XSS 风险。
- 依赖版本较早（Spring 4.2.2、jackson-databind 2.9.10.3 等），存在已知漏洞；`library.sql` 未设置外键约束；项目没有单元测试。


