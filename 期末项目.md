# LanChat：局域网多用户即时通讯与文件传输系统

**课程**：Java 程序设计（2026 学年度 第二学期）
**任课教授**：徐東萬 (Dongmahn Seo)
**作者**：`<장텅원>`（学号：23217528）
**项目地址**：`<请填写 GitHub 仓库地址>`
**完成时间**：2026 年 12 月

---

## 摘要

本项目实现了一个基于 Java 的 C/S 架构局域网聊天系统 LanChat。服务器使用 `ServerSocket` 接受连接，以「每连接一个线程 + 固定线程池」的方式并发处理多用户请求，用 H2 数据库（JDBC）持久化账号、房间、聊天记录与离线消息；客户端使用 Swing 构建图形界面，通过一条独立的读线程接收服务器推送，再用 `SwingUtilities.invokeLater` 回到事件分发线程（EDT）刷新界面。

系统支持多聊天室、群聊广播、点对点私聊、离线消息补发、历史记录检索、在线用户列表与分片式文件传输。为验证正确性，编写了 9 项端到端测试（真实 Socket、真实数据库），全部通过；并实现了自动截图工具，用真实协议跑通对话与 3 MB 文件传输后生成报告配图。

**关键词**：Java、Socket、多线程、Swing、JDBC、H2、即时通讯、文件传输

---

## 1. 项目选题理由

### 1.1 为什么选「聊天 + 文件传输」

课程后半段的四章内容彼此独立：Ch13 讲线程、Ch14 讲高级 Swing、Ch15 讲网络、Ch16 讲 JDBC。单独做一个「线程 Demo」或「Swing 计算器」都只能覆盖一章，难以体现综合运用能力。而一个即时通讯系统天然要把这四块拼在一起：

- 服务器必须同时服务多个客户端 → **必须用多线程**（Ch13）；
- 客户端要有输入框、成员列表、消息区、进度条 → **必须用高级 Swing 组件**（Ch14）；
- 消息要在两台机器之间传递 → **必须用 Socket 与自定义协议**（Ch15）；
- 账号、聊天记录、离线消息要能重登后取回 → **必须用 JDBC 持久化**（Ch16）。

也就是说，这个题目不是「为用而用」，而是需求本身逼着我把四章知识连成一条链。

### 1.2 难度定位

按课程说明分为高/中/低三档，本项目选择**高难度档**，理由如下：

1. **自研应用层协议**：不是简单地把字符串直接 `println` 出去，而是设计了「一行一帧、字段转义、列表以 END 帧收尾」的可扩展协议，客户端与服务器共用同一套常量与编解码类。
2. **并发正确性**：在线用户表被多个工作线程读写，必须用 `ConcurrentHashMap`；同一账号重复登录要原子地拦截；心跳巡检线程要能安全地关闭失效连接。
3. **Swing 线程模型**：网络线程绝不能直接改界面组件，必须切回 EDT；文件发送要在后台线程跑，同时把进度刷到 `JTable`。
4. **数据一致性**：离线消息在投递后要标记 `delivered`，避免重复推送；消息入库与广播的顺序要保证「先入库、后广播」，使历史记录与实时消息一致。
5. **可验证性**：写了端到端测试与自动截图工具，结论不是「我觉得能跑」，而是有日志与截图可以复现。

### 1.3 预期目标

| 编号 | 目标 | 达成情况 |
| --- | --- | --- |
| G1 | 多客户端同时在线、互不阻塞 | 达成（线程池 + 每连接线程） |
| G2 | 群聊与私聊、离线消息不丢 | 达成（9 项测试中的 3 项专门验证） |
| G3 | 历史记录可检索 | 达成（关键字 LIKE + 条数上限 + CSV 导出） |
| G4 | 文件可传输且不阻塞聊天 | 达成（独立发送线程 + 48KB 分片） |
| G5 | 断线可被及时发现 | 达成（20s 心跳 / 75s 超时） |

---

## 2. 相关研究

### 2.1 即时通讯系统的常见实现路线

| 方案 | 通信方式 | 优点 | 缺点 | 本项目是否采用 |
| --- | --- | --- | --- | --- |
| 阻塞式 Socket（BIO）+ 每连接一线程 | `ServerSocket` + `Thread` | 代码直观，符合教材 Ch15 | 连接数上升时线程与栈内存开销大 | **采用**（配合线程池与上限保护） |
| NIO / Selector | 单线程多路复用 | 万级连接、内存占用低 | 状态机复杂，课程未讲授，易写出 bug | 未采用，列为改进方向 |
| WebSocket | HTTP 升级后全双工 | 可穿越代理、浏览器可用 | 需引入容器或第三方库 | 未采用（课程要求以 Socket 为主） |
| 消息中间件（Redis/Kafka） | 发布订阅 | 可水平扩展 | 依赖重，偏离课程范围 | 未采用 |

结论：课程场景下「BIO + 线程池」是性价比最高的选择，也是教材 Ch13/Ch15 的直接应用；其扩展性上限在报告第 6 章讨论。

### 2.2 应用层协议的设计取舍

| 方案 | 可读性 | 兼容性 | 解析复杂度 | 结论 |
| --- | --- | --- | --- | --- |
| Java 对象序列化 | 差（二进制） | 仅 Java，版本敏感 | 低 | 不采用 |
| JSON | 好 | 好 | 需引第三方库 | 未采用（保持零依赖目标） |
| 自定义文本行协议 | 好（日志即协议） | 好（任何语言可实现） | 低 | **采用** |
| 定长二进制帧 | 差 | 好 | 中（需处理长度前缀） | 不采用 |

本项目最终采用 `TYPE\targ1\targ2...\n`：字段内的 `\` `\t` `\n` `\r` 在编码时转义，因此**换行符永远是帧边界**，用 `BufferedReader.readLine()` 读取就不会出现粘包；这比手工计算长度前缀更适合课程作业的调试场景（`telnet` 就能手工发帧）。

### 2.3 界面框架与数据库选型

- **Swing vs JavaFX**：课程 Ch14 讲授 Swing，且 Swing 无需额外模块配置（JavaFX 在 JDK 11 之后需单独引入），因此选 Swing。代价是需要自己处理 EDT 线程规则，这恰好是 Ch13 与 Ch14 的结合点。
- **H2 vs MySQL**：H2 是纯 Java 嵌入式数据库，单个 jar 即可运行，支持 `MODE=MySQL` 让 SQL 写法与 MySQL 基本一致；答辩时不需要在助教机器上安装数据库服务。MySQL 需要独立服务进程与账号配置，不利于「一键运行」。因此选 H2，并在 `sql/schema.sql` 中保留标准 DDL，便于将来迁移到 MySQL。

### 2.4 参考的开源项目与资料（仅作调研，未复制代码）

调研阶段浏览过以下公开资料，用于确认「聊天室类项目通常怎么做」以及避免常见坑（如 Swing 跨线程更新、离线消息重复投递）；**没有复制其中任何代码**：

1. Oracle Java Tutorials — *All About Sockets*、*Concurrency*、*How to Use Tables*。
2. H2 Database 官方文档（JDBC URL、`MODE=MySQL`、`DB_CLOSE_DELAY`）。
3. GitHub 上若干 Java 聊天室示例仓库（仅阅读其 README 与目录结构，了解常见功能边界）。

> 若评阅时希望逐条核对，本项目源码中不含任何与上述资料逐字相同的代码段；所有类结构、命名、协议字段均为本项目自行设计。

---

## 3. 程序设计

### 3.1 需求分析

**功能性需求**

| 编号 | 需求 | 验收方式 |
| --- | --- | --- |
| F1 | 注册、登录、退出，口令不得明文存储 | 数据库中只有 `salt:hash`；测试项 ① ② |
| F2 | 同一账号不能重复登录 | 第二次登录收到 `LOGIN_FAIL`；测试项 ③ |
| F3 | 多聊天室、进房/退房、成员列表 | 界面与 `JOINED_OK/MEMBER/JOINED_END`；测试项 ④ |
| F4 | 群聊消息广播给房间内所有人（含发送者回显） | 测试项 ⑤ |
| F5 | 私聊实时送达并回执；对方离线则入库、下次登录补发 | 测试项 ⑥ ⑨ |
| F6 | 历史记录按房间加载、按关键字检索、可导出 | 测试项 ⑦ |
| F7 | 文件传输：确认后发送、进度可见、内容不入库 | 测试项 ⑧；截图 05 |
| F8 | 在线用户列表与人数统计 | 截图 03 |

**非功能性需求**

| 编号 | 需求 | 落地方式 |
| --- | --- | --- |
| N1 | 单连接异常不影响其他用户 | 每连接独立线程 + 异常捕获后仅关闭自身 |
| N2 | 掉线可检测 | 心跳 20s，75s 无响应回收 |
| N3 | 中文不乱码 | 全链路 UTF-8（`-Dfile.encoding`、`InputStreamReader(UTF_8)`、数据库 URL 参数） |
| N4 | 可配置 | `config/server.properties` + 命令行参数 |
| N5 | 可测试 | 独立 `SmokeTest`，不依赖人工点击 |

### 3.2 总体架构

```
┌─────────────────────────── 客户端 A（Swing）───────────────────────────┐
│ LoginDialog ──► MainFrame ──┬─ ChatPanel（JTree 房间 + 消息区 + 输入区）│
│                             ├─ UserPanel（在线用户 JTable）             │
│                             ├─ HistoryPanel（检索 + CSV 导出）          │
│                             └─ TransferPanel（JTable + 进度条）         │
│        ▲  EDT 回调（invokeLater）        │ 业务调用                    │
│        └──────────── ChatClient ────────┘                              │
│   reader 线程（readLine 循环） │ 心跳调度（20s） │ 发送（PrintWriter）    │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ TCP（UTF-8 文本帧：TYPE\t...\n）
┌──────────────────────────────────┴─────────────────────────────────────┐
│ 服务器 ChatServer                                                      │
│  accept 线程 ──► 线程池（默认 64）──► ClientHandler（每连接一个）      │
│       │                                  │ 解析帧 → 业务分发           │
│       │                                  ├─ 广播（房间内/全体）        │
│       │                                  └─ 文件中转（内存分片转发）   │
│  心跳巡检（ScheduledExecutorService，20s）                              │
│  在线表 ConcurrentHashMap<username, ClientHandler>                     │
│  DAO 层：UserDao / RoomDao / MessageDao / OfflineMessageDao            │
│        └──► H2（jdbc:h2:file:./data/lanchat;MODE=MySQL）               │
└────────────────────────────────────────────────────────────────────────┘
```

**分层说明**

| 层 | 包 | 职责 |
| --- | --- | --- |
| 公共层 | `com.lanchat.common` | 协议常量、帧编解码、数据模型（`User`/`Room`/`ChatMessage`）、时间格式化 |
| 服务端 | `com.lanchat.server` | 监听与并发（`ChatServer`）、单连接协议处理（`ClientHandler`）、配置与启动（`ServerConfig`/`ServerMain`）、演示数据（`DemoData`） |
| 持久层 | `com.lanchat.server.dao` | `Database` 连接与建表、四个 DAO、`DataAccessException` |
| 客户端 | `com.lanchat.client.net` | `ChatClient`（连接、读线程、心跳、事件分发）、`ChatClientListener`（回调接口） |
| 界面层 | `com.lanchat.client.ui` | `LoginDialog`/`MainFrame`/`ChatPanel`/`UserPanel`/`HistoryPanel`/`TransferPanel`/`UiTheme` |

分层的原则是：**服务器不认识 Swing，客户端不认识 SQL**。`common` 只依赖 JDK，因此测试工具可以同时引用两端。

### 3.3 通信协议设计

**帧格式**

```
TYPE \t arg1 \t arg2 \t ... \n
```

- `TYPE`：消息名（`LOGIN`、`CHAT`、`FILE_CHUNK`…）。
- 字段内的 `\` → `\\`，`\t` → `\t`，`\n` → `\n`，`\r` → `\r`，因此帧边界恒为换行符。
- 列表类响应以 `*_END` 收尾（`ROOM_LIST_END`、`MEMBER`→`JOINED_END`、`HISTORY_END`、`SEARCH_END`、`USER_LIST_END`），客户端不需要「猜还有没有下一帧」。
- 数值字段解析失败时回落到默认值（`Frame#argInt(index, default)`），保证旧客户端遇到新字段不会崩溃。

**关键消息字段**

| 消息 | 字段顺序 | 备注 |
| --- | --- | --- |
| `LOGIN`（C→S） | username, password | 成功后服务器推送 `LOGIN_OK` + 房间列表 + 在线用户 + 离线消息 |
| `CHAT`（S→C） | **roomId**, sender, nickname, content, color, time | 首字段是房间号，客户端从 `arg(1)` 起取正文 |
| `PRIVATE`（S→C） | sender, nickname, content, color, time | 无房间号，字段偏移与 `CHAT` 不同 |
| `FILE_OFFER`（S→C） | transferId, fromUser, nickname, fileName, size | 接收方 `FILE_ACCEPT` 后才开始发数据 |
| `FILE_CHUNK`（双向） | transferId, seq, base64(data) | 单片 48KB，Base64 后约 64KB |
| `HEARTBEAT` / `PONG` | — | 20s 一次，75s 未响应判定超时 |

### 3.4 线程模型

**服务器**

| 线程 | 数量 | 职责 | 为什么需要 |
| --- | --- | --- | --- |
| `main` | 1 | 启动、初始化数据库、绑定端口 | — |
| `accept-thread` | 1 | `accept()` 循环，把新连接交给线程池 | 阻塞在接受上，不能占用工作线程 |
| `client-worker-N` | 池大小（默认 64） | 每个 `ClientHandler` 一个任务，`readLine` 循环处理该连接的所有帧 | 阻塞读必须独占线程 |
| `heartbeat-scheduler` | 1（调度器内部线程） | 每 20s 巡检在线表，超时则关闭连接 | 定时任务，与业务解耦 |

**客户端**

| 线程 | 职责 |
| --- | --- |
| EDT（Swing） | 所有界面组件的创建与修改 |
| `reader-<host>` | `readLine` 循环，解析帧后调用监听器 |
| `heartbeat-scheduler` | 每 20s 发 `HEARTBEAT` |
| `file-sender-<id>` | 发送文件分片（每个传输任务一个，daemon） |

**线程安全要点**

1. 在线表用 `ConcurrentHashMap<String, ClientHandler>`，注册/注销/查询都不加全局锁。
2. 「重复登录」判定用 `registerOnline()` 的原子返回值（`putIfAbsent` 语义），避免「先查再放」的竞态。
3. 每个 `ClientHandler` 的 `PrintWriter` 只被自身线程与广播线程写，因此写入方法加 `synchronized`，防止两帧交错。
4. 广播时先复制在线集合再遍历，避免遍历过程中集合被修改抛 `ConcurrentModificationException`。
5. 客户端所有界面更新统一走 `SwingUtilities.invokeLater`，网络线程不碰组件。

### 3.5 数据库设计

```
users(username PK, nickname, password_hash, created_at, last_login)
   │ 1
   │
   │ N
messages(id PK, room_id FK→rooms, sender→users, content, color, sent_at)
rooms(id PK, name UNIQUE, owner→users, created_at)
offline_messages(id PK, receiver→users, sender→users, content, created_at, delivered)
```

- 索引：`idx_messages_room_time(room_id, sent_at)`（取最近 N 条）、`idx_messages_content(content)`（关键字检索）、`idx_offline_receiver(receiver, delivered)`（捞未投递）。
- 口令：`password_hash = Base64(salt):Base64(SHA-256(salt + password))`，`MessageDigest.isEqual` 做定长比较。
- 离线投递：登录时查 `delivered = FALSE`，逐条推送后 `UPDATE ... SET delivered = TRUE`，保证不重复。
- 文件内容**不入库**，只统计字节数（`ChatServer.countFile/countBytes`），避免数据库膨胀。

### 3.6 关键流程

**登录**

```
Client            Server(ClientHandler)              DAO/H2
  │ LOGIN(u,p)           │                              │
  ├─────────────────────►│ UserDao.find(u) ─────────────►│
  │                      │ PasswordUtil.verify(p, hash)  │
  │                      │ registerOnline(u, this)?      │  ← 原子判重
  │◄──── LOGIN_FAIL ─────┤ 否：已被其它客户端登录        │
  │◄──── LOGIN_OK ───────┤ 是：更新 last_login           │
  │◄──── ROOM ... END ───┤ 房间列表 + 人数               │
  │◄──── USER ... END ───┤ 在线用户                      │
  │◄──── OFFLINE ... ────┤ 离线私聊（逐条，投递后置位）  │
```

**群聊**

```
发送者 C_CHAT ──► ClientHandler：校验房间/长度 → MessageDao.save（先入库）
                        │
                        ├─► 回显 S_CHAT 给发送者（时间戳以服务器为准）
                        └─► broadcastToRoom（复制在线集合后逐个 send，跳过自己）
```

**私聊与离线**

```
C_PRIVATE ──► 目标在线？ ── 是 ──► S_PRIVATE 给目标 + S_PRIVATE_ACK(delivered=1) 给发送者
                     └──── 否 ──► offline_messages.save + ACK(delivered=0)
目标下次 LOGIN ──► 查未投递 ──► S_OFFLINE × N ──► UPDATE delivered=TRUE
```

**文件传输**

```
发送方                          服务器                      接收方
FILE_OFFER(id,to,name,size) ───► 校验大小/在线 ──► FILE_OFFER ──► 用户确认
FILE_CHUNK(id,seq,b64) ────────► 转发（不入库）──► FILE_CHUNK
FILE_END(id) ──────────────────► 计数 ─────────► FILE_END ──► 拼接落盘 downloads/
（任一方 FILE_CANCEL/REJECT ──► 清理服务器端 transfer 记录并通知对方）
```

### 3.7 异常与安全设计

| 风险 | 措施 |
| --- | --- |
| 口令泄露 | 加盐 SHA-256，不存明文；比较用 `MessageDigest.isEqual` |
| 重复登录（顶号） | 原子 `registerOnline`，失败即断开新连接 |
| 超长内容撑爆内存/库 | 内容、昵称长度服务端校验；`VARCHAR(2000)` 兜底 |
| 恶意大文件 | `MAX_FILE_BYTES = 200MB`，超出直接拒绝 |
| 半包/粘包 | 行协议 + `readLine`，字段转义 |
| 掉线占用资源 | 心跳 + 超时回收 + `finally` 关闭 socket |
| 界面假死 | 网络与文件 IO 全部在后台线程，EDT 只做渲染 |
| SQL 注入 | 全部使用 `PreparedStatement` 参数化 |

---

## 4. 程序实现

### 4.1 代码规模

| 部分 | 文件数 | 说明 |
| --- | --- | --- |
| `common` | 6 | 协议、帧、模型、时间工具 |
| `server`（含 dao/util） | 11 | 并发、协议处理、配置、DAO、口令、日志 |
| `client`（含 net/ui/util） | 13 | 启动、网络、6 个界面类、传输任务 |
| `test` | 2 | 端到端测试、自动截图 |
| **合计** | **32 个 .java** | 约 5800 行（含中文注释与空行） |

### 4.2 关键实现片段

**（1）帧编解码：让换行符永远是帧边界**（`common/Frame.java`）

```java
public String encode() {
    StringBuilder sb = new StringBuilder(type);
    for (String arg : args) {
        sb.append(Protocol.FIELD_SEPARATOR).append(escape(arg));
    }
    return sb.toString();
}

private static String escape(String value) {
    StringBuilder sb = new StringBuilder(value.length() + 8);
    for (int i = 0; i < value.length(); i++) {
        char c = value.charAt(i);
        switch (c) {
            case '\\' -> sb.append("\\\\");
            case '\t' -> sb.append("\\t");
            case '\n' -> sb.append("\\n");
            case '\r' -> sb.append("\\r");
            default -> sb.append(c);
        }
    }
    return sb.toString();
}
```

**（2）每连接一个处理器 + 线程池**（`server/ChatServer.java`）

```java
while (running) {
    Socket socket = serverSocket.accept();
    if (onlineUsers.size() >= config.getMaxClients()) {   // 上限保护，防止被打满
        socket.close();
        continue;
    }
    // 每个连接一个任务，阻塞读独占线程；池大小可配置
    workers.execute(new ClientHandler(this, socket));
}
```

**（3）口令加盐散列**（`server/util/PasswordUtil.java`）

```java
public static String hash(String rawPassword) {
    byte[] salt = new byte[SALT_BYTES];          // 16 字节随机盐
    RANDOM.nextBytes(salt);
    byte[] digest = digest(salt, rawPassword);   // SHA-256(salt + password)
    return Base64.getEncoder().encodeToString(salt) + ":"
            + Base64.getEncoder().encodeToString(digest);
}
```

**（4）文件分片发送（后台线程 + 进度刷新）**（`client/ui/TransferPanel.java`）

```java
Thread sender = new Thread(() -> {
    try (InputStream in = Files.newInputStream(task.getLocalPath())) {
        byte[] buffer = new byte[Protocol.FILE_CHUNK_BYTES];   // 48KB
        int sequence = 0;
        int read;
        while ((read = in.read(buffer)) > 0) {
            byte[] chunk = read == buffer.length ? buffer : Arrays.copyOf(buffer, read);
            client.sendFileChunk(task.getId(), sequence++, chunk);
            task.addTransferred(read);
            refreshRow(task);                                   // 只改模型，EDT 负责重绘
        }
        client.endFile(task.getId());
        task.setStatus(TransferTask.Status.COMPLETED);
        refreshRow(task);
    } catch (IOException ex) {
        task.setStatus(TransferTask.Status.FAILED);
        client.cancelFile(task.getId(), "发送失败：" + ex.getMessage());
    }
}, "file-sender-" + task.getId());
sender.setDaemon(true);
sender.start();
```

**（5）网络回调切回 EDT**（`client/ui/MainFrame.java`）

```java
private void onEdt(Runnable action) {
    if (SwingUtilities.isEventDispatchThread()) {
        action.run();
    } else {
        SwingUtilities.invokeLater(action);   // 网络线程绝不直接碰组件
    }
}
```

### 4.3 开发过程中遇到的主要问题与解决

| # | 现象 | 原因 | 解决 |
| --- | --- | --- | --- |
| 1 | `javac` 报 `illegal character '\ufeff'` | 用 PowerShell `Set-Content` 写出的 `.java` 带 UTF-8 BOM | 统一用 `UTF8Encoding(false)` 重写全部源文件；脚本文件反而保留 BOM（Windows PowerShell 5.1 需要它才能正确识别中文注释） |
| 2 | 启动时中文变乱码 | 控制台默认 GBK，`-Dfile.encoding=UTF-8` 未生效 | 通过 `JAVA_TOOL_OPTIONS` 与 `-Dstdout.encoding=UTF-8` 固定编码；日志文件按 UTF-8 读取 |
| 3 | 脚本报 `Missing closing '}'` | `.ps1` 存为无 BOM 的 UTF-8，Windows PowerShell 5.1 按 ANSI 解码，中文注释被截断 | 给 `.ps1` 加 BOM，脚本即可在 5.1 与 7.x 下运行 |
| 4 | 房间人数一直显示 0、成员列表为空 | 客户端解析 `ROOM` 帧时丢弃了第 4 个字段（人数）；成员列表把「自己」排除后又没算入人数 | `setMemberCount(frame.argInt(3))`；成员列表包含自己（大厅里另显示"房间成员 3 人"） |
| 5 | 落地的聊天消息没有正文，时间戳显示成 `#1976D2` | `S_CHAT` 首字段是 `roomId`，客户端按「无房间号」的偏移解析，整体错位 | 单独为 `S_CHAT` 从 `arg(1)` 起取值；私聊 `S_PRIVATE` 保持原偏移。这个 bug 是自动截图时发现的，也说明"跑起来看一眼"比只看编译通过更重要 |
| 6 | 登录后界面自动登录却不弹窗 | `LoginDialog` 模态 `setVisible(true)` 会阻塞，自动登录的 `invokeLater` 排在阻塞之后 | 把自动登录动作移到 `super.setVisible()` 之前 |
| 7 | 文件传输时输入框被挤成一条线 | 输入区 `JScrollPane` 未设首选大小 | `setPreferredSize(new Dimension(10, 86))` |

### 4.4 测试与工具代码

- `SmokeTest`：在进程内启动服务器（端口 0 由系统分配）+ 三个真实客户端，逐项 `assert`，最后输出统计。
- `DemoCapture`：启动服务器与三个客户端（其中一个为无界面客户端，自动接受文件并把分片拼回磁盘），按脚本跑对话、私聊、检索、3 MB 文件传输，然后对窗口截图，产出 `images/*.png`。

这两个工具都不属于产品运行路径，放在 `src/test/java`，编译产物进 `out/test-classes`，与主程序隔离。

---

## 5. 程序的运行与结果

### 5.1 运行环境

| 项目 | 配置 |
| --- | --- |
| 操作系统 | Windows 11（64 位） |
| JDK | Microsoft Build of OpenJDK 21.0.13 |
| 数据库 | H2 2.2.224（文件模式） |
| 构建 | `javac`（`build.ps1`），无 Maven/Gradle 也可 |
| 运行端口 | 默认 9527（可配置；测试用 0 端口由系统分配） |

### 5.2 编译与启动

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1          # [1/3] 清理  [2/3] 主程序  [3/3] 测试
powershell -ExecutionPolicy Bypass -File run-server.ps1 --seed
powershell -ExecutionPolicy Bypass -File run-client.ps1 --username alice --password 123456
powershell -ExecutionPolicy Bypass -File run-client.ps1 --username bob   --password 123456
```

服务器启动日志：

```
[INFO ] 数据库初始化完成：jdbc:h2:file:.../data/lanchat;DB_CLOSE_DELAY=-1;MODE=MySQL
[INFO ] 已加载 3 个聊天室
[INFO ] 聊天服务器已启动，监听端口 9527，数据库 ...
演示数据已写入：3 个账号（alice / bob / carol，密码均为 123456），5 条示例消息。
```

### 5.3 界面与运行结果

**登录界面**（`images/01-login.png`）：左侧为功能简介，右侧为服务器地址/端口/用户名/密码，支持「注册新账号」页签。

![登录界面](images/01-login.png)

**群聊界面**（`images/02-chat.png`）：左侧 `JTree` 显示「大厅 3 人 / 技术交流 0 人 / 灌水区 0 人」，下方成员列表；右侧为消息区（`JTextPane`，不同发送者不同颜色、时间戳灰色小字）、颜色/字号工具条、发送目标选择（房间或某个用户）、多行输入框；底部状态栏显示连接地址、当前房间、房间在线人数、总在线人数与时钟。

![群聊界面](images/02-chat.png)

**在线用户**（`images/03-users.png`）：`JTable` 展示用户名、昵称、登录时间、状态，支持按用户名过滤、双击发起私聊、复制用户名。

![在线用户](images/03-users.png)

**历史记录**（`images/04-history.png`）：选择房间 + 关键字（空关键字表示取最近记录）+ 条数上限，结果表显示时间/发送者/内容，"共命中 9 条记录"，可导出 CSV。

![历史记录](images/04-history.png)

**文件传输**（`images/05-transfer.png`）：发送给 `carol` 的 `课程报告.pdf`（3.0 MB），进度 100%，状态「已完成」，顶部状态提示「文件「课程报告.pdf」发送完成」。

![文件传输](images/05-transfer.png)

### 5.4 端到端测试结果

运行 `java -cp "out\classes;out\test-classes;lib\h2-2.2.224.jar" com.lanchat.SmokeTest`：

| # | 用例 | 验证点 | 结果 |
| --- | --- | --- | --- |
| 1 | 注册三个账号 | `REGISTER_OK`，重复用户名被拒 | PASS |
| 2 | 登录三个账号 | `LOGIN_OK` 携带昵称，在线表更新 | PASS |
| 3 | 重复登录应被拒绝 | 第二次登录收到「该账号已在其它客户端登录」 | PASS |
| 4 | 加入大厅并收系统消息 | `JOINED_OK` + `MEMBER`×N + `SYSTEM` | PASS |
| 5 | 群聊消息广播 | 同房间其他客户端收到同一条 `CHAT` | PASS |
| 6 | 私聊消息实时送达 | 目标收到 `PRIVATE`，发送者收到 `ACK(delivered=1)` | PASS |
| 7 | 历史记录检索 | `SEARCH_ROW` + `SEARCH_END(count)` 条数与库中一致 | PASS |
| 8 | 文件分片传输 | 100000 字节 → 3 片 → 接收端字节数、内容一致 | PASS |
| 9 | 离线消息补发 | 对方离线时 `ACK(delivered=0)`；重登收到 `OFFLINE`，库中 `delivered=TRUE` | PASS |

```
======================================
  通过 9 项，失败 0 项
======================================
```

原始输出见 `docs/logs/smoke-test.log`（含服务器逐条日志，可核对"谁在什么时候进房、消息入库、文件转发字节数"）。

### 5.5 性能观测（本机回环，非严格基准）

| 指标 | 观测值 | 说明 |
| --- | --- | --- |
| 9 项测试总耗时 | 约 1.1 s | 含三次登录、一次 100KB 传输、一次重连 |
| 3,145,851 字节文件传输 | 请求到完成约 120 ms | 服务器中转，回环网络；即约 25 MB/s 量级 |
| 单条消息往返 | < 5 ms | 回环 |
| 内存占用 | 服务器约 120 MB（含 H2） | `jcmd` 粗测，未做长稳测试 |

> 说明：以上为单机回环数据，仅用于说明"功能可用、无明显卡顿"，不构成吞吐量结论。

---

## 6. 结果分析与讨论

### 6.1 目标达成情况

第 1.3 节的 G1–G5 全部达成：9 项测试覆盖了账号、房间、群聊、私聊、历史、文件、离线七条主链路，界面截图证明 Swing 端在真实运行中正确刷新（房间人数、成员列表、在线人数、进度条）。

### 6.2 设计上的优点

1. **协议与业务解耦**：`Protocol` 常量 + `Frame` 编解码，服务器与客户端不写字符串字面量；新增消息只需加常量与一个 `case`。
2. **列表响应有明确结束帧**：避免了"用超时判断列表结束"这种脆弱写法。
3. **线程边界清晰**：网络、IO、界面各自在合适的线程上，EDT 只做渲染；这使界面在高频消息下仍不卡顿。
4. **可观测**：服务器日志带时间、线程名、级别；测试与截图都可一键复现，报告中的每个数字都能追到日志。
5. **零第三方依赖（除数据库驱动）**：换机器只要 JDK + 一个 jar，答辩现场不需要联网装环境。

### 6.3 不足与原因分析

| 不足 | 原因 | 影响 | 改进方向 |
| --- | --- | --- | --- |
| BIO + 每连接一线程 | 课程范围与实现复杂度 | 连接数到数千时线程栈内存吃紧 | 改 NIO/Selector 或 Netty，或引入虚拟线程（JDK 21 的 `Thread.ofVirtual()`） |
| 文件经服务器中转且全内存分片 | 简化实现，避免 NAT/防火墙问题 | 大文件占用服务器带宽与内存 | P2P 直连、断点续传、落盘临时文件 |
| 明文协议、无 TLS | 局域网课程演示 | 可被嗅探 | `SSLServerSocket` + 自签证书 |
| 历史列表显示账号名而非昵称 | `messages` 表未存昵称 | 改名后历史仍显示账号 | 增加 `nickname` 列或用 `users` 联表查询 |
| 无消息已读/未读、@提醒 | 工期与优先级 | 交互完整度略低 | 增加 `read_at` 与未读计数 |
| 压测不足 | 以功能验证为主 | 无法给出容量结论 | 用多进程客户端做 500/1000 连接压测，记录 P99 延迟与内存曲线 |

### 6.4 收获

1. **线程不是"开个 Thread 就行"**：真正难的是共享状态的可见性与原子性（在线表、判重、广播时的集合遍历）。
2. **Swing 的线程规则必须当成硬约束**：跨线程改组件会偶发界面错乱，且难复现；统一 `invokeLater` 后问题消失。
3. **协议设计决定了调试成本**：文本帧让"抓一段日志就能看懂一次会话"，比二进制帧省下大量排查时间。
4. **"编译通过"≠"功能正确"**：`S_CHAT` 字段错位只有在真实跑起来、看到界面文字时才发现；这也说明自动化截图/端到端测试的价值。

---

## 7. 参考文献

1. Oracle. *Java SE 21 API Specification*. https://docs.oracle.com/en/java/javase/21/docs/api/
2. Cay S. Horstmann. *Core Java, Volume I — Fundamentals*, 12th Edition. Pearson, 2022.
3. Brian Goetz, Tim Peierls, Joshua Bloch, Joseph Bowbeer, David Holmes, Doug Lea. *Java Concurrency in Practice*. Addison-Wesley, 2006.
4. Oracle. *The Java Tutorials: All About Sockets / Concurrency / How to Use Tables*. https://docs.oracle.com/javase/tutorial/
5. H2 Database Engine. *H2 Documentation*（JDBC URL、MODE=MySQL、DB_CLOSE_DELAY）. https://h2database.com/html/main.html
6. 徐東萬. Java 프로그래밍 강의자료：Chapter 13 스레드와 멀티태스킹、Chapter 14 고급 스윙 컴포넌트、Chapter 15 네트워크、Chapter 16 JDBC.（本课程课件）
7. H2 Database Engine 源码与二进制（版本 2.2.224）. https://github.com/h2database/h2database ，MPL 2.0 / EPL 1.0。

---

## 8. 源代码与注释说明

### 8.1 目录与类职责

| 文件 | 职责 |
| --- | --- |
| `common/Protocol.java` | 协议常量、端口、分片大小、超时时间 |
| `common/Frame.java` | 帧编解码（转义/反转义、按 `\t` 切分、带默认值的取值方法） |
| `common/User.java` / `Room.java` / `ChatMessage.java` | 数据模型（不可变字段 + 只读访问器） |
| `common/TimeUtil.java` | 时间格式化（消息时间、时钟、登录时间） |
| `server/ChatServer.java` | 监听、线程池、在线表、房间表、广播、统计、心跳巡检、停止 |
| `server/ClientHandler.java` | 单连接协议处理：注册/登录/房间/聊天/私聊/历史/文件/心跳 |
| `server/ServerConfig.java` / `ServerMain.java` | 配置加载（文件 + 命令行）、启动入口、Swing 控制台 |
| `server/DemoData.java` | `--seed` 演示账号与示例消息 |
| `server/dao/Database.java` | 连接池无关的简单连接工厂 + 建表 + 迁移 |
| `server/dao/UserDao.java` / `RoomDao.java` / `MessageDao.java` / `OfflineMessageDao.java` | 四张表的 CRUD 与查询 |
| `server/dao/DataAccessException.java` | 受检异常包装，明确"这是数据层错误" |
| `server/util/PasswordUtil.java` / `ServerLog.java` | 加盐散列、统一日志格式 |
| `client/ClientMain.java` | 启动参数解析、登录对话框 → 主窗口 |
| `client/net/ChatClient.java` | 连接、读线程、心跳、发送、事件分发 |
| `client/net/ChatClientListener.java` | 界面回调接口（全部 default 空实现） |
| `client/ui/LoginDialog.java` | 登录/注册、自动登录 |
| `client/ui/MainFrame.java` | 主窗口、菜单/工具栏/状态栏、事件汇总、EDT 切换 |
| `client/ui/ChatPanel.java` | 房间树、成员列表、消息区（StyledDocument）、输入区 |
| `client/ui/UserPanel.java` | 在线用户表、过滤、发起私聊 |
| `client/ui/HistoryPanel.java` | 检索条件、结果表、CSV 导出 |
| `client/ui/TransferPanel.java` | 传输表、选择文件、进度、接收确认、取消、打开目录 |
| `client/ui/UiTheme.java` | 配色、字体、按钮与内边距的统一风格 |
| `client/util/TransferTask.java` | 传输任务状态机（方向、状态、进度、输出流） |

### 8.2 注释规范

- 每个类头部写「这个类解决什么问题、为什么这样设计」，而不是重复类名。
- 关键分支写「为什么」而不是「做了什么」（如"复制在线集合再遍历，避免并发修改异常"）。
- 协议字段在 `Protocol` 与 `ClientHandler` 中双向注明顺序，防止两端偏移不一致（本报告 4.3 第 5 条即由此类问题引出）。
- 所有公开方法均有中文 Javadoc 或行内说明；无 TODO 遗留。

### 8.3 原创性说明

除 `lib/h2-2.2.224.jar`（第三方数据库，未修改）外，本项目所有 `.java`、`.ps1`、`.sql`、`.md` 文件均为本人编写。开发过程中使用 AI 编程助手辅助生成初稿、排查编译与编码问题，全部代码经本人逐行阅读、修改并在真实客户端/服务器上运行验证；设计取舍、协议字段、数据库结构与测试用例由本人确定。未复制任何开源项目或他人代码，故不存在未标注引用的情况。

---

## 9. 附录

### 9.1 协议常量总表

| 客户端 → 服务器 | 服务器 → 客户端 |
| --- | --- |
| `REGISTER` `LOGIN` `LOGOUT` `HEARTBEAT` | `REGISTER_OK` `REGISTER_FAIL` `LOGIN_OK` `LOGIN_FAIL` |
| `ROOM_LIST` `USER_LIST` `ROOM_CREATE` `ROOM_JOIN` `ROOM_LEAVE` | `ROOM` `ROOM_LIST_END` `JOINED_OK` `MEMBER` `JOINED_END` `USER` `USER_LIST_END` |
| `CHAT` `PRIVATE` `HISTORY` | `CHAT` `PRIVATE` `PRIVATE_ACK` `OFFLINE` `SYSTEM` |
| `FILE_OFFER` `FILE_ACCEPT` `FILE_REJECT` `FILE_CHUNK` `FILE_END` `FILE_CANCEL` | `HIST_ROW` `HISTORY_END` `SEARCH_ROW` `SEARCH_END` |
| — | `FILE_OFFER` `FILE_ACCEPT` `FILE_REJECT` `FILE_CHUNK` `FILE_END` `FILE_CANCEL` `ERROR` `PONG` |

### 9.2 关键常量

| 常量 | 值 | 作用 |
| --- | --- | --- |
| `DEFAULT_PORT` | 9527 | 默认端口 |
| `FILE_CHUNK_BYTES` | 48 KB | 单片大小（Base64 后约 64 KB） |
| `MAX_FILE_BYTES` | 200 MB | 单文件上限 |
| `HEARTBEAT_INTERVAL_MS` | 20 s | 心跳间隔 |
| `HEARTBEAT_TIMEOUT_MS` | 75 s | 超时判定 |
| `DEFAULT_HISTORY_LIMIT` / `MAX_HISTORY_LIMIT` | 50 / 500 | 历史条数 |

### 9.3 配置项（`config/server.properties`）

```properties
server.port=9527
server.dbPath=data/lanchat
server.workerThreads=64
server.maxClients=64
```

优先级：命令行参数 > 配置文件 > 代码默认值。

### 9.4 复现命令清单

```powershell
# 编译
powershell -ExecutionPolicy Bypass -File build.ps1

# 服务器（写入演示数据）
powershell -ExecutionPolicy Bypass -File run-server.ps1 --seed

# 客户端 × N
powershell -ExecutionPolicy Bypass -File run-client.ps1 --username alice --password 123456

# 端到端测试（9 项）
java -cp "out\classes;out\test-classes;lib\h2-2.2.224.jar" com.lanchat.SmokeTest

# 重新生成报告截图
java -cp "out\classes;out\test-classes;lib\h2-2.2.224.jar" com.lanchat.DemoCapture
```

### 9.5 提交记录说明

本项目按功能分阶段提交（脚手架 → 协议与网络层 → 数据库层 → 服务端业务 → 客户端网络 → 界面 → 测试 → 文档），每个提交都可通过 `git log --stat` 追溯；详细记录见 GitHub 仓库的 Commit 历史。

###
