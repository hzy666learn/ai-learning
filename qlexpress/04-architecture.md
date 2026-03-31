# 第四章：原理分析

本章深入剖析 QLExpress 的内部工作机制，帮助你理解"脚本是如何变成结果的"，以便在遇到性能问题或异常时能快速定位原因。

---

## 1. 整体架构

### 1.1 执行流水线

QLExpress 的执行分为 **编译** 和 **执行** 两个阶段：

```
                          编译阶段                              执行阶段
                   ┌─────────────────────┐            ┌─────────────────┐
                   │                     │            │                 │
  脚本文本 ──────► │ 词法分析 → 语法分析 │ ──────────► │   虚拟机执行     │ ──────► 结果
  "a + b * c"      │     → 指令集生成    │  InstructionSet │  (基于栈)       │  7
                   │                     │            │                 │
                   └─────────────────────┘            └─────────────────┘
                           ↑                                   ↑
                      可缓存 (isCache=true)              context 提供变量
```

### 1.2 四大核心组件

```
┌──────────────────────────────────────────────────────────┐
│                    ExpressRunner                          │
│  (入口，管理编译缓存、自定义函数/操作符注册)                │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ ExpressParse  │  │InstructionSet│  │InstructionSet │  │
│  │ (解析器)      │  │ (指令集)      │  │Runner (执行器)│  │
│  │              │  │              │  │               │  │
│  │ 词法分析      │  │ 指令数组      │  │ 基于栈的VM    │  │
│  │ 语法分析      │  │ 操作符信息    │  │ 逐条执行指令  │  │
│  │ AST构建      │  │ 变量信息      │  │ 操作数栈管理  │  │
│  └──────────────┘  └──────────────┘  └───────────────┘  │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │ IExpressContext (上下文)                           │    │
│  │ 维护变量和状态：DefaultContext / 自定义 Spring 上下文 │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

---

## 2. 编译阶段详解

### 2.1 v3.x 编译过程

#### Step 1: 词法分析（Tokenize）

将脚本文本拆分为 `Word[]` 数组。基于 `KeyWordDefine4Java` 中预定义的关键字和操作符进行匹配。

```
输入: "sum = 0; for(i=0; i<10; i++) { sum = sum + i; }"

输出 Word[]:
["sum", "=", "0", ";", "for", "(", "i", "=", "0", ";",
 "i", "<", "10", ";", "i", "++", ")", "{", "sum", "=",
 "sum", "+", "i", ";", "}"]
```

每个 Word 只是原始文本片段，尚不具备语义。

#### Step 2: 语法分析（Parse）

将 `Word[]` 转换为 `List<ExpressNode>`，每个 Word 被赋予语义类型：

```
Word "sum"  → ExpressNode(type=VARIABLE, value="sum")
Word "="    → ExpressNode(type=OPERATOR, value="=")
Word "0"    → ExpressNode(type=CONSTANT, value=0)
Word "for"  → ExpressNode(type=KEYWORD, value="for")
Word "+"    → ExpressNode(type=OPERATOR, value="+")
```

然后基于操作符优先级和结合性，构建 **抽象语法树（AST）**。

#### Step 3: 指令集生成（Compile）

遍历 AST，生成可执行的指令序列 `InstructionSet`：

```
表达式: a + b * c

AST:
      (+)
     /   \
    a     (*)
         /   \
        b     c

生成的指令序列:
1. LoadAttr  "a"      // 将变量 a 的值压栈
2. LoadAttr  "b"      // 将变量 b 的值压栈
3. LoadAttr  "c"      // 将变量 c 的值压栈
4. OP_MUL              // 弹出 b,c 执行乘法，结果压栈
5. OP_ADD              // 弹出 a,(b*c) 执行加法，结果压栈
```

常见的指令类型：

| 指令 | 说明 | 示例 |
|------|------|------|
| `LoadData` | 加载常量 | LoadData 10 |
| `LoadAttr` | 加载变量（从 context 中查找） | LoadAttr "price" |
| `OperatorInstruction` | 执行操作符 | OP_ADD, OP_MUL |
| `JumpInstruction` | 条件跳转（用于 if/for/while） | JumpIfFalse offset |
| `CallFunction` | 调用函数 | CallFunction "abs" |
| `ClearDataStack` | 清除栈数据（语句结束时） | ClearDataStack |
| `ReturnInstruction` | 返回结果 | Return |

### 2.2 v4.x 编译过程（Antlr4）

v4.x 使用 **Antlr4** 替代自研解析器，整体流程变为：

```
脚本文本 ──► Antlr4 Lexer ──► Token流 ──► Antlr4 Parser ──► ParseTree ──► 指令集
```

**Antlr4 的 ALL 算法（Adaptive LL）**：

1. 首次解析某条路径时，Antlr4 会进行**探测**（类似回溯）
2. 探测过的路径自动**缓存为 DFA 状态机**
3. 后续再遇到相同的语法结构，直接查表，**性能逼近手写状态机**
4. QLExpress4 在类初始化时对常见语法路径进行**预热**，保证首次运行性能

```
首次解析:  "a + b * c"  →  探测 → 构建DFA → 解析     耗时: ~500μs
二次解析:  "x + y * z"  →  查DFA表 → 解析            耗时: ~50μs (10x 提升)
```

---

## 3. 执行阶段详解

### 3.1 基于栈的虚拟机

执行器采用**栈式虚拟机**模型，核心数据结构是**操作数栈**：

```
指令序列: LoadAttr "a", LoadAttr "b", LoadAttr "c", OP_MUL, OP_ADD
context: {a=1, b=2, c=3}

执行过程:

Step 1: LoadAttr "a"    栈: [1]
Step 2: LoadAttr "b"    栈: [1, 2]
Step 3: LoadAttr "c"    栈: [1, 2, 3]
Step 4: OP_MUL          弹出 2,3 → 计算 2*3=6 → 压栈    栈: [1, 6]
Step 5: OP_ADD          弹出 1,6 → 计算 1+6=7 → 压栈    栈: [7]

结果: 栈顶元素 7
```

### 3.2 控制流的指令实现

`if/else` 通过条件跳转指令实现：

```
脚本: if (a > 10) { return 'big'; } else { return 'small'; }

指令序列:
0: LoadAttr "a"
1: LoadData 10
2: OP_GT                  // a > 10, 结果压栈 (true/false)
3: JumpIfFalse 7          // 如果 false，跳转到指令 7
4: LoadData "big"
5: Return                 // 返回 "big"
6: Jump 9                 // 跳过 else 分支
7: LoadData "small"       // ← else 分支起点
8: Return                 // 返回 "small"
9: (end)
```

`for` 循环同理，通过 Jump 指令实现循环跳转。

### 3.3 函数调用机制

当脚本调用 `abs(-10)` 时：

```
1. CallFunction 指令被执行
2. 查找注册的函数表，找到 "abs" 对应的 Operator 或 Java 方法
3. 从栈中弹出参数 (-10)
4. 调用对应的 Java 方法 Math.abs(-10)
5. 将返回值 10 压栈
```

自定义 Operator 的 `executeInner(Object[] list)` 中的 `list` 参数，就是从栈中弹出的操作数。

---

## 4. 线程安全机制

### 4.1 ExpressRunner 的线程安全

`ExpressRunner` 是**线程安全的**，原因：

- 编译缓存 `HashMap<String, InstructionSet>` 的读写是同步的
- 自定义操作符/函数注册后不会变化（注册发生在初始化阶段）
- `InstructionSet`（编译产物）是不可变的

因此 `ExpressRunner` 可以作为**单例**全局复用。

### 4.2 Context 的线程安全

`DefaultContext` **不是线程安全的**（本质是 HashMap）。因此：

```java
// ✅ 正确：每次执行创建新的 Context
public Object execute(String script, Map<String, Object> params) {
    DefaultContext<String, Object> context = new DefaultContext<>(params);
    return runner.execute(script, context, null, true, false);
}

// ❌ 错误：多线程共享同一个 Context
private final DefaultContext<String, Object> sharedContext = new DefaultContext<>();
```

### 4.3 v3.x 的 ThreadLocal 机制

v3.x 中，运算过程产生的**临时变量**使用 `ThreadLocal` 存储：

```
Thread-1: 执行 "a + b"  →  ThreadLocal{temp1=a的值, temp2=b的值}
Thread-2: 执行 "x * y"  →  ThreadLocal{temp1=x的值, temp2=y的值}
```

两个线程的临时变量互不干扰，保证了并发安全。

---

## 5. 缓存机制

### 5.1 编译缓存原理

```java
// ExpressRunner 内部维护的缓存
private final Map<String, InstructionSet> expressInstructionSetCache = new HashMap<>();

// execute() 方法中的缓存逻辑（简化）:
public Object execute(String express, IExpressContext context,
                      List<String> errorList, boolean isCache, boolean isTrace) {
    InstructionSet instructionSet;
    if (isCache) {
        // 优先从缓存获取
        instructionSet = expressInstructionSetCache.get(express);
        if (instructionSet == null) {
            // 缓存未命中，编译并缓存
            instructionSet = parseInstructionSet(express);
            expressInstructionSetCache.put(express, instructionSet);
        }
    } else {
        // 不使用缓存，每次都编译
        instructionSet = parseInstructionSet(express);
    }
    // 执行指令集
    return executeInstruction(instructionSet, context, errorList, isTrace);
}
```

### 5.2 缓存 Key 的注意事项

缓存 Key 是**脚本文本本身**。这意味着：

```java
// 以下两次调用会命中同一个缓存（脚本文本相同）
runner.execute("a + b", context1, null, true, false);
runner.execute("a + b", context2, null, true, false);

// 以下两次调用不会命中缓存（文本不同，即使逻辑相同）
runner.execute("a+b", context, null, true, false);
runner.execute("a + b", context, null, true, false);  // 空格不同
```

### 5.3 缓存管理

```java
// 获取指令集（自动缓存）
InstructionSet instructionSet = runner.getInstructionSetFromLocalCache("a + b");

// 清除所有缓存（规则更新后调用）
runner.clearExpressCache();
```

### 5.4 缓存容量

默认的 `HashMap` 缓存**没有容量限制**。正常情况下，一个设计合理的应用，脚本数量应该是有限的，缓存是安全的。

如果脚本是动态生成的（如根据用户输入拼接），可能导致缓存无限增长。此时需要：
- 使用 Guava `LoadingCache` 替代（限制最大条数 + LRU 淘汰）
- 定期调用 `clearExpressCache()` 清理

---

## 6. 性能分析

### 6.1 性能数据（v3.x vs v4.x）

| 场景 | v3.x | v4.x | 提升 |
|------|------|------|------|
| 长脚本编译（无缓存） | ~5ms | ~0.5ms | **~10x** |
| 简单计算（开启缓存） | ~20μs | ~10μs | **~2x** |
| 斐波那契递归 | 较慢 | 快 | 显著 |

### 6.2 v4.x 性能优化原理

**编译链路优化**：
- Antlr4 的 ALL 算法：探测路径自动缓存为 DFA
- 首次运行后，相同语法结构的解析性能逼近手写状态机
- 类初始化时预热常见语法路径

**执行链路优化**：

**(1) 超时检测优化**

```
v3.x: 每条指令执行前都获取系统时间 → System.currentTimeMillis() 调用开销巨大
      [LoadAttr → getTime → checkTimeout] [OP_ADD → getTime → checkTimeout] ...

v4.x: 采样检测，不是每条指令都检查
      [LoadAttr] [OP_ADD] [LoadAttr] ... [第N条指令 → getTime → checkTimeout]
```

**(2) 复合指令集**

```
v3.x: "a + b" 产生的指令:
      LoadAttr, LoadAttr, LoadDataToStack, OperateAdd, StoreResult, ClearStack
      → 6 条指令

v4.x: "a + b" 产生的指令:
      LoadAndAdd(a, b)
      → 1 条复合指令，内部完成加载和计算
```

一条复合指令替代多条简单指令，减少内存分配和指令调度开销。

### 6.3 线上性能实测数据（淘天集团）

| 场景 | QPS | 成功率 | 平均 RT |
|------|-----|--------|---------|
| 商品详情 | 400万/s | 99.9999% | < 40μs |
| 下单渲染 | 36.4万/s | 99.999% | < 100μs |
| 交易创单 | 16.3万/s | - | - |

---

## 7. 宏展开原理

宏（Macro）是编译期的文本替换，不是运行时调用：

```java
runner.addMacro("是否优秀", "计算平均成绩 > 90");
runner.addMacro("计算平均成绩", "(语文 + 数学 + 英语) / 3.0");

// 执行 "是否优秀" 时，编译器会递归展开：
// Step 1: "是否优秀" → "计算平均成绩 > 90"
// Step 2: "计算平均成绩 > 90" → "(语文 + 数学 + 英语) / 3.0 > 90"
// Step 3: 对展开后的完整表达式进行编译
```

因此宏不存在运行时调用开销，展开后等同于直接编写完整表达式。

---

## 8. 错误处理机制

### 8.1 v3.x 错误信息

v3.x 的错误信息相对简单：

```
java.lang.Exception: 有没有找到操作符: abc
```

### 8.2 v4.x 错误信息（Token 级精确定位）

v4.x 的错误提示精确到**行号和列号**，并附带上下文代码片段：

```
[Error SYNTAX_ERROR: mismatched input ' ' expecting ')']
[Near: a+b; (a+b]
            ^^^^^
[Line: 2, Column: 4]
```

可以获取结构化的错误信息：

```java
try {
    runner.check("a + b;\n(a + b");
} catch (QLSyntaxException e) {
    e.getLineNo();     // 2（第几行）
    e.getColNo();      // 4（第几列）
    e.getErrorCode();  // "SYNTAX_ERROR"
    e.getMessage();    // 完整错误信息含代码片段
}
```

---

## 9. 本章小结

| 要点 | 说明 |
|------|------|
| 执行流程 | 脚本 → 词法分析 → 语法分析 → 指令集 → 栈式VM执行 → 结果 |
| 编译优化 | v4.x 使用 Antlr4 ALL 算法 + DFA 缓存，编译快 10x |
| 执行优化 | v4.x 采样超时检测 + 复合指令集，执行快 1x |
| 线程安全 | Runner 线程安全可单例；Context 非线程安全需每次创建 |
| 缓存机制 | 脚本文本为 Key 的 HashMap 缓存，生产环境必须开启 |
| 宏原理 | 编译期文本替换，无运行时开销 |
| 错误定位 | v4.x 支持 Token 级行列精确定位 |
