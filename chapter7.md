# 第 7 章：向量化与向量库——Embedding 选择、存储结构与成本控制

## 1. 开篇：为机器构建“语义地图”

如果说切分（Chunking）是将书籍撕成书页，那么**向量化（Embedding）**就是将这些书页翻译成机器能瞬间理解的“坐标”。而**向量库（Vector Database）**则是存放这些坐标的高维地图。

对于基于 Claude Code (CC) 的外挂 RAG，这一层是系统的**大脑皮层**。它的质量直接决定了：
1.  **相关性**：CC 能否在数万行码中，精准定位到你提到的那个“处理登录逻辑的函数”，而不是仅仅找到包含“登录”二字的注释。
2.  **隐私与成本**：是将机密代码发往云端 API，还是在本地静默完成索引？
3.  **响应速度**：是每次按回车等 5 秒，还是毫秒级响应？

本章将带你深入向量化的黑盒，不只讲“怎么存”，更讲“怎么存才能让 CC 用得顺手”。

---

## 2. 核心论述

### 2.1 Embedding 模型选型：权衡的艺术

选择 Embedding 模型不仅仅是看排行榜（如 MTEB Leaderboard），你需要根据 CC 的使用场景在以下四个维度做权衡：

#### A. 语义能力 vs. 代码理解 (General vs. Code-Specific)
*   **通用模型 (e.g., OpenAI text-embedding-3, BGE-M3)**: 擅长理解自然语言文档、FAQ、设计文档。
*   **代码专用模型 (e.g., jina-embeddings-v2-base-code, UniXcoder)**: 经过代码语料微调，能更好理解函数签名、变量命名惯例和代码结构。
*   **建议**：如果你的语料库主要是代码，优先选择对代码优化过的模型；如果是混合语料，通用高维模型通常表现更稳健。

#### B. 上下文窗口 (Context Window)
*   **短窗口 (512 tokens)**: 如 `all-MiniLM-L6-v2`。如果你在第 6 章切分的块很大（如 1000 tokens），尾部信息会被强行截断，导致“虎头蛇尾”的检索失效。
*   **长窗口 (8192 tokens)**: 如 `jina-embeddings-v2`。允许索引整个文件或大函数，适合“粗粒度”检索。

#### C. 部署形态：本地 (Local) vs. 云端 (SaaS)
对于 CC 外挂 RAG，**本地模型通常是更优解**。

| 特性 | 本地模型 (Local/Sidecar) | 云端模型 (OpenAI/Cohere) |
| :--- | :--- | :--- |
| **隐私** | 代码不出网，绝对安全 | 代码需上传第三方 |
| **成本** | 消耗本地 CPU/内存 | 按 Token 计费 ($$) |
| **延迟** | 无网络开销，取决于硬件 | 取决于网络 (100ms+) |
| **离线可用** | 是 | 否 |
| **推荐模型** | `bge-m3`, `nomic-embed-text`, `stella` | `text-embedding-3-small/large` |

> **Rule of Thumb (经验法则)**
> 既然使用 CC 的开发者通常在本地环境工作，推荐使用 **Ollama** 或 **SentenceTransformers** 运行一个 **768 维度的本地模型**。这能兼顾 90% 的语义效果和 100% 的数据隐私。

---

### 2.2 存储结构：为 CC 定制的 Schema

许多教程只教你存 `id` 和 `vector`，但这对外挂 RAG 远远不够。
CC 需要知道**文件名、路径、代码语言、最后修改时间**，甚至需要**原始内容**来做上下文填充。

#### 理想的 Document Schema 设计

```ascii
+-----------------------------------------------------------------------+
|                          Vector Record Schema                         |
+-----------------------------------------------------------------------+
| ID (Primary Key) | 确定性哈希 (例如: sha256(file_path + content))     |
|------------------|----------------------------------------------------|
| Vector (Dense)   | [0.012, -0.15, ... 0.88] (Float32 或 Int8)         |
|------------------|----------------------------------------------------|
| Sparse Vector    | {"api": 0.5, "key": 0.8, "auth": 0.2} (可选，用于混合检索)|
|------------------|----------------------------------------------------|
| Payload/Metadata | {                                                  |
|                  |   "source": "local_repo",                          |
|                  |   "repo_name": "my-backend-service",               |
|                  |   "rel_path": "src/controllers/auth.ts", <--- 关键  |
|                  |   "abs_path": "/Users/me/projects/...",            |
|                  |   "chunk_index": 5,                                |
|                  |   "total_chunks": 12,                              |
|                  |   "start_line": 102,                     <--- 关键  |
|                  |   "end_line": 150,                       <--- 关键  |
|                  |   "language": "typescript",                        |
|                  |   "last_modified": 1715000000,                     |
|                  |   "content": "export class AuthController { ... }" |
|                  | }                                                  |
+-----------------------------------------------------------------------+
```

*   **`rel_path` (相对路径)**: CC 最需要的字段。当 RAG 检索到相关代码时，需要告诉 CC：“去读 `src/controllers/auth.ts`”。
*   **`content` (原始内容)**: 也就是所谓的 chunk text。**必须存入数据库**。虽然这样会增加存储体积，但这避免了检索后还要去磁盘读文件的二次 IO 开销，且防止文件被修改后读取内容与索引不一致。

---

### 2.3 为什么代码检索需要“混合检索” (Hybrid Search)

纯向量检索（Dense Retrieval）有一个致命弱点：**对精确关键词不敏感**。

*   **场景**：用户搜索特定错误码 `ERR_NV_009` 或变量名 `max_retry_count`。
*   **向量模型困境**：这些词在语义空间中可能被映射为“错误”或“配置”，导致检索出一堆无关的错误处理代码。
*   **解决方案**：**BM25 (关键词/稀疏向量) + Embedding (语义/稠密向量)**。

```ascii
       User Query: "How is max_retry_count used in redis config?"
                  /                                \
                 /                                  \
[Sparse Encoder (BM25/Splade)]            [Dense Encoder (Model)]
               |                                    |
   {max:0.4, retry:0.6, ...}              [0.1, 0.9, -0.3, ...]
               |                                    |
     [Keyword Search]                        [Vector Search]
               |                                    |
        (Hits List A)                        (Hits List B)
               \                                  /
                \                                /
                 \-------> [Reciprocal Rank Fusion] (RRF 算法融合排名)
                                   |
                             Final Top-K
```

> **Rule of Thumb**
> 如果你的向量库（如 Chroma, Qdrant, Weaviate）支持混合检索，**务必开启**。如果不支持，作为简单的替代方案，可以在元数据中对 `file_path` 和 `function_name` 做简单的关键词过滤。

---

### 2.4 索引构建与增量更新 (Incremental Indexing)

对整个仓库进行 `git pull` 后，不要傻乎乎地全量重建索引。这不仅慢，还会因为大量 CPU 占用导致电脑卡顿。

#### 状态管理文件 (Registry)
你需要在向量库之外维护一个轻量级记录（如 `sqlite` 或 `.json` 文件），记录文件的“指纹”。

**增量更新逻辑流程图**：

```ascii
[磁盘扫描] -> 获得当前文件列表 (Path, Mtime, Size)
     |
     v
[指纹计算] -> 计算文件内容 Hash (Fast Hash, e.g., XXHash/MD5)
     |
     +-----> 对比 [状态管理文件 (Registry)]
     |
     +---> Case 1: Hash 不存在 (新文件) -> [加入处理队列]
     |
     +---> Case 2: Hash 变了 (修改过的文件) -> [标记旧 ID 删除] -> [加入处理队列]
     |
     +---> Case 3: Hash 一致 (未变动) -> [跳过]
     |
     v
[清理阶段] -> 检查 Registry 中存在但磁盘扫描没见到的文件 (已删除文件) -> [从向量库删除]
```

**版本控制的挑战**：
如果用户切换了 git 分支（`main` -> `feature-x`），大量文件 Hash 会改变。
*   **策略 A (简单)**：视为文件修改，触发大量重索引（耗时）。
*   **策略 B (进阶)**：为每个 Git 分支维护独立的 Collection 或 Namespace。切换分支时，RAG 切换查询目标库。

---

## 3. 本章小结

*   **本地优先**：对于 CC 辅助开发场景，推荐使用本地轻量级模型，配合本地向量库（如 Chroma/LanceDB），实现零隐私泄露和零网络延迟。
*   **Payload 至上**：向量只是入口，元数据（路径、行号、代码块内容）才是喂给 CC 的核心养料。
*   **混合检索是刚需**代码检索必须兼顾“语义理解”和“精确符号匹配”，单纯的向量检索在查找变量名时会失效。
*   **拒接全量重建**：必须实现基于文件 Hash 的增量更新机制，否则你的 RAG 会成为开发机的资源黑洞。

---

## 4. 练习题

### 基础题

**Q1: 维度与存储体积**
你选择了 OpenAI `text-embedding-3-large` (3072 维) 且未进行降维。每个维度是 `float32` (4 bytes)。
如果你有 100 万个 chunks。仅向量数据（不含元数据和索引开销）大约占用多少内存/磁盘？这对于本地运行的 RAG 合理吗？

<details>
<summary>点击查看参考答案</summary>

**答案：**
1.  **单向量大小**：3072 dims * 4 bytes/dim = 12,288 bytes ≈ 12 KB。
2.  **总量**：1,000,000 * 12 KB = 12,000,000 KB ≈ **11.4 GB**。
3.  **结论**：对于本地运行（通常依赖内存加载索引），11GB 的纯向量数据非常庞大，加上 Metadata 和 HNSW 索引结构，可能需要 20GB+ 内存。这对于普开发机**极不合理**。
4.  **建议**：使用量化（Quantization, 如 int8）或更低维度的模型（384/768 维）。
</details>

**Q2: 脏数据入库**
你的 Ingest 脚本没有过滤文件类型。结果检索时，CC 经常收到一堆乱码，经检查是 `.png` 图片和 `.pyc` 字节码文件被强行当做文本读取并索引了。
请设计一个简单的规则集来防止这种情况。

<details>
<summary>点击查看参考答案</summary>
**答案：**
**白名单策略 (Allowlist) > 黑名单策略 (Blocklist)**。
1.  **定义白名单**：只处理 `.md`, `.txt`, `.py`, `.js`, `.ts`, `.go`, `.java`, `.json` 等明确的文本格式。
2.  **二进制检测**：对于无后缀或未知后缀文件，读取前 512 字节，检查是否包含空字节 (`\x00`)。如果包含，通常视为二进制文件并跳过。
3.  **忽略目录**：强制忽略 `.git/`, `node_modules/`, `__pycache__/`, `dist/`, `build/`。
</details>

**Q3: 路径的相对性**
你在 Metadata 中存储了绝对路径 `/Users/tom/project/src/main.py`。
当你想把这个向量库分享给同事 Jerry（路径为 `/Users/jerry/work/project/...`）使用时，会发生什么？CC 能找到文件吗？

<details>
<summary>点击查看参考答案</summary>
**答案：**
1.  **后果**：Jerry 的 CC 读取到 `/Users/tom/...` 的路径，尝试读取文件时会报错“文件不存在”或无权限。
2.  **修复**：始终存储**相对于项目根目录的相对路径** (`src/main.py`)。
3.  **运行时拼接**：在 RAG 服务启动时，接收一个 `--project-root` 参数。检索结果返回给 CC 前，动态将 `rel_path` 拼接为当前机器的绝对路径（如果 CC 需要绝对路径），或者直接给 CC 相对路径（通常 CC 更喜欢相对路径）。
</details>

---

### 挑战题

**Q4: 语义漂移与“过期”索引**
代码库重构了。`AuthController` 类被从 `auth.ts` 移动到了 `users.ts`，且逻辑完全改变。
由于某种原因，你的增量更新逻辑只添加 `users.ts` 的新 chunk，却因为 bug 没有删除 `auth.ts` 的旧 chunk。
此时用户问“如何修改登录逻辑”，RAG 返回了新旧两份代码。这会对 CC 造成什么具体的困扰？

<details>
<summary>点击查看参考答案</summary>
**答案：**
1.  **幻觉源头**：CC 会看到两份相互矛盾的“事实”。它无法区分哪份是最新的，除非 Metadata 中有明确的时间戳且 CC 懂得去比较。
2.  **引用错误**：如果 CC 采纳了旧 chunk 的信息，它可能会建议修改 `auth.ts`。但该文件可能已被删除或不再包含该类。用户执行 CC 给出的 `edit` 命令会失败。
3.  **修复思路**：
    *   **严格的清理逻辑**：索引前必须校验“数据库中的文件列表”与“磁盘文件列表”的差集。
    *   **TTL (Time To Live)**：(高级) 为 chunk 设置过期时间，强迫定期刷新。
</details>

**Q5: 量化 (Quantization) 的代价**
为了节省内存，你启用了向量库的 `Scalar Quantization (Int8)`，将 float32 压缩为 int8。
这大大提升了速度并降低了内存。
但是在什么特定的检索场景下，这种压缩会导致召回率显著下降？

<details>
<summary>点击查看参考答案</summary>
**答案：**
1.  **场景**：当查询非常细微，或者候选项之间的差异极小时（**Fine-grained differences**）。
2.  **例子**：两个版本的代码 `fix_bug_v1` 和 `fix_bug_v2` 只有几行代码差异。在 Float32 空间中，它们的向量距离可能很小但可区分（e.g., distance 0.001）。
3.  **后果**：压缩到 Int8 会丢失精度，导致这两个向量在量化空间中可能被映射到同一个“桶”里，或者排序错乱。
4.  **补救**：使用 **Rescoring (重排序)**。先用 Int8 检索出 Top-100，再读取这 100 个向量的 Float32 原始值（如果存了的话）进行精确排序。
</details>

**Q6: 多租户/多项目隔离**
你希望你的 RAG 服务同时支持多个本地项目。
如果不为每个项目启动一个单独的向量库实例，你应该如何在同一个库中隔离它们？
如果用户在 Project A 中提问，却检索到了 Project B 的代码，这是一个严重的安全/体验事故。

<details>
<summary>点击查看参考答案</summary>
**答案：**
1.  **Namespace/Collection**：大多数向量库支持 Collection 概念。为每个项目创建一个 Collection (`proj_a_vectors`, `proj_b_vectors`)。
2.  **Metadata Partitioning**：如果必须在同一个 Collection，必须在 Metadata 中强制加入 `project_id` 字段。
3.  **强制过滤**：在检索接口层（API Layer），**强制**注入过滤条件 `where={"project_id": current_project}`。绝不能依赖客户端（CC）自己去传过滤条件。
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 1. 忽略 `.gitignore` 导致的“噪声风暴”
*   **现象**：检索结果里充满了 `node_modules` 里的第三方库代码，或者是构建产物 `dist/main.js`（通常是一行超长的混淆代码）
*   **原因**：Ingest 脚本直接遍历目录，没有解析 `.gitignore`。
*   **后果**：索引体积膨胀 10 倍，且检索质量极差（CC 根本不想看 minified code）。
*   **调试**：检查索引后的文件列表，确认是否包含隐藏文件或构建目录。

### 2. 只有 `Top-K` 没有 `Score Threshold`
*   **现象**：用户问了一个完全无关的问题（如“今天天气如何”），RAG 依然强行返回了 5 段代码作为上下文。CC 被迫基于这些无关代码强行回答，或者感到困惑。
*   **原因**：向量检索总能找到“距离最近”的邻居，哪怕最近的邻居距离也很远。
*   **对策**：设置**相似度阈值 (Similarity Threshold/Cut-off)**。例如，如果 Cosine Similarity < 0.7，则丢弃该结果。如果 Top-1 都不满足，则返回空，告诉 CC “没有找到相关资料”。

### 3. ID 设计的随机性
*   **现象**：使用 `uuid()` 生成 ID。每次重建索引或增量更新时，即使内容没，ID 也变了。
*   **后果**：无法去重。数据库里可能存了多份完全相同的 Chunk，浪费空间且污染检索结果。
*   **对策**：使用**确定性 ID**。建议 `ID = hash(file_path + chunk_index)` 或 `ID = hash(chunk_content)`。这样相同的文本永远生成相同的 ID，天然实现幂等写入。

### 4. 盲目追求 MTEB 高分模型
*   **现象**：选用了一个 10B 参数的巨大 Embedding 模型，MTEB 排名前三。
*   **后果**：本地笔记本运行 RAG 时，每次嵌入查询需要 2 秒，检索体验极差。且该模型可能并未针对代码优化，效果不如专门的小型代码模型。
*   **对策**：对于本地外挂 RAG，**速度 > 极致精度**。优先选轻量级（< 500MB）模型。
