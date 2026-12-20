# 005: 字符串函数精简集 fn-string（upper/lower/trim/substr/replace，expression-eval v4.0）

- 状态：integrated（2026-12-20 转正，与提案 004 并同一提交完成转正三步，记录见文末）
- 提案期用例：已迁入 `corpus/expression-eval/v4.0/fn-string.json`（提案期目录随之删除）
- 关联：spec `need20261220-4be0-20261220-c9a6-builtin-function-expansion.md`（实现决策 2、验收场景 FR-3 与 substr 文法错异常流）；调研 20261220-c050 §Q2 雾区字符串函数族边界（第一层快车道候选①）；姊妹提案 [004](004-fn-collection.md)（同轮 fn-collection）；薄规格 `spec/expression.md`
- 摘要：expression-eval 新增字符串函数族模块 `fn-string`，收编精简集五函数：`upper(path)` / `lower(path)` / `trim(path)` 各 1 参，`substr(path, start[, length])` 2–3 参（start/length 无符号整数数字字面量，length 缺省 = 到串尾），`replace(path, 'from', 'to')` 3 参全部替换为初始语义——字符串函数族整族缺席是调研 §Q2 雾区最高频点名项（9/12 产品、业界兼容好），本提案按精简集起步（need D3 最小集），边缘语义（空值/越界/未命中/多字节字符）归提案期用例钉定。语义变更走 expression-eval 主版本 v3.0 → **v4.0**（`GOVERNANCE.md` §3.1/§4，与提案 004 并一个转正 PR）。

## 动机

模板作者要对字段值做大小写规整（证书等级 `gold` → `GOLD`）、编号截取（`A2026-001` 取年份段）、字符替换（别名/错别字规整），现役四函数闭集无任何字符串变换面，只能宿主预处理。调研 20261220-c050 §Q2：字符串函数族是 12 产品中 9 家提供的最高频函数族，且 thin-spec §7 雾区清单已显式列名「字符串函数族」为提案通道候选——本提案按预告通道收编精简集五名（need D3：upper/lower/trim/substr/replace，命名本 spec 拍板、白名单无占用实证 2026-12-20）。

精简集边界（need A3）：不含补位对齐（padStart/padEnd）、长度（length）、拆分（split）、查找定位（indexOf）等——同族成员可增量（加用例 + 主版本），真有反馈再加。

## 语料影响

- 涉及契约与模块文件：`expression-eval` / `fn-string`（**新模块文件**，`GOVERNANCE.md` §3.1 函数族单列）；**主版本 v3.0 → v4.0**（与提案 004 同一版本目录，两族并一个转正 PR）；v4.0 = 六模块文件全量快照；
- 用例变化：fn-string 新增 30 例（提案期用例集逐条迁入），钉面——
  | 用例 | 钉点 |
  |---|---|
  | upper-basic | 正形态：`gold` → `GOLD`（spec FR-3 场景原例） |
  | upper-mixed-case | 大小写混合全变换 |
  | lower-mixed-case | `MiXeD` → `mixed` |
  | upper-multibyte-ascii-only | 仅 ASCII 字母变换：全角字母/汉字不变换不损坏（`ＡＢＣa中文` → `ＡＢＣA中文`） |
  | upper-numeric-value-stringified | 数值终端先字符串化再变换（`98.5` → `98.5`，§2 字符串化复用） |
  | upper-missing-field-empty-signal | 字段缺失 = 空串信号（值面宽松，族级钉例） |
  | upper-empty-value-empty-signal | 空串输入 = 空串 |
  | upper-two-args-syntax-error | 1 参签名，多实参 = 参数个数不符 |
  | upper-first-arg-string-syntax-error | 首参文法层钉死为路径（「变换常量」伪场景，先例 `date-first-arg-string-syntax-error`） |
  | upper-container-type-mismatch | 容器落参数位 = `expression_type_mismatch`（契约现钉划界不例外） |
  | upper-bool-type-mismatch | bool 落参数位 = `expression_type_mismatch`（§6 契约级现钉） |
  | trim-basic | 片段 trim 同款六字符集（空格/制表），两侧全剥 |
  | trim-fullwidth-not-in-charset | 全角空白不在字符集、原样保留（先例 scan `fullwidth-space-not-trimmed`） |
  | substr-basic-to-end | 2 参形态：start 起到串尾（编号截取场景） |
  | substr-with-length | 3 参形态：start=0 + length 截段 |
  | substr-start-out-of-range-empty | start 越界（≥ 码点长）= 空串 |
  | substr-length-past-end-clamps | length 截到串尾不越界 |
  | substr-length-zero-empty | length = 0 = 空串（不是「缺省到串尾」） |
  | substr-codepoint-multibyte | 码点索引：`张三丰` substr(1,1) → `三`（多字节安全，非字节偏移） |
  | substr-second-arg-string-syntax-error | start 写字符串字面量 = `expression_syntax_error`（串参文法错） |
  | substr-second-arg-path-syntax-error | start 写路径 = `expression_syntax_error`（须数字字面量，先例 `number-second-arg-path`） |
  | substr-negative-start-syntax-error | start 负号 = 文法层即错（数字字面量无符号，先例 `number-n-negative`） |
  | substr-negative-length-syntax-error | length 负号同上 |
  | substr-one-arg-syntax-error | 2 口起步，缺 start = 参数个数不符 |
  | replace-all-basic | 全部替换为初始语义：`a-b-a` 替 `a` → `X-b-X` |
  | replace-needle-miss-passthrough | 未命中 = 原文直通（值面） |
  | replace-to-empty-deletes | `'to'` 空串 = 删除命中段 |
  | replace-multibyte | 多字节字面量查找替换（`结业证书` 替 `证书` → `文凭`） |
  | replace-two-args-syntax-error | 3 参必填，缺 `'to'` = 参数个数不符 |
  | replace-second-arg-path-syntax-error | `'from'` 写路径 = `expression_syntax_error`（须字符串字面量） |
- 语义钉定裁决（提案期终裁，spec 实现决策 2 边缘语义授权）：upper/lower = **仅 ASCII 字母变换**（多字节/全角不变换、不损坏——与 PHP `strtoupper`/`strtolower` 默认语义一致，避免 mbstring 依赖）；trim = **片段 trim 同款六字符集**（shell §1 全角空白不在字符集先例）；substr = **0 起始码点索引**（打印物中文域，字节偏移必损坏，PHP 侧取 `mb_substr` 语义、Go 侧码点切片）；replace = **字面量全替换**（未命中原文直通；空 `'to'` = 删除）；
- 值面继承：缺字段/null/空串 = 空串信号（族级钉例 upper 两例，余函数同轴）；容器/bool 落参数位 = `expression_type_mismatch`（契约现钉划界，fn-string 无例外——例外仅 fn-collection 首参数组值，见提案 004）；
- 注册表：**无新 code**、无新保留名、**新模块文件 `fn-string`**（转正时 `SUPPORT-SURFACE.md` §2 注册表增行）；
- 提案期不占 contract 版本、不进合规集；用例文件 meta.contract 预写目标版本 `expression-eval v4.0`（先例提案 003）。

## 薄规格影响

`spec/expression.md` 需正文承接（转正时合入）：

- **新增族条目**：fn-string 签名与语义节——五函数签名表；upper/lower 仅 ASCII 变换；trim 六字符集；substr 无符号整数文法、0 起始码点索引、length 缺省到串尾、越界/零长空串；replace 全替换初始语义、未命中直通、空 `'to'` 删除；值面空串信号与参数位类型划界（容器/bool mismatch）。
- **§7 雾区清单**：「字符串函数族」从未定雾区移除（已收编）；其余雾区项（map、人民币大写、`now()`、严格度档位、条件/计算扩展）保持不动。
- **§5 错误分类汇总 / §0 总览**：与提案 004 同步的闭集表述与零新 code 归位。
- **头部**：版本号 v2.0 → v4.0 补正（与提案 004 同一转正提交）。

## 备选与取舍

- **备选一（被否）：全量字符串族（含 padStart/split/indexOf/length/concat 等）**——调研 §Q2：全量集成员间语义纠缠大（split 触碰数组返回值形态、concat 触碰多实参文法），need D3 拍板精简集最小起步（B4），未点名成员等反馈再增量（need A3）。
- **备选二（被否）：substr 字节偏移（PHP `substr` 原生语义）**——打印物域中文为主，字节偏移切多字节字符必产出损坏字节串（`张三丰` substr(1,1) → 乱码），证书场景不可交付；码点索引为唯一可交付语义（PHP 侧 mb_substr / Go 侧码点切片双端同构），提案期用例 `substr-codepoint-multibyte` 钉定。
- **备选三（被否）：upper/lower 全 Unicode 变换（Go `strings.ToUpper` 语义）**——全变换引入 locale 敏感面（ß/é 等）与双端漂移（PHP `strtoupper` 仅 ASCII）；仅 ASCII 变换是双端零依赖的共同子集，提案期用例 `upper-multibyte-ascii-only` 钉定。
- **备选四（被否）：substr 越界报错**——越界是数据态而非模板态错误，按值面宽松 = 空串（与缺字段同形）；fail-fast 仅限文法/签名面（spec §0 分轴哲学）。
- **备选五（不进本轮，记演进位）：正则 replace、多字符 trim 定制字符集参数**——正则触碰撞回溯/方言面（三端一致不可达），定制字符集参数违反精简集（need A3）；等点名再议。

## 转正记录

- 转正提交：工票 20261220-d166（canvas-semantics 仓，2026-12-20；提案态三件套先行、转正一个提交，与提案 004 同提交；语料先行 → go-canvas runner 红（30/30 用例未知函数 fail-fast 命中，五函数均不在 v3.0 白名单，提案期实证）→ 实现票接线 → 绿，go/php 实现重签随接线票记账）。
- 语料落点：`corpus/expression-eval/v4.0/` 全量快照六模块（fn-string 30 例迁入，与 fn-collection 19 例并目录；shell/path/fn-date/fn-number 的 cases 逐字节承 v3.0、期望值零变化）；提案期目录 `corpus/proposals/005-fn-string/` 迁入后删除。
- 薄规格登记：`spec/expression.md` 新增 §9 fn-string 族节（编排在 §8 fn-collection 之后、§5 错误汇总之后——保 §5/§6/§7 章节号零迁移与仓内指针不断链，落位说明见提案 004 转正记录）；§7 雾区清单移除「字符串函数族」（其余雾区项不动）；头部与权威指针 v2.0 → v4.0 补正（与提案 004 同一转正提交）。
- 注册表登记：`SUPPORT-SURFACE.md` §2 expression-eval 版本规范形升至 `v4.0` + 模块注册表增 `fn-string` 行（§3 示例声明同步）；**无新 code**、无新保留名。
- 钉定终裁（spec 实现决策 2 边缘语义授权）：upper/lower = **仅 ASCII 字母变换**（全角/汉字不变换不损坏——双端零依赖共同子集，否 Go `strings.ToUpper` 式全变换）；trim = 片段 trim 同款六字符集（全角空白不在字符集）；substr = **0 起始码点索引**（否字节偏移——中文域必损坏）；越界/零长 = 空串（数据态按值面宽松）；replace = 字面量全替换、未命中直通、空 'to' 删除。
- 实现仓重签状态：php-canvas-next（求值权威端，仓外）与 go-canvas 随接线票实现五函数 + pin 移动后重签 `support-surface.json`（expression-eval v3.0 → v4.0）——spec 实现决策 7 外部依赖，转正语料即其实现输入；canvas-web 编辑器建议面（FR-4，七函数签名 + 一句话说明）随 canvas-web 接线票，本仓不涉。
