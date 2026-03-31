# 第一章：QLExpress 框架介绍

## 1. 背景与起源

### 1.1 诞生历程

QLExpress 是阿里巴巴开源的一款**轻量级 Java 嵌入式动态脚本引擎**，其发展历程如下：

- **2010 年**：由阿里玄难（墙辉）根据汇金业务需求开始编写，解决电商业务规则、布尔表达式组合、高精度数学计算、语法分析、脚本二次定制等强需求
- **2011 年**：因良好的扩展性和稳定性，被阿里众多团队采用，升级为 2.0 版本
- **2012 年**：发布到 taocode 作为阿里开源产品之一，受到社区广泛关注和反馈
- **2013 年**：升级到 3.0 版本，内部重构了语法定义和匹配算法，代码逻辑更加清晰
- **2015 年起**：业务规则爆炸性增长，经过 60 多个小版本迭代，在双 11 洪流高峰等极端场景下得到充分验证
- **2023-2026 年**：QLExpress4 全面重写，基于 Antlr4 重构解析引擎，性能和功能大幅提升，最新版本 v4.1.0

### 1.2 定位与设计理念

QLExpress 的核心定位是：**将业务规则从代码中解耦出来，以脚本形式独立存储，运行时动态执行**。

```
传统方式：业务逻辑 = 流程控制代码 + 业务规则（硬编码在 if/else 中）
QLExpress：业务逻辑 = 流程控制代码 + 业务规则（脚本化，可动态加载）
```

这意味着：
- 运营人员修改规则时，不需要开发人员修改代码、打包、发布
- 规则变更从**小时级**降低到**分钟级甚至秒级**
- 同一套引擎可以支撑多种不同的业务规则场景

---

## 2. 版本体系

QLExpress 目前存在两个主要版本分支，面向不同的项目需求：

### 2.1 v3.x（经典版）

**Maven 依赖：**

```xml
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>QLExpress</artifactId>
    <version>3.3.4</version>
</dependency>
```

**核心特点：**
- 基于自研语法解析器
- 核心类：`ExpressRunner`、`DefaultContext`、`Operator`
- 成熟稳定，阿里内部大规模使用多年
- JAR 包仅约 250KB，极度轻量
- 目前处于维护状态（`branch_version_3.x.x` 分支）

**适用场景：**
- 已有 v3.x 项目的维护和迭代
- 对 JDK 兼容性要求高的低版本环境
- 简单规则表达式计算场景

### 2.2 v4.x（最新版）

**Maven 依赖：**

```xml
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>qlexpress4</artifactId>
    <version>4.1.0</version>
</dependency>
```

**核心特点：**
- 基于 Antlr4 重写解析引擎（ALL 算法 + DFA 缓存）
- 核心类：`Express4Runner`、`QLOptions`、`CustomFunction`
- 编译性能提升约 **10 倍**，执行性能提升约 **1 倍**
- 新增：表达式追踪、原生 JSON、Lambda/函数式编程、动态字符串、附件透传
- 友好的报错提示（编译/运行时错误精确到 token 级别）
- 默认安全（脚本默认不允许和应用代码交互）

**适用场景：**
- 新项目优先选择 v4.x
- 需要表达式追踪（归因分析）的场景
- 需要 JSON 数据映射规则的场景
- 性能敏感的高 QPS 场景

### 2.3 版本选择建议

| 维度 | v3.x | v4.x |
|------|------|------|
| 成熟度 | 十年生产验证 | 阿里内部已大规模使用 |
| 性能 | 够用 | 编译快 10x，执行快 1x |
| 功能 | 基础规则能力 | Lambda/JSON/追踪等高级特性 |
| 学习成本 | 低 | 稍高（新 API） |
| JDK 要求 | JDK 6+ | JDK 8+ |
| 状态 | 维护模式 | 活跃开发 |

> **建议**：新项目直接使用 v4.x；存量 v3.x 项目根据需要评估升级。

---

## 3. 典型应用场景

### 3.1 电商优惠券规则配置

**痛点**：大促期间优惠规则频繁调整（如"满300减60"改为"满200减50"），传统方式需要修改代码→打包→发布→重启。

**QLExpress 方案**：
```java
// 规则脚本存储在数据库中，运营人员可通过管理后台修改
String rule = "if (totalAmount >= 200) { return totalAmount - 50; } "
            + "else if (totalAmount >= 100) { return totalAmount - 20; } "
            + "else { return totalAmount; }";

Map<String, Object> context = new HashMap<>();
context.put("totalAmount", 250);
Object finalPrice = runner.execute(rule, context, null, true, false);
// finalPrice = 200
```

规则修改后立即生效，无需重新发版。

### 3.2 风控系统规则判定

**痛点**：风控策略需要根据市场情况实时调整，审核规则复杂多变。

**QLExpress 方案**：
```java
String riskRule =
    "if (deviceType == '模拟器') { return 'REJECT:模拟器登录'; } "
  + "else if (ip != loginIp) { return 'REVIEW:IP地址异常'; } "
  + "else if (applyCount > 5) { return 'REVIEW:申请过于频繁'; } "
  + "else if (behaviorScore < 60) { return 'REJECT:行为评分过低'; } "
  + "else { return 'PASS'; }";

// 不同维度的规则可以独立管理，按需组合
```

### 3.3 流程引擎条件配置

**痛点**：审批流程中的条件判断逻辑复杂，不同类型申请走不同的审批链路。

**QLExpress 方案**：
```java
// 条件表达式保存在流程节点配置中
String condition = "isManager(approverId) || hasPermission(approverId, 'order:approve:all')";
// isManager 和 hasPermission 是注册到引擎中的 Java 方法
```

### 3.4 推荐系统策略配置

```java
String recommendRule =
    "if (isNewUser && tags.contains('运动')) { return '推荐：运动入门课程'; } "
  + "else if (activityScore > 80) { return '推荐：高阶训练计划'; } "
  + "else if (age < 18) { return '推荐：青少年专属内容'; } "
  + "else { return '推荐：通用内容'; }";
```

### 3.5 表单搭建控件关联

在低代码/表单搭建平台中，利用 QLExpress 脚本配置不同控件间的关联关系，例如：选中某个下拉框选项后，联动显示/隐藏其他控件。

### 3.6 广告系统计费规则

广告结算涉及不同计费模式（CPC、CPM、CPA），计费公式随业务变化而频繁调整，通过规则脚本化实现动态配置。

---

## 4. 与其他规则引擎/脚本引擎对比

### 4.1 vs Drools

| 维度 | QLExpress | Drools |
|------|-----------|--------|
| 定位 | 嵌入式脚本引擎 | 独立规则管理平台 |
| 学习成本 | 低（类Java语法） | 高（需学习DRL语法） |
| 包大小 | ~250KB | 数十MB |
| 规则表达 | 脚本式 | 声明式 RETE 网络 |
| 适用场景 | 中小规模规则，嵌入应用 | 大规模复杂规则编排 |
| 运维复杂度 | 低 | 高（需独立部署） |

**选择建议**：规则数量在数百条以内、偏脚本计算型的场景选 QLExpress；需要复杂规则编排、决策表、规则版本管理等重量级功能选 Drools。

### 4.2 vs Groovy

| 维度 | QLExpress | Groovy |
|------|-----------|--------|
| 执行性能 | 相当 | 相当 |
| 安全性 | 默认安全隔离 | 需额外配置沙箱 |
| 内存占用 | 解释执行，不占JVM元空间 | 动态编译，占用元空间 |
| 扩展能力 | 自定义操作符/宏/函数 | 完整语言能力 |
| 风险 | 低（可控） | 高（可执行任意代码） |

**选择建议**：需要安全可控的规则执行选 QLExpress；需要完整编程语言能力（如复杂脚本插件）选 Groovy。

### 4.3 vs Aviator

| 维度 | QLExpress | Aviator |
|------|-----------|---------|
| 语法能力 | 完整控制流(if/for/while/function) | 表达式求值为主 |
| 扩展方式 | 操作符/宏/方法绑定 | 自定义函数 |
| 中文DSL | 支持关键字别名 | 不原生支持 |
| 复杂度 | 中等 | 低 |

**选择建议**：简单表达式计算选 Aviator；需要完整控制流和 DSL 能力选 QLExpress。

### 4.4 vs Easy Rules

| 维度 | QLExpress | Easy Rules |
|------|-----------|------------|
| 规则定义 | 脚本文本 | Java对象/注解/YAML |
| 规则组合 | 脚本内自由组合 | Pipeline/Group编排 |
| 动态性 | 脚本可热更新 | 需重新注册规则对象 |

**选择建议**：需要脚本化动态执行选 QLExpress；喜欢声明式 Java 对象规则定义选 Easy Rules。

---

## 5. 快速体验

### 5.1 Hello World（v3.x）

```java
import com.ql.util.express.DefaultContext;
import com.ql.util.express.ExpressRunner;

public class QuickStart {
    public static void main(String[] args) throws Exception {
        ExpressRunner runner = new ExpressRunner();
        DefaultContext<String, Object> context = new DefaultContext<>();
        context.put("a", 1);
        context.put("b", 2);
        context.put("c", 3);
        Object result = runner.execute("a + b * c", context, null, true, false);
        System.out.println(result); // 输出：7
    }
}
```

### 5.2 Hello World（v4.x）

```java
import com.alibaba.qlexpress4.Express4Runner;
import com.alibaba.qlexpress4.InitOptions;
import com.alibaba.qlexpress4.QLOptions;

public class QuickStartV4 {
    public static void main(String[] args) {
        Express4Runner runner = new Express4Runner(InitOptions.DEFAULT_OPTIONS);
        Map<String, Object> context = new HashMap<>();
        context.put("a", 1);
        context.put("b", 2);
        context.put("c", 3);
        Object result = runner.execute("a + b * c", context, QLOptions.DEFAULT_OPTIONS).getResult();
        System.out.println(result); // 输出：7
    }
}
```

---

## 6. 本章小结

| 要点 | 说明 |
|------|------|
| 定位 | 轻量级 Java 嵌入式动态脚本引擎 |
| 来源 | 阿里巴巴电商业务规则驱动，2012 年开源 |
| 核心价值 | 业务规则与代码解耦，规则可动态加载执行 |
| 版本选择 | 新项目推荐 v4.x，存量项目可继续使用 v3.x |
| 典型场景 | 电商优惠、风控策略、流程条件、推荐策略、广告计费 |
| 技术特色 | 轻量（250KB）、安全、线程安全、高性能、可扩展 |
