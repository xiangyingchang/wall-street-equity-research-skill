# Report Contract

## 变更目的约定

所有变更的目的，都是得出更加准确、科学的研究报告，帮助用户理解风险、收益和行动条件，指导实际投资。不要为了完善而完善；始终围绕投资判断保持目标意识。

每项变更先说明要减少哪类研究错误、改善哪项投资判断，再用相应证据或测试验证。不能提高研究准确性、可验证性或决策清晰度的改动，不因增加功能、检查或流程而推进。事实、解释与假设分开；结论不确定时明确说明，不制造确定性。

## Actual TTM and action consistency

实际 TTM 必须使用四个不同且连续的季度，与基线 `quarterly_series` 的 EPS 季度窗口一致，并且每个季度结束日不晚于 `report.as_of`。非自然年财务季度必须填写 ISO 日期 `period_end`；预测数据不能作为实际 TTM。

V3 的 `research.final_verdict.summary`、`hold_equals_buy`、`research_graph.debate.adjudication` 和每个 Theme 的 `decision_impact` 必须使用 `text_template` + `value_refs`，以 `format: action` 绑定 `/decision/new_money_action`。已有仓位动作可绑定 `/decision/existing_position_action` 或 `/decision/existing_position_candidate_action`。旧 Spec 的静态动作结论必须迁移；公司研究理由保留，但明确的动作词必须来自计算结果。此约束检查指定字段的绑定及明确动作词，不代替对全部研究文字的人工判断。上期评级对比由旧动作和当前动作生成，旧说明保留在审计数据中。

## Default Inputs

If the user says "按默认", state this near the top:

```markdown
> 默认输入：税务身份=中国大陆个人；持有周期=长期 3-10 年；机会成本=对应计价货币 10Y 国债 x2 + 相关高质量替代资产。
```

Adjust the benchmark by currency and asset class:

- USD assets: US 10Y Treasury x2, Nasdaq 100, S&P 500, Alphabet, Microsoft, NVIDIA, or other relevant US alternatives.
- RMB/HKD China assets: China 10Y government bond x2, CNOOC, Shenhua, CMB, broad China equity alternatives.

The tax identity and opportunity-cost benchmark are not optional flavor text: `report_lint.py` blocks any report that omits the tax identity, and blocks any valuation report that names no opportunity-cost benchmark. See Semantic Lint Gates below.

## Output Mode Defaults

These phrases imply a full report with [Notion delivery](notion-delivery.md):

- "跑一下 + 股票名/代码"
- "分析下 + 股票名/代码"
- "看看 + 股票名/代码"
- a bare ticker/company request that clearly refers to a stock

Only use a chat-only quick take when the user explicitly asks for "快评", "简单说下", "不用建文档", "先别写文件", or equivalent.

The saved report must not include visible YAML frontmatter. It must include default input, First-Page Verdict, Evidence Ledger, Key Forces, Variant View, Pre-Mortem, one Action Matrix, 9 fixed modules plus pre-module sections, final verdict, and source links.

Read `references/data-validation.md` before populating the Evidence Ledger. Automation may calculate and flag, but it must not fetch or silently resolve evidence conflicts.

Metadata such as ticker, company, market, date, verdict, and action belongs in the filename, title, Evidence Ledger, or internal workflow notes. Do not expose YAML frontmatter in the final report body.

For new reports, start from `templates/full-report.md` or generate a skeleton with `scripts/new_report.py`. Hand-written skeletons are not acceptable for full legacy-format reports. The generator runs recognition automatically and fails closed. For a manually created or copied canonical skeleton, immediately run `python3 scripts/report_audit.py recognize --report <report.md>`. Placeholder values are valid, but every mandatory decision field label must be recognized without ambiguity. Both paths must rerun recognition before extraction.

## Durable Research Pack

For a resumable or multi-session full report, initialize `research-pack-v1` with `scripts/new_report.py --research-pack [path]` or `scripts/research_pack.py init`. Initialization records absolute report continuity paths and refuses report/pack symlinks. `new_report.py` validates arguments and pack conflicts before touching an existing report, stages report and pack outputs, and rolls back both sides on failure; without a pack it prints only the historical report-path line. Follow `references/research-pack-v1.md` for the strict source, fact, checkpoint, and valuation-basis contracts.

The pack is a durable recovery checkpoint. It may preserve canonical inputs and detect stale downstream stages, but it does not fetch or validate real-world evidence and does not replace the report, lint, recognition, or audit verdict. Every downstream stage and valuation revision requires all upstream checkpoints through `facts_ready` to remain current by recomputed hash; a stale valuation lock may be replaced only after upstream recovery. Strict schema validation rejects duplicate JSON keys, unknown defined keys, non-finite JSON, malformed types, missing or cyclic fact/derived/source references, detached TTM fiscal dates (including shifted Q4 or annual FY anchors), invalid unit algebra/rounding/bindings, nonempty deferred `evidence_gates`, and recursive case-insensitive telemetry keys. URL hosts normalize IDNA dot variants and DNS trailing dots before source identity. Every skill-supported pack writer shares an advisory lock across read-modify-write; this prevents lost updates among cooperative writers but cannot protect against unrelated processes that bypass the lock.

## First-Page Verdict

Start full reports in this order:

1. First-Page Verdict (pre-module section)
2. Evidence Ledger (pre-module section)
3. 9 fixed modules

The verdict table must include:

| Item | Required judgment |
|---|---|
| Final rating | Buy / Hold-Index / Watchlist / Avoid |
| Current action | Buy / Hold / Reduce / Sell / Wait |
| Core reason | One sentence |
| Worth buying again at today's price | Yes / No / Unclear |
| Beats opportunity cost | Yes / No / Unclear |
| 10-year payback test | Pass / Fail / Super-compounder exception only |
| Safe buy zone | Target multiple and implied price |
| Biggest risk | One sentence |
| Needs manual verification | 1-3 most important items |

Immediately below this table, add one compact `### Researchability Record`, including First-page Confidence. Follow `references/researchability.md` exactly; do not add a second generic report-confidence label. The final verdict only confirms the distinction, without repeating the record.

## Key Forces

Inside module 1 (v3.2 Reader title: `## 1. Overview：商业模式与本次财报`; legacy title `## 1. 华尔街式全景扫描 Overview`), include a dedicated subsection named `### Key Forces`. Do not create an extra top-level `## Key Forces` section that interrupts the 9-module structure.

v3.2 Spec requirement: `research.overview.business_model` (who pays and how the company makes money) and `research.overview.earnings_update` (`period` / `changed` / `unchanged`) are mandatory; `research.overview.segments` (≥2, each bound to a revenue Fact) is strongly recommended so the Reader can render the segment revenue/mix/YoY table.

Rules:

- Identify 1-3 variables that will decide intrinsic value over the next 3-5 years.
- Give extra depth to modules connected to these variables; do not spread attention evenly when the value driver is concentrated.
- For latest-earnings updates only, add two bullets: `本次财报改变了什么` and `本次财报没有改变什么`. For ordinary full stock reports, do not force these bullets; use `Key Forces` to explain the core business model, value driver, and 1-3 variables that decide intrinsic value.

## Evidence Ledger

Include, when relevant:

- Current price, market cap, EV
- Net debt, cash, debt, interest coverage
- Revenue, net income, EPS, OCF, capex, FCF
- EPS/share and FCF/share using TTM, forward, or normalized口径
- PE, forward PE, EV/EBITDA, FCF yield, PB, dividend yield
- Dividend DPS, total dividends, buybacks, SBC, share count trend
- Segment revenue/profit, key operating metrics
- Liquidity and average trading value only when liquidity is a real constraint; for large liquid names, do not create a standalone liquidity module.
- 2-3 direct competitor valuation references
- Relevant 10Y government bond yield and opportunity-cost benchmark

Each row should include value, date, source/tier,口径, and confidence.

For calculated fields, add an input/output check: market cap (price x shares), valuation multiple (price / per-share metric), FCF/share, and any scenario target. Run `scripts/financial_rigor.py` where applicable. Record `consistent` at <=1%; reconcile and explain >1%-5%; block values >5% until Tier 1 verification. After lint, rerun recognition. Reports without a research pack use Audit v4 `extract --results-out` and `verdict --results`; v4 paths must be distinct and output files are an atomic pair. Its legacy numeric parser is frozen, so `/share` support is v5-only. Reports with strict bound derived records and current checkpoints through `draft_ready` use Audit v5 `extract --pack` and `verdict --pack`. V5 inputs use `fact_ref`/acyclic `derived_ref`; only payback years may be literal. Fiscal-date plausibility and unit algebra are validated before exact cells. V5 rejects `--results`, duplicate JSON keys, path collisions, symlink inputs, forged snapshot values or Python types, and cooperative concurrent pack changes. Verdict holds the shared pack lock from its in-lock snapshot comparison through commit. A failed verdict leaves artifacts unchanged; PASS atomically writes the manifest-bound `audit_passed` pack, and identical reruns remain PASS without byte changes. Both modes are offline, and legacy v4 manifest bytes and decisions remain compatible.

For A-share reports, the Evidence Ledger should be seeded from `scripts/a_share_prefetch.py` when possible. Use `summary` first, `peer_comparison` second, and raw `financials` only for drill-down. Do not blindly paste the JSON: convert it into the report table, keep Tier 1/Tier 2 labels explicit, and preserve `summary.manual_verification_notes`.

For US, HK, and other non-A-share reports, complete and disclose this preflight before the verdict:

- Latest company IR earnings release and any earnings deck/prepared-remarks PDF.
- Latest regulator filing: SEC 10-K/10-Q/8-K/20-F/6-K, HKEX annual/interim/announcement, or local equivalent.
- Filing gap: state when the press release is newer than the latest 10-Q/annual filing.
- Current close/latest regular-session price; add after-hours/pre-market price separately when material.
- Relevant 10Y government bond yield and opportunity-cost benchmark.
- Peer valuation set and any source conflicts.

If a source is a PDF, extract text with `scripts/pdf_text_extract.py <pdf_or_url>` when possible. If extraction fails, record the tool/dependency failure and cap confidence for any management-commentary claim based only on headlines or snippets.

If `summary.business_model_flags.equity_method_holding_company` is true:

- State that consolidated FCF is structurally less useful and should be deweighted.
- Do not ignore FCF; use it as a cash pass-through warning rather than a simple operating-quality verdict.
- Emphasize EPS, dividend payout, investment-income durability, major investee quality, ownership percentages, and dividend pass-through.
- Cap the rating at Watchlist unless Tier 1 filings have been checked for major investees and cash-distribution mechanics.

## Valuation Consistency Contract

`references/valuation-consistency.md` is authoritative for valuation semantics. Every valuation report must include a Valuation Basis Registry, One-off Adjustment Ledger, Scenario Valuation, and—when capital intensity is material—a Capex / Owner Earnings Bridge. Fair value, buy price, and stress price are distinct outputs. The price-zone summary must be derived from the Scenario Valuation table rather than introducing independent boundaries.

Run `python3 scripts/valuation_consistency.py <report.md>` before structural lint and audit. Errors block delivery. Warnings require explicit human review.

The 10-year payback remains mandatory as a pressure test, but a failed payback row is not a sole Buy/Reduce/Sell veto. Opportunity cost is judged on expected total shareholder return / IRR, not by mechanically requiring current FCF yield to exceed a bond yield or `10Y ×2`.

## Rating Caps

- Missing latest annual report: do not rate Buy.
- Missing latest quarterly/interim report: maximum Watchlist.
- Missing EPS or FCF/share: do not rate Buy.
- Missing current price or valuation multiples: do not rate Buy.
- Missing debt/cash data: maximum Watchlist.
- Missing liquidity data: do not recommend more than 5% portfolio weight.
- Only Tier 2/3 data and no filing spot-check: confidence maximum Medium.
- Conflicting data with unresolved source quality: show the conflict and use the conservative口径.

## 10-Year Payback

Use the payback model as a pressure test, not a full DCF.

Forward PE:

```text
M = sum_{t=0}^{9}(1+g)^t = ((1+g)^10 - 1) / g
```

TTM PE:

```text
M = sum_{t=1}^{10}(1+g)^t
```

Run EPS and FCF/share where possible. For cyclical companies, add normalized mid-cycle earnings and do not rely on peak-cycle PE.

For cyclical or capex-heavy companies, the valuation section must include a dual-base table:

- Peak/current-cycle EPS and FCF multiples.
- Normalized mid-cycle EPS and FCF multiples.
- EV/FCF, especially when capex is structurally high.
- A verdict sentence naming which earnings base drives the rating.

Default to this stricter treatment for memory, semiconductors, energy, shipping, commodities, banks, insurers, brokers, real estate, autos, airlines, and hardware supply-chain companies.

Before the final verdict, explicitly answer:

1. If holding equals buying today, would you buy at the current price?
2. Since sunk cost is not cost and opportunity cost is the real cost, does it beat the relevant alternative?
3. Is the required 10-year growth physically plausible, especially under r=8%?

The discounted 10-year payback test must always include four explicit rows:

| Discount rate | Purpose |
|---|---|
| Relevant 10Y government bond yield ×1 | Risk-free baseline |
| Relevant 10Y government bond yield ×2 | Opportunity-cost hard hurdle |
| 8% | Normal equity-cost hurdle |
| 10% | High-risk equity hurdle |

Do not replace the four-row test with only `r=8%` / `r=9%`, even when `10Y×2` is close to 9%.

Use a dedicated heading such as `### 三原则扣问`. These answers must appear in the final verdict section, not only in the First-Page Verdict table.

A Buy rating requires an adequate Base-case expected IRR versus opportunity cost, no unresolved thesis break, and a valuation range with genuine safety margin. A failed 10-year payback test must be explained and lowers confidence, but it is not a sole veto when Scenario IRR, Reverse Expectations, and business evidence support the rating.

## Analysis Density Gates

These gates are lint-enforced and apply to every full report:

1. **Moat score table (module 3):** Must contain a Markdown table with at least 5 scored dimensions. Columns must include a score column (named 'score' or '分数') and non-empty evidence per row.
2. **Multi-scenario valuation gate (module 4):** Triggered for high-capex (≥$50B) or cyclical companies. Must contain a table with 3+ rows covering multiple valuation scenarios (peak, mid-cycle, normalized, EV/FCF). Non-cyclical, low-capex companies are exempt.
3. **Peer comparison table:** Report must include a table comparing at least 2 competitors with 2+ metrics (PE, margin, growth, market share, market cap). If no direct competitors exist, state "无直接可比竞品" with a reason.
4. **Variant View placement:** Must appear as `### Variant View` inside module 9 (Final Verdict) only. Must not appear in module 6.
5. **Price-zone summary (module 8):** Must contain a Markdown table whose header or cells reference at least 2 of the three zone tiers (safe-margin / observation / overvalued). Pure-observation names may state "无价格区间" with a reason to skip; holding positions may not use this exemption.
6. **Target PE / target price (module 8 or 9):** Must contain a target-price keyword (目标 PE / 目标价 / target PE / target price / 安全买入) near a numeric value. Pure qualitative wording does not satisfy the gate.
7. **Amount unit standardization:** Absolute money amounts, share counts, and user/engagement metrics must use "亿" (yi) with the original currency, not Western M/B/T suffixes (e.g. `$1,300亿` not `$130B`, `25.66亿股` not `2.566B`, `36亿 DAP` not `3.60B`). No cross-currency conversion. Per-share amounts, multiples, ratios, and KRW amounts are exempt. Any Western suffix on these quantities fails lint.

## Variant View, Pre-Mortem, and Action Matrix

Every full report must include these dedicated headings:

- `### Variant View`: trace one evidence-backed disagreement through company exposure and its financial impact to a specific reassessment trigger. Treat unsupported consensus as unknown. See [the evidence chain](variant-view.md).
- `### Pre-Mortem`: if the investment fails, name the most likely failure path and the earliest observable warning signal.
- `### Action Matrix`: include exactly one table in module 8 with the exact columns `Action | Trigger type | Executable condition | Position/execution`. It must cover Buy, Add, Hold, Reduce, Sell and price, valuation, operating, thesis-break trigger types. Honest N/A is allowed only for Buy or Add; non-N/A executable rows must still cover every trigger type and at least Hold, Reduce, and Sell.
When a research pack is present and its `action_matrix` is non-empty, Audit v5 cross-checks that the report's module 8 table is in structural correspondence with the pack entries: the same action set and trigger-type set, with no missing or extra actions. Each pack `action_matrix` entry must declare exactly `action`, `trigger_type`, `condition`, `execution`, and `na` (true only for Buy or Add).

All executable conditional trades and thresholds belong only in this matrix. First-Page Verdict and Final Verdict may state the current action and summarize price ranges, but must not define a conditional trade. The legacy `Action Triggers` heading is not allowed.

### v3.2 Reader override

In v3.2 Reader reports (compiled from `research.decision_support`), the rule above is superseded:

- `### Action Triggers` is required in module 8 and must cover five types: price, valuation, operating, cash_flow, thesis_break. Every numeric threshold is bound through `value_refs`, never typed as free text.
- `### Pre-Mortem` is required in module 8: most likely failure path, earliest observable signal, and what action that signal triggers.
- `### 新资金价格阶梯` is required: floors strictly descending, each tier with position range and operating premise; tiers at or above the target-return price must allocate zero new money, tiers at or above the buy price are capped at `watch_trial_cap`; exactly one row is marked `◀ 价格所在` and at most one row `✓ 可执行`; the table has a `前提状态` column and is followed by the sentence `可执行新资金仓位上限 X%`.
- The first page (before `## 1.`) must contain the execution-check table with `现金门槛` and `可执行新资金上限`.
- Required v3.2 coherence sections: `### 现金流升级表` (header contains `触发计数（季度）`, current row `◀ 当前级`), `### ROIC 与增量 ROIC` (with `增量 ROIC`), `#### 利润率 × 退出市盈率（Base IRR）`, and a plain-language statement of the actual-FCF cash-return hurdle price in the cash valuation section. Action Triggers header: `| 类别 | 触发条件 | 新资金动作 | 已有仓位 |`; the peers table has an `口径` column.
- Also required: 现金口径估值, 三口径回本测试, 同业对比 (≥3), 情景经营前提, 正常化桥, CapEx/研发与资产负债表, 5 年趋势, 风险 (≥5, each with probability, damage, leading indicator, action), 流动性, 5 年税后股息, 最小复核清单.
- Missing any block fails build; deleting any heading fails lint.

## Semantic Lint Gates

`scripts/report_lint.py` enforces three semantic gates in addition to its structural checks:

- **Tax identity**: the report must declare a tax identity context (for example `税务身份=中国大陆个人`, a US-listed investor, or an HK-listed investor) so tax friction is not silently omitted. An explicit `N/A` is allowed only with a stated reason. This prevents reports that omit tax considerations entirely.
- **Opportunity-cost benchmark**: whenever the report mentions valuation, it must reference an opportunity-cost benchmark (a 10Y government bond yield, an index return, or an explicit alternative asset). The contract already requires an opportunity-cost pass for Buy ratings in module 9; this gate extends the benchmark requirement to every rating, so a non-Buy report cannot lean on valuation language while naming no benchmark.
- **Previous-report delta**: when the pack's `previous_report` is set or the report text references a prior report, the report must contain a delta/comparison covering at least the rating change (or an explicit "unchanged"), a key metric change, and the thesis change (or an explicit "unchanged"). This stops reruns from silently dropping the comparison against the prior report.

## Variant View Boundary

Do not add a four-lens section or roleplay quotes. Only list unresolved material disagreements in `### Variant View` or Final Verdict, capped at four bullets; otherwise synthesize the conclusion normally. The authoritative lens-to-module mapping is in `references/full-methodology.md`.


## Supplemental legacy price table

### Price Discipline

For cyclical or high-CapEx companies, add a dedicated `### Price Discipline 价格纪律` subsection. It must separate:

| 价格线 | 公式 | 作用 |
|---|---|---|
| **盈利参考价**（`Earnings reference price`） | 常态 EPS × 参考 PE | 估值位置参考，不自动等于买入价 |
| **目标回报价**（`Target-return price`） | 由估值程序倒推 | 满足目标回报门槛时的最高可接受价 |
| **现金流确认价**（`Cash-confirmation price`） | 常态 FCF/股 ÷ 现金收益率门槛 | 现金回报确认线 |
| **联合新资金价**（`Joint new-money price`） | `min(active executable gates)` | 所有有效执行闸门中的最低价 |
| **安全边际价**（`Safety price`） | 目标回报价 ×（1 - 安全边际），`valuation_math.safety_price` | 在目标回报价下方增加缓冲；与 v3 Bundle 的 buy price 同一定义 |

The first column must use the Chinese reader-facing labels above; English identifiers stay in parentheses only to preserve reproducibility. Add one plain-language reading guide: the reference price is for valuation context, the target-return price is the return ceiling, the cash-confirmation price is the cash gate, the joint price is the strictest active gate, and the safety price adds another discount. The subsection must disclose scenario labels, normalized EPS/FCF inputs, reference PE and cash-hurdle rationale, confidence and action mapping. Reference PE bands may be company-specific; never turn a single company's PE or FCF-yield thresholds into global constants. A conditional, low-confidence, or unconfirmed cash case may produce a calculated cash price but must keep the new-money action at `Review`.


This five-line table applies when using the legacy Markdown template. The active v3.1 Reader keeps Bundle-owned price lines and the sole Action Matrix; do not invent additional price gates absent from the Spec/Bundle.
