# 第五章：最佳实践

本章总结 QLExpress 在生产环境中的使用规范、安全策略、性能调优、规则管理架构和版本升级指南。

---

## 1. 编码规范

### 1.1 ExpressRunner 管理

```java
// ✅ 推荐：单例复用，通过 Spring Bean 管理
@Bean
public ExpressRunner expressRunner() {
    ExpressRunner runner = new ExpressRunner(false, false);
    // 在此注册全局操作符、函数、宏
    return runner;
}

// ❌ 避免：每次执行都创建新实例
// 这样做会丢失编译缓存和全局注册信息
public Object execute(String script) {
    ExpressRunner runner = new ExpressRunner();  // 每次 new
    return runner.execute(script, context, null, true, false);
}
```

### 1.2 Context 使用规范

```java
// ✅ 每次执行创建新 Context（线程安全）
public Object executeRule(String script, Map<String, Object> params) {
    DefaultContext<String, Object> context = new DefaultContext<>();
    if (params != null) {
        context.putAll(params);
    }
    return runner.execute(script, context, null, true, false);
}

// ❌ 共享 Context（非线程安全，并发下数据串扰）
private final DefaultContext<String, Object> sharedCtx = new DefaultContext<>();
```

### 1.3 始终开启编译缓存

```java
// execute 方法签名中 isCache 参数始终传 true
runner.execute(script, context, null, true, false);
//                                     ^^^^ isCache=true
```

唯一例外：如果脚本是一次性的（如用户输入的临时测试表达式），可以不缓存以避免内存泄漏。

### 1.4 关闭 Trace 模式

```java
// 生产环境 isTrace 始终传 false
runner.execute(script, context, null, true, false);
//                                           ^^^^^ isTrace=false
// trace 模式会输出编译解析的完整过程，严重影响性能
```

---

## 2. 安全策略

### 2.1 必须设置执行超时

```java
// ✅ 带超时保护（防止死循环脚本拖垮服务）
runner.execute(script, context, null, true, false, 1000);
//                                                  ^^^^ 超时毫秒数

// 推荐不同场景的超时设置：
// - 简单条件判断：100ms
// - 复杂计算规则：500ms
// - 包含外部调用：2000ms
```

### 2.2 安全隔离配置

**v3.x 生产环境必须配置：**

```java
@Bean
public ExpressRunner expressRunner() {
    ExpressRunner runner = new ExpressRunner(false, false);

    // 1. 沙箱模式（推荐）：完全隔离脚本与 Java 的自由交互
    QLExpressRunStrategy.setSandBoxMode(true);

    // 2. 或者使用白名单模式：只允许特定类
    QLExpressRunStrategy.setCompileWhiteCheckerList(Arrays.asList(
        "java.lang.Math",
        "java.lang.String",
        "java.lang.Integer",
        "java.lang.Double",
        "java.math.BigDecimal",
        "java.util.List",
        "java.util.Map"
    ));

    return runner;
}
```

**v4.x：默认安全，无需额外配置。** 如需开放 Java 交互：

```java
// 仅在可信场景下使用
Express4Runner runner = new Express4Runner(
    InitOptions.builder()
        .securityStrategy(QLSecurityStrategy.open())
        .build()
);
```

### 2.3 脚本输入校验

所有来自外部（用户输入/数据库/配置中心）的脚本，执行前必须校验：

```java
public Object safeExecute(String script, Map<String, Object> params) {
    // 1. 语法校验
    try {
        runner.parseInstructionSet(script);
    } catch (Exception e) {
        throw new IllegalArgumentException("脚本语法错误: " + e.getMessage());
    }

    // 2. v4.x 操作符白名单校验
    // Set<String> allowed = Set.of("+", "-", "*", "/", ">", "<", "==", "!=", "&&", "||");
    // runner.check(script, CheckOptions.builder()
    //     .operatorCheckStrategy(OperatorCheckStrategy.whitelist(allowed))
    //     .build());

    // 3. 带超时执行
    DefaultContext<String, Object> context = new DefaultContext<>(params);
    return runner.execute(script, context, null, true, false, 1000);
}
```

---

## 3. 性能调优

### 3.1 性能 Checklist

| 序号 | 检查项 | 说明 |
|------|--------|------|
| 1 | ExpressRunner 单例复用 | 避免重复创建，复用编译缓存 |
| 2 | 开启编译缓存 (isCache=true) | 避免重复编译同一脚本 |
| 3 | 关闭 trace (isTrace=false) | 生产环境不需要调试输出 |
| 4 | 设置合理超时 | 防止死循环拖垮线程池 |
| 5 | 自定义函数用 Java 实现 | 比脚本内 function 定义性能更好 |
| 6 | 避免脚本内创建大量对象 | 减少 GC 压力 |
| 7 | 脚本文本规范化 | 相同逻辑保持相同文本，提高缓存命中率 |

### 3.2 高频规则预编译

对于高 QPS 场景，可以在应用启动时预编译所有规则：

```java
@PostConstruct
public void precompile() {
    for (RuleScript rule : getAllRules()) {
        try {
            // 预编译并缓存
            runner.execute(rule.getScript(),
                new DefaultContext<>(), null, true, false);
        } catch (Exception e) {
            // 预编译失败不影响启动，但需要告警
            log.warn("规则预编译失败: {}", rule.getRuleName(), e);
        }
    }
    log.info("规则预编译完成");
}
```

### 3.3 自定义缓存策略

如果脚本数量可能无限增长，使用 Guava Cache 替代默认 HashMap：

```java
private final LoadingCache<String, InstructionSet> expressCache =
    CacheBuilder.newBuilder()
        .maximumSize(1000)               // 最大缓存 1000 条
        .expireAfterWrite(1, TimeUnit.HOURS) // 1 小时过期
        .build(new CacheLoader<String, InstructionSet>() {
            @Override
            public InstructionSet load(String express) throws Exception {
                return runner.parseInstructionSet(express);
            }
        });
```

---

## 4. 规则管理架构

### 4.1 推荐的规则管理流程

```
                 规则管理后台
                     │
         ┌───────────┼───────────┐
         │           │           │
    ① 编写规则  ② 语法校验  ③ 变量分析
         │           │           │
         └───────────┼───────────┘
                     │
              ④ 保存到数据库
                     │
         ┌───────────┼───────────┐
         │           │           │
    灰度发布     版本管理     审批流程
         │           │           │
         └───────────┼───────────┘
                     │
              ⑤ 推送到应用
              (Nacos/MQ/定时拉取)
                     │
              ⑥ 应用加载并缓存
                     │
              ⑦ 规则执行
                     │
              ⑧ 执行日志记录
```

### 4.2 规则版本管理

```sql
CREATE TABLE t_rule_version (
    id           BIGINT PRIMARY KEY AUTO_INCREMENT,
    rule_name    VARCHAR(100) NOT NULL,
    version      INT NOT NULL,
    script       TEXT NOT NULL,
    change_desc  VARCHAR(500),
    operator     VARCHAR(50) COMMENT '操作人',
    create_time  DATETIME DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY uk_rule_version (rule_name, version)
);
```

每次修改规则时，不是直接 UPDATE，而是 INSERT 一个新版本，保留完整历史，支持快速回滚。

### 4.3 规则执行日志

```sql
CREATE TABLE t_rule_execute_log (
    id           BIGINT PRIMARY KEY AUTO_INCREMENT,
    rule_name    VARCHAR(100),
    input_params JSON COMMENT '输入参数',
    result       VARCHAR(500) COMMENT '执行结果',
    execute_time INT COMMENT '执行耗时(ms)',
    success      TINYINT COMMENT '是否成功',
    error_msg    TEXT COMMENT '错误信息',
    create_time  DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_rule_name (rule_name),
    INDEX idx_create_time (create_time)
);
```

作用：
- 问题排查：某条规则为什么对某个用户返回了错误结果？
- 效果分析：统计各条件的命中比例
- 性能监控：发现执行耗时过长的规则

### 4.4 规则灰度发布

```java
public Object executeRuleWithGray(String ruleName, Map<String, Object> params) {
    // 根据灰度策略决定使用新版还是旧版规则
    String userId = (String) params.get("userId");
    boolean useNewVersion = grayStrategy.shouldUseNewVersion(ruleName, userId);

    String script = useNewVersion
        ? ruleRepository.getLatestScript(ruleName)
        : ruleRepository.getStableScript(ruleName);

    return executeRule(script, params);
}
```

---

## 5. 错误处理策略

### 5.1 分类处理

```java
public Object executeRuleSafely(String ruleName, Map<String, Object> params) {
    try {
        return ruleEngineService.executeRule(ruleName, params);
    } catch (QLCompileException e) {
        // 编译错误：脚本语法不正确
        log.error("[规则编译失败] rule={}, error={}", ruleName, e.getMessage());
        // 通知规则管理员
        alertService.sendAlert("规则编译失败: " + ruleName);
        return getDefaultResult(ruleName);

    } catch (QLTimeoutException e) {
        // 超时：可能存在死循环
        log.error("[规则执行超时] rule={}", ruleName);
        alertService.sendAlert("规则执行超时: " + ruleName);
        return getDefaultResult(ruleName);

    } catch (QLSecurityRiskException e) {
        // 安全风险：脚本调用了禁止的 API
        log.error("[规则安全风险] rule={}, risk={}", ruleName, e.getMessage());
        // 立即禁用该规则
        ruleEngineService.toggleRule(ruleName, false);
        alertService.sendUrgentAlert("规则安全风险，已自动禁用: " + ruleName);
        return getDefaultResult(ruleName);

    } catch (Exception e) {
        // 其他运行时异常
        log.error("[规则执行异常] rule={}", ruleName, e);
        return getDefaultResult(ruleName);
    }
}

/**
 * 降级默认结果
 */
private Object getDefaultResult(String ruleName) {
    // 根据规则类型返回安全的默认值
    // 如折扣规则返回原价，风控规则返回 PASS
    return defaultResultMap.getOrDefault(ruleName, null);
}
```

---

## 6. v3.x 升级 v4.x 指南

### 6.1 核心变更对照

| 维度 | v3.x | v4.x |
|------|------|------|
| Maven artifactId | `QLExpress` | `qlexpress4` |
| 入口类 | `ExpressRunner` | `Express4Runner` |
| 上下文 | `DefaultContext` / `IExpressContext` | `Map<String, Object>` |
| 执行返回值 | `Object` | `QLResult`（通过 `.getResult()` 获取） |
| 自定义函数 | 继承 `Operator` | 实现 `CustomFunction` 接口 |
| 初始化 | 构造函数参数 | `InitOptions` Builder |
| 执行选项 | 方法参数 | `QLOptions` Builder |
| 安全策略 | `QLExpressRunStrategy` | `QLSecurityStrategy` |

### 6.2 代码迁移示例

**v3.x 代码：**

```java
ExpressRunner runner = new ExpressRunner(false, false);
runner.addFunction("myFunc", new MyOperator());
DefaultContext<String, Object> ctx = new DefaultContext<>();
ctx.put("a", 1);
Object result = runner.execute("myFunc(a)", ctx, null, true, false);
```

**v4.x 代码：**

```java
Express4Runner runner = new Express4Runner(InitOptions.DEFAULT_OPTIONS);
runner.addFunction("myFunc", new MyCustomFunction());  // 实现 CustomFunction 接口
Map<String, Object> ctx = new HashMap<>();
ctx.put("a", 1);
Object result = runner.execute("myFunc(a)", ctx, QLOptions.DEFAULT_OPTIONS).getResult();
```

### 6.3 自定义函数迁移

**v3.x Operator：**

```java
public class MyOperator extends Operator {
    @Override
    public Object executeInner(Object[] list) throws Exception {
        return ((Number) list[0]).intValue() * 2;
    }
}
```

**v4.x CustomFunction：**

```java
public class MyCustomFunction implements CustomFunction {
    @Override
    public Object call(QContext qContext, Parameters parameters) throws Throwable {
        int value = ((Number) parameters.get(0)).intValue();
        return value * 2;
    }
}
```

### 6.4 渐进式迁移策略

不建议一次性替换所有代码。推荐分步迁移：

1. **新规则用 v4.x**：新增的规则使用 v4.x 编写和执行
2. **双版本并行**：v3.x 和 v4.x 同时存在，通过配置决定使用哪个版本执行
3. **逐步迁移**：验证 v4.x 稳定后，逐步将存量规则迁移
4. **下线 v3.x**：所有规则迁移完成后，移除 v3.x 依赖

---

## 7. 监控与运维

### 7.1 关键监控指标

| 指标 | 说明 | 告警阈值建议 |
|------|------|-------------|
| 规则执行 RT | 单次执行耗时 | P99 > 100ms |
| 规则执行失败率 | 执行异常比例 | > 1% |
| 编译缓存命中率 | 缓存效率 | < 90% 需排查 |
| 规则加载数量 | 活跃规则总数 | 异常增长需告警 |
| 超时次数 | 触发超时保护次数 | > 0 即需排查 |

### 7.2 Spring Boot Actuator 集成

```java
@Component
public class RuleEngineHealthIndicator implements HealthIndicator {

    @Autowired
    private RuleEngineService ruleEngineService;

    @Override
    public Health health() {
        try {
            // 用简单规则测试引擎是否可用
            Object result = ruleEngineService.executeRule("health_check",
                Collections.singletonMap("value", 1));
            return Health.up()
                .withDetail("ruleCount", ruleEngineService.getAllRules().size())
                .withDetail("testResult", result)
                .build();
        } catch (Exception e) {
            return Health.down()
                .withException(e)
                .build();
        }
    }
}
```

---

## 8. 本章小结

| 类别 | 关键实践 |
|------|----------|
| 编码规范 | Runner 单例、Context 每次新建、缓存开启、Trace 关闭 |
| 安全策略 | 超时保护、沙箱/白名单、脚本校验、安全异常自动禁用 |
| 性能调优 | 预编译、自定义缓存、Java 实现函数、脚本文本规范化 |
| 规则管理 | 数据库存储、版本管理、执行日志、灰度发布 |
| 错误处理 | 分类捕获、降级默认值、告警通知 |
| 版本升级 | 渐进式迁移、双版本并行、核心 API 对照 |
| 监控运维 | RT/失败率/缓存命中率监控、健康检查 |
