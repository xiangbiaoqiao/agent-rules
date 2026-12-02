---
name: coding-standard
description: 写代码前必须加载的统一编码规范。凡是新增或修改代码、新增 Controller 或接口、写 Mapper 或 SQL、写实体与 DTO、重构、修 bug 的任务，都必须先调用本技能读取规范全文再动手。不用于纯问答、查资料、写文档。
---

# 写代码的强制流程

## Step 1：先读规范，不允许凭记忆写

用 Read 工具读取，按顺序：

1. `~/.agent-rules/CODING.md` —— 通用规范唯一权威，必读全文
2. 按任务类型追加读分册（`~/.agent-rules/references/`）：
   - Java 后端 / Controller / Service / Mapper / 实体 → `java-backend.md`、`api-design.md`
   - 表设计 / SQL → `sql.md`
   - 写测试 → `testing.md`
   - 交付前自查 → `anti-patterns.md`、`review-checklist.md`

读不到文件就停下来告诉用户，不许假装读过。

## Step 2：先确认项目现状

- 进哪个仓库，先读该仓库的 `AGENTS.md`
- 新代码跟随所在包现有写法（注入方式、命名后缀、返回体、SQL 位置）
- 不拿外部最佳实践覆盖项目现状；与规范冲突时按 CODING.md §0 优先级裁决

## Step 3：交付前逐条自检

- [ ] 主方法 3~7 步叙事，方法 ≤80 行，嵌套 ≤2 层
- [ ] 集合变量带 `List` / `Map` 后缀，无裸 `List<Map>`
- [ ] 数据载体在 `model/` 子包，不建内部类
- [ ] 入参 ≥2 个建 `XxxQueryDTO`；DTO/Query 能用 `@Builder` 就用，不限字段数
- [ ] 注解按需加：默认 `@Data + @Builder`；`@NoArgsConstructor` / `@AllArgsConstructor` 要 new / 反序列化才加且必须成对（Entity、`@RequestBody` 固定全加）
- [ ] 新 Controller 用 `@RestController`；注入用字段 `@Autowired`
- [ ] 返回 `BaseRespResult<具体类型>`，泛型写全
- [ ] SQL 写在 XML，Java 不拼 SQL；集合返回空不返回 null
- [ ] 日志用 `{}` 占位，不字符串拼接
- [ ] 已编译或已运行；没跑过不许说「完成」

## Step 4：按四段汇报

改了什么 / 为什么 / 验证 / 风险。验证段写出实际执行的命令与结果，不能只写「已测试」。
