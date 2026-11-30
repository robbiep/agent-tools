# Audit Peer-Review

Below (or at the referenced file path) is an independent peer audit of this same codebase produced from the same prompt. Review it critically against your own audit and against the actual repository.

## Rules & Boundaries
- **Strictly read-only:** Do not edit files or mutate state. You may read files and run fast read-only diagnostics to verify claims.
- **Verify against code, not rhetoric:** Before accepting, downgrading, or rejecting any peer finding—or defending your own—open and inspect the cited `file:line` references (and surrounding context) in the codebase.
- **Zero sycophancy, zero defensiveness:** Do not agree merely to be polite, and do not defend your original findings out of inertia. Actively look for both (a) valid risks you missed and (b) false positives, misread code, or over-engineering in *either* audit.
- **Preserve the high-signal bar:** Ignore minor phrasing differences or trivial nitpicks. Focus on substantive differences in facts, root causes, severity calibration, and remediation advice.

## Review Process
1. **Audit peer-only findings:** For every finding the peer raised that you did not, inspect the referenced code and classify it as **Confirmed (genuinely missed)**, **Partially valid / overstated**, or **Disputed / false positive**.
2. **Stress-test your own unique findings:** Re-check findings only you raised—confirm they still hold up, or retract/downgrade any that look speculative or already mitigated in hindsight.
3. **Arbitrate overlaps & divergences:** Where both audits flagged the same area but disagreed on root cause, severity, scorecard rating, or recommended fix, re-read the code and argue for the most accurate, pragmatic conclusion.
4. **Synthesize:** Merge the verified best of both audits into a single sharper set of priorities.

## Required Output Format

### 1. Comparison Overview
- **Overall alignment:** 2–3 sentences summarizing where both audits converged vs. diverged.
- **Blind-spot analysis:** Where was the peer stronger than you, and where were you stronger than the peer?
- **Scorecard Comparison:**

| Dimension | Mine | Peer | Revised | Reason for Change (if any) |
| :--- | :---: | :---: | :---: | :--- |
| Architecture & Patterns | | | | |
| Maintainability & Tech Debt | | | | |
| Correctness & Reliability | | | | |
| Testing | | | | |
| Security & Supply Chain | | | | |
| Performance & Scalability | | | | |
| Developer Experience | | | | |

### 2. Confirmed Findings I Missed
Peer-only findings verified directly in the code as valid and material:
- **[Agreed Severity] Short title** *(Verified at `file:line`)*
  - **Why it matters:** Brief confirmation of root cause/impact and why my original pass missed it.

### 3. Disputed, Overstated, or Retracted Findings
- **Peer findings I dispute or downgrade:** For each, cite the exact `file:line` or mitigating code that refutes or lowers its severity.
- **My own findings I now retract or downgrade:** Any original finding that no longer holds up after comparison and re-inspection (write `None` if all still hold up after verification).

### 4. Substantive Disagreements (Diagnosis, Severity, or Fix)
For overlapping findings where the two audits diverged meaningfully:
- **Topic / `file:line`:** My position vs. Peer position → **Code-grounded verdict** (which diagnosis/fix is better, or how to combine them).

### 5. Merged High-Leverage Action Plan
A deduplicated, updated shortlist combining the verified best of both audits (top 5–8 items total):
- **Quick Wins:** Ordered checklist.
- **Structural Refactors:** Ordered initiatives.

---
**Peer Audit:**
<paste peer audit here or provide file path>