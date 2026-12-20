# 004: 收集函数族 fn-collection（join/count 形态一，expression-eval v4.0）

- 状态：integrated（2026-12-20 转正，与提案 005 并同一提交完成转正三步，记录见文末）
- 提案期用例：已迁入 `corpus/expression-eval/v4.0/fn-collection.json`（提案期目录随之删除）
- 关联：spec `need20261220-4be0-20261220-c9a6-builtin-function-expansion.md`（实现决策 1/3、验收场景 FR-1/FR-2 与异常流 need E1–E4 对应用例）；调研 20261220-c050 §Q1 形态一判定；姊妹提案 [005](005-fn-string.md)（同轮 fn-string 精简集）；薄规格 `spec/expression.md`
- 摘要：expression-eval 新增收集函数族模块 `fn-collection`：`join(数组路径, '属性名', '分隔符')` 取列拼接 + `count(数组路径)` 计数，「数组路径 + 属性名/分隔符常量参」的形态一写法（Liquid `map`+`join`/Airtable `ARRAYJOIN`/飞书 `CONCATENATE` 同形佐证，调研来源 6/7/8）；「容器落参数位 = `expression_type_mismatch`」按函数签名开例外——fn-collection 首参要求数组值，标量落该位反向 `expression_type_mismatch`；外壳文法/路径文法/实参文法零改动（路径 `users` 本身合法，变更点仅在签名/求值语义层）。语义变更走 expression-eval 主版本 v3.0 → **v4.0**（`GOVERNANCE.md` §3.1/§4）。

## 动机

证书/单据类模板要在单元格内输出「名单：张三、李四」「共 N 名学员」。现役四函数闭集（date/number/fixed/percent）装不下数组：数组落标量位即 `expression_type_mismatch`（`path:type-mismatch-array-at-scalar`）、具名段穿数组静默空串（数组中途下钻 = 缺字段信号），字符串函数族整族缺席——唯一出路是宿主往 dataset 塞预拼接/预聚合字段，语义被推出语料权威面、一致性靠宿主自律（need 20261220-4be0 问题陈述；调研 20261220-c050 §Q1）。

形态选择：形态一（属性名常量参）文法零改动——路径 `users` 本身合法、实参文法不动，变更点仅在「函数参数位容器值」的签名/求值语义划界 + 新 `fn-<族名>` 模块（§3.1 常规提案通道）；形态二（`users[].name` 收集后缀）触碰路径文法禁改面（§2.6，元提案成本）已被 need D1 拍板不做；嵌套调用形态（`join(map(users,'name'))`）触碰外壳调用文法且收益重复，调研已否。

## 语料影响

- 涉及契约与模块文件：`expression-eval` / `fn-collection`（**新模块文件**，`GOVERNANCE.md` §3.1 函数族单列）；**主版本 v3.0 → v4.0**，v3.0 目录冻结不动；v4.0 = 六模块文件全量快照（shell/path/fn-date/fn-number 的 cases 逐字节承 v3.0，fn-collection/fn-string 新增）；
- 用例变化：fn-collection 新增 19 例（提案期用例集逐条迁入），钉面——
  | 用例 | 钉点 |
  |---|---|
  | join-multi-element | 正形态：2 元素数组 + 属性名 + 分隔符 → 「张三、李四」 |
  | join-single-element | 单元素无分隔符 |
  | join-empty-array-empty | 空数组 → 空串 |
  | join-missing-element-field-placeholder | 元素缺属性 = 空串占位、分隔符照常（need E2 倾向形态钉定：中位缺失 → 「张三、、王五」） |
  | join-null-element-placeholder | 元素为 null 同缺属性占位（尾位缺失 → 「张三、」） |
  | join-attribute-miss-empty-signal | 属性名不命中全元素 = 输出空串不报错（need E3 缺字段信号面） |
  | join-first-arg-missing-empty-signal | 首参路径未命中 = 空串信号（need E1，join 侧） |
  | join-first-arg-null-empty-signal | 首参 null 同缺字段信号 |
  | join-first-arg-scalar-type-mismatch | 标量落数组位 = `expression_type_mismatch`（反向划界，spec 实现决策 1） |
  | join-deep-path-column-type-mismatch | 深路径列写法解析为标量落数组位 = `expression_type_mismatch`（need E4 指回非目标，不静默降级） |
  | join-one-arg-syntax-error | 字面单参简写形态先中 3 参必填签名 = `expression_syntax_error`（深路径双例并存的文法侧分例，spec §8 引用） |
  | join-object-type-mismatch | 对象落数组位 = `expression_type_mismatch`（首参要求数组，对象非数组） |
  | join-second-arg-path-syntax-error | 第二参写路径（非字符串字面量）= `expression_syntax_error`（先例 `date-second-arg-path`） |
  | join-third-arg-number-syntax-error | 第三参写数字（非字符串字面量）= `expression_syntax_error`（先例 `date-second-arg-number-syntax-error`） |
  | join-two-args-syntax-error | 分隔符必填（3 参），缺实参 = 参数个数不符 |
  | count-two-elements | 正形态：2 元素 → 「2」 |
  | count-empty-array-zero | 空数组 → 「0」（有空数组与缺数组是两个信号） |
  | count-missing-empty-signal | 首参未命中数组 = 空串信号（need E1，count 侧形态钉定：空串，继承缺字段分轴，spec 备注 6 终裁授权） |
  | count-scalar-type-mismatch | 标量落数组位 = `expression_type_mismatch`（与 join 同划界） |
- 语义钉定裁决（提案期终裁，spec 备注 6 授权）：join 元素缺属性 = **空串占位、分隔符照常**（有任一非空取值时）；属性名不命中全元素（无任何非空取值）= **输出空串**（与缺字段信号同形，「无物可拼」不作分隔符残渣输出）；count 首参未命中 = **空串**（继承缺字段分轴——空串 = 「无此数组」、`0` = 「有数组且为空」，两形态分例钉死）；
- 首参划界例外面：fn-collection 首参求值允许数组值终端（既有「容器落参数位 = `expression_type_mismatch`」在此位按签名开例外）；对象/标量落该位反向 `expression_type_mismatch`；fn-number 族现钉不动；
- 元素取值字符串化复用 §2 路径字符串化（null → 空串、整数直书、浮点最短往返）；
- 注册表：**无新 code**（`expression_syntax_error` / `expression_type_mismatch` 复用，`GOVERNANCE.md` §3.4 零新 code）、无新保留名、**新模块文件 `fn-collection`**（转正时 `SUPPORT-SURFACE.md` §2 注册表增行）；
- 提案期不占 contract 版本、不进合规集（`GOVERNANCE.md` §7）；用例文件 meta.contract 预写目标版本 `expression-eval v4.0`，双写互检自迁入 v4.0 目录起生效（先例提案 003）。

## 薄规格影响

`spec/expression.md` 需正文承接（转正时合入）：

- **新增 §5 前的族条目**（§4 与错误汇总之间）：fn-collection 签名与语义节——join 3 参必填、第二/三参须字符串字面量（先例 date 第二参）、count 1 参；首参数组值例外与标量/对象反向 mismatch 划界；元素缺属性/null = 空串占位、分隔符照常；全元素取值皆空（含属性名不命中）= 空串；首参未命中/null = 空串信号；count 输出 = 元素数十进制直书、空数组 `0`、缺失空串。
- **§0 总览**：内建函数闭集行「v1 四函数」扩为现役闭集表述（fn-collection/fn-string 随 v4.0 收编，扩充只走提案 + 主版本不变）。
- **§5 错误分类汇总**：两族落既有三 code 的归位表述（签名/文法错并入 `expression_syntax_error`、类型错复用 `expression_type_mismatch`），零新 code。
- **头部**：标题与权威指针版本号 v2.0 → v4.0 补正（调研 20261220-c050 §遗留① 漂移信号，随本转正 PR 顺带完成）。

## 备选与取舍

- **备选一（被否）：形态二收集后缀 `join(users[].name, '、')`**——触碰 §2.6 路径文法禁改面，元提案修 GOVERNANCE + 双契约风险 + 三端解析内核重写（调研 §Q1 两级成本）；need D1 拍板不做，指回非目标。
- **备选二（被否）：宿主预拼接/预聚合字段**——语义推出语料权威面、三端一致性靠宿主自律，恰是本仓要消灭的形态（need 问题陈述原话）。
- **备选三（被否）：count 缺失输出 `0`**——「无此数组」（缺字段信号）与「有数组且为空」（`0`）是两个不同事实，合并成 `0` 会让「字段拼错」静默变成合法的零计数输出；继承缺字段空串分轴（spec §0 值面宽松）把拼错暴露为空串，与 join 同轴。提案期用例 `count-missing-empty-signal` 钉定，spec 备注 6 授权终裁。
- **备选四（被否）：元素缺属性整串报错**——违反值面宽松分轴（数据逐行变化，某行缺键不炸整批）；空串占位 + 分隔符照常使单行缺失退化为占位而非整批失败（need A2 倾向形态）。
- **备选五（不进本轮，记演进位）：sum/min/max 聚合、多列组合、属性名参扩路径参**——need 范围只点名 join/count（need D2）；属性参扩路径参（`join(users, 'profile.name', '、')`）属形态一表达力扩充，等点名后走新一轮主版本（调研 §Q1 形态一自然延伸位）。

## 转正记录

- 转正提交：工票 20261220-d166（canvas-semantics 仓，2026-12-20；提案态三件套先行、转正一个提交，与提案 005 同提交；语料先行 → go-canvas runner 红（49/49 用例未知函数 fail-fast 命中，七函数均不在 v3.0 白名单，提案期实证）→ 实现票接线 → 绿，go/php 实现重签随接线票记账）。
- 语料落点：`corpus/expression-eval/v4.0/` 全量快照六模块（shell/path/fn-date/fn-number 的 cases 逐字节承 v3.0、期望值零变化 + fn-collection 19 例 + fn-string 30 例迁入）；提案期目录 `corpus/proposals/004-fn-collection/` 迁入后删除。
- 薄规格登记：`spec/expression.md` 头部与权威指针 v2.0 → v4.0 补正（调研 20261220-c050 §遗留①漂移随本转正顺带完成）；§0 内建函数闭集行扩至 11 函数；§1 函数名空间白名单表述同步；§5 错误分类追加两族零新 code 归位行；新增 §8 fn-collection 族节。落位说明：族节编排在 §5 错误汇总之后（§8/§9）而非「§4 与错误汇总之间」的初稿编排——保 §5/§6/§7 章节号与其内外部引用零迁移（corpus/README 等仓内指针不断链），代价 = 函数节与 fn-date/fn-number（§3/§4）不连续。
- 注册表登记：`SUPPORT-SURFACE.md` §2 expression-eval 版本规范形升至 `v4.0` + 模块注册表增 `fn-collection`/`fn-string` 两行（§3 示例声明同步）；**无新 code**、无新保留名（`spec/error-codes.json` 零改动）。
- 钉定终裁（spec 备注 6 授权通道）：join 元素缺属性 = 空串占位、分隔符照常（need A2 倾向形态照准）；属性名不命中全元素 = 空串（need E3 缺字段信号面照准）；count 首参未命中 = **空串**（need A1 两可形态裁决为空串——「无此数组」与「有数组且为空 = `0`」两信号分例钉死，`count-missing-empty-signal` / `count-empty-array-zero`）；深路径列写法 = 标量落数组位 `expression_type_mismatch`（need E4 不静默降级照准，单参简写形态先中参数个数不符、双例并存钉面）。
- 实现仓重签状态：php-canvas-next（求值权威端，仓外）与 go-canvas 随接线票实现七函数 + pin 移动后重签 `support-surface.json`（expression-eval v3.0 → v4.0）——spec 实现决策 7 外部依赖，转正语料即其实现输入；canvas-web（编辑器画像，仅 scan）零改动。
