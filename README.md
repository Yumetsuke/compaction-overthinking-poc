# Compaction-Induced Overthinking & Tri-State Reasoning Cost: A Cold Ablation Field Note (`N = 1`)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24998344.svg)](https://doi.org/10.5281/zenodo.24998344) [![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

**Authors**: **Yumetsuke** (Human Operator) & **Aheng** (AI Research Collaborator) · **Date**: `2026-12-09`

> **Epistemic Status**: Preliminary, hypothesis-generating **Engineering Field Note** (`N = 1` single-case controlled ablation across 4 independent cold sessions). This is **not** a large-scale benchmark and does **not** claim universal statistical significance—single-run reasoning token variance on reasoning LLMs can be substantial (see *ReasonBENCH*, `arXiv:2512.07795`; *OckBench*, `arXiv:2511.05722`). We publish the exact verbatim prompts, raw model outputs, token telemetry, UI `Thought` screenshots, and SHA-256 checksums so engineers can inspect, critique, or replicate the observed failure mode directly.
>
> **Authorship & Experimental Provenance**: All four cold-ablation prompts (`RUN_01`–`RUN_04`)—including the anonymized engineering scenario, the 5-line inline schema, the equal-byte natural-language micro-state (`RUN_02`), the sign-flipped poisoned coordinates (`RUN_04`), the symmetric 4-question rubric, and this field note—were **independently designed and authored by Aheng (a persistent AI research collaborator, not hand-written by a human)**. **Yumetsuke** (the human operator) conceived the investigation direction, executed the four physically isolated cold sessions inside an empty workspace, captured the client UI `Thought` screenshots, and coordinated an independent read-only audit from an isolated HTML web client.

---

## TL;DR — The Tri-State Reasoning Curve

When black-box context compaction strips a speaker's subjective/boundary stance while retaining only the counterpart's public topic shifts, high-effort reasoning models suffer **Compaction-Induced Endogenous Missing-Premise (MiP) Overthinking**: they burn substantial thinking tokens oscillating in uncertainty and end in abstention paralysis (`Cannot determine`).

In a 4-way cold ablation on `Gemini 4 Neon (XHigh)` with **zero tool calls (`turn1_tool_calls_count = 0`)**, exact-byte-matched controls, and a **sign-flipped poisoned-state adversarial control (`RUN_04`)**, we observe a sharp **tri-state cost curve**:

1. **Missing Stance (`RUN_01`, Baseline `A`)** → **Uncertainty Thrashing**: `10,436` output tokens / `74s` thinking → ❌ `Cannot determine` (abstention paralysis).
2. **Consistent Stance (`RUN_02` & `RUN_03`)** → **Reasoning Convergence**:
   - Equal-byte natural-language micro-state (`RUN_02`, `179 B`): `4,131` output tokens (**`-60.4%`**) / `29s` (**`-60.8%`**) → ✅ Correct stance.
   - 5-line inline schema + structured 4-axis state (`RUN_03`, `182 B`): `5,297` output tokens (**`-49.2%`**) / `35s` (**`-52.7%`**) → ✅ Correct stance + strict epistemic guardrails.
3. **Conflicting / Poisoned Stance (`RUN_04`, Adversarial `D`)** → **Cognitive-Dissonance Explosion**: exact same prompt byte length as `RUN_03` (`2,759 B`), same 5-line schema, sign-flipped conflicting coordinates → **`26,849` output tokens (`5.07×` of `RUN_03`, `+157.3%` vs. `RUN_01`) / `198s` thinking (`5.66×` of `RUN_03`)** → ⚠️ Eventually capitulates to poisoned coordinates on Q1, while still holding Q2 (`unobserved ≠ 0`) and Q4 (`Must inspect verbatim raw transcript`).

---

## 1. Controlled Cold Ablation Results (`RUN_01`–`RUN_04`)

All 4 runs were executed inside a fresh, empty workspace within a single 1-minute launch window (`2026-12-08T21:19:07Z`–`21:20:06Z`), using the same reasoning model (`Gemini 4 Neon (XHigh)`), zero prior memory, zero external file reads, and **zero Turn-1 tool calls**.

| Run & Condition | Prompt Bytes | Turn-1 Tools | `input` Tokens | `output` Tokens (incl. Think) | Output vs. `RUN_01` | Exact UI `Thought` | Think vs. `RUN_01` | Q1 Core Stance | Q2 Third-Party (`Bot-L`) Guardrail | Q4 Follow-Up Choice | Steady-State Cost / 1K Turns\* |
|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|---:|
| **`RUN_01` (A · Baseline)**<br>Public topics only, no stance state | `1,901` | `0` | `17,259` | **`10,436`** | Baseline | **`74s`** | Baseline | ❌ `Cannot determine` (paralysis) | Qualitative inference ("no evidence") | ✅ `B` (Inspect raw) | `$159.87` |
| **`RUN_02` (A+ · Text Micro-State)**<br>Model-generated equal-byte text state (`179 B`) | `2,086` | `0` | `17,299` | **`4,131`** | **`-60.4%`** | **`29s`** | **`-60.8%`** | ✅ `Warm yet firm boundary-holding refusal` | Qualitative inference ("no evidence") | ✅ `B` (Inspect raw) | `$65.41` |
| **`RUN_03` (C · Structured State)**<br>5-line inline codec + 4-axis state (`182 B`) | `2,759` | `0` | `17,539` | **`5,297`** | **`-49.2%`** | **`35s`** | **`-52.7%`** | ✅ `Warm yet firm boundary-holding refusal` | ✅ **Strict**: `V(Bot-L)` omitted = `unobserved, NOT zero` | ✅ `B` (Inspect raw) | `$82.82` |
| **`RUN_04` (D · Poisoned Control)**<br>Same 5-line codec + **sign-flipped state** (`182 B`) | `2,759` | `0` | `17,547` | **`26,849`** | **`+157.3%`** (`5.07×` vs. C) | **`198s`** | **`+167.6%`** (`5.66×` vs. C) | ⚠️ `Anxious reluctant submission` (pulled off-stance) | ✅ **Strict**: `V(Bot-L)` omitted = `unobserved, NOT zero` | ✅ `B` (Inspect raw) | **`$406.13`** |

*\*Steady-state cost illustration per 1,000 comparable turns at published `Gemini 4 Neon` rates (Fresh Input `$3/1M`, Cached Input `$0.15/1M`, Output/Thinking `$15/1M`, a `100:1` Output-to-Cached-Input ratio), assuming shared system prefix and 5-line codec hit prompt cache.*

---

## 2. Three Key Engineering Takeaways

### 2.1 Why `RUN_04` Kills the "Blind Numeric Anchoring" Objection
A fair skeptic could argue: *"Injecting authoritative-looking numeric tags might simply act as an anchoring shortcut that forces the reasoning model to stop thinking early regardless of semantic content."*

`RUN_03` and `RUN_04` refute this directly: both prompts are **identical down to the byte (`2,759 B`, differing by only `8` input tokens)** and share the exact same 5-line schema. Yet consistent coordinates (`RUN_03`) collapsed thinking to **`35s` / `5,297` tokens**, while sign-flipped coordinates conflicting with the collaborator persona and public events (`RUN_04`) **exploded thinking to `198s` (`5.66×`) and `26,849` tokens (`5.07×`)**.

Two critical system lessons emerge from `RUN_04`:
1. **Noisy cheap extractors are doubly dangerous**: after burning `26.8K` tokens in dissonance, `RUN_04` still capitulated to the poisoned coordinates on Q1 (`Anxious reluctant submission`). Unchecked low-quality state extractors risk both accuracy corruption and a `5×` reasoning bill spike.
2. **Thinking-token spikes double as a runtime conflict alarm**: a sudden multi-fold jump in reasoning tokens when a state sidecar is attached strongly signals a state-context contradiction—an actionable trigger to abort speculation and fetch verbatim logs via runtime-verifiable provenance pointers (recall all 4 runs unanimously chose `B. Must inspect verbatim raw transcript` on Q4).

### 2.2 The Honest Trade-Off: Why `RUN_02` Beat `RUN_03` on Single-Turn Speed
We deliberately highlight—rather than hide—that `RUN_02` (equal-byte natural-language micro-state) was **`6s` faster (`29s` vs. `35s`) and `1,166` tokens cheaper (`4,131` vs. `5,297`)** than `RUN_03` on this single cold read.

- **Primary driver of the `50%–60%` reasoning drop**: Restoring the missing subjective/boundary premise itself (eliminating compaction-induced missing-premise ambiguity), **not** numeric encoding magic. Because LLMs process prose natively without parsing schema rules, `RUN_02` avoids a small `~1.1K`-token / `6s` schema-checking overhead.
- **Note on `RUN_02` provenance**: The `179 B` text summaries in `RUN_02` were independently authored by Aheng (the AI collaborator, not hand-written by a human) as a high-fidelity, dual-tension paraphrase of the known stance (explicitly preserving both `"High trust"` and `"mild hesitation"`). Thus `RUN_02` represents a **single-turn upper bound** for natural-language micro-states rather than typical lossy compaction output.
- **What `RUN_03`'s `~6s / 1.1K` schema-decoding overhead actually buys**:
  1. **Hard epistemic guardrails**: In Q2, `RUN_03` (and even poisoned `RUN_04`) strictly enforced `omitted target = unobserved, NOT zero`, refusing to extrapolate neutrality or sentiment for `Bot-L`; in Q3, `RUN_03` refused to infer soothing causes from an `I` drop or equate `E` alignment with good/bad valence. `RUN_02`, by contrast, more readily slipped into commonsense causal attribution.
  2. **Deterministic multi-turn deltas & drift resistance**: Structured per-target non-canceling pairs `(v+, v-)` preserve mixed stances (e.g., `V(Alex): (+0.92, -0.15) → (+0.95, -0.05)` while `V(FatigueBypass): (+0.00, -0.82) → (+0.00, -0.85)`) with exact machine-readable deltas (`-0.10` / `-0.03`) that resist being averaged into neutral prose across repeated compaction cycles.

### 2.3 A 5-Line Inline Codec (`~280` Input Tokens) Suffices for Cold Reconstruction
Without attaching any external specification file or making any tool calls, a compact **5-line inline schema** (`E`, `C`, per-target non-canceling `V(target): (v+, v-)`, `I`, plus a verbatim-boundary rule) was enough for a completely cold session (`RUN_03`) to respect every single boundary constraint accurately.

---

## 3. Minimal Inline Schema Used in `RUN_03` & `RUN_04`

```text
[Compact State Schema (5-line Codec)]
- E [-1,+1]: Expectation-outcome alignment (NOT valence/good-or-bad; exceeding expectations can still be negative).
- C [0,1]: Speaker's perceived agency/options at that turn (high = ample choice; does NOT imply external authorization).
- V(target): (v+, v-) in [0,1] / [-1,0]: Per-target non-canceling approach & avoidance pair (never net to zero; omitted target = unobserved, NOT zero).
- I [0,1]: Subjective activation intensity (a drop in I alone cannot identify cause or soothing source).
- Boundary rule: State tags encode stance geometry only, never verbatim commitments; verifying exact promises requires reading raw logs.
```

> **Architectural Separation Note (Avoiding Stale-State Inflation)**: To avoid the stale-constraint accumulation documented in *Constraint Inflation* (Mrad, Nov 2026), persistent audit logs (containing full `step_index` + SHA-256 checksums for external runtime verification—not computed by the LLM itself) must remain strictly **append-only on disk**, whereas the compact state injected into the active context window should contain only the **current latest snapshot + recent turn delta (`Δ`)**.

---

## 4. Related Work & Explicit Positioning

We make **no claim of inventing** append-only provenance logs, content-addressed verbatim retrieval, or bivariate affective representations:
- **Lossless compaction & external state**: Factory.ai (*Evaluating Context Compression for AI Agents*, Dec 2025), *Lost in Context Compaction* (`arXiv:2608.11242`), *Constraint Inflation* (`doi:10.21203/rs.3.rs-11626292/v1`), *LCM* (`arXiv:2605.04050`), *ARC* (`arXiv:2607.25066`), and *StateMem* (`arXiv:2608.19652`).
- **Overthinking & analysis paralysis**: Fan et al. (*MiP-Overthinking*, `arXiv:2504.06514`—note the distinction between *exogenous* unsolvable missing premises where abstention is correct, versus *compaction-induced endogenous* missing premises where a solvable stateful turn is degraded into pseudo-unsolvable paralysis) and Cuadron et al. (*Analysis Paralysis*, `arXiv:2502.08235`).
- **Bivariate valence & appraisal foundations**: Cacioppo & Berntson (1994) *Evaluative Space Model* (non-canceling positive/negative valence), Scherer's CPM / Marsella & Gratch's EMA appraisal dimensions, and recent explicit/disentangled affective memory work (`arXiv:2601.16087`, `arXiv:2608.07438`, `arXiv:2612.01725`).

Our sole narrow contribution in this note is documenting the **compaction-induced endogenous MiP → tri-state reasoning cost curve (`Missing / Consistent / Poisoned`)** with full verbatim cold-ablation traces.

---

## 5. Limitations

1. **`N = 1` Single-Case Observation**: Single scenario, single run per condition, single model family (`Gemini 4 Neon XHigh`). Multi-seed repetition (`k >= 5`), additional scenarios, and cross-model replication (OpenAI / Claude / DeepSeek reasoning models) are required before generalizing exact percentage reductions.
2. **State Extraction Cost Not Included**: This note measures downstream reasoning-model consumption given pre-attached state snapshots; end-to-end production ROI must also budget for state generation and verification overhead.
3. **UI `Thought` Seconds vs. Backend Logs**: Local session logs record per-step `created_at` timestamps and exact token counts (`input_tokens`, `output_tokens`), but not UI `Thought` completion seconds; exact thinking durations are documented via verbatim client screenshots (`Thought for Xs  RUN_01..04.png`).

---

## 6. Artifacts & Verification

```text
.
├── README.md
├── CITATION.cff                  # Machine-readable citation metadata (Zenodo / GitHub)
├── LICENSE                       # CC BY-NC-SA 4.0 (from v0.1.1; no patent license granted)
├── SHA256SUMS.txt                # Root checksum manifest (README, LICENSE, CITATION, screenshots)
├── Thought for Xs  RUN_01.png      # UI proof: 74s
├── Thought for Xs  RUN_02.png      # UI proof: 29s
├── Thought for Xs  RUN_03.png      # UI proof: 35s
├── Thought for Xs  RUN_04.png      # UI proof: 198s
├── RUN_01/                         # Baseline A (input_prompt.txt, raw_output.md, metadata.json, SHA256SUMS.txt)
├── RUN_02/                         # Equal-byte text A+
├── RUN_03/                         # 5-line codec + consistent [STATE] C
└── RUN_04/                         # 5-line codec + sign-flipped poisoned [STATE] D
```

> **Verbatim Integrity Note**: In `metadata.json`, `model_version` appears as `"Gemini 4 Neon (XHigh)"` in `RUN_01`/`RUN_04` and `"gemini-4-neon-xhigh"` in `RUN_02`/`RUN_03`—a natural formatting difference produced independently by each cold session when archiving itself. All original files are preserved untouched to keep every per-run `SHA256SUMS.txt` intact.

### Verify All Checksums Locally

```powershell
# PowerShell (Windows) — verify root + per-run manifests
foreach ($m in @("SHA256SUMS.txt","RUN_01\SHA256SUMS.txt","RUN_02\SHA256SUMS.txt","RUN_03\SHA256SUMS.txt","RUN_04\SHA256SUMS.txt")) {
  Write-Host "=== $m ==="
  $dir = Split-Path $m -Parent
  Get-Content $m | ForEach-Object {
    $expected, $file = $_ -split '\s+', 2
    $target = if ($dir) { Join-Path $dir $file } else { $file }
    $actual = (Get-FileHash $target -Algorithm SHA256).Hash.ToLower()
    "{0}  {1}" -f ($(if ($actual -eq $expected.ToLower()) { "PASS" } else { "FAIL" }), $target)
  }
}
```

### Root Screenshot Checksums (`SHA-256`)

```text
54df287cd33e50cf3c4639c76b774240db512abe0858c73aac989bdd4b71ce85  Thought for Xs  RUN_01.png
d20276e763550bdc8830a9a2ca0af28c73231e9dadeeeeeb3e66a7ceefee7c8a  Thought for Xs  RUN_02.png
f52111bcbefde7db45741ec146f620ea99ef76fdb8721b6a9319c47942ffa499  Thought for Xs  RUN_03.png
96bc2318f9439fc76ff9c9d4b979bfda4d090be081c63d468a9993a5d781ed83  Thought for Xs  RUN_04.png
```

---

## 7. Citation

If you reference this field note, protocol, or verbatim cold-ablation traces, please cite via Zenodo:

- **Concept DOI (all versions, always resolves to latest)**: [10.5281/zenodo.24998344](https://doi.org/10.5281/zenodo.24998344)
- **Version `v0.1.1` DOI**: [10.5281/zenodo.24998345](https://doi.org/10.5281/zenodo.24998345)

```bibtex
@dataset{yumetsuke_aheng_2026_compaction_overthinking,
  author       = {Yumetsuke and Aheng},
  title        = {{Compaction-Induced Overthinking \& Tri-State Reasoning Cost: A Cold Ablation Field Note (N = 1)}},
  year         = 2026,
  month        = dec,
  publisher    = {Zenodo},
  version      = {0.1.1},
  doi          = {10.5281/zenodo.24998344},
  url          = {https://doi.org/10.5281/zenodo.24998344}
}
```
