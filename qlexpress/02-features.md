# 第二章：主要特性及功能

本章是整个学习指南中内容最丰富的章节，涵盖 QLExpress v3.x 和 v4.x 的所有核心特性，每个特性都配有可直接运行的示例代码。

---

## 1. 基本语法

### 1.1 支持的运算符

QLExpress 使用类 Java 语法，支持以下运算符：

```
算术运算符：+, -, *, /, %(mod)
比较运算符：<, >, <=, >=, ==, !=, <>（等同于!=）
逻辑运算符：&&, ||, !
自增自减：++, --
SQL风格：in, like
三目运算符：? :
```

**示例：基本运算**

```java
ExpressRunner runner = new ExpressRunner();
DefaultContext<String, Object> context = new DefaultContext<>();
context.put("price", 100);
context.put("discount", 0.8);

// 算术运算
runner.execute("price * discount", context, null, true, false);  // 80.0

// 比较运算
runner.execute("price > 50", context, null, true, false);  // true

// 逻辑运算
runner.execute("price > 50 && discount < 1", context, null, true, false);  // true

// 三目运算符
runner.execute("price > 200 ? price * 0.7 : price * discount", context, null, true, false);  // 80.0
```

### 1.2 控制流语句

支持 `if/else`、`for`、`while`、`break`、`continue`、`return`：

```java
// for 循环
String forScript = "int sum = 0; for(int i = 0; i < 10; i++) { sum = sum + i; } return sum;";
runner.execute(forScript, context, null, true, false);  // 45

// if-else
String ifScript = "if (score >= 90) { return 'A'; } "
                + "else if (score >= 80) { return 'B'; } "
                + "else if (score >= 60) { return 'C'; } "
                + "else { return 'D'; }";
context.put("score", 85);
runner.execute(ifScript, context, null, true, false);  // "B"

// while 循环
String whileScript = "int count = 0; while(count < 5) { count = count + 1; } return count;";
runner.execute(whileScript, context, null, true, false);  // 5
```

### 1.3 脚本中定义函数

```java
String script = "function add(int a, int b) { return a + b; }; "
              + "function mul(int a, int b) { return a * b; }; "
              + "return add(3, 4) + mul(2, 5);";
runner.execute(script, context, null, true, false);  // 17
```

### 1.4 与 Java 语法的重要差异（v3.x）

以下是初学者必须注意的差异点：

```java
// ❌ 不支持 try/catch
// ❌ 不支持 Java 8 Lambda（v4.x 已支持）
// ❌ 不支持 for-each: for (Item item : list) {}
// ❌ 不支持泛型声明: Map<String, Object> map = new HashMap<>();

// ✅ 正确的 QL 写法：
keys = new ArrayList();                          // 不要写泛型
deviceNames = ["ng", "si", "umid", "ut"];        // 数组用 [] 声明
reqDTO = param.getReqDTO();                      // 不需要类型声明

// ✅ 遍历集合：用下标访问
for (i = 0; i < list.size(); i++) {
    item = list.get(i);
    // 处理 item
}

// ⚠️ 保留关键字，不要用作变量名：
// min, max, round, print, println, like, in
```

---

## 2. 自定义操作符（Operator）

这是 QLExpress 最强大的扩展能力，可以让脚本支持自定义的操作符语义。

### 2.1 定义 Operator

继承 `Operator` 类，实现 `executeInner` 方法：

```java
import com.ql.util.express.Operator;

/**
 * 自定义 join 操作符
 * 使用方式：1 join 2 join 3 → [1, 2, 3]
 */
public class JoinOperator extends Operator {
    @Override
    public Object executeInner(Object[] list) throws Exception {
        java.util.List<Object> result = new java.util.ArrayList<>();
        for (Object item : list) {
            if (item instanceof java.util.List) {
                result.addAll((java.util.List<?>) item);
            } else {
                result.add(item);
            }
        }
        return result;
    }
}
```

### 2.2 三种注册方式

```java
ExpressRunner runner = new ExpressRunner();
DefaultContext<String, Object> context = new DefaultContext<>();

// 方式一：注册为操作符（二元中缀表达式）
runner.addOperator("join", new JoinOperator());
Object r1 = runner.execute("1 join 2 join 3", context, null, false, false);
System.out.println(r1);  // [1, 2, 3]

// 方式二：替换已有操作符
runner.replaceOperator("+", new JoinOperator());
Object r2 = runner.execute("1 + 2 + 3", context, null, false, false);
System.out.println(r2);  // [1, 2, 3]（+ 号行为被替换）

// 方式三：注册为函数（可接收任意个参数）
runner.addFunction("joinFunc", new JoinOperator());
Object r3 = runner.execute("joinFunc(1, 2, 3, 4, 5)", context, null, false, false);
System.out.println(r3);  // [1, 2, 3, 4, 5]
```

> **注意**：作为操作符时，左右两边都必须有参数；作为函数时则无此限制。

### 2.3 实战：自定义"区间包含"操作符

```java
public class InRangeOperator extends Operator {
    @Override
    public Object executeInner(Object[] list) throws Exception {
        double value = ((Number) list[0]).doubleValue();
        double min   = ((Number) list[1]).doubleValue();
        double max   = ((Number) list[2]).doubleValue();
        return value >= min && value <= max;
    }
}

// 注册并使用
runner.addFunction("inRange", new InRangeOperator());
context.put("score", 85);
runner.execute("inRange(score, 60, 100)", context, null, true, false);  // true
runner.execute("inRange(score, 90, 100)", context, null, true, false);  // false
```

### 2.4 OperatorBase（高级用法）

如果需要在操作符中**访问和修改执行上下文**，可以继承 `OperatorBase`：

```java
import com.ql.util.express.instruction.op.OperatorBase;
import com.ql.util.express.InstructionSetContext;
import com.ql.util.express.ArraySwap;
import com.ql.util.express.OperateData;

public class OperatorContextPut extends OperatorBase {
    public OperatorContextPut(String name) {
        this.name = name;
    }

    @Override
    public OperateData executeInner(InstructionSetContext parent, ArraySwap list)
            throws Exception {
        String key = list.get(0).toString();
        Object value = list.get(1);
        parent.put(key, value);  // 直接修改上下文
        return null;
    }
}

// 注册并使用
runner.addFunction("contextPut", new OperatorContextPut("contextPut"));
String exp = "contextPut('result', '处理成功'); contextPut('code', 200)";
DefaultContext<String, Object> ctx = new DefaultContext<>();
runner.execute(exp, ctx, null, false, true);
System.out.println(ctx);  // {result=处理成功, code=200}
```

---

## 3. 绑定 Java 方法

QLExpress 支持将 Java 类的静态方法或对象的实例方法直接绑定为脚本函数。

### 3.1 绑定类的静态方法

```java
// addFunctionOfClassMethod(函数名, 类全名, 方法名, 参数类型[], 错误信息)
runner.addFunctionOfClassMethod("取绝对值", Math.class.getName(),
    "abs", new String[]{"double"}, null);

runner.addFunctionOfClassMethod("转大写", BeanExample.class.getName(),
    "upper", new String[]{"String"}, null);

runner.execute("取绝对值(-100)", context, null, true, false);  // 100.0
runner.execute("转大写('hello world')", context, null, true, false);  // "HELLO WORLD"
```

其中 `BeanExample` 类：

```java
public class BeanExample {
    public static String upper(String str) {
        return str.toUpperCase();
    }

    public boolean anyContains(String str, String searchStr) {
        for (char c : str.toCharArray()) {
            if (searchStr.contains(String.valueOf(c))) return true;
        }
        return false;
    }
}
```

### 3.2 绑定对象的实例方法

```java
// addFunctionOfServiceMethod(函数名, 对象实例, 方法名, 参数类型[], 错误信息)
runner.addFunctionOfServiceMethod("打印", System.out, "println",
    new String[]{"String"}, null);

runner.addFunctionOfServiceMethod("包含字符", new BeanExample(), "anyContains",
    new Class[]{String.class, String.class}, null);

runner.execute("打印('你好QLExpress')", context, null, true, false);
// 控制台输出：你好QLExpress

runner.execute("包含字符('helloworld', 'aeiou')", context, null, true, false);
// true（包含元音字母）
```

### 3.3 同时支持方法调用和属性调用

```java
// addFunctionAndClassMethod 同时支持 a.fun(b) 和 fun(a,b) 两种写法
runner.addFunctionAndClassMethod("isBlank", String.class, new IsBlankOperator());

// 以下两种写法都可以：
runner.execute("isBlank('')", context, null, true, false);       // true
runner.execute("''.isBlank()", context, null, true, false);       // true
```

### 3.4 不定参数支持

```java
// Java 方法
public Object getTemplate(Object... params) {
    StringBuilder result = new StringBuilder();
    for (Object obj : params) {
        result.append(obj).append(",");
    }
    return result.toString();
}

// 注册
runner.addFunctionOfServiceMethod("getTemplate", this, "getTemplate",
    new Class[]{Object[].class}, null);

// 需要开启动态参数支持
DynamicParamsUtil.supportDynamicParams = true;

// 使用
runner.execute("getTemplate(11, '22', 33, true)", context, null, false, false);
// "11,22,33,true,"
```

---

## 4. 操作符别名（中文 DSL）

这是实现业务友好型 DSL 的关键特性，可以让非技术人员也能理解规则。

### 4.1 基本用法

```java
runner.addOperatorWithAlias("如果", "if", null);
runner.addOperatorWithAlias("则", "then", null);
runner.addOperatorWithAlias("否则", "else", null);

String exp = "如果 (1 > 2) { return 10; } 否则 { return 5; }";
runner.execute(exp, context, null, true, false);  // 5
```

### 4.2 完整中文规则示例

```java
// 定义中文别名
runner.addOperatorWithAlias("如果", "if", null);
runner.addOperatorWithAlias("则", "then", null);
runner.addOperatorWithAlias("否则", "else", null);
runner.addOperatorWithAlias("大于等于", ">=", null);

// 绑定中文函数
runner.addFunctionOfClassMethod("输出", MyUtils.class.getName(),
    "print", new String[]{"String"}, null);

// 绑定逻辑判断函数
runner.addFunctionOfServiceMethod("是否新用户", userService, "isNewUser",
    new Class[]{Integer.class}, null);

// 完全中文的业务规则
String rule = "如果 (是否新用户(userId)) 则 { 输出('赠送优惠券') } "
            + "否则 { 输出('赠送积分') }";
context.put("userId", 1001);
runner.execute(rule, context, null, true, false);
```

> **效果**：运营人员看到的规则是 `如果 (是否新用户(1001)) 则 { 赠送优惠券 }...`，可读性极强。

---

## 5. 宏定义（Macro）

宏是 **生产环境中使用最频繁** 的特性。它将一段表达式文本替换为一个名称，编译期展开。

### 5.1 基本用法

```java
runner.addMacro("计算平均成绩", "(语文 + 数学 + 英语) / 3.0");
runner.addMacro("是否优秀", "计算平均成绩 > 90");

DefaultContext<String, Object> context = new DefaultContext<>();
context.put("语文", 88);
context.put("数学", 99);
context.put("英语", 95);

Boolean result = (Boolean) runner.execute("是否优秀", context, null, false, false);
System.out.println(result);  // true（平均分 94）
```

### 5.2 宏的嵌套组合（核心用法）

宏的强大之处在于可以层层嵌套，将复杂规则拆分为可组合的片段：

```java
// 第一层：基础判断条件
runner.addMacro("是否VIP用户",   "userLevel == 'VIP'");
runner.addMacro("是否新用户",    "registerDays < 30");
runner.addMacro("订单金额达标",  "orderAmount >= 100");
runner.addMacro("购物车非空",    "cartSize > 0");

// 第二层：组合规则
runner.addMacro("享受VIP折扣",   "是否VIP用户 && 订单金额达标");
runner.addMacro("享受新人优惠",  "是否新用户 && 订单金额达标");
runner.addMacro("推送购物提醒",  "购物车非空 && !是否VIP用户");

// 第三层：最终规则
runner.addMacro("执行优惠策略",
    "if (享受VIP折扣) { return 'VIP八折'; } "
  + "else if (享受新人优惠) { return '新人立减20'; } "
  + "else { return '无优惠'; }");

// 执行
context.put("userLevel", "VIP");
context.put("registerDays", 100);
context.put("orderAmount", 200);
context.put("cartSize", 3);
runner.execute("执行优惠策略", context, null, true, false);  // "VIP八折"
```

### 5.3 宏 vs 函数的区别

| 维度 | 宏（Macro） | 函数（Function） |
|------|-------------|------------------|
| 本质 | 文本替换（编译期展开） | 运行时调用 |
| 参数 | 无参数，引用上下文变量 | 有参数列表 |
| 适用场景 | 规则片段组合 | 封装复杂计算逻辑 |
| 性能 | 展开后等同于内联 | 有函数调用开销 |

### 5.4 宏命名注意事项

- 宏名只能是字符串
- **不要使用 MD5 等以数字开头的字符串**作为宏名，QLExpress 解析时会将其当作数字类型，导致异常
- 推荐使用有业务语义的中文名称

---

## 6. 集合操作

### 6.1 快捷创建集合

```java
// 创建 Map
String exp1 = "abc = NewMap(1:1, 2:2); return abc.get(1) + abc.get(2);";
runner.execute(exp1, context, null, false, false);  // 3

// 创建 List
String exp2 = "abc = NewList(1, 2, 3); return abc.get(1) + abc.get(2);";
runner.execute(exp2, context, null, false, false);  // 5

// 数组语法
String exp3 = "abc = [1, 2, 3]; return abc[1] + abc[2];";
runner.execute(exp3, context, null, false, false);  // 5
```

### 6.2 遍历 Map

```java
String script =
    "map = new HashMap();" +
    "map.put('a', 'a_value');" +
    "map.put('b', 'b_value');" +
    "keySet = map.keySet();" +
    "objArr = keySet.toArray();" +
    "for (i = 0; i < objArr.length; i++) {" +
    "    key = objArr[i];" +
    "    println(key + '=' + map.get(key));" +
    "}";
runner.execute(script, context, null, false, false);
// 输出：a=a_value  b=b_value
```

---

## 7. 外部变量解析

在不执行脚本的情况下，静态分析出脚本需要从外部 context 传入的变量名。

### 7.1 基本用法

```java
String express = "int 平均分 = (语文 + 数学 + 英语 + 综合考试.科目2) / 4.0; return 平均分";
String[] names = runner.getOutVarNames(express);
// names = ["数学", "综合考试", "英语", "语文"]
// 注意：脚本内 int 声明的变量不会出现在结果中
```

### 7.2 同时解析所需函数

```java
String express = "a + fun1(a) + fun2(a + b) + c.getName()";
String[] varNames = runner.getOutVarNames(express);    // ["a", "b", "c"]
String[] funcNames = runner.getOutFunctionNames(express); // ["fun1", "fun2"]
```

### 7.3 应用价值

这个特性在规则配置平台中极为有用：
1. 用户编写规则后，系统自动识别所需变量
2. 据此动态生成表单，让用户填写或绑定变量数据源
3. 执行前自动校验是否所有变量都已提供

---

## 8. 高精度计算

Java 的 `float`、`double`、`int`、`long` 在四则运算和比较时存在大量隐式转换和精度丢失问题，在金融场景中尤为致命。

### 8.1 开启高精度模式

```java
// 构造参数 isPrecise=true 开启高精度模式
ExpressRunner runner = new ExpressRunner(true, false);
```

开启后，所有中间运算过程自动使用 `BigDecimal`，保证不丢失精度。

### 8.2 示例：订单价格计算

```java
// 公式：订单总价 = 单价 * 数量 + 首重价格 + (总重量 - 首重) * 续重单价
String priceFormula = "单价 * 数量 + 首重价格 + (总重量 - 首重) * 续重单价";

ExpressRunner runner = new ExpressRunner(true, false);  // 高精度
DefaultContext<String, Object> context = new DefaultContext<>();
context.put("单价", new BigDecimal("19.99"));
context.put("数量", 3);
context.put("首重价格", new BigDecimal("8.00"));
context.put("总重量", new BigDecimal("2.5"));
context.put("首重", new BigDecimal("1.0"));
context.put("续重单价", new BigDecimal("3.50"));

Object result = runner.execute(priceFormula, context, null, true, false);
// result = 73.22（精确计算，无浮点误差）
```

---

## 9. 逻辑短路控制

### 9.1 默认行为（短路开启）

```java
// 默认 isShortCircuit=true
// 对于 false && expr2，expr2 不会被执行
// 对于 true || expr2，expr2 不会被执行
```

### 9.2 关闭短路（用于归因分析）

在业务决策系统中，往往需要获取所有条件的计算结果，而非短路跳过：

```java
// 规则：star > 10000 and shopType in ('tmall','juhuasuan') and price between (100,900)
// 假设第一个条件不满足，默认会短路跳过后续条件
// 但业务需要知道每个条件分别是否满足

// v3.x：通过 ExpressRunner 设置
// v4.x：通过 QLOptions 配置
```

关闭短路后，即使前面条件不满足，后面的条件仍会被计算，可以输出每个条件的中间结果。

---

## 10. QLExpress4 新特性（v4.x 专属）

### 10.1 表达式追踪（Expression Tracing）—— 独有杀手级特性

这是 v4.x 最有价值的新功能，其他规则引擎均不具备。

**原理**：执行表达式后，不仅返回最终结果，还返回一棵**追踪树**，记录每个中间节点的计算值。

```java
Express4Runner runner = new Express4Runner(InitOptions.DEFAULT_OPTIONS);
Map<String, Object> context = new HashMap<>();
context.put("isVip", true);
context.put("daysSinceLogin", 5);

// 开启追踪
QLResult result = runner.execute(
    "isVip && daysSinceLogin > 10",
    context,
    QLOptions.builder().enableTrace(true).build()
);

// result.getResult() = false
// result.getTraceTree() 返回追踪树：
//
//     && (false)
//     ├── isVip (true)          ← VIP条件满足
//     └── > (false)             ← 登录天数条件不满足
//         ├── daysSinceLogin (5)
//         └── 10 (10)
```

**应用价值**：
- **规则归因分析**：线上 1000 条规则，到底是哪个条件导致用户未命中优惠？
- **业务报表**：统计各条件的命中/未命中比例，支撑业务决策
- **AI 诊断**：结合 MCP，让大模型自动分析规则执行原因

**实际案例**（淘天集团）：利用追踪能力对物流时效规则进行归因聚类，产出的报表帮助业务分析每条规则的命中分布。

### 10.2 原生 JSON 语法

```java
// JSON 数组 → List
list = [1, 2, 3, "hello", true]

// JSON 对象 → Map
config = {
    "name": "rule1",
    "threshold": 100,
    "enabled": true
}

// 嵌套复杂结构
users = [
    {"name": "Li", "age": 10},
    {"name": "Wang", "age": 15}
]
// users[0].name → "Li"

// 构造 Java 对象
myHome = {
    '@class': 'com.example.MyHome',
    'sofa': 'a-sofa',
    'chair': 'b-chair',
    'myDesk': {
        '@class': 'com.example.MyDesk',
        'book1': 'The Moon and Sixpence'
    }
}
// myHome.sofa → "a-sofa"
```

**应用场景**：模型映射规则——定义从一个 JSON 结构到另一个 JSON 结构的映射关系（钉钉连接平台已落地）。

### 10.3 Lambda 与函数式编程

v4.x 将函数提升为**一等公民**：

```java
// Lambda 表达式
add = (a, b) -> { return a + b; };
result = add(1, 2);  // 3

// 函数作为参数传递
applyOp = (fn, x, y) -> { return fn(x, y); };
applyOp(add, 10, 20);  // 30

// 配合 Stream API
list = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
evenSum = list.stream()
    .filter(x -> x % 2 == 0)
    .mapToInt(x -> x)
    .sum();
// evenSum = 30

// 列表过滤和映射
names = ["Alice", "Bob", "Charlie"];
upper = names.stream()
    .map(s -> s.toUpperCase())
    .toList();
// ["ALICE", "BOB", "CHARLIE"]
```

### 10.4 动态字符串

在字符串中直接嵌入表达式计算结果：

```java
name = "QLExpress"
version = 4
greeting = "Hello, ${name} v${version}!"
// greeting = "Hello, QLExpress v4!"

// 可嵌入任意表达式
price = 100
discount = 0.8
msg = "原价${price}元，折后${price * discount}元，省${price - price * discount}元"
// "原价100元，折后80.0元，省20.0元"
```

### 10.5 附件透传（Attachments）

有些信息不希望暴露给脚本变量（如租户名、密钥等），但自定义函数内部需要使用：

```java
// 定义自定义函数
public class HelloFunction implements CustomFunction {
    @Override
    public Object call(QContext qContext, Parameters parameters) throws Throwable {
        // 从附件中获取租户信息（脚本无法直接访问）
        String tenant = (String) qContext.attachment().get("tenant");
        return "hello, " + tenant;
    }
}

// 注册函数
Express4Runner runner = new Express4Runner(InitOptions.DEFAULT_OPTIONS);
runner.addFunction("hello", new HelloFunction());

// 执行时通过 attachments 传入敏感信息
String result = (String) runner.execute("hello()",
    Collections.emptyMap(),
    QLOptions.builder()
        .attachments(Collections.singletonMap("tenant", "jack"))
        .build()
).getResult();
// result = "hello, jack"
```

### 10.6 语法校验增强

v4.x 提供了更精细的语法校验能力：

```java
Express4Runner runner = new Express4Runner(InitOptions.DEFAULT_OPTIONS);

// 1. 基本语法校验
try {
    runner.check("a + b;\n(a + b");  // 缺少右括号
} catch (QLSyntaxException e) {
    System.out.println(e.getLineNo());    // 2
    System.out.println(e.getColNo());     // 4
    System.out.println(e.getErrorCode()); // "SYNTAX_ERROR"
    // 错误信息精确到行列，附带上下文片段和指向箭头
}

// 2. 操作符白名单校验
Set<String> allowedOps = new HashSet<>(Arrays.asList("+", "*", ">", "<", "=="));
CheckOptions options = CheckOptions.builder()
    .operatorCheckStrategy(OperatorCheckStrategy.whitelist(allowedOps))
    .build();
runner.check("a + b * c", options);  // 通过
runner.check("a - b", options);       // 抛异常（- 不在白名单中）

// 3. 禁用函数调用
CheckOptions noFuncOptions = CheckOptions.builder()
    .disableFunctionCalls(true)
    .build();
runner.check("a + b", noFuncOptions);           // 通过
runner.check("Math.max(1, 2)", noFuncOptions);  // 抛异常
```

### 10.7 分号可省略

```java
// v3.x 必须加分号
"a = 1; b = 2; return a + b;"

// v4.x 可以省略
"a = 1
 b = 2
 return a + b"
```

---

## 11. 安全控制

### 11.1 v3.x 安全机制

**（1）黑名单控制（默认开启）**

默认阻断以下高危操作：
- `Runtime.exec()` — 执行系统命令
- `System.exit()` — 退出 JVM
- `ProcessBuilder` — 创建系统进程

**（2）白名单控制**

```java
// 编译期白名单：限制脚本中可以使用的类
QLExpressRunStrategy.setCompileWhiteCheckerList(Arrays.asList(
    "java.lang.Math",
    "java.lang.String",
    "com.example.MyService"
));

// 运行期白名单
QLExpressRunStrategy.addRunWhiteCheckerList(Arrays.asList(
    "java.util.HashMap",
    "java.util.ArrayList"
));
```

**（3）沙箱模式**

```java
// 开启沙箱模式：完全隔离脚本与 Java 应用的自由交互
QLExpressRunStrategy.setSandBoxMode(true);
// 只允许通过自定义操作符/宏/函数与应用进行受控交互
```

### 11.2 v4.x 安全机制

```java
// 默认安全：脚本不能访问任何 Java 类
Express4Runner runner = new Express4Runner(InitOptions.DEFAULT_OPTIONS);

// 如需开放（仅限可信场景）：
Express4Runner openRunner = new Express4Runner(
    InitOptions.builder()
        .securityStrategy(QLSecurityStrategy.open())
        .build()
);
```

---

## 12. 本章小结

| 特性 | 说明 | 推荐场景 |
|------|------|----------|
| 自定义操作符 | 继承 Operator，支持三种注册方式 | 扩展脚本语义 |
| Java 方法绑定 | 静态方法/实例方法绑定为脚本函数 | 复用现有 Java 逻辑 |
| 操作符别名 | 为关键字定义中文别名 | 面向非技术人员的 DSL |
| 宏定义 | 文本替换，支持嵌套组合 | 规则片段拆分与复用 |
| 高精度计算 | 自动 BigDecimal | 金融/财务场景 |
| 表达式追踪 | 返回中间结果追踪树（v4.x） | 归因分析、规则诊断 |
| 原生 JSON | 直接在脚本中使用 JSON（v4.x） | 数据映射规则 |
| Lambda | 函数作为一等公民（v4.x） | 复杂数据处理 |
| 安全控制 | 黑/白名单、沙箱、默认安全 | 生产环境必须配置 |
