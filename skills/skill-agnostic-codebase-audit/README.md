# Cross-Model Codebase Audit

A reusable, stack-agnostic, three-round workflow for auditing any codebase using two independent AI coding agents (e.g., **Neon** and **Opus**).

Running two models independently, having them blindly peer-review each other against the actual code, and reconciling the result dramatically reduces hallucinations, catches blind spots, and produces a single execution-ready engineering roadmap.

---

## Folder Contents

| File | Round | Purpose | Where to Run |
| :--- | :---: | :--- | :--- |
| `skill-agnostic-codebase-audit.md` | **1** | Independent, read-only codebase audit across 7 engineering dimensions | Both Agent A & Agent B (separately) |
| `skill-agnostic-codebase-audit-peer-review.md` | **2** | Blind, code-verified peer review comparing the other model's audit to its own | Both Agent A & Agent B (Turn 2) |
| `skill-agnostic-codebase-audit-peer-review-reconciliation.md` | **3** | Adjudicates remaining disputes and compiles the final canonical report | Chosen final editor — Agent A or B (Turn 3) |

---

## Workflow at a Glance

```text
Round 1 (Independent)                            Round 2 (Blind Peer Review)                                               Round 3 (Reconciliation)
─────────────────────                            ───────────────────────────                                               ────────────────────────
Agent A + skill-agnostic-codebase-audit.md ───► Audit A ──┐         ┌──► Agent A + skill-agnostic-codebase-audit-peer-review.md + Audit B ──► Review A ──┐
                                                          ├─ swap ──┤                                                                                    ├──► Agent A + skill-agnostic-codebase-audit-peer-review-reconciliation.md + Review B ──► Final Report
Agent B + skill-agnostic-codebase-audit.md ───► Audit B ──┘         └──► Agent B + skill-agnostic-codebase-audit-peer-review.md + Audit A ──► Review B ──┘
```

---

## Step-by-Step Instructions

### Prerequisites
- Open **two separate agent sessions** pointed at the **same repository and commit** using two different models (referred to below as **Agent A** and **Agent B**).
- Both agents should have read access to the codebase and permission to run fast, read-only shell commands (e.g., `git log`, typecheck, lint, test). All three prompts enforce **strictly read-only** behavior—no files will be modified.

---

### Round 1: Independent Audits
1. Paste the contents of **`skill-agnostic-codebase-audit.md`** into **Agent A**.
2. Paste the exact same **`skill-agnostic-codebase-audit.md`** into **Agent B**.
   - *Optional scoping:* For large repos or targeted reviews, prepend a single focus line to both sessions (e.g., `Focus primarily on packages/api and auth/billing flows.`). Keep the scope identical across both agents.
3. Let both finish and save/copy their outputs (`Audit A` and `Audit B`).

---

### Round 2: Blind Symmetrical Peer Review
1. Before pasting, **remove any labels or headers that identify which model produced each audit** to prevent model-name bias.
2. In **Agent A's existing session** (Turn 2), paste **`skill-agnostic-codebase-audit-peer-review.md`** and attach/paste **`Audit B`** at the bottom (or point to a temporary file path).
3. In **Agent B's existing session** (Turn 2), paste **`skill-agnostic-codebase-audit-peer-review.md`** and attach/paste **`Audit A`** at the bottom.
4. Let both finish and save/copy their peer-review outputs (`Review A` and `Review B`).

---

### Round 3: Final Reconciliation & Recommendation Document
1. Choose one agent to act as the final editor (for example, **Agent A**).
2. In **Agent A's existing session** (Turn 3)—which already holds `Audit A`, `Audit B`, and `Review A`—paste **`skill-agnostic-codebase-audit-peer-review-reconciliation.md`** and attach/paste **`Review B`** (Agent B's review of Agent A's audit) at the bottom.
   - *Optional — write report to disk:* By default, the prompt stays strictly read-only and prints the report in chat. To save it directly to a file, prepend:
     `Write the final output to AUDIT_FINAL.md (do not modify any other files).`
3. Use the resulting **Final Report** as your single source of truth.

---

## Reading the Final Report

- **Consensus vs. Code-Verified findings:** Items marked `Consensus` were independently validated by both models and are the highest-confidence risks. Items marked `Code-Verified` were caught by one model and confirmed against the codebase during reconciliation.
- **Prioritized Execution Roadmap:** Sequenced into Quick Wins, Core Risk Reduction, and Structural Refactors—each finding includes exact `file:line` references and a *"Done looks like"* check so items can be handed straight to an engineer or coding agent.
- **Open Trade-Offs for Decision:** Genuine architectural/product judgment calls are intentionally escalated here instead of forcing false consensus.
- **Reconciliation Ledger:** Brief audit trail of accepted critiques, rejected claims (with code evidence), and scope limitations.

---

## Tips for Best Results

- **Keep sessions continuous:** Run Rounds 1, 2, and 3 as consecutive turns in the same two conversations so each agent retains full context of what it already read.
- **Don't mix commits:** Ensure the working tree stays clean and on the same commit across all three rounds so `file:line` references stay valid during peer verification.
- **Swap the final editor occasionally:** If you run this workflow on multiple repos, alternating which model handles Round 3 helps you evaluate which model reconciles more objectively.