# 第 4 章：外挂 RAG 的架构设计——模块划分、接口契约与时序

## 1. 开篇

在上一章，我们像法医一样解剖了 CC（Claude Code）的数据载荷。现在，我们要利用这些数据，为 CC 打造一个“第二大脑”。

很多开发者在尝试外挂 RAG 时，容易陷入“脚本陷阱”：写一个几百行的 Python 脚本，混杂着文件读取、OpenAI API 调用和简单的余弦相似度计算。这种“大泥球”架构在 Demo 阶段能跑通，但一旦接入 CC 进行高频交互，就会遇到三个致命问题：

1.  **延迟不可控**：每次查询都重新加载 Embedding 模型，导致 CC 像卡死了一样。
2.  **上下文爆炸**：缺乏精细的 Token 预算控制，直接撑爆 CC 的上下文窗口或导致巨额账单。
3.  **调试黑盒**：CC 说“找不到文件”，你却不知道是检索挂了，还是 Rerank 把正确结果过滤掉了。

**本章学习目标：**
1.  掌握生产级 RAG 的 **Ingest-Index-Retrieve-Rerank-Serve** 五层架构。
2.  学会设计 **“驻留型” vs “临时型”** 架构以平衡性能与资源。
3.  定义严格的 **接口契约（Schema）**，让 RAG 像标准零件一样嵌入 CC。
4.  设计 **Token 预算算法**，在“给得够多”和“给得太多”之间找到平衡。

---

## 2. 宏观架构：驻留服务 vs 临时命令

在深入模块之前，必须先决定你的 RAG 以什么形态存在。这直接决定了架构的复杂度。

### 形态 A：临时命令模式 (CLI Mode)
每次 CC 调用工具时，启动一个新进程（如 `python search.py`）。
*   **优点**：无状态，开发简单，不占后台内存，无“僵尸进程”风险。
*   **缺点**：**冷启动慢**。每次都要加载 Embedding 模型（几百 MB）和引，延迟可能高达 3-5 秒，体验极差。
*   **适用场景**：只用关键词检索（BM25），或调用云端 API（无需本地加载模型）。

### 形态 B：驻留服务模式 (Server/Daemon Mode) —— **推荐**
启动一个本地 HTTP/RPC 服务（如 `localhost:8000`），CC 的工具只是一个轻量级 `curl` 包装。
*   **优点**：**毫秒级响应**。模型常驻内存，索引预热。支持后台静默更新索引（Watch Mode）。
*   **缺点**：占用系统内存，需要管理服务生命周期。
*   **适用场景**：本地向量检索，代码库较大，对交互流畅度有要求。

> **Rule of Thumb (经验法则)**：
> 如果你要做本地 Embedding（如使用 HuggingFace 模型），**必须**采用形态 B（驻留服务）。否则 CC 每次思考都要等你几秒钟，你会疯的。

---

## 3. 核心模块详解（五层漏斗模型）

一个健壮的 RAG 系统就像一个漏斗，数据层层筛选，最终滴出精华。

```ascii
[ Disk / Network ]
       |
       v
+-------------+
|  1. Ingest  |  <-- "脏"数据入口 (ETL)
+-------------+
       | (Clean Text + Metadata)
       v
+-------------+
|  2. Index   |  <-- 向量化与存储 (The Map)
+-------------+
       | (Vector DB)
       v
+-------------+      Query
|  3. Retrieve|  <-- 粗筛 (Recall Top-100)
+-------------+
       | (Candidates)
       v
+-------------+
|  4. Rerank  |  <-- 精排 (Precision Top-10)
+-------------+
       | (Ranked Chunks)
       v
+-------------+
|  5. Serve   |  <-- 包装与预算 (Format & Cut)
+-------------+
       |
       v
[ Claude Code ]
```

### 3.1 Ingest 层（摄取与清洗）
不仅仅是读文件。这一层决定了“垃圾进，垃圾出”。
*   **文件发现**：递归扫描，但必须尊重 `.gitignore`。
*   **去噪**：剔除 `package-lock.json`、构建产物、二进制文件。
*   **变化检测**：使用文件哈希（MD5/SHA）对比，只处理变动的文件（增量更新）。

### 3.2 Index 层（索引构建）
*   **Chunking (切分)**：
    *   **代码**：按类/函数切分（AST 解析最佳，缩进解析次之）。
    *   **文档**：按 Markdown 标题层级切分。
*   **Embedding**：调用模型将文本转为 Vector。
*   **Metadata Binding**：这是关键！每个 Vector 必须绑定：
    *   `file_path`: `src/main.rs`
    *   `line_range`: `10-50`
    *   `last_modified`: `1719283200`

### 3.3 Retrieve 层（混合检索）
单一的向量检索（Dense Retrieval）在代码场景往往表现不佳（例如搜索具体的变量名 `MAX_RETRY_COUNT`）。
*   **混合策略**：
    *   **语义检索 (Dense)**：捕获“如何连接数据库”这种意图。
    *   **关键词检索 (Sparse/BM25)**：捕获“UserFactory”这种精确标识符。
*   **加权融合**：`Score = 0.7 * Dense + 0.3 * BM25`。

### 3.4 Rerank 层（重排裁判）
Retrieve 层为了速度（召回 100 个），牺牲了精度。Rerank 层使用更强的模型（Cross-Encoder）对这 100 个进行精细打。
*   **为什么需要？**：向量相似度高不代表真的是答案。Rerank 模型能读懂“问题”和“片段”的逻辑蕴含关系。
*   **输入**：(Query, Candidate_1), (Query, Candidate_2)...
*   **输出**：重新排序后的列表。

### 3.5 Serve 层（服务与组装）
这是直接面对 CC 的门户。
*   **Token 预算控制**：假设 CC 当前上下文还剩 8k，你的 RAG 工具被限制只能返回 2k。
*   **Prompt 注入防御**：确保检索到的内容不会包含恶意的 `</tool_output>` 闭合标签，防止注入攻击。
*   **格式化**：将结构化数据转为 CC 易读的 XML 或 Markdown。

---

## 4. 接口契约设计 (Interface Contract)

这是你和 CC 签订的协议。任何一方违反，系统就会崩溃。

### 4.1 输入契约 (Request Schema)
这是你在 CC 的工具定义（Tool Definition）中需要配置的 JSON Schema。

```json
{
  "name": "search_codebase",
  "description": "Search the codebase for snippets relevant to a query. Use this when you need to understand how functions are defined or used.",
  "input_schema": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "The natural language query or specific code symbol to search for."
      },
      "project_root": {
        "type": "string",
        "description": "Absolute path to the root of the project being worked on."
      },
      "file_pattern": {
        "type": "string",
        "description": "Optional glob pattern to restrict search (e.g., 'src/**/*.py')."
      },
      "max_results": {
        "type": "integer",
        "default": 10,
        "description": "Maximum number of code chunks to return."
      }
    },
    "required": ["query", "project_root"]
  }
}
```

### 4.2 输出契约 (Response Structure)
RAG 服务返回给 CC 的内容。建议包含**结构化元数据**和**人类可读文本**两部分。

**JSON 载荷示例：**

```json
{
  "status": "success",
  "meta": {
    "total_found": 42,
    "returned": 3,
    "search_time_ms": 150
  },
  "results": [
    {
      "file": "src/auth/login.py",
      "lines": [15, 30],
      "score": 0.92,
      "content": "def login(user, password):\n    # implementation..."
    },
    // ... more items
  ],
  "formatted_output": "<results>\n<item file='src/auth/login.py'>\n..." // 预组装好的Prompt片段
}
```

> **Rule of Thumb (经验法则)**：
> 虽然 CC 能读 JSON，但提供一段预格式化好的 `formatted_output` 往往效果更好。因为你可以控制换行、缩进和 XML 标签，确保 LLM 能够以一种“视觉上”清晰的方式阅读代码块。

---

## 5. 关键算法：Token 预算与上下文填充

在 Serve 层，如何把结果塞进有限的窗口？这里介绍 **"贪婪填充算法" (Greedy Packing)**。

**算法逻辑：**
1.  **设定预算**：例如 `MAX_TOKENS = 4000`。
2.  **预留开销**：减去 XML 包装标签和提示词的固定开销（约 100 tokens）。
3.  **排序**：确保候选列表已经按 Rerank 分数降序排列。
4.  **循环填充**：
    *   取出分数最高的 chunk。
    *   计算其 Token 数。
    *   `if (current_tokens + chunk_tokens) <= MAX_TOKENS`:
        *   加入结果集。
        *   `current_tokens += chunk_tokens`
    *   `else`:
        *   跳过（或者尝试截断，但代码通常不建议截断）。
5.  **停止**：列表遍历完或预算耗尽。

---

## 6. 时序图：由于 CC 的同步特性

理解这个时序图对于性能优化至关重要。

```ascii
User      CC (Agent)      RAG Tool (Client)     RAG Server (Daemon)
 |            |                   |                     |
 |--(Query)-->|                   |                     |
 |            |--(Think)--------->|                     |
 |            |                   |                     |
 |            |--(Tool Call)----->|                     |
 |            |  "search(q, n)"   |--(HTTP POST)------->|
 |            |                   |                     | [1. Embed Query]
 |            |                   |                     | [2. Vector Search]
 |            |                   |                     | [3. Rerank]
 |            |                   |                     | [4. Pack Context]
 |            |                   |<--(JSON Resp)-------|
 |            |<--(StdOut)--------|                     |
 |            |                   |                     |
 |            |--(Read Context)-->|                     |
 |            |--(Gen Answer)---->|                     |
 |<-(Reply)-- |                   |                     |
```

**性能瓶颈点：**
*   **[1] Embed Query**：如果在 CPU 上跑，可能需要 200ms-500ms。
*   **[3] Rerank**：这是最慢的一步。Cross-Encoder 如果处理 50 个文档，CPU 上可能需要 1-2 秒。
*   **[Network]**：如果 RAG Server 在云端，还要算上 RTT。

---

## 7. 本章小结

1.  **架构分层**：不要把所有逻辑写在一个文件里。Ingest/Index/Retrieve/Serve 应该解耦。
2.  **驻留优先**：为了用户体验，尽量编写一个后台常驻服务（Daemon）来承载 Embedding 模型，而不是每次 CLI 调用都冷启动。
3.  **接口契约**：使用严格的 JSON Schema 定义输入，使用带有清晰 XML 标签的格式返回输出。
4.  **数据流**：不仅要传内容，还要传 `file_path` 和 `lines`，这是 CC 能够“引用”而不是“瞎编”的基础。

---

## 8. 练习题

### 基础题 (巩固概念)

1.  **架构绘图**：请在纸上画出，当用户新增一个 `.md` 文档时，数据是如何流经 Ingest 和 Index 层，最终到达 Vector DB 的？
2.  **接口设计**：CC 需要知道检索结果的时效性。请修改 4.2 节的 `Response Structure`，增加一个字段来表示文件的“最后修改时间”。
3.  **组件选择**：如果你的机器内存只有 8GB，且不能使用 GPU，你应该选择哪种 Rerank 策略？(A) 跑一个 500M 参数的 Cross-Encoder (B) 仅使用 Embedding 相似度，放弃 Rerank (C) 使用基于关键词匹配的简单打分。

### 挑战题 (实战思考)

4.  **多项目隔离**：你的 RAG 服务同时服务于 Project A 和 Project B。这两个项目都有 `utils.py`。如何设计 Index 结构和 Retrieve 接口，确保在 Project A 提问时不会搜到 Project B 的代码？
5.  **冷启动优化**：如果你必须使用“临时命令模式”（CLI Mode），有什么办法能将 Embedding 模型的加载时间从 3 秒优化到 0.5 秒以内？（Hint: ONNX, Quantization, 或者是某种系统级缓存机制？）
6.  **上下文窗口溢出**：CC 的上下文窗口很大（如 200k），但并非无限。如果在一次长对话中，CC 连续调用了 10 次搜索，每次都返回 5k tokens 的内容。作为架构师，你应该在 Serve 层设计什么机制来避免之前的检索结果把窗口挤爆？（Hint: 这个问题涉及 CC 侧的历史管理，但 RAG 端能否配合？）
7.  **流式传输**：CC 支持工具调用的流式输出吗？如果支持，你的架构如何调整以实“边搜边吐”？如果不支持，这意味着什么？

<details>
<summary>点击展开参考答案</summary>

**1. 架构绘图**
*   File Event -> Watcher -> Filter (.gitignore) -> Parser (Extract Text) -> Chunker -> Embedding Model -> Vector DB (Upsert).

**2. 接口设计**
*   在 `results` 数组的每个对象中增加 `"last_modified_iso": "2023-10-27T10:00:00Z"` 字段。

**3. 组件选择**
*   **推荐 (B) 或 (C)**。在 8GB 内存且无 GPU 的机器上跑 Cross-Encoder 会非常慢（可能超过 2-3 秒），严重影响体验。建议优化 Embedding 模型本身（使用 MTEB 排名靠前的轻量模型），或者使用混合检索（BM25+Vector）来替代重排层。

**4. 多项目隔离**
*   **Index 侧**：在 Vector DB 的 Metadata 中增加 `project_id` 或 `root_path` 字段。或者为每个项目创建一个独立的 Collection/Namespace。
*   **Retrieve 侧**：输入契约中必须强制包含 `project_root`，查询时在向量库中执行 Filter 操作：`where project_root == input.project_root`。

**5. 冷启动优化**
*   **ONNX Runtime**：将 PyTorch 模型导出为 ONNX，启动速度快很多。
*   **量化 (Quantization)**：使用 INT8 量化模型，减小模型体积，加快加载。
*   **mmap**：某些库支持内存映射加载模型。
*   **架构规避**：其实最好的办法是不要优化 CLI 冷启动，而是改用 Server 模式。

**6. 上下文窗口溢出**
*   这是一个 trick question。RAG 服务本身是无状态的，不知道“第几次调用”。
*   **解法 1（RAG 端）**：提供 `summarize=True` 参数，返回摘要而不是全文。
*   **解法 2（CC 端/Prompt）**：系统提示词应指示 CC “当获得新信息且旧信息不再相关时，要在内心独白中明确忽略旧 context”。
*   **解法 3（高级）**：RAG 返回的结果带上 `id`，CC 下次查询时可以说 `exclude_ids=[...]`，但这增加了复杂性。通常依赖 CC 自身的上下文滑动窗口机制。

**7. 流式传输**
*   前大多数 Agent 框架（包括 CC）在工具调用时是**等待完整返回**的。这意味着架构必须是 Request-Response 模型。你不能“边搜边吐”。这意味着 Serve 层必须等所有步骤（包括 Rerank）做完才能一次性返回 JSON。这也是为什么延迟控制如此重要。

</details>

---

## 9. 常见陷阱与错误 (Gotchas)

### 🔴 陷阱 1：Eager Loading 的诅咒
*   **现象**：把所有库（Torch, Transformers, Numpy, VectorDB Client）都放在 Python 脚本顶层 import。
*   **后果**：哪怕用户只是想运行 `rag --help`，都要等 3 秒钟 import 库。
*   **对策**：在 Python 中使用 **Lazy Import**（在函数内部 import），或者将 CLI 解析逻辑与重量级业务逻辑分离。

### 🔴 陷阱 2：忽略 `.gitignore`
*   **现象**：RAG 把 `node_modules` 或 `venv` 里的几万个库文件都索引了。
*   **后果**：索引极其缓慢，向量库体积爆炸，检索结果被第三方库代码淹没，搜不到用户写的代码。
*   **对策**：Ingest 层必须集成 `gitignore` 解析器（如 python 的 `pathspec` 库）。

### 🔴 陷阱 3：返回绝对路径
*   **现象**：RAG 返回 `/Users/tom/projects/my-app/src/main.py`。
*   **后果**：CC 有时会感到困惑，特别是当它运行在容器或受限环境中时，或者当你在 Prompt 中使用相对路径指代文件时。
*   **对策**：始终返回**相对于项目根目录的相对路径**（`src/main.py`）。这样 CC 可以直接用这个路径去读文件或做 patch。

### 🔴 陷阱 4：JSON 字符串转义地狱
*   **现象**：代码片段中包含 `"` 或 `\` 或换行符，直接拼接进 JSON 导致格式错误。
*   **后果**：CC 报错 "Tool output parsing failed"。
*   **对策**：务必使用标准的 JSON 序列化库（如 `json.dumps`），**严禁**手动拼接字符串生成 JSON。

---

[< 上一章：CC 数据完整拆解](chapter3.md) | [下一章：数据摄取 >](chapter5.md)
