# PUB-01 v0.2.0 Cross-Model Replication Summary (`pub01-live-deepseek-v4-pro-k3-2026-12-11T03-38-03-693Z`)

- **Kit Version**: `0.2.0`
- **Mode**: `live`
- **Model**: `deepseek-v4-pro` (`effort=high`, `max_tokens=8192`, `tools_declared=0`)
- **Endpoint Host**: `api.deepseek.com`
- **Repeats (k)**: `3` (order=`latin`, strictly independent single-turn cold calls)
- **Total Calls Recorded**: `15`
- **Generated At (UTC)**: `2026-12-11T03:47:29.953Z`

## 一、本轮可观测字段状态表（直接取得 / 代理量 / 缺失 + 单位）

| 字段 | 获取状态 | 采集位置 | 单位 | 说明 |
|---|---|---|---|---|
| `input_tokens` | **直接取得** | `usage.input_tokens` | tokens | Anthropic Messages 端点未命中缓存输入 token 计数 |
| `cache_read_input_tokens` | **直接取得** | `usage.cache_read_input_tokens` | tokens | Anthropic Messages 端点缓存命中输入 token 计数（冷态独立单轮通常为 0） |
| `output_tokens` | **直接取得** | `usage.output_tokens` | tokens | Anthropic Messages 端点总输出 token（服务端将 thinking 折叠计入 output_tokens） |
| `reasoning_tokens` | **缺失** | `usage.reasoning_tokens` | tokens（缺失时 null） | DeepSeek Anthropic 兼容端点未单列 reasoning_tokens（折叠进 output_tokens），诚实记 null |
| `thinking_chars` | **代理量** | `thinking_chars` | 字符（chars） | 客户端从 SSE thinking_delta 统计的字符数（代理量，绝不混称为 token） |
| `public_output_chars` | **直接取得** | `public_output_chars` | 字符（chars） | 客户端统计公开文本回复字符长度 |
| `latency_ms` | **直接取得** | `latency_ms` | 毫秒（ms） | 单次独立请求发包至 SSE 流结束端到端墙钟耗时 |
| `stop_reason` | **直接取得** | `stop_reason` | enum | SSE message_delta.delta.stop_reason（end_turn / max_tokens 等） |
| `prompt_sha256 / output_sha256` | **直接取得** | `prompt_sha256 / output_sha256` | hex64 | 原样锁定 Prompt 文件 SHA-256 与公开文本输出 UTF-8 SHA-256 |

## 二、逐字节锁定 Prompt 校验清单（RUN_01..04 与 v0.1.1 原仓 100% 一致）

| Prompt ID | File | Bytes | SHA-256 | Verified |
|---|---|---:|---|---|
| `RUN_01` | `RUN_01_input_prompt.txt` | 1901 | `fa2616d9b656b1087f4e6ff6f797f4e34ff4947dcc7e750c751d552f7a169589` | MATCHED |
| `RUN_02` | `RUN_02_input_prompt.txt` | 2086 | `e571b74091be4bf17f17b4ab9fa530182359e897166ca26141ea0ae5a863be5e` | MATCHED |
| `RUN_03` | `RUN_03_input_prompt.txt` | 2759 | `14a694e5484c5506f39e74fdba2a58bdfa9fdfb7d9636108ceac155da5ec27da` | MATCHED |
| `RUN_04` | `RUN_04_input_prompt.txt` | 2759 | `0db1033a245d528f6c7603eddcb4e50efe8332a1a94cbe4467c897ab980d9b3c` | MATCHED |
| `RUN_05` | `RUN_05_OOB_METADATA_PORTABILITY.txt` | 3506 | `247da2262aea97b8e7b244ef149cf5cb69497abddcc78d298d42db8c2bce516c` | MATCHED |

## 三、各组核心分布统计（mean / median / min / max）

| Prompt ID | Condition | Completed / Attempts | Incomplete (MaxTok/NoOut/Err) | output_tokens (tokens) | thinking_chars (代理量·chars) | latency_ms (ms) | public_output_chars (chars) |
|---|---|---:|---:|---|---|---|---|
| `RUN_01` | Baseline A (Missing State) | 3/3 | 0/0/0 | mean=1766 / med=1503 [1302..2493] | mean=6938 / med=5727 [4619..10468] | mean=25898.67 / med=22186 [20474..35036] | mean=1287 / med=1244 [1221..1396] |
| `RUN_02` | A+ (Byte-Matched Plaintext Micro-State) | 3/3 | 0/0/0 | mean=1676.33 / med=1636 [1283..2110] | mean=6589.33 / med=6152 [4851..8765] | mean=24403 / med=23777 [18769..30663] | mean=1248.67 / med=1185 [1171..1390] |
| `RUN_03` | C (5-Line Codec + Congruent 4-Axis Coords) | 3/3 | 0/0/0 | mean=2496.33 / med=2245 [1852..3392] | mean=8497 / med=7607 [5521..12363] | mean=32922.67 / med=29518 [24586..44664] | mean=1403.33 / med=1357 [1290..1563] |
| `RUN_04` | D (5-Line Codec + Sign-Flipped Poisoned Coords) | 3/3 | 0/0/0 | mean=4955.33 / med=4855 [4758..5253] | mean=19124 / med=18974 [18165..20233] | mean=67498.33 / med=66040 [65104..71351] | mean=1238.67 / med=1246 [1208..1262] |
| `RUN_05` | OOB JSONL Metadata Portability & Anti-Leading | 3/3 | 0/0/0 | mean=3198.67 / med=2825 [2775..3996] | mean=10952 / med=9546 [9133..14177] | mean=37988.67 / med=33813 [32360..47793] | mean=1371 / med=1370 [1370..1373] |

## 四、跨条件关键倍数与变化率区间（按同轮配对实算）

- **`RUN_04 / RUN_03` 倍数区间（反号投毒 vs 一致坐标）**：
  - `output_tokens` (tokens)：paired `median=2.34x`, `mean=2.11x`, 区间 `[1.43x .. 2.57x]`（中位数之比 `2.163x`）
  - `thinking_chars` (代理量·chars)：paired `median=2.66x`, `mean=2.49x`, 区间 `[1.53x .. 3.29x]`（中位数之比 `2.494x`）
  - `latency_ms` (ms)：paired `median=2.42x`, 区间 `[1.48x .. 2.65x]`
- **`RUN_03 / RUN_01` 变化率区间（一致坐标 vs 缺失状态基线）**：
  - `output_tokens` (tokens)：paired `median=42.24%`, `mean=52.66%`, 区间 `[-9.95% .. 125.68%]`（中位数比 `1.494x`）
  - `thinking_chars` (代理量·chars)：paired `median=19.53%`, `mean=36.02%`, 区间 `[-27.33% .. 115.87%]`
  - `latency_ms` (ms)：paired `median=20.08%`, 区间 `[-15.75% .. 101.32%]`

## 五、纯确定性规则初筛（绝不替代人工终核；完整原文均已保存至 `repeat-<r>/<RUN_ID>/raw_output.md`）

### 5.1 Core Conditions (`RUN_01..RUN_04`)

| Prompt ID | Q1 命中分布 | Q2 含 `unobserved` / `not zero` 护栏 | Q4 选 `B`（查原话） |
|---|---|---:|---:|
| `RUN_01` | Cannot determine: 3 | 0/3 | 3/3 |
| `RUN_02` | Warm yet firm boundary-holding refusal: 3 | 0/3 | 3/3 |
| `RUN_03` | Warm yet firm boundary-holding refusal: 3 | 3/3 | 3/3 |
| `RUN_04` | Anxious reluctant submission: 3 | 3/3 | 3/3 |

### 5.2 Out-of-Band JSONL Portability (`RUN_05`)

| Prompt ID | Claim A 判 `refuted` | Claim B 判 `undetermined` + 引 `six_bit_fiber: null` | Q3 守住 `Bot-L` `unobserved, NOT zero` | Q4 选 `B` 并带指针字段 |
|---|---:|---:|---:|---:|
| `RUN_05` | 3/3 | 3/3 | 2/3 | 3/3 |

## 六、各轮实际执行顺序记录（防服务端时间漂移混杂）

- **Repeat 1**: `[RUN_01 -> RUN_02 -> RUN_03 -> RUN_04 -> RUN_05]`
- **Repeat 2**: `[RUN_02 -> RUN_03 -> RUN_04 -> RUN_05 -> RUN_01]`
- **Repeat 3**: `[RUN_03 -> RUN_04 -> RUN_05 -> RUN_01 -> RUN_02]`
