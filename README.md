# ChatBI Project

企业级 ChatBI / Text2SQL 最小可行产品：把业务人员的自然语言问题转换成 SQL，查询 MySQL 数据库并返回格式化结果。

系统以 `query_parser → prompt_builder → llm_client → database → result_formatter` 为主链路，并逐步集成了规则修复、指标知识注入、Schema Linking、指标 RAG、Agent 规划等增强能力。既可通过命令行交互使用，也可作为 REST API 提供服务，附带 SSE 流式查询和简易前端页面。

## 核心能力

- **自然语言转 SQL**：基于大语言模型生成 SQL，支持 Few-shot 示例与业务规则约束，降低生成错误率。
- **指标知识注入**：从 `indicators.json` / `indicators_full.json` 中识别业务指标口径，注入提示词，保证统计口径一致。
- **Schema Linking**：按需检索相关表结构，避免全量 Schema 占用上下文。
- **指标 RAG**：基于 Chroma 向量库语义检索指标定义，可作为关键词匹配路径的补充。
- **查询分解与 Join 推理**：`query_decomposer.py` / `join_resolver.py` 处理复杂多表问题。
- **安全控制**：`security.py` 提供用户上下文与权限校验，限制越权数据访问。
- **执行结果评估**：`evaluator.py` 对比生成 SQL 与预期 SQL 的执行结果，计算 Execution Accuracy。
- **服务化接口**：FastAPI 提供同步查询、SSE 流式查询、健康检查，并挂载静态前端页面。

## 项目结构

```text
chatbi-project/
├── main.py                 # 主入口：ChatBISystem 主类 + 命令行交互
├── api_service.py          # FastAPI 服务入口：REST / SSE 接口
├── config.py               # 配置管理（环境变量 → 应用配置）
├── database.py             # 数据库连接与查询执行
├── query_parser.py         # 问题解析
├── prompt_builder.py       # 提示词构建
├── llm_client.py           # LLM 调用封装
├── result_formatter.py     # 结果格式化
├── security.py             # 用户上下文与权限控制
├── indicator_knowledge.py  # 指标知识（关键词路径）
├── indicator_retriever.py  # 指标 RAG 检索
├── schema_generator.py     # Schema Linking 相关
├── field_matcher.py        # 字段匹配
├── table_retriever.py      # 表检索
├── query_decomposer.py     # 复杂问题分解
├── join_resolver.py        # Join 路径推理
├── agent_planner.py        # Agent 规划
├── error_analyzer.py       # 错误分析
├── evaluator.py            # SQL 效果评估
├── report_generator.py     # 报告生成
├── runtime_factory.py      # 运行时组件装配
├── indicators*.json        # 指标定义
├── test_cases.json         # 评估测试用例
├── tests/                  # 单元测试
├── static/index.html       # 简易前端页面
├── text2sql_v0.py / v1.py  # 早期教学版本（Zero-shot / Few-shot）
└── pyproject.toml          # 项目依赖与元数据
```

## 环境要求

- Python >= 3.13
- MySQL（默认库：`chatbi_mvp`）
- 兼容 OpenAI 协议的 LLM 服务（默认配置使用千问兼容接口）
- 推荐使用 [uv](https://docs.astral.sh/uv/) 管理依赖

## 快速开始

### 1. 安装依赖

```bash
uv sync
```

### 2. 配置环境变量

在项目根目录创建 `.env` 文件（该文件已在 `.gitignore` 中，不会提交）：

```dotenv
# LLM 配置
OPENAI_API_KEY="your-api-key"
OPENAI_BASE_URL="https://your-llm-endpoint/v1"
LLM_MODEL="qwen4-max"
EMBEDDING_MODEL="text-embedding-v4"

# 数据库配置
DB_HOST="127.0.0.1"
DB_PORT="3306"
DB_USER="root"
DB_PASSWORD="your-password"
DB_NAME="chatbi_mvp"
```

可选配置项（均有默认值）：`APP_ENV`、`DB_DRIVER`、`DB_DEFAULT_SOURCE`、`DB_POOL_SIZE`、`DB_POOL_MAX_OVERFLOW`、`DB_POOL_TIMEOUT`、`DB_SLOW_QUERY_THRESHOLD_MS`、`DB_CONNECT_TIMEOUT`、`DB_READ_TIMEOUT`、`DB_WRITE_TIMEOUT`、`LLM_MAX_TOKENS`。

功能开关（通过环境变量控制，默认只在 `APP_CONFIG["features"]` 中生效）：

| 开关 | 默认值 | 说明 |
|------|--------|------|
| `FEATURE_FEW_SHOT` | `true` | Few-shot 示例 |
| `FEATURE_RULES` | `true` | 业务规则约束 |
| `FEATURE_GUARDS` | `true` | 错误防护 |
| `FEATURE_INDICATOR_KNOWLEDGE` | `true` | 指标知识注入 |
| `FEATURE_SCHEMA_LINKING` | `false` | Schema Linking |
| `FEATURE_INDICATOR_RAG` | `false` | 指标 RAG |

### 3. 命令行使用

```bash
# 直接提问
uv run python main.py "上个月各产品线的销售额是多少？"

# 交互模式（输入 exit / quit / q 退出）
uv run python main.py
```

### 4. 启动 API 服务

```bash
uv run python api_service.py
```

服务默认监听 `0.0.0.0:8000`：

| 地址 | 说明 |
|------|------|
| `http://localhost:8000/docs` | Swagger 交互式 API 文档 |
| `http://localhost:8000/openapi.json` | OpenAPI 规范（可导入 Apifox） |
| `http://localhost:8000/static/index.html` | 简易前端页面 |
| `http://localhost:8000/health` | 健康检查 |

### API 端点

| 接口 | 方法 | 说明 |
|------|------|------|
| `/api/v1/query` | POST | 同步查询，一次性返回完整结果 |
| `/api/v1/query/stream` | POST | SSE 流式查询，逐步推送 SQL 和结果 |
| `/health` | GET | 健康检查 |

同步查询示例：

```bash
curl -X POST http://localhost:8000/api/v1/query \
  -H "Content-Type: application/json" \
  -d '{"question": "统计各区域的销售额"}'
```

请求体可选字段：`use_few_shot`、`use_rules`、`use_guards`、`use_indicator_knowledge`、`use_schema_linking`、`use_indicator_rag`、`source_id`。

SSE 流式接口事件类型：

| 事件 | data 结构 | 说明 |
|------|-----------|------|
| `sql_chunk` | `{"content": "SELECT..."}` | SQL 文本片段，前端逐字拼接 |
| `sql_done` | `{"sql": "SELECT ..."}` | 完整 SQL |
| `result` | `{"columns": [], "rows": [], "row_count": 0}` | 查询结果 |
| `error` | `{"error": "...", "error_type": "..."}` | 错误信息 |

### 5. 运行测试

```bash
uv run pytest tests/
```

## 数据库说明

示例业务模型围绕电池/储能业务，主要表包括：

- `dim_customers`：客户维度表
- `dim_products`：产品维度表
- `sales_orders`：销售订单表
- `exchange_rates`：汇率表
- `finance_expenses`：费用表

指标口径定义在 `indicators.json` 和 `indicators_full.json`，可由指标知识模块或向量检索模块注入到提示词中。

## 注意事项

- `.env` 含密钥，请勿提交到版本库；生产环境应通过密钥管理服务注入。
- API 服务当前 CORS 配置为 `allow_origins=["*"]`，仅限本地开发使用，上线前请收紧为具体域名。
- `chroma_db/` 为向量库本地数据，已加入 `.gitignore`，首次使用指标 RAG 时需初始化。

## 许可证

本项目仅用于内部学习与演示。
