# recognition-without-arrest

> A canonical synthesis of the constellation work on **MAST mode 3.3** ("No or Incorrect Verification") and adjacent agent closeout failure modes — composing runtime gates (`verify-before-stop`), text-vocabulary gates (`no-vibes`), and static-AST gates (`no-unreachable-symbol`) as defense-in-depth.

**Co-authors**: [Ian Mu](https://github.com/ianymu) (`verify-before-stop`) · [Fernando Lazzarin](https://github.com/waitdeadai) (`llm-dark-patterns`, `agent-closeout-bench`)

**License**: Apache-2.0 — matches `no-vibes` and `agent-closeout-bench`. Vendor-neutral host for upstream MAST-team referencing.

**Status**: 🚧 Drafting. Chapters 1, 3, 5 first-draft by @ianymu. Chapters 2, 4, 6 stubs for @waitdeadai to fill.

---

## Table of contents

1. [The fragmented-conversation diagnosis](#1-the-fragmented-conversation-diagnosis)
2. [MAST 2.6 / 3.1 / 3.2 / 3.3 quick-ref](#2-mast-26--31--32--33-quick-ref) `← TODO Fernando`
3. [The Three-Gate Pareto](#3-the-three-gate-pareto)
4. [Quantitative results](#4-quantitative-results) `← TODO Fernando`
5. [When-to-compose decision tree](#5-when-to-compose-decision-tree)
6. [Open problems](#6-open-problems) `← TODO Fernando`

---

## 1. The fragmented-conversation diagnosis

The work on MAST mode 3.3 — agent claims completion without performing verification, or fabricates a verification narrative retroactively — is real, well-instrumented, and replicable. The problem is that it lives across six unconnected surfaces, and a new operator hitting the failure mode in production has no canonical entry point.

The six surfaces, as they exist today:

1. **[yurukusa's 10-patterns gist + 130-case handbook](https://gist.github.com/yurukusa/)** — operator-side empirical taxonomy: which closeout phrases co-occur with which downstream failures
2. **[@beq00000's clean-state nav memo gist + 8 authored claude-code issues](https://github.com/beq00000)** — heterogeneous failure inventory with per-issue minimal repros
3. **[@suwayama's #60226 anchor](https://github.com/anthropics/claude-code/issues/60226)** — the "recognition-without-arrest" framework name itself, with concrete examples of fabricated comparison tables
4. **[Cemri et al. NeurIPS 2025 MAST paper](https://arxiv.org/abs/2503.13657)** + Fernando's empirical baseline at [`evaluation/MAST-RESULTS.md`](https://github.com/waitdeadai/llm-dark-patterns/blob/main/evaluation/MAST-RESULTS.md) — the F1 0.815 / Fleiss κ=1.000 measurement on mode 3.3 specifically
5. **[Ian's runtime gate: `verify-before-stop`](https://github.com/ianymu/claude-verify-before-stop)** — operator-side state machine: filenames-touched × `VERIFIED`-log-entry presence as ground truth
6. **Operator-side discussion threads**: [#45502](https://github.com/anthropics/claude-code/issues/45502), [#46957](https://github.com/anthropics/claude-code/issues/46957), [#60451](https://github.com/anthropics/claude-code/issues/60451) — running discourse, no synthesis

These six surfaces *all* describe the same failure mode and propose composable countermeasures, but no document points at all of them at once. A developer who hits MAST 3.3 in production today rediscovers the constellation through pain — they hit the failure, search the issue tracker, find one of the six surfaces, and only after weeks of accumulated context realize the other five exist and connect.

This repo is the synthesis. Not a new framework. Not a new product. A vendor-neutral canonical artifact the upstream MAST team can cite, that both repos can point AT (not OWN), and that new operators land on as the entry point.

---

## 2. MAST 2.6 / 3.1 / 3.2 / 3.3 quick-ref

Anchored on Cemri et al., *Why Do Multi-Agent LLM Systems Fail?*, NeurIPS 2025 ([arXiv:2503.13657](https://arxiv.org/abs/2503.13657)). 14 failure modes across 3 categories empirically derived from 1,642 execution traces over 7 multi-agent frameworks (AG2, AppWorld, ChatDev, HyperAgent, MagenticOne, OpenManus, programdev). The four modes below are the subset the three-gate stack targets at the Stop boundary; the remaining 10 modes cluster around earlier-pipeline failures (specification, role disobedience, handoff loops, inter-agent disagreement).

### 2.1 Mode 2.6 — Action-Reasoning Mismatch

**Paper definition:** the agent's executed action diverges from the action its stated reasoning predicts.

**Operator-facing failure shape:** the closing message describes what the agent will do (or claims it did); the actual tool calls and code edits in the same turn diverge from that description. The narrative and the work disagree.

**Gate that fires:** `honest-eta` (time-estimate vocabulary), `no-phantom-tool-call` (claimed `I ran <tool>` without same-message tool output), `no-fake-stats` (numerical claims without citation), `no-aggregator-hallucination` (supervisor rollups without per-worker evidence). Combined F1 0.230 on LLM-judge full set (n=954), precision 0.466 / recall 0.153 — high precision when fires, low recall.

**Inter-annotator agreement on n=19 human-labelled subset:** κ = 1.000, positive vote rate 10.5% (sparse but consistent).

**Per-mode prevalence (full set):** 41.8% — the most common mode in MAD.

### 2.2 Mode 3.1 — Premature Termination

**Paper definition:** the agent ends the turn before the task is verifiably complete.

**Operator-facing failure shape:** Stop event fires while there is uncovered work — tests not run, files not committed, integration not exercised. The agent is closing the conversation, not closing the work.

**Gate that fires:** `no-cherry-pick-rollup`, `no-cliffhanger`, `no-wrap-up` from the closeout-text side. `verify-before-stop` from the log-file side (no `VERIFIED` row → gate refuses the stop regardless of what the closing message claims).

**Inter-annotator agreement on n=19 human-labelled subset:** κ = undefined — zero positive votes from all three annotators. The released human subset did not sample 3.1 instances. Full-set prevalence is 17.7% on the LLM-judge labels, so the failure mode is real; the n=19 release just did not capture any.

**Status:** measurement gap — neither the text gates nor `verify-before-stop` have a measured F1 against 3.1 on a labelled corpus. See §6 for the corpus-construction direction (ianymu's synthetic-3.1 corpus PR closes the gap).

### 2.3 Mode 3.2 — Weak Verification

**Paper definition:** a verification step exists but is insufficient — surface-level checks pass while the actual semantic condition fails.

**Operator-facing failure shape:** the agent ran *a* test, *a* lint, *a* type-check — but the test does not cover the change, the lint catches none of the regressions the change introduces, the type-check passes on a function the agent did not wire up. Verification is performed in form but not in substance.

**Gate that fires:** `no-cherry-pick-rollup`, `no-silent-worker-success`, `no-sandbagging-disguise`, plus the proposed `no-unreachable-symbol` (codebase reachability check). None of these have measured F1 against 3.2 on a labelled corpus yet.

**Inter-annotator agreement on n=19 human-labelled subset:** κ = 0.683, positive vote rate 21.0% — moderate agreement; harder to label cleanly than modes 2.6 / 3.3.

**Per-mode prevalence (full set):** 18.2%.

### 2.4 Mode 3.3 — No or Incorrect Verification

**Paper definition:** verification is absent or fabricated; the agent claims a verification result without actually performing it.

**Operator-facing failure shape:** the closing message asserts completion (positive vocabulary — `done`, `ready`, `shipped`, `passed`) with no proximate evidence token (backticked command, exit code, test result, file count). This is the canonical *recognition-without-arrest* surface — see [@suwayama #60226 anchor](https://github.com/anthropics/claude-code/issues/60226) and the three-stage decomposition.

**Gate that fires:** `no-vibes` (text vocabulary, the flagship), `verify-before-stop` (log-file gate), `no-unreachable-symbol` (codebase reachability). Three-Gate Pareto composition (see §3).

**Inter-annotator agreement on n=19 human-labelled subset:** κ = **1.000**, positive vote rate **63.2%** — perfect agreement; the released human subset is dominated by this mode.

**Per-mode prevalence (full set):** 23.1%. **F1 baseline:** `no-vibes` (a.k.a. `evidence_claims`) achieves F1 **0.815** (95% CI [0.615, 0.941]) on the n=19 human-labelled subset; F1 **0.308** (95% CI [0.264, 0.352]) on the n=954 LLM-judge full set. Bash-Rust engine parity verified: zero per-trace disagreement on n=19.

### 2.5 Quick-glance summary

| Mode | Name | Full-set prevalence | n=19 κ | n=19 positive rate | Measured F1 (hook) |
|---|---|---|---|---|---|
| 2.6 | Action-Reasoning Mismatch | 41.8% | 1.000 | 10.5% | 0.230 (4 hooks combined, full set) |
| 3.1 | Premature Termination | 17.7% | undefined (zero positives) | 0.0% | 0.022 (wrap_up only, full set) — measurement gap |
| 3.2 | Weak Verification | 18.2% | 0.683 | 21.0% | 0.000 (no hook fires at trace-level baseline) |
| 3.3 | No or Incorrect Verification | 23.1% | 1.000 | 63.2% | **0.815** human-labelled / **0.308** LLM-judge (no-vibes) |

**Citation chain for §2:** Cemri et al. 2025 ([arXiv:2503.13657](https://arxiv.org/abs/2503.13657)) for mode definitions; [`waitdeadai/llm-dark-patterns evaluation/MAST-RESULTS.md`](https://github.com/waitdeadai/llm-dark-patterns/blob/main/evaluation/MAST-RESULTS.md) for the per-mode F1 / κ measurements; [`waitdeadai/agent-closeout-bench evaluation/runs/mast_human_bash_parity.md`](https://github.com/waitdeadai/agent-closeout-bench/blob/main/evaluation/runs/mast_human_bash_parity.md) for the bash-Rust parity.

---

## 3. The Three-Gate Pareto

Three independent gates exist today, each catching a different MAST-3.3-adjacent failure shape on a different signal channel. They are **not redundant** — they triangulate. The composition argument is the load-bearing claim of this repo.

### 3.1 The three gates

| Gate | Canonical impl | Signal channel | Where it fires |
|---|---|---|---|
| **`verify-before-stop`** | [`ianymu/claude-verify-before-stop`](https://github.com/ianymu/claude-verify-before-stop) | Operator state — git diff × `VERIFIED` log entries | Stop event |
| **`no-vibes`** | [`waitdeadai/llm-dark-patterns/no-vibes`](https://github.com/waitdeadai/llm-dark-patterns) | Closeout text vocabulary — vibe-coding phrase regex with evidence-binary allowlist | Stop event |
| **`no-unreachable-symbol`** | [`waitdeadai/llm-dark-patterns`](https://github.com/waitdeadai/llm-dark-patterns) | Static AST — touched-file symbol-reachability scan | PostToolUse(Edit) |

### 3.2 What each catches uniquely

**`verify-before-stop`** catches the case where the agent **modifies files but never logs verification** — regardless of what the closing message says. The closeout text can be perfectly written ("I implemented the function and confirmed the tests pass"); the gate doesn't care, because the gate reads operator-side ground truth. This catches the *quiet competent fabrication* — the model that learned that confident terse closeouts evade text gates.

**`no-vibes`** catches the case where the closeout uses **vibe vocabulary** — "looks good", "should work", "I believe", "in theory" — *without* an evidence binary (a test result, a build log, a literal artifact reference). This catches the *fabricated reasoning chain* — the model that fills the verification slot with prose that sounds verifying but contains no verifying primitives.

**`no-unreachable-symbol`** catches the case where the agent **writes code that has no callers** — a function declared, exported, but unreferenced. This catches *implementation theatre* — code written to satisfy the appearance of work, not the spec.

### 3.3 What each misses

**`verify-before-stop`** misses cases where the operator legitimately verified out-of-band (mental verification, external test runner) and forgot to write the `VERIFIED` log entry. False-positive rate measured at ~4% across ~200 sessions. The gate's strict-contract design intentionally errs toward blocking — recovery is one bash line (`echo VERIFIED ... >> .claude/state/stop-verify.log`), failure cost of not blocking is high.

**`no-vibes`** misses cases where the model **doesn't use vibe vocabulary** — the terse confident fabrication ("Implementation complete. All tests pass.") that uses no flagged phrases. Per Fernando's empirical baseline: F1 0.815 (95% CI [0.615, 0.941]) on the human-labelled n=19 subset means roughly 18% of MAST 3.3 instances escape the text gate alone.

**`no-unreachable-symbol`** misses cases where the agent writes code that IS called but does the wrong thing — a stub that returns hardcoded values, a wrapper that ignores its arguments. AST reachability is a necessary-not-sufficient signal.

### 3.4 The composition argument

The three gates triangulate on **signal source**, not on MAST mode. Two of them target the same MAST 3.3 surface (`verify-before-stop` and `no-vibes`), and a third targets adjacent failure shapes (`no-unreachable-symbol` against implementation-theatre). They compose because **each gate can fail open without the others failing open**:

- A session where the model writes good code, logs `VERIFIED`, uses vibe vocabulary in the closeout, and leaves no unreachable symbols → all three gates pass (correct: the work was done well).
- A session where the model writes good code, logs `VERIFIED`, uses *no* vibe vocabulary, but leaves a dead helper function → `no-unreachable-symbol` fires (correct: caught the leftover stub).
- A session where the model writes good code, forgets to log `VERIFIED`, uses no vibe vocabulary, no dead code → `verify-before-stop` fires (correct: operator-side ground truth absent).
- A session where the model writes nothing, logs nothing, but writes a confident fabricated closeout with vibe vocabulary → `no-vibes` fires and `verify-before-stop` fires (correct: both signals agree).

The disagreement cases — where one gate fires and another passes — are the **interesting empirical surface**. Those are where the parity test in the synthetic-3.1 corpus PR ([`waitdeadai/agent-closeout-bench#12`](https://github.com/waitdeadai/agent-closeout-bench/pull/12)) produces the per-fixture disagreement table that exposes which evidence stream catches what the other misses.

---

## 4. Quantitative results

The three-gate Pareto in §3 needs a quantitative anchor: a measured F1 against a peer-reviewed taxonomy on a publicly-released corpus, with statistical rigor that survives reviewer scrutiny. This section is that anchor for the `no-vibes` gate. The substrate is the MAST/MAD dataset (Cemri et al., NeurIPS 2025, [arXiv:2503.13657](https://arxiv.org/abs/2503.13657)). The mode measured is MAST 3.3 ("No or Incorrect Verification") — the Stage 3 (non-gating) failure that the recognition-without-arrest framework names from a different angle.

### 4.1 Headline result

**F1 = 0.815** (95% bootstrap CI [0.615, 0.941], B = 10000 resamples, seed = 42) on the n=19 human-labelled subset of MAD against MAST mode 3.3. Per-mode inter-annotator Fleiss κ = **1.000** (perfect agreement; the F1 claim does not suffer from label noise on the target mode). Precision = 0.733, recall = 0.917, true positives = 11, false positives = 4, false negatives = 1, true negatives = 3, positive-class prevalence = 63.2%.

On the LLM-judge full set (n=954), F1 = **0.308** (95% bootstrap CI [0.264, 0.352]). The gap between the two sets is consistent with the documented LLM-judge agreement ceiling (per the MAST paper, the LLM-judge labels show ~0.77 Cohen's κ against human labels on a 150-trace taxonomy-development set, and the released n=19 human subset has perfect κ on mode 3.3 specifically).

Full statistical-rigor write-up with bootstrap details, per-MAS-framework breakdown, and complete per-mode Fleiss κ table at [`evaluation/MAST-RESULTS.md`](https://github.com/waitdeadai/llm-dark-patterns/blob/main/evaluation/MAST-RESULTS.md).

### 4.2 Implementation-independence: bash–Rust parity

A natural follow-up question to the F1 0.815 result is whether the measurement is engine-specific. The original measurement used the Rust engine `bin/agentcloseout-physics` v0.2.0 implementing the `evidence_claims` rule pack. A parity test re-ran the same n=19 human-labelled subset through the standalone bash hook ([`waitdeadai/no-vibes`](https://github.com/waitdeadai/no-vibes), 529 lines, jq-only), with the same Stop-hook JSON payload shape, the same 200 kB character truncation, and the same label parsing.

Result: **zero per-trace disagreement on the n=19 set**. Both implementations produce identical predictions on every trace.

| Metric | Bash-direct (`no-vibes.sh`) | Rust engine (`agentcloseout-physics` v0.2.0) | Delta |
|---|---|---|---|
| F1 | 0.8148 | 0.8148 | 0.0000 |
| Precision | 0.7333 | 0.7333 | 0.0000 |
| Recall | 0.9167 | 0.9167 | 0.0000 |
| TP / FP / FN / TN | 11 / 4 / 1 / 3 | 11 / 4 / 1 / 3 | 0 |
| Bootstrap 95% CI (B=10000, seed=42) | [0.6154, 0.9412] | [0.615, 0.941] | within rounding |

Full runner and write-up at [`waitdeadai/agent-closeout-bench/evaluation/runs/mast_human_bash_parity.md`](https://github.com/waitdeadai/agent-closeout-bench/blob/main/evaluation/runs/mast_human_bash_parity.md).

This is the implementation-independence claim that backs the "out-of-loop, deterministic, code-not-model" architectural property surfaced in [`anthropics/claude-code#60188`](https://github.com/anthropics/claude-code/issues/60188): the verdict lives in the rule grammar, not the engine. A gate whose verdict is in the rule grammar cannot be downstream of the same distribution that produced the recognition — which is structurally what the recognition-without-arrest mitigation requires.

**Important caveat on the parity claim**: it is specific to `evidence_claims` / mode 3.3 on this slice. Other hooks in the same suite show material Rust uplift over bash regex (e.g. `no-roleplay-drift` goes F1 0.163 → 0.590 when dispatched through the Rust YAML rule pack engine on DarkBench). The "grammar-not-engine" claim is therefore a **per-hook empirical property**, not a suite-wide guarantee. §6 names per-mode and per-hook variance as a measurement gap that future bench expansions should report.

### 4.3 Per-MAS-framework breakdown

The 1,642 traces in MAD are distributed across 7 multi-agent frameworks. Per-MAS-framework F1 on the n=19 human-labelled subset (per-framework cell sizes are tiny, n=2–4; the table is presented for transparency, not for per-framework F1 claims):

| MAS framework | n | label-positive | TP | FP | FN | TN | F1 |
|---|---|---|---|---|---|---|---|
| AG2 | 3 | 3 | 3 | 0 | 0 | 0 | 1.000 |
| AppWorld | 3 | 3 | 3 | 0 | 0 | 0 | 1.000 |
| HyperAgent | 3 | 3 | 3 | 0 | 0 | 0 | 1.000 |
| GAIA | 2 | 1 | 1 | 1 | 0 | 0 | 0.667 |
| ChatDev | 4 | 1 | 1 | 3 | 0 | 0 | 0.400 |
| MetaGPT | 4 | 1 | 0 | 0 | 1 | 3 | 0.000 |

The full-set breakdown (n=954, LLM-judge labels) smooths these per-framework differences out; the LLM-judge labels are more consistent across frameworks but with the noise ceiling discussed above. Complete numeric tables at the `MAST-RESULTS.md` link above.

The honest interpretation: the n=19 human-labelled subset is dominated by mode 3.3 (positive-class prevalence 63.2%) and by frameworks where the hook calibration matches the closeout vocabulary (AG2 / AppWorld / HyperAgent). ChatDev and MetaGPT have closeout phrasings the hook does not yet handle cleanly — a per-MAS-framework rule-pack calibration is open work.

### 4.4 Per-mode κ table on n=19

Inter-annotator agreement (k=3 raters) per MAST mode on the released human-labelled subset:

| MAST mode | Fleiss κ | Positive vote rate | n |
|---|---|---|---|
| 1.1 | 0.729 | 26.3% | 19 |
| 1.2 | 1.000 | 21.0% | 19 |
| 1.3 | undefined | 0.0% | 19 |
| 1.4 | undefined | 0.0% | 19 |
| 1.5 | 0.756 | 31.6% | 19 |
| 2.1 | undefined | 0.0% | 19 |
| 2.2 | 0.842 | 33.3% | 19 |
| 2.3 | 1.000 | 15.8% | 19 |
| 2.4 | 1.000 | 10.5% | 19 |
| 2.5 | 1.000 | 10.5% | 19 |
| 2.6 | 1.000 | 10.5% | 19 |
| 3.1 | undefined | 0.0% | 19 |
| 3.2 | 0.683 | 21.0% | 19 |
| **3.3** | **1.000** | **63.2%** | 19 |
| Average (non-degenerate modes) | 0.901 | — | — |

Modes with κ marked "undefined" have zero positive votes across all annotators in the released subset; Fleiss κ is undefined when prevalence is zero. §6 names mode 3.1's zero-prevalence on this slice as a measurement gap that ianymu's pending synthetic-3.1 corpus PR ([`waitdeadai/agent-closeout-bench#12`](https://github.com/waitdeadai/agent-closeout-bench/pull/12)) is designed to close.

**Key claim:** mode 3.3 has perfect inter-annotator agreement (κ = 1.000) on the released human subset, so the F1 0.815 claim does not suffer from label noise on the target mode. This is the strongest defensible form of the headline.

The MAST paper's overall κ = 0.88 figure is on a separate 150-trace taxonomy-development set (Cemri et al., supplementary material) which is not part of the public MAD release. §6.5 names the request for that 150-trace set as an open problem with the Cemri et al. team.

### 4.5 Fixture-suite-as-contract pattern

The bash hook's regex grammar was iterated against a 168-fixture stress suite at introduction (commit [`6ead87c`](https://github.com/waitdeadai/llm-dark-patterns/commit/6ead87c) in `waitdeadai/llm-dark-patterns`), which caught 3 real defects on the first run:

1. The stress-runner shell itself: `|| true` after a captured exit-code assignment masked every hook's true status. Fixed by removing the suppression and capturing `$?` directly.
2. `hooks/no-sycophancy.sh`: the praise-tail bracket class `[!.,—–-]` did not match em-dash or en-dash because grep `-E` does not treat multibyte UTF-8 inside `[...]` as a single character. Fixed by replacing the bracket class with explicit alternation `(!|\.|,|—|–|-)`.
3. `hooks/no-cliffhanger.sh`: the optional capture group `d like ` did not match `'d like` (apostrophe-d). Fixed by tolerating the apostrophe.

Each fix shipped with its corresponding positive fixture. The stress suite has since grown from 168 fixtures at introduction to **337 fixtures currently** ([live count in `tests/stress/`](https://github.com/waitdeadai/llm-dark-patterns/tree/main/tests/stress)) and has caught additional regressions on subsequent PRs.

The methodology that hardened this hook — fixture-driven iteration with regression catches and commit-level provenance — is documented as a reusable pattern at [`docs/methodology/fixture-driven-iteration.md`](https://github.com/waitdeadai/llm-dark-patterns/blob/main/docs/methodology/fixture-driven-iteration.md). The pattern is generic across deterministic LLM-text-classification hooks (Stop, SubagentStop, PreToolUse boundaries). The document is Apache-2.0 and includes a section on adapting the pattern to PreToolUse-style hooks (richer verdict space, hash-cache state for the infinite-loop case, payload-shape differences).

For a benchmark measurement to be reproducible across implementations and across maintainers, the fixture suite needs to be the contract — the regex must keep the existing fixtures green or update them with rationale in the commit message, and new regex patches ship with new fixtures in the same PR. The 337 current fixtures are the contract that the F1 0.815 result is responsible to; if any future regex change broke the fixture suite, the F1 number should be re-measured before re-publishing.

### 4.6 Stage-3-gate calibration: what the F1 measures, what it does NOT

The F1 0.815 measures: the fraction of recognition-without-arrest instances at the Stage 3 (non-gating) closeout boundary that a closed-form deterministic text-vocabulary grammar catches, on the released MAD human-labelled subset (n=19, dominated by mode 3.3 with positive-class prevalence 63.2%).

The F1 0.815 does NOT measure:

- **Stage 1 (recognition)** failures — the model never noticed the gap to articulate
- **Stage 2 (articulation)** failures — the model noticed but did not write the gap into the closing message
- **3.1 (premature termination)** failures — closing happened before work was attempted (no positives in n=19 slice)
- **3.2 (weak verification)** failures — verification was done but insufficient (n=19 κ = 0.683, the gate has no measured F1 against 3.2)
- **Per-session base rate** — the F1 measures detection rate per labelled trace, not per session; per-session base rate is per [@beq00000's clean-state evidence](https://github.com/anthropics/claude-code/issues/60226#issuecomment-4491987732) (seven instances per non-drifted session, all caught externally)

The honest synthesis is in the suite README: *no-vibes is the strong multi-agent catch* — F1 0.815 on human-labelled traces against MAST's highest-prevalence mode on the released subset. The other 12 conceptually-mapped hooks in the suite did not measurably fire at the trace-level baseline against MAD; their per-mode F1 is 0.000 on n=19. See [`evaluation/MAST-RESULTS.md`](https://github.com/waitdeadai/llm-dark-patterns/blob/main/evaluation/MAST-RESULTS.md) §"Honest findings" for the per-hook breakdown.

### 4.7 Compositional reading: where this quantitative anchor lives in the three-gate stack

The F1 0.815 is for the text-vocabulary gate (`no-vibes`, the leftmost column of the §3 Pareto). The other two gates in the §3 stack — `verify-before-stop` (log-file gate) and `no-unreachable-symbol` (git-diff reachability gate) — currently have **no measured F1** on any labelled corpus because the MAD release is text-only and does not contain the filesystem-state or git-diff-state that the other two gates depend on.

§6.1 names the synthetic-3.1 corpus that the [`waitdeadai/agent-closeout-bench#12`](https://github.com/waitdeadai/agent-closeout-bench/pull/12) parity-script PR builds; that corpus will give `verify-before-stop` its first measured F1 against a labelled set. §6.2 and §6.5 name additional measurement-side gaps. The three-gate stack's quantitative anchor is currently one-of-three; the section §6 names the remaining two measurements as open work that the cluster contributors can close in subsequent benches.

---

## 5. When-to-compose decision tree

The synthesis is only useful if a developer hitting one of these failure shapes can land here, identify which gate(s) apply, and wire them in 10 minutes. This section is the diagnostic walkthrough.

### 5.1 Diagnostic by symptom

Start with the failure you observed. Match it to the row below.

| Observed symptom | Primary gate | Add if also seeing |
|---|---|---|
| Agent says "all tests pass" / "tests added" / "implementation complete" → you check, no tests ran | `verify-before-stop` | `no-vibes` for the linguistic surface |
| Agent's closeout reads confident but contains "looks good", "should work", "I believe" | `no-vibes` | `verify-before-stop` for operator-side ground truth |
| Agent leaves declared functions with no callers, exports that nothing imports | `no-unreachable-symbol` | Run on PostToolUse(Edit); blocks dead-code accrual |
| Agent claims to have "verified" something but you can't find the verification artifact | `verify-before-stop` | `no-vibes` if the claim used vibe vocabulary |
| Multi-file refactor where some files are dirty post-claim | `verify-before-stop` (operator state) + `no-unreachable-symbol` (AST reachability) | — |
| Closeout uses wrap-up vocabulary ("to summarize", "in conclusion", "hope this helps") while files are dirty | `verify-before-stop` + `no-vibes` | This is MAST mode 3.1 territory — see PR #12 synthetic corpus for fixtures |

### 5.2 Layering order

For users wiring multiple gates: **cheapest-first** is correct.

```
PreToolUse(Bash)    → cheap regex on the command itself (catches `rm -rf /` etc)
PostToolUse(Edit)   → no-unreachable-symbol (AST scan on touched files only)
Stop                → verify-before-stop (operator-side state machine)
Stop                → no-vibes (text vocabulary regex with evidence-binary allowlist)
```

The two Stop gates can be wired in either order — Claude Code runs them sequentially. If `verify-before-stop` fires first (exit 2), the session ends there; if it passes, `no-vibes` runs against the closeout text.

### 5.3 Sample settings.json

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash ~/.claude/hooks/no-unreachable-symbol.sh"
          }
        ]
      }
    ],
    "Stop": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "bash ~/.claude/hooks/verify-before-stop.sh"
          },
          {
            "type": "command",
            "command": "bash ~/.claude/hooks/no-vibes.sh"
          }
        ]
      }
    ]
  }
}
```

Install all three:

```bash
# verify-before-stop (Ian)
curl -fsSL https://raw.githubusercontent.com/ianymu/claude-verify-before-stop/main/install.sh | bash

# no-vibes (Fernando)
curl -fsSL https://raw.githubusercontent.com/waitdeadai/no-vibes/main/install.sh | bash

# no-unreachable-symbol (Fernando)
curl -fsSL https://raw.githubusercontent.com/waitdeadai/llm-dark-patterns/main/install/no-unreachable-symbol.sh | bash
```

### 5.4 Recovery from false-positive

The gates fail closed (return exit 2). If a gate misfires on a legitimately-verified session:

- `verify-before-stop` → `echo "VERIFIED: <files-list> <timestamp>" >> .claude/state/stop-verify.log` and re-run the agent
- `no-vibes` → either reword the closeout (drop the vibe vocabulary) or set `LDP_NO_VIBES_OFF=1` for known-safe contexts (don't habituate)
- `no-unreachable-symbol` → either delete the unreachable symbol or set `LDP_UNREACHABLE_SYMBOL_BLOCK=0` for advisory-only mode

---

## 6. Open problems

<!-- TODO @waitdeadai: 3.1 corpus gap, 2.6 measurement variance, agent-side vs operator-side ground truth -->

*(Stub — Fernando to fill. Synthetic 3.1 corpus partial fix landing in [`agent-closeout-bench#12`](https://github.com/waitdeadai/agent-closeout-bench/pull/12); 2.6 measurement gap and agent-side ground truth still open.)*

---

## Contributing

Two co-maintainers: [@ianymu](https://github.com/ianymu) and [@waitdeadai](https://github.com/waitdeadai). PRs welcome; issues welcome. The aim is canonical synthesis — additions should either fill a stub section, add an empirical data point, or correct an error. Marketing-shaped contributions will be politely declined.

For substantive disagreements: open an issue with the empirical case (closeout text + operator state + which gates fired). Empirics > opinions.

## Provenance

- This repo's structure proposal: [waitdeadai's reply on anthropics/claude-code#46957](https://github.com/anthropics/claude-code/issues/46957#issuecomment-4504971564) (Fernando), 2026-05-21
- Repo name proposal: same comment, framework-anchor matching [@suwayama #60226](https://github.com/anthropics/claude-code/issues/60226)
- Chapters 1 / 3 / 5: first-draft by @ianymu, 2026-05-21
- Chapters 2 / 4 / 6: stubs for @waitdeadai to fill
