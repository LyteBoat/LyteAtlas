# 山海图 LyteAtlas

山海图把一个垂直领域的本体、领域知识和 SOP 编译成一棵目录，让轻舟（LyteBoat）上的业务智能体用 read、grep、glob、write 直接在里面工作。给构建业务智能体的垂域团队用。

## 项目专属：依赖与文档

- 仓库处在设计阶段，还没有代码，语言和依赖未定。定下以后在这里写明主要依赖和引入方式，并改掉「编码约定」里的工具链一条。
- 运行时接在轻舟和 DeepSeek Harness（dsh）现成的接缝上：文件工具、`AGENTS.md` 加载、`tools/pre-execute` 闸门。接 dsh 的插件放在轻舟仓库的插件层，不放在本仓库。
- 先用框架和现成的库，不造轮子。框架缺的或有毛病的，在框架里补，不在本仓库另写一套。复用不了的，在设计里写明原因。
- 设计方向和路线图见 `README.md`。有代码以后，系统架构写进 `docs/architecture.md`。

## 项目专属：分层

依赖只向下。本仓库只放与框架无关的部分。

```
cli/        `lyteatlas build`、`lyteatlas check` 命令，只调用 runtime 和 spec
runtime/    挂载器、派生视图、闸门、只读的 query
spec/       目录约定、front-matter schema、一致性夹具；不做 IO
```

- 目录名是当前方案，第 2 阶段定格式时按实际代码改。
- 同一段逻辑有了第二个调用方，才提成 runtime 里的一个函数。

## 项目专属：业务红线和口径单源

下面五条来自 README「设计方向」。目前还没有测试守护，第 2 阶段由 `lyteatlas check` 和一致性夹具守护，届时在每条后面写上测试名。

- 路径用英文和编号，是实体的稳定身份；中文显示名只放在文件内容里。
- 关系写成相对路径，不另设遍历工具。
- 看得见就是有权限：会话世界里只挂这个会话能看的数据。
- 数据进实体文件，指令进 `AGENTS.md`。数据源里的自由文本永远不写进 `AGENTS.md`。
- 写文件不等于执行：不可逆的业务动作先写意图文件，过闸门，再执行。

## 行为准则

- 先想再写。说明假设，不清楚就问；有多种解读时摆出来，不要默默选一个。
- 简单优先。不加没要求的抽象、可配置性和错误处理。错的抽象比重复更糟，第三次重复才提取。
- 外科手术式改动。匹配既有风格，不重构任务之外能跑的代码。
- 目标驱动。按任务类型定测试要求，见「测试」一节。
- 不打补丁。没有特殊情况，不做打补丁式的临时修复，要干净的设计。每个 PR 或变更都在 PR 描述和 record 里列出「补丁式临时改动」，没有就写「无」。只要有一处，必须得到 Yue 对这一项的明确批准才能合并。

## 编码约定

- 工具链只用 `uv`，不用 pip 或 poetry。I/O 用 `httpx`，不用 requests。语言定下以后按实际工具链改这一条。
- 配置只从一个读口取，不写 `os.getenv("API_KEY")` 这类旁路。
- 命名带定语，读名字就知道它属于谁：写 `LyteAtlasEntity`，不写 `Entity`。文件名按实际定义的东西命名，比如 `behavior_provider.py`，不用裸的 `protocol.py`、`client.py`、`utils.py`。
- 不用 `hasattr` 或带默认值的 `getattr` 做能力探测。跨模块的可选能力用 `typing.Protocol`，配合 `@runtime_checkable` 和 `isinstance()`。
- 继承深度 ≤ 2，优先组合。函数 ≤ 160 行，嵌套 ≤ 3 层。
- 不往已被 gitignore 的 `data/` 里加文件。

### 注释与 docstring

默认不写注释。要写，就写代码看不出来的原因。

- 可以写：模块、类和公共函数的 docstring（PEP 257，一行用途摘要）；解释非直观原因的 inline 注释，比如外部系统的怪癖、隐藏约束、workaround、单一数据源提醒。
- 不写：复述代码在做什么，比如 `# validate input`；讲历史或过程，这些归 PR 描述；引用 bug 或 task 编号；没有 owner 的 TODO；不写理由的 `# type: ignore`。

```python
# ❌ # 检查 user_id 是否为空
if not user_id: ...

# ✅ 上游网关大小写敏感：只认 "ALL"，不认 "all"。
AREA_ALL = "ALL"
```

### 日志

- 每个模块用 `logger = logging.getLogger(__name__)`，不用 `print` 调试。
- 级别：DEBUG 记诊断细节，INFO 记关键生命周期，WARNING 记已处理的失败和降级，ERROR 记中断的操作并配合 `logger.exception`。
- 不静默吞异常，不记凭证和 PII。

## 工作流

- 简单任务（bug、chore、docs、config）直接修。
- 结构性任务（feature、refactor）写代码前自顶向下过一遍 C4：C1 系统上下文，C2 容器即动哪几层，C3 组件即 Protocol 边界，最后 C4 代码。改动触及公共 Protocol 或跨层边界时，先和用户确认。写不出干净的测试，说明设计有问题。
- 设计稿照 `docs/design-templates/` 的模板交单个 HTML，规矩见项目文件 `principles/design-docs.md`。
- 一个线程里按步骤分 effort：主线程用 high 做实现；设计交子代理 `designer`（xhigh），设计审核和合并前验收交 `reviewer`（high），跑测试交 `tester`（medium），写文档和 PR 描述交 `doc-writer`（medium）。定义在 `.claude/agents/`。

改动范围：每一行改动都要能追溯回任务，diff 小比 diff 整齐更重要。

- 必须清掉你的改动造成的孤儿 import、helper 和分支。
- 可以清理正在编辑的文件里的死代码，前提是可证明无引用，并且不是公共 API。
- 不顺手改名或重排版，不重构任务之外能跑的代码，不在没碰过的文件里修 lint。

完成标准：只跑你的改动真能影响到的门禁。

1. 动了代码：快速测试（见「命令」表） 通过。改动中先跑相关的测试文件，推送前再跑一次全量。全量的输出用 `tee` 存进日志文件，要看哪条失败就从日志里查，不为换一种看法重跑。命令接了 `| tail`、`| grep` 时先 `set -o pipefail`，否则失败的退出码会被吞掉。
2. 新代码的测试符合下面「测试」一节的表。
3. 动了类型：类型检查 不引入新错误。
4. 动了前端：前端构建 成功。
5. diff 在任务范围内。

## 测试

| 任务标签 | 测试要求 |
|---|---|
| `feature` | happy path 加至少 1 个边界情况。错误路径只在逻辑不平凡时写。 |
| `bug` | 回归测试：修复前失败，修复后通过。 |
| `refactor` | 既有测试在改动前后都通过。 |
| `chore`、docs | 跳过。受影响的路径可能回归时，跑既有测试。 |

测试按 AAA（Arrange、Act、Assert）组织，一个测试只测一个行为，命名为 `test_<function>_<scenario>`。只 mock 边界（LLM、DB、网络），不 mock 被测单元。断言要具体。同样的 setup 重复 3 次以上才提取 fixture。

## 无人值守

- 新测试失败只做一次聚焦修复。仍然失败就标 ⚠️ 部分完成，测试留 skip 或 xfail，并写明原因。
- 假设写进 PR 描述，不要默默猜。
- 只推任务指定的功能分支，绝不推 `main`、`master`、`develop`。

## 命令

| 用途 | 命令 |
|---|---|
| 快速测试 | 暂无，仓库还没有代码 |
| Lint 和类型检查 | 暂无，仓库还没有代码 |
| 启动 | 暂无，仓库还没有代码 |
| 前端构建 | 暂无，仓库还没有代码 |
| 设计稿出成 HTML | `uv run --with playwright python /mnt/project-files/principles/design-doc-templates/tools/design_doc_build.py 源.html 输出.html` |
| PR 记录页 | `uv run --with markdown python /mnt/project-files/prs/tools/record_to_html.py /mnt/project-files/prs/<PR号>` |

## 中文写作

本节适用于对话回复、artifact、设计文档、commit message 和 PR 描述。

回复的结构、篇幅、行文和用词统一由 `.claude/output-styles/terse.md` 控制，包括金字塔结构、篇幅控制、AI 口癖清单和用词规则。本节只管中文排版和本项目的术语约定。

- 一句话只讲一件事。逗号隔开的每一段尽量不超过 20 个字，超过 40 个字就拆开。
- 本项目内部的简称第一次出现时换成大白话，或者用半句话解释。函数名和文件名不当句子主语，先说它做什么，再给名字。界面上的文案用「」原样引用。
- 中文和数字之间加空格。并列项用顿号或「和」连接，不用斜杠。
- 汇报改动时，先讲用户能感知的变化，最好给出改动前后的对比，再列需要 review 的代码位置。没跑的测试、没做完的部分直接说。
- 文档和 artifact 的第一屏写清这是什么、结论是什么、需要读者决定什么；每节第一句就是这一节的结论；代码位置集中放在末尾。

<examples>
<example>差：这条规则未映射，不进分母。
好：系统没能把这条规则转成能自动判断的条件，所以它不参与计算，界面上显示「未映射」。</example>
<example>差：两页提交后按计数重取；e2e 加第 7 步。
好：以前提交以后要刷新页面那一行才会更新，按钮也一直留着，容易重复提交。现在提交完就当场刷新。端到端脚本加了一步，专门检查这个行为。</example>
</examples>
