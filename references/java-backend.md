# Java / Spring Boot 后端规范

融合自 Codex `java-dev`（SKILL.md + conventions.md + spring-boot.md）。
**先做一件事：看项目实际的包结构。下面的结构是默认期望，不是强制真相。项目已有一套就服从项目。**

---

## 1. 分层

```
Controller → Service → Mapper → DB
     ↓          ↓
   DTO/VO    Entity
```

| 层 | 只做 | 绝不做 |
|---|---|---|
| Controller | 接参、`@Valid` 校验、调 Service、返回 `Result<T>` | 写业务逻辑、拼 SQL、try-catch 组装返回 |
| Service | 业务编排、事务边界 | 直接拼 HTTP 响应、依赖 `HttpServletRequest` |
| Mapper | 数据访问 | 业务判断、跨表事务 |

### 分层深度按需求定档

分层是给复杂度准备的，不是给「架构感」准备的。动手前先定档，档位错了，后面怎么改都别扭。

| 档 | 场景 | 该有的结构 | 明确不要 |
|---|---|---|---|
| 平铺 | 单表 CRUD、简单查询、参数透传 | `Controller` 直接调 `Service` 的一个方法，5~15 行 | 在接口 + impl 之外再加 `Manager` / `Handler` / `Factory` / `Assembler` / `Validator` |
| 分步 | 多步骤业务：校验 → 计算 → 落库 → 通知 | 主方法只做叙事（3~7 步调用），每步一个 `private` 方法 | 为每一步建类，或为每一步建接口 |
| 扩展 | 真有两个以上实现，或变体由配置决定 | 接口 + 实现类 / 策略枚举 | 只有一个实现的「预留扩展点」 |

判定问句：**把下一个需求说出来，它打在哪一层？** 平铺档一句话就够（「改 Service 那个方法」），扩展档也说得出（「加一个实现类」）。要是「每层都得动一点」，档位就错了。

**允许保留的小方法**：只被调一次，但能命名一个独立业务概念（如「按日龄筛选」）、删掉后主方法开始嵌套——保留。判据是「删了之后读者得重新理解一段逻辑」，不是「这方法有几行」。这是 P0#3「全否 → 内联」的豁免口，两者冲突时以主方法叙事性为准。

```java
// 平铺档，够了。需求本身就是一句话
@PostMapping
public BaseRespResult<String> save(@RequestBody FarmDTO farmDTO) {
    return BaseRespResult.success(farmService.save(farmDTO));
}
```

## 2. 新建模块的生成顺序

1. `Entity`（`@TableName` / `@TableId` / `@TableLogic` / `@TableField(fill=...)`）
2. `Mapper`（MyBatis-Plus `BaseMapper<T>` 优先，复杂 SQL 才写 `@Select` 或 XML）
3. `DTO` / `VO`（请求 / 响应分离；不要让 Entity 直接出网关）
4. `Service` 接口 + `impl`
5. `Controller`

## 3. 命名

| 类型 | 规则 | 例 |
|---|---|---|
| 类 | PascalCase | `UserService` `OrderController` |
| 方法/变量 | camelCase | `getById` `userName` |
| 常量 | UPPER_SNAKE | `MAX_RETRY_COUNT` |
| 包 | 全小写连续 | `com.example.user` |
| 查单条 | `getXxx` / `findXxx` | `getById` |
| 查列表 | `listXxx` / `queryXxx` | `listByUserId` |
| 分页 | `pageXxx` | `pageByCondition` |
| 新增 | `insert` / `save` | |
| 更新 | `update` | |
| 删除 | `delete` / `remove` | |

**Mapper 方法名要跟项目现有的一致。** 项目全用 `list*`，你别造 `selectList*`。

### 变量命名（用户 P0 第 6 条，硬性）

| 类型 | 后缀 | 例 |
|---|---|---|
| 列表 / 数组 | `List` / `Arr` | `orderList`、`idArr` |
| Map | `Map` | `userMap` |

- 常量 `private static final` + `UPPER_SNAKE_CASE`
- 禁止 `a`/`b`/`c`/`m`/`ev` 一类命名
- 豁免：JSON / SSE 等协议字符串的 key 不算变量名
- **注意区分**：Mapper **方法名**用 `listXxx`（`listByUserId`），**变量名**用 `xxxList`（`orderList`）——两者不冲突
- ⚠️ 全局重命名防子串误伤：`rows` → `rowList` 会把 `throws` 变成 `throwrowList`，改完必须 `mvn -q compile` 验证

## 4. 类结构顺序

1. 静态常量 → 2. 实例变量 → 3. 构造 → 4. 公共方法 → 5. 私有方法

## 5. Controller 模板

```java
@RestController
@RequestMapping("/api/user")
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;

    @GetMapping("/{id}")
    public Result<UserVO> getById(@PathVariable Long id) {
        return Result.success(userService.getById(id));
    }

    @PostMapping
    public Result<Long> create(@Valid @RequestBody UserCreateDTO dto) {
        return Result.success(userService.create(dto));
    }
}
```

要点：`@Valid` + JSR-303 注解做参数校验；统一 `Result<T>` 包装；不写业务逻辑。

## 6. Service

- 接口 + `impl/` 实现类，`@Service`
- 事务：`@Transactional(rollbackFor = Exception.class)`
- 注入：**跟随项目现状用字段 `@Autowired`**（实测 `com.pigdata` 下绝大多数 Controller/Service 都是字段注入，`@RequiredArgsConstructor` 仅 4 处）。同一模块内不许混用两种风格——别在新类里单独上构造注入，否则同一个包里出现两套写法。

## 7. 代码风格

- 缩进 4 空格，不用 Tab；单行 ≤ 120 字符
- Lombok：`@Data` `@Builder` `@RequiredArgsConstructor` `@Slf4j`（项目没用 Lombok 就别引）；实体/DTO 默认 `@Data + @Builder`，无参/全参构造按需成对加（见下条）
- `@Builder`：**构造请求类 / 查询类 / payload DTO，能用就用，不限字段数**。注解**按需加，不凑四件套**（2026-11-27 改）：默认 `@Data + @Builder` 就够（`@Builder` 自挂包私有全参构造，单独用可编译）；`@NoArgsConstructor` / `@AllArgsConstructor` 只在需要 `new Xxx()` / Jackson 反序列化 / MyBatis 实例化时才加，且**必须成对**——只写 `@NoArgsConstructor` 会把 `@Builder` 依赖的全参构造挤掉，编译报 `constructor Xxx in class Xxx cannot be applied to given types`；只写 `@AllArgsConstructor` 则 `new Xxx()` 编译不过。Entity 与 `@RequestBody` DTO 因为一定要被框架实例化，固定 `@Data + @Builder + @NoArgsConstructor + @AllArgsConstructor`。价值：字段增改只动 builder 链上一处，不用改每一行 set。哪怕只有 2 个字段、只是"改个日期构造新请求"，builder 都比 set 清晰。构造过程含隐藏计算时（"算上期日期"、"拷组织维度改日期"），把 builder 包在 Service 内部 `private buildXxxRequest(...)` 方法里。纯字段赋值拷入 Entity/DTO：**builder 链超过 3 行就抽**（`builder()` + 字段 + `build()` 合起来算行数）——判据不是"有没有隐藏计算"，而是"这条链会不会把主方法的叙事挤断"（2026-11-26 补：一条 4~5 行的 builder 夹在两段业务步骤中间，读者要跨过它找主线；哪怕只有 2 个字段也一样）。

**例外（2026-11-26 补）**：方法本身就是「组装并返回一个对象」的出口时不再拆——`toXxxVO` / `from` / `of` / `buildXxx`，方法体只有判空 + builder + return，它已经是抽出来的结果，再拆就是 `buildA → buildA1 → buildA2` 的套娃。反过来也不许把业务方法改名成 `buildXxx` 规避这条，判据是「除组装外还有没有业务步骤」。抽出来的方法参数压到 3 个以内，归一后的值回写 DTO 只传 DTO + 少量结果变量。对外入口仍留语义化静态工厂（`from` / `of`），不直接把 `builder()` 当公共构造入口。**详见 CODING.md 第 24 条**
- **方法 ≤ 80 行**；主方法保持叙事性（3~7 步调用或 ≤ 40 行），不是越短越好
- **嵌套 ≤ 2 层**，超了用卫语句提前 `return`
- **集合返回空不返回 null**（`Collections.emptyList()`）
- **魔法值常量化**
- 公共方法写 Javadoc（用途 / 参数 / 异常）；函数体内注释只写"为什么"
- 私有方法返回 `null` 表示校验通过、返回错误串表示失败——仅在项目已是这个约定时沿用

## 8. 异常与日志

- 业务异常用自定义 `BusinessException`（或项目已有的）
- 全局异常处理：`@RestControllerAdvice`
- 不吞异常，至少 `log.error("xxx", e)`
- `@Slf4j`；info/debug/error 分级；日志带业务标识（userId / orderId）
- **日志用 `{}` 占位符，不拼字符串**：`log.info("user {}", userId)`，不是 `log.info("user " + userId)`
- **对外错误消息用中文，技术细节（堆栈、内部标识）进日志**

## 9. 数据库映射

- 表/字段 snake_case → 实体 camelCase
- MyBatis-Plus：`@TableName`、`@TableId(type = IdType.AUTO)`、`@TableLogic`、`@TableField(fill = FieldFill.INSERT)`
- 分页统一 `Page<T>`
- 金额用 `BigDecimal`，禁用 `double`

### 金额精度：表列与 Java 类型是一对，必须一起改（2026-11-26 补）

踩过的坑：表列已经是 `numeric(20,2)`，Java 里映射成 `Integer` → MyBatis 调 `rs.getInt()` 对 decimal **静默截断**，`0.05` 变 `0`，不报错、不告警，账目直接错。判据一句话：**Java 类型精度低于列精度 = 静默丢数据**。

反向也别侥幸：列是 `int`、Java 是 `BigDecimal` 能读（向上兼容），但只要写一次小数，列就把小数截掉。所以**两边必须同批上线，不能只改一边**。

改造清单（一次改完，别只改余额）：

| 层 | 要动的 |
|---|---|
| 表 | 余额 / 累计入出 / 流水变动额 / 流水变动后余额 / 单价 → `numeric(20,6)` |
| 载体 | Entity / VO / DTO / Query 对应字段全改 `BigDecimal`，**入参 DTO 同样** |
| Dao | 返回金额的方法 `Integer` → `BigDecimal`；`SUM(...)` 的 `resultType` 尤其容易漏 |
| Service | 比较用 `compareTo`；取负用 `negate()`；`int` 入参用 `BigDecimal.valueOf(int)` 显式转换 |

**入参必须一起改，这是业务问题不是显示问题**：余额出现小数后，若「分配 / 回收」仍限制整数，用户永远回收不到 0（比如余额 0.95），子账户就永远解不了绑。最小额校验也要从「>= 1」放宽到「> 0」。

**数量语义不要跟着改**：次数、人数、token 数保持 `Integer`，只有金额/单价用 `BigDecimal`。

**验证**：`mvn compile` 只证明类型对得上。精度是否真生效，要在测试库实扣一笔小数（如 `-0.05`）再回读——`132.000000 - 0.05 = 131.950000` 才算过。

## 10. 数据载体：禁止裸 `List<Map>`

> **这条是硬性拦截。** `List<Map>` / `List<Map<String, Object>>` 作为 Mapper / Service 的返回类型，默认不合格。

### 为什么禁

| 问题 | 后果 |
|---|---|
| 字段名是字符串 | SQL 别名写错、表字段改名，**编译期不报**，运行时才炸或静默返回 null |
| 类型全丢 | 拿到的是 `Object`，每处都要 `(BigDecimal)` 强转，转错就是 `ClassCastException` |
| 无补全无重构 | IDE 无法提示 key，改一个字段得全局搜字符串 |
| 空值陷阱 | 列不存在返回 `null` 而不是报错，排查成本极高 |
| 调用方靠猜 | 下一个接手的人不知道这个 Map 里到底有什么 key |
| 无文档 | 接口契约变成"你自己看 SQL" |

**用 Map 的本质是"不想搞清楚字段"**——和虚构字段名是同一类逃避，只是一个编了假名字，一个干脆不起名字。

### 正确做法

**单表查询 → 返回 Entity：**
```java
public interface OrderMapper extends BaseMapper<Order> {
    List<Order> listByUserId(@Param("userId") Long userId);
}
```

**多表 Join / 只取部分列 → 建 VO（投影对象）：**
```java
// OrderSumVO.java
@Data
public class OrderSumVO {
    private Long orderId;
    private String customerName;
    private BigDecimal totalAmount;
}

// Mapper
List<OrderSumVO> listOrderSum(@Param("batchId") Long batchId);
```
列少也不要紧，3 个字段的 VO 也比 Map 强。VO 就是契约。

**注意**：MyBatis 自动映射要求 `mapUnderscoreToCamelCase=true`（Spring Boot 默认开）。列名 `customer_name` → 字段 `customerName` 自动对上；用别名时保证别名与字段名一致。

### 唯一允许的场景

**列集在编译期无法确定**——典型是动态报表、行列转置、由配置决定输出哪些列。

即便如此也必须满足：

1. 泛型写全：`List<Map<String, Object>>`，**不许裸 `List<Map>`**
2. Mapper 方法上加注释说明**为什么**不能用 VO（"列由报表模板配置决定"）
3. 在 Service 边界内消化掉，**不许泄漏到 Controller 对外响应**
4. 优先考虑替代方案：列集有限且可枚举 → 建宽 VO；列集来自配置 → 用 `LinkedHashMap` 保序并写清 key 契约

### 参数侧同理

- 方法参数超过 3 个、或会被多处传 → 建 DTO，**不用 `Map<String, Object>` 传参**。
- MyBatis 的 `@Param` 多参数是标准做法，不算 Map 传参。
- 动态条件查询用 `QueryWrapper` / `LambdaQueryWrapper`，不拼 Map。

### 自查

```
[ ] Mapper 有没有返回 List<Map> / Map<String,Object>？
    → 有：能不能改成 Entity 或 VO？能就改，不能就按"唯一允许的场景"四条补齐
[ ] Service 方法有没有收 Map 当入参？（超过 3 个键就该建 DTO）
[ ] Controller 有没有把 Map 直接当响应体返回？
[ ] SQL 别名有没有和 VO 字段名对上？mapUnderscoreToCamelCase 开了吗？
```

## 11. 泛型与函数式能力边界

> 这几项不是「能不能用」，是「什么情况不许用」。本项目实测：`@FunctionalInterface`、`<? extends>`、`<T, R>` 泛型方法均为 **0 使用**；可变参数仅 8 处，全是 `String...` 同类型场景。**跟随现状，不主动引入。**

| 能力 | 允许 | 禁止 |
|---|---|---|
| 可变参数 | 同类型、语义天然成组：`firstNotEmpty(String... values)`、`dels(String... keys)`、日志 / 批量操作 | 拿它顶替参数对象——不同类型参数 ≥3 个仍走 P0#21 上下文对象；`Object...` 一律不用（等于放弃类型检查） |
| 泛型方法 | 框架层统一执行器 / 模板方法，确实存在多种返回类型 | 业务 Service 写 `<T, R> R execute(T req)` 这类编排；返回一律 `BaseRespResult<具体类型>`，不用泛型占位符糊弄 |
| 通配符 | 入参消费集合：`void fill(List<? super Order> targetList)` | 出现在返回类型：`List<? extends Order>` 会让调用方拿不到具体类型，等于自废泛型 |
| 函数式接口 | JDK 内置 `Function` / `Consumer` / `Supplier` / `Predicate` | 自造 `@FunctionalInterface`；现有 JDK / hutool 能表达就不新增 |

判据一句话：**泛型是为了让调用方少强转，不是为了写得「高级」。** 加一层泛型后如果没让任何一处少写 `(Order)`，就不该加。

## 12. 配置

- 配置进 `application.yml`，不硬编码
- 环境分离：`application-dev.yml` / `application-prod.yml`
- 敏感信息走环境变量或配置中心，**不写进代码**

## 13. 常用依赖（按需，别多引）

| 功能 | 依赖 |
|---|---|
| Web | `spring-boot-starter-web` |
| 校验 | `spring-boot-starter-validation` |
| DB | `mybatis-plus-boot-starter` 或 `spring-boot-starter-data-jpa` |
| Redis | `spring-boot-starter-data-redis` |
| 工具 | `lombok`、`hutool-all`（项目已有才用） |
| 测试 | `spring-boot-starter-test` |

## 14. 构建命令

- 有 wrapper 用 wrapper：`./mvnw`
- 编译 `mvn -q compile` / 测试 `mvn -q test` / 打包 `mvn package -DskipTests` / 运行 `mvn spring-boot:run`
- Gradle：`./gradlew compileJava -q` / `./gradlew test`

**改完必须编译。** 只改一个 getter 也要编译。
