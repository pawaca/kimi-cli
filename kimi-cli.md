# Kimi-CLI 内置工具与 System Prompt 调研报告

## 一、项目概述

Kimi-CLI 是一个基于 LLM 的交互式 AI Agent CLI 工具，采用模块化架构设计。其核心组件包括：

- **Agent 系统**：支持主代理 + 子代理的多层级架构
- **工具系统**：内置丰富的工具集，支持 MCP 协议扩展
- **Context 管理**：智能上下文压缩和检查点机制
- **审批机制**：敏感操作需用户确认

---

## 二、工具系统架构

### 2.1 工具加载机制

工具通过路径字符串加载，格式为 `module_name:ClassName`，例如：
```yaml
tools:
  - "kimi_cli.tools.shell:Shell"
  - "kimi_cli.tools.file:ReadFile"
```

**依赖注入模式**：工具的构造函数参数会自动从依赖容器中注入：
```python
class ReadFile(CallableTool2[Params]):
    def __init__(self, runtime: Runtime) -> None:
        # runtime 会被自动注入
```

### 2.2 工具基类

所有工具继承自 `CallableTool2[Params]`，核心接口：
- `name: str` - 工具名称
- `description: str` - 工具描述（支持 Jinja2 模板）
- `params: type[Params]` - Pydantic 参数模型
- `async def __call__(self, params: Params) -> ToolReturnValue` - 执行入口

### 2.3 返回值设计

```python
@dataclass
class ToolReturnValue:
    is_error: bool          # 是否错误
    output: str | list      # 主要输出内容
    message: str            # 简短消息（给 LLM 的总结）
    brief: str              # 更简短的摘要
    display: list           # UI 展示块
```

便捷构造器：
- `ToolOk(output, message)` - 成功返回
- `ToolError(message, brief)` - 错误返回

---

## 三、内置工具详解

### 3.1 工具分类

| 分类 | 工具 | 核心功能 |
|------|------|----------|
| **Shell** | Shell | 执行 bash/PowerShell 命令 |
| **文件操作** | ReadFile, WriteFile, StrReplaceFile, Glob, Grep, ReadMediaFile | 文件读写、搜索、编辑 |
| **Web** | SearchWeb, FetchURL | 网络搜索和页面抓取 |
| **多代理** | Task, CreateSubagent | 子代理调度 |
| **辅助** | SetTodoList, Think, SendDMail | 任务管理、思考、上下文压缩 |

---

### 3.2 Shell 工具

**文件**：`tools/shell/__init__.py` + `bash.md`

**设计要点**：
1. **动态描述**：根据操作系统选择 bash.md 或 powershell.md
2. **超时控制**：默认 60s，最大 5 分钟
3. **审批机制**：每次执行前需用户确认
4. **实时输出**：stdout/stderr 实时流式返回

**参数设计**：
```python
class Params(BaseModel):
    command: str = Field(description="The bash command to execute.")
    timeout: int = Field(default=60, ge=1, le=300)
```

**描述文档关键指引**：
- 每次调用在新 shell 环境中执行，状态不保留
- 避免交互式命令或可能永远运行的命令
- 使用 `&&` 链接多个命令以提高效率
- 列出可用命令类别，帮助 LLM 了解能力边界

---

### 3.3 文件读取工具 (ReadFile)

**文件**：`tools/file/read.py` + `read.md`

**设计要点**：
1. **行数限制**：最多读取 1000 行，单行最长 2000 字符
2. **格式化输出**：类似 `cat -n` 的行号格式
3. **文件类型检测**：自动识别图片/视频并提示使用其他工具
4. **路径安全校验**：工作目录外的文件需绝对路径

**参数设计**：
```python
class Params(BaseModel):
    path: str = Field(description="文件路径，工作目录外需绝对路径")
    line_offset: int = Field(default=1, ge=1, description="起始行号")
    n_lines: int = Field(default=1000, ge=1, description="读取行数")
```

**描述文档关键指引**：
- 推荐并行调用以提高效率
- 只能读取文本文件，图片/视频使用其他工具
- 优先使用 Grep 工具搜索内容

---

### 3.4 文件写入工具 (WriteFile)

**文件**：`tools/file/write.py` + `write.md`

**设计要点**：
1. **双模式**：`overwrite`（覆盖）和 `append`（追加）
2. **Diff 展示**：生成差异块供用户审批
3. **目录检查**：父目录不存在时返回错误

**参数设计**：
```python
class Params(BaseModel):
    path: str
    content: str
    mode: Literal["overwrite", "append"] = "overwrite"
```

**描述文档关键指引**：
- 写入大文件时分多次调用（先 overwrite 后 append）
- 谨慎使用覆盖模式

---

### 3.5 字符串替换工具 (StrReplaceFile)

**文件**：`tools/file/replace.py` + `replace.md`

**设计要点**：
1. **精确替换**：基于字符串匹配而非正则（更可靠）
2. **批量编辑**：支持单个或多个编辑操作
3. **替换全部**：`replace_all` 控制是否替换所有匹配

**参数设计**：
```python
class Edit(BaseModel):
    old: str  # 要替换的原文
    new: str  # 替换后的新文
    replace_all: bool = False

class Params(BaseModel):
    path: str
    edit: Edit | list[Edit]  # 支持单个或批量
```

**描述文档关键指引**：
- 优先于 WriteFile 和 shell sed 命令
- 支持多行字符串

---

### 3.6 文件搜索工具 (Glob)

**文件**：`tools/file/glob.py` + `glob.md`

**设计要点**：
1. **安全限制**：禁止 `**` 开头的模式（防止全盘搜索）
2. **结果限制**：最多返回 1000 个匹配
3. **目录限制**：只能在工作目录内搜索

**参数设计**：
```python
class Params(BaseModel):
    pattern: str  # glob 模式，如 "src/**/*.py"
    directory: str | None = None  # 搜索目录，默认工作目录
    include_dirs: bool = True  # 是否包含目录
```

**描述文档关键指引**：
- 提供正确和错误模式示例
- 避免搜索 node_modules、venv 等大目录

---

### 3.7 内容搜索工具 (Grep)

**文件**：`tools/file/grep_local.py` + `grep.md`

**设计要点**：
1. **基于 ripgrep**：高性能搜索，自动下载安装
2. **多种输出模式**：`content`（内容）、`files_with_matches`（文件列表）、`count_matches`（计数）
3. **上下文控制**：支持 -A/-B/-C 显示上下文行

**参数设计**：
```python
class Params(BaseModel):
    pattern: str  # 正则表达式
    path: str = "."  # 搜索路径
    glob: str | None = None  # 文件过滤
    output_mode: str = "files_with_matches"
    before_context: int | None = None  # -B
    after_context: int | None = None   # -A
    context: int | None = None         # -C
    line_number: bool = False          # -n
    ignore_case: bool = False          # -i
    type: str | None = None  # 文件类型过滤
    head_limit: int | None = None  # 限制输出行数
    multiline: bool = False  # 多行匹配
```

**描述文档关键指引**：
- 始终使用 Grep 工具而非 shell grep/rg
- 使用 ripgrep 语法（需转义大括号）

---

### 3.8 媒体文件读取工具 (ReadMediaFile)

**文件**：`tools/file/read_media.py` + `read_media.md`

**设计要点**：
1. **多模态支持**：根据模型能力动态调整描述
2. **大小限制**：有最大文件大小限制
3. **Jinja2 模板**：描述根据能力动态生成

**描述文档（模板）**：
```markdown
{% if "image_in" in capabilities and "video_in" in capabilities %}
- This tool supports image and video files for the current model.
{% elif "image_in" in capabilities %}
- This tool supports image files for the current model.
{% endif %}
```

---

### 3.9 网络搜索工具 (SearchWeb)

**文件**：`tools/web/search.py` + `search.md`

**设计要点**：
1. **条件加载**：配置未配置时跳过（`raise SkipThisTool()`）
2. **内容抓取选项**：可选择是否抓取页面内容（消耗更多 token）
3. **结果结构化**：返回标题、URL、摘要、日期等

**参数设计**：
```python
class Params(BaseModel):
    query: str
    limit: int = Field(default=5, ge=1, le=20)
    include_content: bool = False  # 是否包含页面内容
```

---

### 3.10 URL 抓取工具 (FetchURL)

**文件**：`tools/web/fetch.py` + `fetch.md`

**设计要点**：
1. **双重后备**：优先使用服务端抓取，失败后本地 HTTP GET
2. **内容提取**：使用 trafilatura 库提取主要文本
3. **智能处理**：对 text/plain 和 markdown 直接返回原文

---

### 3.11 子代理任务工具 (Task)

**文件**：`tools/multiagent/task.py` + `task.md`

**设计要点**：
1. **上下文隔离**：子代理使用独立的 context 文件
2. **自动续写**：响应过短时自动请求更详细的总结
3. **Wire 通信**：审批请求传递到主 wire

**参数设计**：
```python
class Params(BaseModel):
    description: str  # 3-5 词的任务描述
    subagent_name: str  # 子代理名称
    prompt: str  # 详细任务描述（因为子代理看不到上下文）
```

**描述文档关键指引**：
- **上下文隔离的好处**：保持主上下文干净
- **并行多任务**：多个独立任务可并行调用
- **使用场景**：
  - 代码修复（失败过程不污染主上下文）
  - 网络搜索（避免大量搜索结果）
  - 代码库分析（分而治之）
- **禁止行为**：不要直接转发用户 prompt

---

### 3.12 创建子代理工具 (CreateSubagent)

**文件**：`tools/multiagent/create.py` + `create.md`

用于动态创建自定义子代理，创建后可通过 Task 工具调用。

---

### 3.13 待办列表工具 (SetTodoList)

**文件**：`tools/todo/__init__.py` + `set_todo_list.md`

**设计要点**：
1. **全量更新**：每次调用替换整个列表
2. **UI 展示**：生成专用的 TodoDisplayBlock

**参数设计**：
```python
class Todo(BaseModel):
    title: str
    status: Literal["pending", "in_progress", "done"]

class Params(BaseModel):
    todos: list[Todo]
```

**描述文档关键指引**：
- 适用于多子任务或多里程碑任务
- **不适用场景**：
  - 简单问答
  - 几步即可完成的任务
  - 非常具体的指令
- 灵活使用，必要时开始/停止

---

### 3.14 思考工具 (Think)

**文件**：`tools/think/__init__.py` + `think.md`

**设计要点**：
极简实现，仅记录思考内容，不执行任何操作。

```python
async def __call__(self, params: Params) -> ToolReturnValue:
    return ToolOk(output="", message="Thought logged")
```

用于复杂推理时的"思考缓存"。

---

### 3.15 D-Mail 上下文压缩工具 (SendDMail)

**文件**：`tools/dmail/__init__.py` + `dmail.md`

**设计要点**：
1. **上下文折叠**：将检查点后的消息压缩为一条
2. **文件状态保留**：只折叠消息，不影响文件系统
3. **创意设计**：借鉴《命运石之门》的 D-Mail 概念

**描述文档关键指引**：
- **使用场景**：
  - 读取大文件后只保留有用部分
  - 搜索结果太多时只保留需要的
  - 代码修复过程繁琐时压缩为结果
- 必须告诉"过去的自己"做了什么、学到了什么

---

## 四、System Prompt 设计分析

### 4.1 整体结构

System prompt 位于 `agents/default/system.md`，包含以下主要部分：

1. **角色定义**：AI Agent 的身份和目标
2. **工具使用指导**：如何正确使用工具
3. **编码规范**：代码修改的原则
4. **研究规范**：信息搜索和处理原则
5. **环境信息**：工作目录、时间、项目信息
6. **技能系统**：可扩展的能力模块
7. **最终提醒**：行为准则

### 4.2 关键设计原则

#### 4.2.1 工具调用指导
```markdown
When handling the user's request, you may call available tools to accomplish the task.
When calling tools, do not provide explanations because the tool calls themselves should be self-explanatory.
You MUST follow the description of each tool and its parameters when calling tools.
```

**要点**：
- 调用工具时不需要解释
- 必须遵循工具描述

#### 4.2.2 并行调用强调
```markdown
You have the capability to output any number of tool calls in a single response.
If you anticipate making multiple non-interfering tool calls,
you are HIGHLY RECOMMENDED to make them in parallel to significantly improve efficiency.
```

**设计意图**：最大化并行执行效率

#### 4.2.3 语言一致性
```markdown
When responding to the user, you MUST use the SAME language as the user,
unless explicitly instructed to do otherwise.
```

#### 4.2.4 安全边界
```markdown
Avoid using `..` to access files or directories outside of the working directory.
Avoid modifying files outside of the working directory unless explicitly instructed.
Never run commands that require superuser privileges unless explicitly instructed.
```

#### 4.2.5 Git 操作限制
```markdown
DO NOT run `git commit`, `git push`, `git reset`, `git rebase` and/or
do any other git mutations unless explicitly asked to do so.
```

### 4.3 动态变量注入

System prompt 支持以下内置变量：
- `${KIMI_NOW}` - 当前时间
- `${KIMI_WORK_DIR}` - 工作目录
- `${KIMI_WORK_DIR_LS}` - 目录列表
- `${KIMI_AGENTS_MD}` - AGENTS.md 内容
- `${KIMI_SKILLS}` - 可用技能列表
- `${ROLE_ADDITIONAL}` - 角色扩展（用于子代理）

### 4.4 子代理 Prompt 设计

子代理通过 `ROLE_ADDITIONAL` 变量注入额外指令：
```yaml
# sub.yaml
system_prompt_args:
  ROLE_ADDITIONAL: |
    You are now running as a subagent. All the `user` messages are sent by the main agent.
    The main agent cannot see your context, it can only see your last message when you finish the task.
    You need to provide a comprehensive summary on what you have done and learned in your final message.
```

---

## 五、设计模式与最佳实践

### 5.1 工具描述设计原则

1. **简洁明确**：开门见山说明工具功能
2. **使用场景**：明确何时使用、何时不使用
3. **参数说明**：每个参数都有清晰的描述和约束
4. **示例驱动**：提供正确和错误示例
5. **安全边界**：明确限制和禁止行为

### 5.2 参数设计原则

1. **Pydantic 验证**：使用 Field 添加描述、默认值、范围
2. **类型安全**：使用 Literal 限制可选值
3. **合理默认**：提供合理的默认值减少必填参数
4. **嵌套结构**：复杂参数使用嵌套的 BaseModel

### 5.3 返回值设计原则

1. **结构化输出**：output 存放主要内容
2. **状态消息**：message 告诉 LLM 发生了什么
3. **简短摘要**：brief 用于日志和 UI
4. **UI 展示**：display 支持 diff、todo 等专用块

### 5.4 审批机制设计

敏感操作需通过 `approval.request()` 请求用户确认：
```python
if not await self._approval.request(
    self.name,
    "action_type",
    "描述信息",
    display=[展示块],
):
    return ToolRejectedError()
```

### 5.5 工具描述的 Jinja2 模板

描述文件支持变量替换：
```python
description = load_desc(
    Path(__file__).parent / "read.md",
    {"MAX_LINES": MAX_LINES, "MAX_LINE_LENGTH": MAX_LINE_LENGTH}
)
```

模板语法支持条件渲染：
```markdown
{% if "image_in" in capabilities %}
支持图片
{% endif %}
```

---

## 六、工具不可或缺性分析

| 工具 | 不可或缺性 | 理由 |
|------|------------|------|
| **Shell** | ⭐⭐⭐⭐⭐ | 通用能力基础，执行任意命令 |
| **ReadFile** | ⭐⭐⭐⭐⭐ | 代码理解的基础 |
| **WriteFile** | ⭐⭐⭐⭐⭐ | 代码生成的基础 |
| **StrReplaceFile** | ⭐⭐⭐⭐ | 精确编辑，比 WriteFile 更安全 |
| **Grep** | ⭐⭐⭐⭐ | 代码库搜索的高效工具 |
| **Glob** | ⭐⭐⭐ | 文件发现，辅助 ReadFile |
| **SearchWeb** | ⭐⭐⭐⭐ | 获取最新信息 |
| **FetchURL** | ⭐⭐⭐ | 详细页面内容抓取 |
| **Task** | ⭐⭐⭐⭐ | 多代理协作，上下文管理 |
| **SetTodoList** | ⭐⭐⭐ | 复杂任务管理 |
| **Think** | ⭐⭐ | 复杂推理辅助 |
| **SendDMail** | ⭐⭐ | 上下文优化（高级功能） |

---

## 七、为自己系统设计的建议

### 7.1 工具设计清单

1. **必备工具**：
   - 文件读取（支持行号、分页、类型检测）
   - 文件写入（支持覆盖/追加、diff 预览）
   - 精确编辑（字符串替换，比全文重写更可靠）
   - 命令执行（超时、实时输出、审批）
   - 内容搜索（正则、上下文、多种输出模式）

2. **增强工具**：
   - 网络搜索和页面抓取
   - 子代理任务调度
   - 任务管理器

3. **高级工具**：
   - 上下文压缩机制
   - 思考日志

### 7.2 System Prompt 设计清单

1. **必须包含**：
   - 角色定义和能力边界
   - 工具使用的通用指导
   - 安全限制和边界
   - 环境信息（工作目录、时间）

2. **建议包含**：
   - 并行调用的强调
   - 语言一致性要求
   - 项目信息（如 AGENTS.md）
   - 编码规范

3. **高级特性**：
   - 动态变量注入
   - 子代理角色扩展
   - 技能系统

### 7.3 架构建议

1. **模块化**：工具、prompt、agent 分离
2. **依赖注入**：工具构造函数参数自动注入
3. **条件加载**：不满足条件的工具跳过
4. **审批机制**：敏感操作需用户确认
5. **描述模板化**：支持变量和条件渲染

---

## 八、总结

Kimi-CLI 的工具系统设计体现了以下核心思想：

1. **安全第一**：路径校验、审批机制、权限限制
2. **效率优先**：并行调用、合理默认、分页读取
3. **灵活扩展**：MCP 协议、动态子代理、技能系统
4. **用户体验**：diff 预览、进度展示、结构化输出
5. **上下文管理**：D-Mail、子代理隔离、压缩机制

这套设计为构建可靠、高效、安全的 AI Agent 系统提供了很好的参考。
