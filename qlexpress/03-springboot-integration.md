# 第三章：与 Spring Boot 2.7 集成

本章以 v3.x 为主、v4.x 为辅，详细讲解如何在 Spring Boot 2.7 项目中集成 QLExpress，构建一套完整的动态规则引擎服务。

---

## 1. 项目依赖配置

### 1.1 v3.x 依赖

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.7.18</version>
</parent>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- QLExpress v3.x -->
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>QLExpress</artifactId>
        <version>3.3.4</version>
    </dependency>
</dependencies>
```

### 1.2 v4.x 依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- QLExpress v4.x -->
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>qlexpress4</artifactId>
        <version>4.1.0</version>
    </dependency>
</dependencies>
```

---

## 2. Spring 上下文桥接（核心集成点）

### 2.1 问题背景

QLExpress 的 `DefaultContext` 只是一个简单的 `HashMap`，脚本只能访问手动 `put` 进去的变量。在 Spring 项目中，我们希望脚本能**直接通过 Bean 名称引用 Spring 容器中的服务**，例如：

```java
// 脚本中直接使用 Spring Bean
"userService.getLevel(userId)"
```

### 2.2 解决方案：自定义 IExpressContext

关键思路是：当 context 中找不到某个变量时，自动从 Spring 的 `ApplicationContext` 中查找同名 Bean。

```java
package com.example.rule.context;

import com.ql.util.express.IExpressContext;
import org.springframework.context.ApplicationContext;

import java.util.HashMap;
import java.util.Map;

/**
 * 桥接 QLExpress 与 Spring 容器的上下文
 * 当脚本引用变量在 context 中找不到时，自动从 Spring 容器查找同名 Bean
 */
public class SpringQLExpressContext extends HashMap<String, Object>
        implements IExpressContext<String, Object> {

    private final ApplicationContext applicationContext;

    /**
     * @param initialVars   初始变量（如请求参数）
     * @param appContext     Spring 应用上下文
     */
    public SpringQLExpressContext(Map<String, Object> initialVars,
                                  ApplicationContext appContext) {
        if (initialVars != null) {
            super.putAll(initialVars);
        }
        this.applicationContext = appContext;
    }

    @Override
    public Object get(Object name) {
        // 1. 优先从显式传入的变量中查找
        Object result = super.get(name);

        // 2. 找不到则尝试从 Spring 容器中获取 Bean
        if (result == null && applicationContext != null) {
            try {
                if (applicationContext.containsBean((String) name)) {
                    result = applicationContext.getBean((String) name);
                    // 缓存到 map 中，避免重复查找
                    super.put((String) name, result);
                }
            } catch (Exception e) {
                // Bean 不存在，返回 null
            }
        }
        return result;
    }
}
```

### 2.3 使用效果

注册上述上下文后，脚本中可以直接使用 Spring Bean：

```java
// 假设 Spring 容器中有一个名为 "userService" 的 Bean
// 脚本可以直接引用：
"userService.isVip(userId) && orderService.getTotalAmount(orderId) > 100"
```

---

## 3. 配置类

### 3.1 ExpressRunner 配置（v3.x）

```java
package com.example.rule.config;

import com.ql.util.express.ExpressRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class QLExpressConfig {

    /**
     * ExpressRunner 是线程安全的，可以作为单例 Bean
     * 编译缓存会在内部 HashMap 中维护，单例有利于缓存复用
     */
    @Bean
    public ExpressRunner expressRunner() {
        // 参数1: isPrecise（是否高精度），参数2: isTrace（是否输出调试信息）
        ExpressRunner runner = new ExpressRunner(false, false);

        // ===== 注册全局自定义操作符和函数 =====

        // 中文别名
        runner.addOperatorWithAlias("如果", "if", null);
        runner.addOperatorWithAlias("则", "then", null);
        runner.addOperatorWithAlias("否则", "else", null);
        runner.addOperatorWithAlias("并且", "&&", null);
        runner.addOperatorWithAlias("或者", "||", null);
        runner.addOperatorWithAlias("大于", ">", null);
        runner.addOperatorWithAlias("小于", "<", null);
        runner.addOperatorWithAlias("等于", "==", null);

        // 全局宏
        // 这些宏在所有规则中都可以使用
        // runner.addMacro("是否VIP", "userLevel == 'VIP'");

        return runner;
    }
}
```

### 3.2 Express4Runner 配置（v4.x）

```java
package com.example.rule.config;

import com.alibaba.qlexpress4.Express4Runner;
import com.alibaba.qlexpress4.InitOptions;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class QLExpress4Config {

    @Bean
    public Express4Runner express4Runner() {
        return new Express4Runner(InitOptions.DEFAULT_OPTIONS);
    }
}
```

---

## 4. 规则引擎核心 Service

### 4.1 规则实体类

```java
package com.example.rule.entity;

import java.time.LocalDateTime;

/**
 * 规则脚本实体（实际项目中对应数据库表）
 */
public class RuleScript {

    private String ruleName;        // 规则名称（唯一标识）
    private String script;          // 规则脚本内容
    private String description;     // 规则描述
    private boolean enabled;        // 是否启用
    private LocalDateTime updateTime;

    // 构造函数
    public RuleScript() {}

    public RuleScript(String ruleName, String script, String description) {
        this.ruleName = ruleName;
        this.script = script;
        this.description = description;
        this.enabled = true;
        this.updateTime = LocalDateTime.now();
    }

    // getter / setter 省略
    public String getRuleName() { return ruleName; }
    public void setRuleName(String ruleName) { this.ruleName = ruleName; }
    public String getScript() { return script; }
    public void setScript(String script) { this.script = script; }
    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }
    public boolean isEnabled() { return enabled; }
    public void setEnabled(boolean enabled) { this.enabled = enabled; }
    public LocalDateTime getUpdateTime() { return updateTime; }
    public void setUpdateTime(LocalDateTime updateTime) { this.updateTime = updateTime; }
}
```

### 4.2 规则引擎 Service（v3.x 完整实现）

```java
package com.example.rule.service;

import com.example.rule.context.SpringQLExpressContext;
import com.example.rule.entity.RuleScript;
import com.ql.util.express.ExpressRunner;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.ApplicationContext;
import org.springframework.stereotype.Service;

import javax.annotation.PostConstruct;
import java.util.*;
import java.util.concurrent.ConcurrentHashMap;

@Service
public class RuleEngineService {

    private static final Logger log = LoggerFactory.getLogger(RuleEngineService.class);

    @Autowired
    private ExpressRunner expressRunner;

    @Autowired
    private ApplicationContext applicationContext;

    /**
     * 规则缓存（实际项目中替换为数据库 + Redis）
     */
    private final Map<String, RuleScript> ruleCache = new ConcurrentHashMap<>();

    /**
     * 初始化默认规则
     */
    @PostConstruct
    public void init() {
        // VIP 折扣规则
        addRule(new RuleScript("vip_discount",
            "if (userLevel == 'GOLD') { return price * 0.8; } "
          + "else if (userLevel == 'SILVER') { return price * 0.9; } "
          + "else { return price; }",
            "VIP用户折扣规则"));

        // 满减活动规则
        addRule(new RuleScript("full_reduction",
            "if (totalAmount >= 300) { return totalAmount - 60; } "
          + "else if (totalAmount >= 200) { return totalAmount - 30; } "
          + "else if (totalAmount >= 100) { return totalAmount - 10; } "
          + "else { return totalAmount; }",
            "满减活动规则"));

        // 风控规则
        addRule(new RuleScript("risk_check",
            "if (loginFailCount > 5) { return 'BLOCK'; } "
          + "else if (ipChanged && !deviceTrusted) { return 'REVIEW'; } "
          + "else { return 'PASS'; }",
            "登录风控规则"));

        log.info("规则引擎初始化完成，加载规则 {} 条", ruleCache.size());
    }

    // ===== 规则 CRUD =====

    public void addRule(RuleScript rule) {
        ruleCache.put(rule.getRuleName(), rule);
    }

    public void updateRule(String ruleName, RuleScript rule) {
        rule.setRuleName(ruleName);
        ruleCache.put(ruleName, rule);
        // 清除该规则的编译缓存，使下次执行时重新编译
        expressRunner.clearExpressCache();
        log.info("规则更新成功: {}", ruleName);
    }

    public void toggleRule(String ruleName, boolean enabled) {
        RuleScript rule = ruleCache.get(ruleName);
        if (rule != null) {
            rule.setEnabled(enabled);
        }
    }

    public List<RuleScript> getAllRules() {
        return new ArrayList<>(ruleCache.values());
    }

    // ===== 规则执行 =====

    /**
     * 执行指定规则
     *
     * @param ruleName  规则名称
     * @param params    外部传入的变量
     * @return 规则执行结果
     */
    public Object executeRule(String ruleName, Map<String, Object> params) {
        RuleScript rule = ruleCache.get(ruleName);
        if (rule == null) {
            throw new RuntimeException("规则不存在: " + ruleName);
        }
        if (!rule.isEnabled()) {
            throw new RuntimeException("规则已禁用: " + ruleName);
        }

        // 使用 Spring 桥接上下文
        SpringQLExpressContext context =
            new SpringQLExpressContext(params, applicationContext);

        try {
            // isCache=true 开启编译缓存
            // isTrace=false 关闭调试信息
            Object result = expressRunner.execute(
                rule.getScript(), context, null, true, false);
            log.info("规则执行成功: {}, 结果: {}", ruleName, result);
            return result;
        } catch (Exception e) {
            log.error("规则执行失败: {}", ruleName, e);
            throw new RuntimeException("规则执行失败: " + e.getMessage(), e);
        }
    }

    /**
     * 带超时保护的规则执行
     */
    public Object executeRuleWithTimeout(String ruleName, Map<String, Object> params,
                                         long timeoutMillis) {
        RuleScript rule = ruleCache.get(ruleName);
        if (rule == null || !rule.isEnabled()) {
            throw new RuntimeException("规则不可用: " + ruleName);
        }

        SpringQLExpressContext context =
            new SpringQLExpressContext(params, applicationContext);

        try {
            return expressRunner.execute(
                rule.getScript(), context, null, true, false, timeoutMillis);
        } catch (Exception e) {
            log.error("规则执行异常: {}", ruleName, e);
            throw new RuntimeException("规则执行异常: " + e.getMessage(), e);
        }
    }

    // ===== 规则校验工具 =====

    /**
     * 校验脚本语法是否正确
     */
    public boolean validateScript(String script) {
        try {
            expressRunner.parseInstructionSet(script);
            return true;
        } catch (Exception e) {
            log.warn("脚本语法校验失败: {}", e.getMessage());
            return false;
        }
    }

    /**
     * 获取脚本所需的外部变量
     */
    public String[] getRequiredVariables(String script) {
        try {
            return expressRunner.getOutVarNames(script);
        } catch (Exception e) {
            log.warn("变量解析失败: {}", e.getMessage());
            return new String[0];
        }
    }
}
```

---

## 5. REST API 控制器

### 5.1 规则管理接口

```java
package com.example.rule.controller;

import com.example.rule.entity.RuleScript;
import com.example.rule.service.RuleEngineService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.*;

@RestController
@RequestMapping("/api/rules")
public class RuleController {

    @Autowired
    private RuleEngineService ruleEngineService;

    /**
     * 查询所有规则
     * GET /api/rules
     */
    @GetMapping
    public ResponseEntity<List<RuleScript>> getAllRules() {
        return ResponseEntity.ok(ruleEngineService.getAllRules());
    }

    /**
     * 新增规则
     * POST /api/rules
     * Body: { "ruleName": "xxx", "script": "...", "description": "..." }
     */
    @PostMapping
    public ResponseEntity<String> addRule(@RequestBody RuleScript ruleScript) {
        // 先校验语法
        if (!ruleEngineService.validateScript(ruleScript.getScript())) {
            return ResponseEntity.badRequest().body("脚本语法校验失败");
        }
        ruleEngineService.addRule(ruleScript);
        return ResponseEntity.ok("规则添加成功");
    }

    /**
     * 更新规则
     * PUT /api/rules/{ruleName}
     */
    @PutMapping("/{ruleName}")
    public ResponseEntity<String> updateRule(@PathVariable String ruleName,
                                             @RequestBody RuleScript ruleScript) {
        if (!ruleEngineService.validateScript(ruleScript.getScript())) {
            return ResponseEntity.badRequest().body("脚本语法校验失败");
        }
        ruleEngineService.updateRule(ruleName, ruleScript);
        return ResponseEntity.ok("规则更新成功");
    }

    /**
     * 启用/禁用规则
     * PATCH /api/rules/{ruleName}/toggle?enabled=true
     */
    @PatchMapping("/{ruleName}/toggle")
    public ResponseEntity<String> toggleRule(@PathVariable String ruleName,
                                             @RequestParam boolean enabled) {
        ruleEngineService.toggleRule(ruleName, enabled);
        return ResponseEntity.ok("操作成功");
    }

    /**
     * 执行规则
     * POST /api/rules/execute/{ruleName}
     * Body: { "userLevel": "GOLD", "price": 100 }
     */
    @PostMapping("/execute/{ruleName}")
    public ResponseEntity<Map<String, Object>> executeRule(
            @PathVariable String ruleName,
            @RequestBody Map<String, Object> params) {
        Map<String, Object> response = new HashMap<>();
        try {
            Object result = ruleEngineService.executeRule(ruleName, params);
            response.put("success", true);
            response.put("result", result);
            response.put("ruleName", ruleName);
        } catch (Exception e) {
            response.put("success", false);
            response.put("error", e.getMessage());
        }
        return ResponseEntity.ok(response);
    }

    /**
     * 解析脚本所需变量
     * POST /api/rules/analyze
     * Body: { "script": "a + b * c" }
     */
    @PostMapping("/analyze")
    public ResponseEntity<Map<String, Object>> analyzeScript(
            @RequestBody Map<String, String> request) {
        String script = request.get("script");
        Map<String, Object> response = new HashMap<>();
        response.put("valid", ruleEngineService.validateScript(script));
        response.put("requiredVariables", ruleEngineService.getRequiredVariables(script));
        return ResponseEntity.ok(response);
    }
}
```

### 5.2 API 调用示例

```bash
# 1. 查询所有规则
curl http://localhost:8080/api/rules

# 2. 执行 VIP 折扣规则
curl -X POST http://localhost:8080/api/rules/execute/vip_discount \
  -H "Content-Type: application/json" \
  -d '{"userLevel": "GOLD", "price": 100}'
# 响应: {"success": true, "result": 80.0, "ruleName": "vip_discount"}

# 3. 动态更新满减规则（双11临时调整）
curl -X PUT http://localhost:8080/api/rules/full_reduction \
  -H "Content-Type: application/json" \
  -d '{
    "script": "if (totalAmount >= 200) { return totalAmount - 50; } else if (totalAmount >= 100) { return totalAmount - 20; } else { return totalAmount; }",
    "description": "双11满减规则（临时）"
  }'
# 响应: "规则更新成功"
# 效果：规则立即生效，无需重启服务

# 4. 分析脚本所需变量
curl -X POST http://localhost:8080/api/rules/analyze \
  -H "Content-Type: application/json" \
  -d '{"script": "if (age > 18 && score >= 60) { return true; } else { return false; }"}'
# 响应: {"valid": true, "requiredVariables": ["age", "score"]}
```

---

## 6. 规则动态加载方案

### 6.1 基于数据库的规则管理

实际项目中，规则脚本应存储在数据库中。以下是数据库表设计建议：

```sql
CREATE TABLE t_rule_script (
    id           BIGINT PRIMARY KEY AUTO_INCREMENT,
    rule_name    VARCHAR(100) NOT NULL UNIQUE COMMENT '规则名称',
    script       TEXT NOT NULL COMMENT '规则脚本内容',
    description  VARCHAR(500) COMMENT '规则描述',
    category     VARCHAR(50) COMMENT '规则分类：DISCOUNT/RISK/FLOW',
    enabled      TINYINT DEFAULT 1 COMMENT '是否启用：0-禁用，1-启用',
    version      INT DEFAULT 1 COMMENT '版本号',
    create_time  DATETIME DEFAULT CURRENT_TIMESTAMP,
    update_time  DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_category (category),
    INDEX idx_enabled (enabled)
);
```

### 6.2 基于 Nacos 的规则热加载

与 Nacos 配置中心集成，实现规则修改后实时推送生效：

```java
@Component
public class RuleNacosListener {

    @Autowired
    private RuleEngineService ruleEngineService;

    @Autowired
    private NacosConfigManager nacosConfigManager;

    @PostConstruct
    public void init() throws Exception {
        // 监听 Nacos 中的规则配置变化
        nacosConfigManager.getConfigService().addListener(
            "rule-scripts",     // dataId
            "DEFAULT_GROUP",    // group
            new Listener() {
                @Override
                public Executor getExecutor() { return null; }

                @Override
                public void receiveConfigInfo(String configInfo) {
                    // 解析配置内容，更新本地规则
                    reloadRules(configInfo);
                }
            }
        );
    }

    private void reloadRules(String configYaml) {
        // 解析 YAML 格式的规则配置，更新到 ruleEngineService
        // ... 具体解析逻辑
    }
}
```

### 6.3 基于 YAML 文件的规则配置

对于简单场景，可以直接在 `application.yml` 中配置规则：

```yaml
# application.yml
ql-rules:
  scripts:
    vip_discount:
      description: "VIP折扣规则"
      script: >
        if (userLevel == 'GOLD') { return price * 0.8; }
        else if (userLevel == 'SILVER') { return price * 0.9; }
        else { return price; }

    full_reduction:
      description: "满减规则"
      script: >
        if (totalAmount >= 200) { return totalAmount - 50; }
        else { return totalAmount; }
```

对应的配置读取类：

```java
@Component
@ConfigurationProperties(prefix = "ql-rules")
public class QLRulesProperties {

    private Map<String, RuleConfig> scripts = new HashMap<>();

    public static class RuleConfig {
        private String description;
        private String script;
        // getter/setter
    }

    // getter/setter
}

// 在 RuleEngineService 中注入并加载
@Autowired
private QLRulesProperties rulesProperties;

@PostConstruct
public void init() {
    rulesProperties.getScripts().forEach((name, config) -> {
        addRule(new RuleScript(name, config.getScript(), config.getDescription()));
    });
}
```

---

## 7. 业务场景集成示例

### 7.1 订单处理流水线

将多条规则串联执行，模拟真实订单处理流程：

```java
@Service
public class OrderService {

    @Autowired
    private RuleEngineService ruleEngine;

    /**
     * 处理订单：依次执行 VIP折扣 → 满减 → 积分计算
     */
    public OrderResult processOrder(String userLevel, double originalPrice) {
        OrderResult result = new OrderResult();
        result.setOriginalPrice(originalPrice);

        // Step 1: VIP 折扣
        Map<String, Object> discountParams = new HashMap<>();
        discountParams.put("userLevel", userLevel);
        discountParams.put("price", originalPrice);
        double afterDiscount = ((Number) ruleEngine.executeRule("vip_discount", discountParams))
            .doubleValue();
        result.setAfterDiscount(afterDiscount);

        // Step 2: 满减
        Map<String, Object> reductionParams = new HashMap<>();
        reductionParams.put("totalAmount", afterDiscount);
        double finalPrice = ((Number) ruleEngine.executeRule("full_reduction", reductionParams))
            .doubleValue();
        result.setFinalPrice(finalPrice);

        // Step 3: 计算节省金额
        result.setSaved(originalPrice - finalPrice);

        return result;
    }
}
```

### 7.2 风控前置拦截

```java
@Component
public class RiskCheckInterceptor implements HandlerInterceptor {

    @Autowired
    private RuleEngineService ruleEngine;

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) throws Exception {
        Map<String, Object> params = new HashMap<>();
        params.put("loginFailCount", getLoginFailCount(request));
        params.put("ipChanged", isIpChanged(request));
        params.put("deviceTrusted", isDeviceTrusted(request));

        Object result = ruleEngine.executeRule("risk_check", params);

        if ("BLOCK".equals(result)) {
            response.setStatus(403);
            response.getWriter().write("{\"error\":\"访问被拒绝\"}");
            return false;
        }
        if ("REVIEW".equals(result)) {
            // 标记需要二次验证
            request.setAttribute("needReview", true);
        }
        return true;
    }
}
```

---

## 8. 本章小结

| 要点 | 说明 |
|------|------|
| 核心集成点 | 自定义 `SpringQLExpressContext` 桥接 Spring 容器 |
| Runner 管理 | 作为 Spring 单例 Bean，全局复用编译缓存 |
| 规则存储 | 数据库（推荐）/ Nacos / YAML 文件 |
| 规则校验 | 保存前调用 `parseInstructionSet()` 校验语法 |
| 变量解析 | `getOutVarNames()` 自动识别外部依赖变量 |
| 热更新 | 更新规则后清除编译缓存，下次执行自动重编译 |
| 安全 | 生产环境必须配置超时保护和安全策略 |
