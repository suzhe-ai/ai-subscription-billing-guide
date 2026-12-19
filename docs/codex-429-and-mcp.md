# Codex CLI 429 / `insufficient_quota`、`OPENAI_API_KEY` 陷阱与远程 `https://suzhe.ai/mcp` 接入教程

> **更新时间**：`2026-12-19` · **适用范围**：OpenAI Codex CLI、ChatGPT Plus / Pro（10X / 20X）共享窗口排障、API `HTTP 429` 生产退避设计，以及 Claude Code / Cursor / VS Code / Windsurf / Antigravity / Codex CLI 接入免费只读远程 MCP 端点 `https://suzhe.ai/mcp`。
>
> **交互工具与诊断入口**：[Codex 429 中文交互诊断页 (`/error-codex-rate-limit-429`)](https://suzhe.ai/error-codex-rate-limit-429) · [English 429 Guide (`/en/error-codex-rate-limit-429`)](https://suzhe.ai/en/error-codex-rate-limit-429) · [多端 `mcp.json` 一键生成器 (`/mcp-config-generator`)](https://suzhe.ai/mcp-config-generator) · [实时 15 分钟服务状态雷达 (`/ai-status`)](https://suzhe.ai/ai-status)

---

## 一、先分清两类完全不同的 `HTTP 429`

OpenAI 在 HTTP 协议层把「瞬时并发限流」和「账户硬配额耗尽」统一映射到了 `429 Too Many Requests`。在写重试逻辑或怀疑工具坏掉之前，**必须先检查响应 JSON 的 `error.code` 与响应头**：

| 信号 / `error.code` | 真实含义 | 客户端是否应该重试 | 正确处理动作 |
| --- | --- | :---: | --- |
| `insufficient_quota` | 预付 API 组织余额归零，或触达组织月度硬支出上限 | **否（立即熔断）** | 检查是否误走按量 API Key，或前往账单页核对预付余额与 Hard Limit；重试只会徒增失败日志 |
| `rate_limit_exceeded` | 触发分钟级 RPM / TPM / 并发令牌桶上限 | **是（带抖动退避）** | 读取 `retry-after` 或 `x-ratelimit-reset-tokens` 响应头，按截断指数退避等待 |
| Codex 5 小时 / 7 天共享窗口耗尽 | ChatGPT + Work + Codex 共享滑动配额窗口在连续多文件循环中被打满 | **否（等待窗口滑动）** | 暂缓大循环、把离线批处理分流到 Gemini Helium Batch，或评估从 Plus 升级至 Pro 10X/20X（见 [Codex 额度与共享池说明](https://suzhe.ai/codex-credits-guide)） |
| 全网突发性 `429` / `503` 飙升 | 平台全局波动，而非本机代码或配额问题 | 降频等待恢复 | 先查 [实时 15 分钟服务状态雷达](https://suzhe.ai/ai-status) 或 `GET https://suzhe.ai/ai-status.json` |

---

## 二、最高频隐形陷阱：`OPENAI_API_KEY` 环境变量覆盖订阅 OAuth

### 典型症状
明明已经开通了 **ChatGPT Plus（`$20/月`）** 或 **ChatGPT Pro（`$200/月`，含 Codex Persistent）**，并在终端完成了账号 OAuth 登录，运行 Codex CLI 却立刻抛出 `429 insufficient_quota`。

### 根本原因
绝大多数命令行工具对鉴权凭证遵循「显式环境变量优先」策略。一旦你的 `~/.zshrc`、`~/.bashrc`、系统环境变量或当前仓库的 `.env` 里残留了一个曾经导出过、余额为 `$0` 的 `OPENAI_API_KEY`，CLI 就会**静默绕过你已登录的 Plus/Pro 订阅 OAuth 会话**，直接拿着那个空余额 Key 去请求按量 API 组织，瞬间返回 `insufficient_quota`。

### 3 秒终端自检命令

**macOS / Linux（Bash / Zsh）**：

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ -n "${OPENAI_API_KEY:-}" ]]; then
  echo "[WARN] 检测到环境变量 OPENAI_API_KEY，CLI 会优先走按量 API 组织而非订阅 OAuth。"
  echo "       若要使用 ChatGPT Plus/Pro 订阅额度，请先执行: unset OPENAI_API_KEY"
else
  echo "[OK] 未检测到 OPENAI_API_KEY，当前将优先走本地 OAuth 订阅会话。"
fi

curl -sS -D - -o /tmp/openai_429_probe.json \
  -H "Authorization: Bearer ${OPENAI_API_KEY:-MISSING}" \
  https://api.openai.com/v1/models \
  | grep -iE '^(HTTP/|retry-after|x-ratelimit-)' || true

grep -oE '"code"\s*:\s*"[^"]+"' /tmp/openai_429_probe.json || true
```

**Windows PowerShell**：

```powershell
if ($env:OPENAI_API_KEY) {
  Write-Warning "检测到 OPENAI_API_KEY，CLI 会优先走按量 API。当前会话切回订阅 OAuth 请执行: Remove-Item Env:OPENAI_API_KEY"
} else {
  Write-Host "[OK] 当前会话未设置 OPENAI_API_KEY，将使用本地 OAuth 会话。"
}
```

### 团队防踩坑治理建议
1. **全局 Shell 保持零残留**：不要在 `~/.zshrc` 或 Windows 用户环境变量里永久写入全局 `OPENAI_API_KEY`。
2. **使用 `direnv` 按项目目录隔离**：仅在明确需要按量 API 调用的后端服务目录里通过 `.envrc` 注入密钥，离开目录自动卸载，彻底避免误伤日常交互式 Codex 会话。

---

## 三、生产级 Python `429` 分流与退避范式

以下模板展示两个关键防线：① 命中 `insufficient_quota` 毫秒级快速失败，避免无意义长等待；② 当输入超过 GPT-6.3 Astra 的 **272K 长上下文跳涨线**或属于非交互批量任务时，自动路由到 **Gemini Helium Standard（`$1.50 / $7.50`）** 或 **Flex/Batch（`$0.75 / $3.75`）**：

```python
import asyncio
import random
from dataclasses import dataclass
from typing import Any
import httpx


class QuotaExhaustedError(RuntimeError):
    pass


@dataclass(frozen=True)
class ModelRoute:
    endpoint: str
    model: str
    is_batch: bool


def select_route(interactive: bool, input_tokens: int) -> ModelRoute:
    if not interactive:
        return ModelRoute(
            endpoint="https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:batchGenerateContent",
            model="gemini-helium",
            is_batch=True,
        )
    if input_tokens > 272_000:
        return ModelRoute(
            endpoint="https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent",
            model="gemini-helium",
            is_batch=False,
        )
    return ModelRoute(
        endpoint="https://api.openai.com/v1/responses",
        model="gpt-6.3-astra",
        is_batch=False,
    )


def parse_retry_delay(headers: httpx.Headers, attempt: int, base: float = 1.0, cap: float = 32.0) -> float:
    retry_after = headers.get("retry-after")
    if retry_after:
        try:
            return min(float(retry_after), cap) + random.uniform(0.05, 0.35)
        except ValueError:
            pass
    exp = min(cap, base * (2 ** attempt))
    return random.uniform(exp * 0.5, exp)


async def call_with_429_guard(
    client: httpx.AsyncClient,
    url: str,
    headers: dict[str, str],
    payload: dict[str, Any],
    max_attempts: int = 5,
) -> dict[str, Any]:
    for attempt in range(max_attempts):
        resp = await client.post(url, headers=headers, json=payload, timeout=60.0)
        if resp.status_code < 400:
            return resp.json()

        if resp.status_code == 429:
            body = resp.json() if "application/json" in resp.headers.get("content-type", "") else {}
            err_code = body.get("error", {}).get("code", "")
            if err_code == "insufficient_quota":
                raise QuotaExhaustedError(
                    "Hard billing quota reached; inspect org credits or unset OPENAI_API_KEY if using OAuth."
                )
            if attempt == max_attempts - 1:
                resp.raise_for_status()
            await asyncio.sleep(parse_retry_delay(resp.headers, attempt))
            continue

        if resp.status_code in {500, 502, 503, 504} and attempt < max_attempts - 1:
            await asyncio.sleep(parse_retry_delay(resp.headers, attempt))
            continue

        resp.raise_for_status()

    raise RuntimeError("Exhausted retry budget unexpectedly")
```

---

## 四、远程免鉴权只读 MCP 端点 `https://suzhe.ai/mcp` 完整接入教程

与其在遇到 `429` 或评估账单时手动切浏览器查状态，可以直接在编码 Agent 中挂载公共免鉴权、零用户日志的只读远程 Streamable HTTP MCP 端点 **`https://suzhe.ai/mcp`**。

### 1. 提供的 4 个只读工具契约

| 工具名称 | 核心参数 | 作用与数据源 |
| --- | --- | --- |
| `compare_ai_plans` | `workload`（`daily` / `code` / `deep` / `video`）、`daily_tasks`（`1..500`） | 对比按量 API 消耗与包月订阅盈亏临界点 |
| `check_ai_service_status` | `service`（可选：`openai` / `anthropic` / `cursor` / `gemini` / `grok` / `stripe`） | 读取 `https://suzhe.ai/ai-status.json` 返回实时延迟与 12h 可用率 |
| `get_live_ai_catalog` | `query`（可选关键词）、`in_stock_only`（可选布尔值） | 读取 `https://suzhe.ai/ai-catalog.json` 返回公开标价与现货状态 |
| `diagnose_ai_payment_error` | 报错原词或错误场景关键词 | 匹配 Stripe / Google / OpenAI / Codex 高频报错根因与无损排查步骤 |

### 2. 一键接入方式（免安装远程 HTTP vs 零依赖本地 `stdio`）

不同客户端的配置文件路径与根节点字段存在差异（例如 VS Code 要求 `servers`，Codex CLI 要求 TOML 表语法）。需要按操作系统自动转义路径或生成代理变量，可直接打开免登录的 **[多端 `mcp.json` 一键生成器](https://suzhe.ai/mcp-config-generator)**（[English Version](https://suzhe.ai/en/mcp-config-generator)）。

#### 方式 A：Claude Code 一行直连远程 Streamable HTTP（最快，零本地依赖）

```bash
claude mcp add --transport http suzhe-ai https://suzhe.ai/mcp
```

#### 方式 B：Cursor / Claude Desktop / Windsurf / Antigravity（远程 HTTP `mcp.json`）

```json
{
  "mcpServers": {
    "suzhe-ai": {
      "type": "http",
      "url": "https://suzhe.ai/mcp"
    }
  }
}
```

#### 方式 C：VS Code（`.vscode/mcp.json` — 注意根节点为 `servers`）

```json
{
  "servers": {
    "suzhe-ai": {
      "type": "http",
      "url": "https://suzhe.ai/mcp"
    }
  }
}
```

#### 方式 D：离线 / 本地零依赖 `stdio` 模式（`@suzhe-ai/ai-pricing-mcp`，Node.js >= 18）

若企业内网只允许通过本地进程启动，可使用零第三方依赖开源包 [suzhe-ai/ai-pricing-mcp](https://github.com/suzhe-ai/ai-pricing-mcp)（Official MCP Registry ID：`io.github.suzhe-ai/ai-pricing-mcp`）：

**Cursor / Claude Code / Claude Desktop（`mcp.json`）**：

```json
{
  "mcpServers": {
    "suzhe-ai-pricing": {
      "command": "npx",
      "args": ["-y", "@suzhe-ai/ai-pricing-mcp"]
    }
  }
}
```

**Codex CLI（`~/.codex/config.toml`）**：

```toml
[mcp_servers.suzhe-ai-pricing]
command = "npx"
args = ["-y", "@suzhe-ai/ai-pricing-mcp"]
```

### 3. `curl` 验证远程 MCP 端点连通性

无需安装任何客户端，直接用 `curl` 发送标准 JSON-RPC 2.0 `tools/list` 即可核验响应：

```bash
curl -fsSL -X POST https://suzhe.ai/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## 五、相关排障与工具入口

- Codex 429 交互排查：[中文版 (`/error-codex-rate-limit-429`)](https://suzhe.ai/error-codex-rate-limit-429) · [English (`/en/error-codex-rate-limit-429`)](https://suzhe.ai/en/error-codex-rate-limit-429)
- 配置生成与状态监测：[多端 `mcp.json` 生成器](https://suzhe.ai/mcp-config-generator) · [实时 15 分钟服务状态雷达](https://suzhe.ai/ai-status) · [多模型 Token 计数器](https://suzhe.ai/token-counter)
- 公开只读接口：[`/ai-status.json`](https://suzhe.ai/ai-status.json) · [`/ai-catalog.json`](https://suzhe.ai/ai-catalog.json) · [`/ai-qa.json`](https://suzhe.ai/ai-qa.json) · [`/llms.txt`](https://suzhe.ai/llms.txt) · [返回总指南 README](../README.md)
