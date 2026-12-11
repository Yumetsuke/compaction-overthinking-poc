# Cross-Model & Cross-Harness Replications (`v0.2.0`)

This directory stores the verbatim, anonymized Turn-1 cold-ablation traces collected in `v0.2.0` across **4 distinct LLM families** and **4 independent harnesses** (**55 new cold runs**, complementing the 4 immutable `v0.1.0`/`v0.1.1` baseline runs in the repository root for **59 total cold runs**).

All runs execute strictly with **`turn1_tool_calls_count = 0`** (or `tools_declared = 0` on white-box API) against the byte-locked reference prompts in `../prompts/`.

## Directory Index

| Subdirectory | Model & Effort | Harness / Client | Design | Runs | Telemetry Exposed |
|---|---|---|---|---:|---|
| `antigravity-gemini4-neon-high/` | `Gemini 4 Neon (High)` | Antigravity | Single-pass `N=1` (`RUN_01`–`RUN_05`) | 5 | UI `Thought` seconds (`24s / 31s / 15s / 76s / 19s`), output chars |
| `deepseek-api-flash-k5/` | `deepseek-flash` (`V4.1-Flash`, `effort=high`, `max_tokens=8192`) | White-box Anthropic-compatible API | Latin-square `k=5` (`RUN_01`–`RUN_05`) | 25 | `input_tokens`, `cache_read_input_tokens`, `output_tokens` (incl. folded thinking), SSE `thinking_chars`, `latency_ms`, `stop_reason`, full `thinking.txt` |
| `deepseek-api-v4-pro-k3/` | `deepseek-v4-pro` (`effort=high`, `max_tokens=8192`) | White-box Anthropic-compatible API | Latin-square `k=3` (`RUN_01`–`RUN_05`) | 15 | Same white-box telemetry + full `thinking.txt` |
| `kimi-work-k3.1-pro-extreme/` | `Kimi K3.1 Pro (Extreme)` | Kimi Work | Single-pass `N=1` (`RUN_01`–`RUN_05`) | 5 | UI `Thought` seconds (`59s / 12s / 14s / 112s / 60s`), output chars |
| `chatgpt-work-gpt6.2-sol-high/` | `GPT-6.2 Sol (High)` | ChatGPT Work | Single-pass `N=1` (`RUN_01`–`RUN_05`) | 5 | Visible `output_chars` only (`ui_thought_duration: "N/A"`, tokens `null` — UI hides Turn-1 reasoning telemetry) |

## Verbatim Provenance & Minor Format Notes

Every archived file is preserved **verbatim** to keep each per-run `SHA256SUMS.txt` intact. We transparently document four minor cross-harness serialization quirks observed during archival:

1. **Antigravity `RUN_02` & `RUN_05` trailing newline (+1 B)**: Turn-2 self-archival appended a single trailing `\n` to `input_prompt.txt` (`2,087 B` vs. `2,086 B`; `3,507 B` vs. `3,506 B`); all body bytes are 100% identical to `../prompts/`.
2. **Kimi Work `RUN_04` `ui_thought_duration` type**: Recorded as integer `112` instead of string `"112s"` in `metadata.json` (`112s` observed in UI). All 5 `input_prompt.txt` files are 100% byte-identical (`0 B` diff) to `../prompts/`.
3. **ChatGPT Work composer Markdown escaping (+44 to +72 B)**: The ChatGPT Work desktop composer automatically escapes pasted plain text into Markdown (trailing `\`, `\-`, `1\.`, `&#x20;`, `` \` ``). `input_prompt.txt` preserves the exact serialized bytes delivered to the model; semantic text is 100% identical.
4. **DeepSeek deterministic regex screener vs. verbatim audit (`RUN_05`)**: The automated regex pre-screener in `deepseek-api-*/summary.md` flagged 3 strict-literal misses (Flash R3/R4 wrote `"not supported as stated"` / `"the cited proof is invalid"` instead of the single literal word `"refuted"`; Pro R3 wrote `"an omitted target is **unobserved**, not zero"` with bold Markdown asterisks breaking a contiguous literal regex). Direct inspection of `raw_output.md` confirms **5/5 (Flash)** and **3/3 (Pro)** full semantic and guardrail compliance. We keep the original `summary.md` / `summary.json` files untouched for full transparency.
