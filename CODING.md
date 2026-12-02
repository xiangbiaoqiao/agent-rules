# 统一编码规范（所有 Agent 工具共用）

> **本文件是唯一权威。** 改这里 → `python ~/.agent-rules/sync.py` → 分发到各工具。
> 详细内容在 `~/.agent-rules/references/`，**按需读取，不要一次全读**（见第 8 节索引）。
> 本文件保持精简，是为了让 Agent 真的能读进去——细则一律下沉到分册。

---

## 0. 优先级

```
P0  本文件（用户显式设定，跨项目跨语言）
P1  项目现有代码风格与实际约定
P2  语言/框架通行惯例
```

冲突时 P0 → P1 → P2。**P0 只约束新写的代码，老代码不返工。**

---

**写代码的目标（先看这个，再往下）**

下面多数条款是「不许做什么」。这里先说「要写成什么样」——**目标是让下一个改这段代码的人少费劲，不是让代码看起来高级。**

1. **意图可读**：方法名用业务语言（`settleMonthlyCost`），不用技术动作（`doProcess`）。
2. **变化可控**：新需求来了能一句话说清只改哪一层；说不清 = 分层错了。
3. **复杂度有账**：每个抽象、模式、泛型层次都要能回答「不用它，将来哪种变更会痛」。答不上就删——这是本规范唯一欢迎的「删代码」理由。
4. **该平则平**：单表 CRUD、简单查询平铺直叙，不套 `Manager` / `Handler` / `Factory` / `Assembler`。结构是给复杂度准备的，不是给「显得专业」准备的。
5. **该用就用**：工具包、现代 API（`forEach`/`stream`/`computeIfAbsent`/`Optional`）、框架已有能力，能少写且更好读就直接用；不为「纯函数」「零副作用」把简单逻辑拆碎，也不手写库里已有的实现。**规范是底线不是模板**，没覆盖的场景按这一处的目标判断，不机械套条款。

**写法基准（2026-11-17）**：优先声明式、无多余可变状态——一条 `stream` 链能一眼看完的，不要拆成 for + 临时变量累加；扩展点收敛到一张表 / 一个方法，加一项只改一处。完整示例见 `references/p0-detail.md` §14 的 `buildLocationBlock`。

**并发基准（2026-11-17）**：默认接口会被并发调用——单例 Bean 不持请求级可变状态、静态集合初始化后不可变、缓存有界 + TTL + 线程安全。写的时候顺手问一句「同一秒 100 个请求打进来，这段会不会串数据 / 打爆下游」。并发原语先查 `java.util.concurrent`，不手写 `wait/notify`、自旋锁、无界 `Executors` 工厂。

**高级 = 复杂处刚好有结构，简单处一眼看得完。** 后者更难，也更值钱。

---

## 1. 动手前的 60 秒（不许跳）

1. **判型**：语言、框架、项目类型。
2. **读现场**：被改文件**全文** + 同目录 2–3 个同类文件。看包结构、命名习惯、返回包装类、异常处理、日志写法、注入方式、有无可复用工具。
3. **查依赖**：判断「项目用不用某个库」看 **依赖声明（pom / package.json）+ 全仓使用数**，不能只看当前模块。**新模块零使用 ≠ 项目约定**。
4. **只读该读的分册**（第 8 节）。
5. **先报方案**：一句话说清「改哪几个文件、为什么、影响面」。**超过 3 个文件必须先说。**
6. 动手。
7. **验证**：编译 / 测试 / 实跑。**没跑过不许说完成。**
8. **自查全文**：交付前把**本次新写的每个文件**按 §2 逐条过一遍，不是只改用户点名的位置——点名清单永远滞后于自查。
9. **汇报**：区分「已验证」和「未验证」。

---

## 2. P0 硬规则（30 条速查）

> 每条只有一句判据。**不确定怎么写、或想知道为什么时，读 `references/p0-detail.md`**（完整解释 + 正反例）。

**写法**

1. **方法 ≤ 80 行**，单一职责（校验 / 主逻辑 / 清理三段分层）。
2. **主方法叙事性**：3~7 步调用或 ≤40 行。不是越短越好——拆成 5 个 3 行函数更难读。抽象层次要一致：把每行换成一句话，能连成一段通顺的话。
3. **拆分三问**：会复用吗？>20 行或含复杂嵌套吗？函数名能自解释吗？**全否 → 内联**，禁止纯传话筒函数。
4. **链式适度**：Stream / Builder / Promise 该用；单条件 `if` 不硬塞进链；禁止为链式牺牲可调试性。
5. **嵌套 ≤ 2 层**，超了用卫语句提前 return，不许一直往右缩进。
6. **命名**：集合变量带 `List` / `Map` 后缀；禁 `a`/`b`/`c`/`obj`/`item`/`result`。⚠️ 全局替换防子串：`rows`→`rowList` 会把 `throws` 改坏，替换后必须编译。
7. **集合返回空，不返回 null**（`CollUtil.emptyIfNull`）。
8. **日志与异常**：`{}` 占位符不拼字符串；`catch` 必须带上下文日志，**禁吞异常**；有全局异常处理器时 Controller/Service **不包兜底 try-catch**；对外中文提示，堆栈进日志。
9. **常量与注释**：魔法值常量化；协议标记值（如 `"1"`/`"0"` 开关、SSE 事件 type）不许裸写，一律引用常量类（跨模块用不了常量类的在本类 `private static final` 一份，注释标明与对端常量同步）；**显式传 / 回 null 用常量类的泛型静态方法 `nullRef()`（如 `AiConstants.nullRef()`），不写裸 `null`**——判空仍走工具类（`ObjectUtil.isNull` 等），不用 `nullRef()` 做比较；公共方法写 Javadoc；函数体内注释只写「为什么」。常量按职责归位（多类共用→独立常量类，单类→`private`），声明处不赋值、类尾 `static {}` 赋值，可见性给最小。**例外（2026-11-25 补）**：跨进出的**协议字符串**——SSE 事件的 phase、chunk 通道、事件体里的字段键名（`stats` / `categories` / `note` 这类前端要按它取值的）——一律进协议常量类（本项目是 `ReportSseProtocol`），**即使只有一个类在用**；这类串是前后端契约，散在业务类里加一个字段就得两头找。留在业务类 `private` 的只有**本类的业务阈值**（如 `MAX_CATEGORY_COUNT`、`WARNING_RECENT_DAYS`）。**Entity / DTO / VO / Query 每个字段必须一行注释**，写清业务含义 + 码值语义（如 `1 启用 / 0 停用`）+ 可空语义，禁止裸字段。
10. **一次改动不重排别人的代码**：不顺手调格式、改名、挪位置。**例外：作者就是当前操作者本人的历史代码，可以顺手按本规范修正（2026-11-27 补）**。判据用 `git blame -L <起>,<止> -- <file>` 看每行作者，与 `git config user.name`（本机当前是 `qiaoxiangbiao`）一致的就是自己的债，改到哪片顺手把那片的规范问题一起修；**作者是别人的行一律不动**，除非本次需求必须改那一行——那时最小改动、只改逻辑不加格式。`blame` 显示 `Not Committed Yet` 的是本次未提交改动，按本次改动处理。这条只管「顺带」，不许专门拉一个提交去扫别人的历史代码。

**类型与命名**

11. **对象变量用类型名**：`loginLogSummaryRow`，不用 `row`/`data`/`result`（兜底别名可保留语义名）。
12. **类名后缀表达分层**：`Controller`/`Service`/`ServiceImpl`/`Dao`/`Mapper`/`Util`/`Enum`/`Config`；数据载体按流向选 `DTO`（入参）/`VO`（出参）/`Query`/`BO`。**语义已清楚就不硬加**（`OrderResult` 优于 `OrderResultVO`）。
13. **工具先找现成**：项目 util → JDK → hutool/Guava/Commons → 最后自己写。判空**一律用工具**（`CollUtil`/`StrUtil`/`ObjectUtil`），**没有卫语句例外**——`if (x == null) return` 也要写成 `ObjectUtil.isNull(x)`。判空**按类型选专用工具**：集合→`CollUtil.isEmpty`、Map→`MapUtil.isEmpty`、字符串→`StrUtil.isEmpty`、数组→`ArrayUtil.isEmpty`；`ObjectUtil.isEmpty` 只用于**类型不确定**的入参（它对集合/字符串之外的类型一律返回 false，等于漏判）。常量**也优先用现成的**（`StrUtil.EMPTY` 不写 `""`、`StringUtil.EMPTY_JSON_ARRAY` 不写 `"[]"`、只读空集合用 `Collections.emptyList()`），不手写等值字面量。**数字字面量（int / 长整 / 浮点 / BigDecimal）同样不裸写**：有现成常量用现成的（BigDecimal 用 hutool `NumberUtil.ZERO` / `ONE`），没有的按业务语义建常量类常量（如 `ZERO_COUNT` / `MIN_CREDIT_AMOUNT`，不搞无意义的 `ZERO` / `ONE` 复读）。**Boolean 一律 `Boolean.TRUE` / `FALSE`，不写裸 `true` / `false`**——含原始类型槽位（`return` / 实参 / 赋值 / 数组初始化），用户偏好这种写法；字符串里嵌入的 true/false（日志文案、JSON 字面量、`@Value` 默认值）不受限。**但禁止 `Boolean.TRUE.equals(原始boolean变量)`**：原始类型不可能为 null，这个包装判断纯属噪声，直接 `if (flag)` 就行；`Boolean.TRUE.equals(x)` 只允许用在 `x` 真是装箱 `Boolean`（可能为 null）的地方，如 `request.getConsoleCredit()`、`Map<String,Object>` 里取出的值。BigDecimal 优先 `NumberUtil.ZERO` / `ONE`，不必进常量类。自造 util 必须 Javadoc 说明标准库为何不满足。
14. **现代 API 优先**：stream / `forEach` / Optional / removeIf / computeIfAbsent / merge，该用就用，不因保守退回手写循环；前提是**可读性不降**。lambda 允许写入本方法内新建的局部容器（`list::add`、`map::put`、顺序流的 `StringBuilder::append`），**禁止**改共享/成员状态、禁止在 lambda 里查库 / 发 RPC / 做重 IO。**可空值兜底按「兜底值要不要现算」分流（2026-11-27 补）**：兜底值需要现算（有成本或副作用）→ `Optional.ofNullable(x).orElseGet(() -> ...)`；兜底值是常量 / `null` / 空串、且只判一层 → **直接用三目 + 工具判空**（`ObjectUtil.isNull(x) ? 兜底 : x.getY()`），它比 `Optional.ofNullable(x).map(X::getY).orElse(兜底)` 短一半，读的人也不用在脑子里展开管道；链条 ≥2 步（`map` + `filter` + 多级空安全取值）时才上链式。**链式用 JDK `Optional` 或 hutool `Opt` 都行（2026-11-27 补）**：两者等价，`Opt` 多出 `ofTry`（异常转空）/ `peek`（链中副作用）/ `ofEmptyAble`（空串与空集合也当空）三样能力，需要它们就用 `Opt`，否则 `Optional` 即可（仓里现状 43 处 `Optional`、0 处 `Opt`）；**同一个类里别两种混着用**，跟进所在文件已有的那种；⚠️ `Opt.ofEmptyAble` 把 `""` 和空集合也算空，`Optional` 不算，两者互换时行为会变。判据是**哪种读起来一眼更清楚就用哪种**，不许为「显得现代」把一行三目写成 Optional 管道。**一层三目是否够用，看兜底值是否等于第二层的空值（2026-11-27 补）**：`ObjectUtil.isNull(x) ? XX.nullRef() : x.getY()` 是自洽的——`getY()` 返回 null 时结果也是 null，与兜底值一致；但兜底值若是空串 / 0 / 默认对象，`getY()` 返回 null 时就会漏出去（`? StrUtil.EMPTY : x.getQuestion()` 在 `getQuestion()` 返回 null 时给的是 null，不是空串），此时要么改用 `StrUtil.blankToDefault(...)` / `ObjectUtil.defaultIfNull(...)` 这类**本身就能兜两层**的工具，要么用链式；**不许在注释里声称兜了空串、实现却只判了一层**。**空安全取值不许另造 `mapOrDefault` / `ifNull` 这类小工具（2026-11-27 补）**：hutool `Opt.ofNullable(x).map(f).orElse(d)` 已是等价物，自造属重复造轮子（P0#13）；更要命的是这类实现通常只判 `source != null`、不判 `mapper` 的返回值——`mapOrDefault(request, X::getQuestion, "")` 在 `getQuestion()` 返回 null 时照样吐出 null，名字说「取不到给默认」实际只兜一层，要兜两层反而比三目更绕。同一段代码出现 3 次以上同款、且兜底值需要现算，才值得抽工具。纯卫语句仍用 `ObjectUtil.isNull/isNotNull`；字段 / 参数**不裹** Optional；返回值语义是「可能没有」时**可以**声明 `Optional<T>`（取数降级、查找未命中等场景），调用方用 `isPresent`+`get` / `ifPresent` / `map` / `orElse` 链式消化，**不裸 `get()`**。
15. **并发默认安全，JUC 优先，并行按实测**：单例 Bean 不持请求级可变状态；静态集合初始化后不可变；缓存必须有界 + TTL + 线程安全（过期只放一个线程回源）；池化资源复用；请求路径禁 N+1 / 全表扫描 / 重复解析。并发容器 / 原子类 / 同步器 / 线程池一律先用 `java.util.concurrent`（`ConcurrentHashMap`、`AtomicXxx`/`LongAdder`、有界 `BlockingQueue`、`CountDownLatch`/`Semaphore`、`ThreadPoolExecutor`），**禁止手写 `wait/notify`、自旋锁、`Executors` 无界工厂**；并行只在有实测收益且线程安全时用，自定义线程池，**禁止 `ForkJoinPool.commonPool`**，说不出省了多少毫秒就不加。⚠️ MyBatis `SqlSession` 与 Spring 事务绑 ThreadLocal，异步会脱事务。
16. **字段一律包装类**（Entity/DTO/VO/BO 全用，防静默填 0）；方法内三问——可能为 null？要用包装类 API？要对接泛型/Optional？全否 → 用基本类型。包装类算术前防拆箱 NPE，比较用 `equals`。
17. **循环**：循环体里用到的变量**一律在 for 外声明、循环内只赋值**（每轮先赋值再使用，防止带上上一轮残留值；`for (Xxx x : list)` 的迭代变量受语法限制除外）；需要跨轮复用的对象（`StringBuilder`/`Pattern`/`DateTimeFormatter`/累加值）同样在循环外；能用 stream 表达优先用。优化顺序固定：**SQL 与索引 → 减少往返 → 裁列裁行 → 最后才是循环内细节**；循环里查库（N+1）最致命。

**结构与分包**

18. **数据载体与业务逻辑分包**：域下建 `model/`（只放数据），枚举放 `enums/`；不建 `util`/`constant`/`interface` 这类按语法形态分的大杂烩包。
19. **不建内部类**：数据载体一律独立文件（严格私有、只服务外层一个类的实现细节除外）。
20. **协议取值用枚举**：`enums/` 包，`static {}` 建 `CODE_MAP` 查找表，**不要在 `of()` 里遍历 `values()`**。不枚举化两类：表字段映射（要拼 SQL）、纯阈值（TTL/MAX_TOKENS）。
21. **参数 >3，或同组参数在 ≥3 个方法重复 → 建上下文对象**。它只装「这次请求的事实」，不装业务规则。**Mapper 多 `@Param` 同理**：查询条件连翻页行号一起装进 `XxxQuery`（域下 `model/`，Lombok `@Builder`）单参传入，XML 直接 `#{字段名}` 引用，不逐个 `@Param` 平铺。
22. **SQL 一律落 MyBatis XML**，Java 源码禁止拼 SQL 字符串；「就拼一次」也要落 XML，参数走 `#{}`。
23. **不用 Map 套 Map 装业务数据**，建 model 类。仅两处豁免：key 由数据决定的动态列、平台 API 原始返回（边界处一次性转实体）。
24. **构造请求类 / 查询类 / payload DTO → 能用 Lombok Builder 就用，不限字段数**。① **注解按需加，不凑「四件套」**（2026-11-27 改）：默认 `@Data + @Builder` 两个就够——`@Builder` 挂在类上自带包私有全参构造，单独用能编译、能 builder。`@NoArgsConstructor` / `@AllArgsConstructor` **什么时候需要什么时候加**：需要 `new Xxx()`、需要 Jackson 反序列化（`@RequestBody` / `@JsonCreator` 之外的默认路径）、需要 MyBatis 反射实例化时才加；不加的表现是 `new` 报「无可访问无参构造」、反序列化抛 `InvalidDefinitionException`。**两条硬约束**：(a) 这俩**必须成对**——只写 `@NoArgsConstructor` 会把 `@Builder` 依赖的那个全参构造挤掉，`@Builder` 直接编译失败（`constructor Xxx in class Xxx cannot be applied to given types`），补上 `@AllArgsConstructor` 才过；只写 `@AllArgsConstructor` 则 `new Xxx()` 编译不过。(b) 判据是「**这个类有没有被 new / 被框架反序列化**」，不是「顺手凑齐四个」：纯 builder 装配的 DTO 就 `@Data + @Builder`；**Entity（MyBatis 要实例化）和 `@RequestBody` 入参 DTO 一律 `@Data + @Builder + @NoArgsConstructor + @AllArgsConstructor`**，这类少写会在运行期炸，不是可选项；② 调用侧一行 builder 链 + `build()`，字段增改只动 builder 链上一处；③ 构造过程含隐藏计算（"算上期日期"、"拷组织维度改日期"）时，把 builder 包在 Service 内部 `private buildXxxRequest(...)` 方法里，业务计算逻辑收进去；④ 纯数据拷入 Entity/DTO 时仍内联（那是字段赋值，不是语义构造）；⑤ **能用的判断标准**：这个 DTO 字段 ≥2 个且你不想写逐行 set——就上 builder。哪怕只有 2 个字段、哪怕只是"改个日期构造新请求"，builder 都比 set 清晰。⑥ **builder 链本身要抽（2026-11-26 补）**：builder 链**超过 3 行就抽成 `private buildXxx(...)`**，主方法只留「校验 → 调用 → 收尾」。判据不是"有没有隐藏计算"，是**主方法还能不能一眼读出叙事**——哪怕只有 2 个字段，一条 4~5 行的链夹在业务步骤中间也会打断阅读。**例外：方法本身就是「组装并返回一个对象」的出口**（`toXxxVO` / `from` / `of` / `buildXxx`，方法体只有判空 + builder + return）——它已经是抽出来的结果，链再长也不再往下拆，否则会变成 `buildA` 调 `buildA1` 调 `buildA2` 的套娃。反过来说，**不许把业务方法改名成 `buildXxx` 来规避这条**：判据是「除了组装还有没有业务步骤」，有步骤就抽出去，纯组装就留着。抽出来的方法参数压到 3 个以内（P0#21）：归一后的值回写到入参 DTO，只传 DTO + 少量结果变量。
25. **固定键值对构造 LinkedHashMap（SSE 协议事件 / 小 payload）→ 用 `MetaUtil.of("k1", v1, "k2", v2, ...)`**。① 判据：纯固定键值对、4~8 条、插入有序；② Java 8 没有 `Map.entry()`，`MetaUtil.of(Object... kvs)` 用 varargs 传偶数个键值对（偶数校验 + LinkedHashMap + 逐对 put）；③ 有条件 put 的（if 非空才 put）仍用显式 put——MetaUtil 不适合混合条件逻辑；④ 调用侧一行写完，代替 `new LinkedHashMap<>() + put × N`；⑤ **工具类优先**：这类复用概率高的小工具（MetaUtil、DateUtil、CollectionUtil 等）不要放 Service 私有方法，建 `report/util/` 子包放工具类。Service 只写业务逻辑，工具类职责单一、独立测试、多 Service 共享。
26. **工具类放置原则：跟主要业务关系不大的 → 都挪工具类**。Service 里只留**业务编排逻辑**（"先查数据、再算环比、最后推 SSE"这种调用流程），以下全部挪工具类：① 纯计算无状态（MetaUtil.of / 日期差值计算 / Map 转换 / 字符串处理）；② 数据结构构造（固定键值对 Map / 请求 DTO builder 封装）；③ 辅助判断逻辑（"是不是保留句式"这种从句式里抽出来的纯判断）。**例外**：直接操作主业务实体的核心计算（比如 SmartReportService 里 `buildReportText` 调 ReportMarkdownWriter 生成 Markdown 正文）保持 Service 内部——那是业务本身，不是工具。**一句话**：打开 Service 文件，你看到的应该全是"做什么"，不是"怎么算"、"怎么转"、"怎么拼"。

27. **存在性 / 匹配判断用 stream，不手写循环找第一个（2026-11-25 补）**。「数组/集合里有没有等于 X 的」「有没有满足条件的」写成一行 `Arrays.stream(arr).anyMatch(x::equals)` / `list.stream().anyMatch(...)`。手写 `for` + 命中即 `return true` + 末尾 `return false` 的版本比 stream 多 3~5 行、多 2 个出口，读的人还得自己确认「是不是找到第一个就停」。**判据**：循环能一句话说成「有没有 / 是不是全都 / 取第一个满足的」→ 用 stream；要说成「一边累加、一边改状态、还要记日志」→ 用循环，别硬塞。同一条也适用于「整串相等匹配」——`isExactWord` 那种，`Arrays.stream(wordArr).anyMatch(compact::equals)` 就是全部实现。

28. **一轮任务一个提交，body 用 `1.` `2.` `3.` 编号（2026-11-26 补）**。「一件事」= 一次任务 / 一个问题域，**不是**一个模块：同一轮改动按 `je-ai` / `je-web`、按 java / js 劈成几个提交是错的——部署时要挑多个产物、漏一个就是半套，回滚只能回一半，`bisect` 会停在前后不配套的中间态。要拆的只有**无关**改动（顺手改格式 → 单独 `style`；依赖升级 → 单独 `build`；不相干的需求 → 各自一个）。提交信息写多件事时 body 必须逐条编号，每条给「改了什么 + 为什么 + 实测数据」；**副作用**单独成条（如「必须携带 sessionId，所以前端 jsp 一起换了」——部署的人靠这条决定要一起上哪些文件）；没做完的部分末尾用 `遗留：` 说清为什么不做。并列关系才用 `-`。细则见 `references/git-convention.md` §0 / §5 / §5.1。

29. **推送前孤立编译「提交本身」，不能只编译工作区（2026-11-26 补）**。工作区编译通过 ≠ 那个提交能构建：被调用的方法定义可能还在磁盘上没进这次提交。并发改同一工作区时最易出——A 提交了自己写的调用点，B 写的定义还在 B 的工作区，远端就停在编译不过。做法：`git worktree add --detach` 临时目录检出该提交单独编译，跑完删掉（不碰别人在写的文件）。判据：**别人 clone 下来能不能构建**。

30. **改数据库列精度必须同步改 Java 类型，金额入参也是（2026-11-26 补）**。`numeric(20,6)` 的列映射成 `Integer`，MyBatis 走 `rs.getInt()` **静默截断**，`0.05` 变 `0`，不报错、不告警，账直接错；只改表不改代码、或只改代码不改表，任一边落单都丢数据。判据：**Java 类型精度 < 列精度 = 静默丢数据**。金额语义（余额 / 累计入出 / 变动额 / 单价）一律 `BigDecimal`，**入参 DTO 同样**——余额有小数后若「分配 / 回收」还限整数，用户永远回收不到 0，子账户就永远解不了绑，这是业务死锁不是显示问题。数量语义（次数 / 人数 / token 数）保持 `Integer`。细则见 `references/java-backend.md` §9、JE 平台元数据重建表的坑见 `references/je-platform.md`。

---

## 3. 通用铁律（8 条）

1. **先读后写。** 没看过同类代码就动手 = 给项目留第二种风格。禁止凭记忆补 API、凭感觉猜字段名。
2. **最小改动。** 只改必需的行，不顺手格式化/改名/升依赖。
3. **跟随现有风格。** 项目用 `Result<T>` 就用它；项目用字段注入就别改构造注入。**服从现状，不服从「最佳实践」。**
4. **不新增依赖。** 标准库或已有依赖能解决就不引包。
5. **不为一次调用造抽象。** 没有第二个调用点，不抽接口/工厂/策略/Manager。
6. **不吞异常。** 空 `catch` 一律不合格。
7. **不虚报完成。** 没编译不说「通过」，没跑不说「已验证」。
8. **注释写「为什么」。** `// 设置用户ID` 直接删。

---

## 4. 数据载体：禁止裸动态容器

`List<Map<String, Object>>`、裸 `dict`、`Record<string, any>`、`map[string]interface{}` —— **默认不合格**。

| 语言 | 禁止 | 该写成 |
|---|---|---|
| Java | `List<Map>` / `Map` 当入参或返回 | Entity / VO / DTO |
| Python | 裸 `dict` 表示业务对象 | `dataclass` / `TypedDict` / Pydantic |
| TypeScript | `Record<string, any>` / `any` | `interface` / `type` |
| Go | `map[string]interface{}` | struct |

- **判据**：key 在写代码时是否已知？已知 → 必须建类型；未知（列集由配置决定）→ 允许，但泛型写全 + 注释说明原因 + 在边界内消化，不许传到对外接口。
- **泛型能写全就写全**：`BaseRespResult<LoginLogSummaryResult>`，禁止裸 `List` / `Map` / `BaseRespResult` 一路往上传。
- 完整讨论（含为什么、唯一豁免场景、自查清单）见 `references/java-backend.md` 第 10 节。

---

## 5. 语言要点（细节见分册）

| 场景 | 一句话要点 | 分册 |
|---|---|---|
| Java / Spring | Controller 只接参返回、Service 管事务、Mapper 管数据 | `java-backend.md` |
| SQL Server | 显式 `JOIN...ON`；大表 `EXISTS` 优于 `IN`；重复子查询抽 CTE | `sql.md` + `sql-dialects.md` |
| 链式 / Stream | 集合批处理用 Stream；单次查找别用；lambda 不许有副作用 | `style-chain.md` |
| Vue 2 前端 | **存量维护**；组件 ≤300 行；`v-for` 必带业务 key；定时器/echarts 必须销毁 | `frontend-vue2.md` |
| 接口设计 | 统一 `BaseRespResult`；**成功码是 `"1000"` 不是 200** | `api-design.md` |
| Git 提交 | 一个提交一件事；`type: 中文描述`；两个仓库别混 | `git-convention.md` |
| JE 平台 | `ConditionsWrapper` 能力边界、`selectSql` 的坑、多表必须手写 SQL | `je-platform.md` |

---

## 6. 验证纪律

| 项目 | 最低验证 |
|---|---|
| Java/Maven | `mvn -q compile`，涉及逻辑再 `mvn -q test` |
| Java/Gradle | `./gradlew compileJava -q` |
| Python | `python -m py_compile <file>`，有测试跑 `pytest -q` |
| Node/TS | `npx tsc --noEmit` 或 `npm run build` |
| 前端页面 | 起服务实际打开看一次 |
| SQL | 测试库先 `SELECT` 验数，改数据前备份/事务 |
| Shell | `bash -n` 语法检查 + 小样本试跑 |

**汇报三态**：已验证（贴命令+输出）/ 部分验证（说清边界）/ 未验证（说明原因）。
「应该能跑」「逻辑上没问题」「已优化」——禁止出现。

**主动应用**：本册规则（常量类、`Boolean.TRUE` / `FALSE`、工具类、包装类等）由代理写代码时**主动执行**，不等用户提醒；拿不准先查本册；用户纠正过的写法记入本册，不犯第二次。

---

## 7. 汇报格式（强制）

```
改了什么：<文件 → 具体变更，一行一个>
为什么：<对应需求/根因>
验证：<命令 → 结果>  或  「未验证：<原因>」
风险/遗留：<未覆盖的分支、需人工确认的点>
```

有 3 个文件改动就列 3 行，不写「优化了多处逻辑」。

---

## 8. 分册索引

**按场景只读该读的那一份。**

| 场景 | 分册 |
|---|---|
| 要细究某条 P0、判断自己的写法算不算违规 | `p0-detail.md` |
| 写/改 Java 后端 | `java-backend.md` |
| 写/改 JE 平台的数据访问、Controller | `je-platform.md` |
| 写/改 SQL | `sql.md`（方言 `sql-dialects.md`） |
| 写/改 Vue 2 前端页面 | `frontend-vue2.md` |
| 新增或改接口 | `api-design.md` |
| 提交代码、写 commit message | `git-convention.md` |
| 链式 / Stream / Optional 风格 | `style-chain.md` |
| 要看反面案例、验证细节 | `anti-patterns.md` |
| 用户要求 review diff/MR | `review.md` |
| 用户要求安全审查 | `security-review.md` |
| 写 Web 代码需安全基线 | `security-general.md` → `security/<lang>-<framework>-<stack>-security.md` |
| 用户直接要求调试/定位根因 | `debug.md` |
| 用户完整原始规则（含需求处理偏好） | `user-rules.md` |

---

## 9. 边界

- 专用报表模板（如 `.rpx`）解析 → 用对应的报表解析工具，本文只约束里面的 SQL 写法。
- Office 文档/表格生成 → 用对应 Office 技能。
- 本文管：**代码怎么写、怎么改、怎么审、怎么验证**。
