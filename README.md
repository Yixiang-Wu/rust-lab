# rust-lab — Rust 学习实验室

> 目标：学到**能读懂、能小改 NautilusTrader 代码**的程度。
> 副目标：和 C++ 对照，深化对"内存/所有权/并发"的理解。

## 章节计划（15 章，3 阶段）

### 阶段 1：Rust 基础（第 1~5 章）

| 章 | 主题 | 练什么 | 对应 NautilusTrader |
|----|------|--------|--------------------|
| 1 | 变量/类型/函数/控制流 | hello + 小函数 | 看懂基本语法 |
| 2 | **所有权（ownership）** | move/copy/clone 实验 | Rust 核心，读代码绕不开 |
| 3 | 借用/引用/生命周期 | `&mut` 实验、编译错误观察 | 理解 `&self`、生命周期 |
| 4 | struct/enum/模式匹配 | 定义订单、撮合结果 enum | 订单、事件都是 struct/enum |
| 5 | 集合（Vec/HashMap/String） | 订单簿数据结构练习 | 撮合引擎的容器 |

### 阶段 2：Rust 进阶（第 6~10 章）

| 章 | 主题 | 练什么 | 对应 NautilusTrader |
|----|------|--------|--------------------|
| 6 | trait + 泛型 | 定义 `Order` trait | 类型抽象 |
| 7 | 错误处理（Result/thiserror） | 自定义错误类型 | 它的 `Error` 定义 |
| 8 | 模块系统（mod/crate/workspace） | 拆多文件 | 它的 workspace 结构 |
| 9 | 闭包 + 迭代器 | 遍历订单流 | 事件处理 |
| 10 | 智能指针（Box/Arc）+ 并发基础 | Arc 共享状态实验 | 跨线程共享 |

### 阶段 3：NautilusTrader 专用（第 11~15 章）

| 章 | 主题 | 练什么 | 对应 NautilusTrader |
|----|------|--------|--------------------|
| 11 | **async/await 基础** | 异步函数实验 | 事件驱动核心 |
| 12 | **tokio 运行时**（task/channel/select） | 消息总线小 demo | 消息传递 |
| 13 | serde 序列化 + chrono | 配置/消息序列化 | 配置和消息 |
| 14 | **读 NautilusTrader 实战**：撮合模块 | 精读 matching 模块 | 直接读仓库 |
| 15 | 小修改实战 | 加小功能 / 修 bug | 你的"修改"目标 |

## 学习资源

| 资源 | 用途 | 位置 |
|------|------|------|
| The Rust Book（官方） | 主教材 | https://doc.rust-lang.org/book/ |
| rustlings | 练习（小练习改错题） | https://github.com/rust-lang/rustlings |
| Rust by Example | 查语法 | https://doc.rust-lang.org/rust-by-example/ |

## 学习方法（每章）

1. 读 The Rust Book 对应章节
2. 写一个练习（放 `notes/` 下，命名 `chXX-主题.md`，含代码 + 理解笔记）
3. 笔记里写"和 C++ 的对照"（Rust 的 X = C++ 的 Y，差别在哪）

## 里程碑

```
✅ 第 14 章 = 能读懂 NautilusTrader 撮合模块 → 开始精读
✅ 第 15 章 = 能给 NautilusTrader 做一个小修改
```

## 进度

- [ ] 第 1 章 变量/类型/函数/控制流
- [ ] 第 2 章 所有权
- [ ] 第 3 章 借用/生命周期
- [ ] 第 4 章 struct/enum/模式匹配
- [ ] 第 5 章 集合
- [ ] 第 6 章 trait/泛型
- [ ] 第 7 章 错误处理
- [ ] 第 8 章 模块系统
- [ ] 第 9 章 闭包/迭代器
- [ ] 第 10 章 智能指针/并发
- [ ] 第 11 章 async/await
- [ ] 第 12 章 tokio
- [ ] 第 13 章 serde/chrono
- [ ] 第 14 章 读 NautilusTrader 撮合模块
- [ ] 第 15 章 小修改实战
