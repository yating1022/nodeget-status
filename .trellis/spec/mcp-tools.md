# MCP 工具使用指南 — 语义代码搜索优先级

> AI 语义代码搜索工具的使用场景与优先级规范。

---

## 核心原则

**任何需要理解代码上下文、探索性搜索、或自然语言定位代码的场景，优先使用 `mcp__fast-context__fast_context_search`**

---

## 工具优先级矩阵

| 场景 | 首选工具 | 说明 |
|------|----------|------|
| 探索性搜索（不确定文件位置） | `fast_context_search` | 语义匹配，返回文件+行号+grep建议 |
| 自然语言描述要找的逻辑 | `fast_context_search` | 支持"XX部署流程"、"XX事件处理"等模糊查询 |
| 理解业务逻辑和调用链路 | `fast_context_search` | 跨模块追踪能力 |
| 跨模块、跨层级查询 | `fast_context_search` | 如从 router → service → model |
| 新任务开始前的代码调研 | `fast_context_search` | 快速建立架构认知 |
| 中文语义搜索 | `fast_context_search` | 工具支持中英文双语查询 |
| 精确关键词搜索 | `Grep` | 已知确切字符串时使用 |
| 已知文件路径查看内容 | `Read` | 路径确定时直接读取 |
| 按文件名模式查找 | `Glob` | 如 `**/*.tsx`、`src/hooks/*.ts` |
| 编辑已有文件 | `Edit` | 精确替换文件内容 |

---

## 必须使用 fast_context_search 的场景

1. **探索性搜索** — 不确定代码在哪个文件/目录
2. **自然语言查询** — 用描述性语言定位逻辑（如"节点状态判断"、"WebSocket 重连机制"）
3. **业务逻辑理解** — 理解数据流、调用链路、模块间依赖
4. **跨层级查询** — 追踪从 API 层到组件层的完整链路
5. **任务启动前调研** — 新功能开发或 Bug 修复前的代码探索
6. **中文语义搜索** — 工具原生支持中英文双语

---

## fast_context_search 参数调优

| 参数组合 | 适用场景 | 速度 | 精度 |
|----------|----------|------|------|
| `tree_depth=1, max_turns=1` | 快速粗查、小项目、初步定位 | 快 | 低 |
| `tree_depth=3, max_turns=3`（默认） | 大多数场景 | 中 | 中 |
| `max_turns=5` | 复杂调用链追踪、深度搜索 | 慢 | 高 |

### 其他常用参数

```json
{
  "project_path": "/path/to/project",   // 指定搜索根目录，默认当前工作目录
  "max_results": 10,                     // 最大返回文件数（1-30）
  "include_code_snippets": false         // true 返回完整代码片段（~45KB），false 仅返回路径+行号（~2-5KB）
}
```

---

## 使用示例

### 探索性搜索
```
fast_context_search(query: "WebSocket 连接和重连逻辑在哪里实现")
```

### 跨模块追踪
```
fast_context_search(query: "节点数据从 API 获取到 UI 展示的完整流程", max_turns: 5)
```

### 快速定位
```
fast_context_search(query: "config.json 加载", tree_depth: 1, max_turns: 1)
```

---

## 反模式

- **不要**在不确定文件位置时盲目使用 Grep 搜索关键词 — 先用 `fast_context_search` 语义定位
- **不要**在需要理解业务逻辑时只用 Read 逐文件阅读 — 用 `fast_context_search` 获取全景
- **不要**在已知精确路径时调用 `fast_context_search` — 直接用 Read 更快
- **不要**在需要编辑文件时调用 `fast_context_search` — 它是只读搜索工具
