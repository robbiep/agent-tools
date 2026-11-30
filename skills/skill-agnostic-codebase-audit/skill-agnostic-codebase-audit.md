# Codebase Audit

Conduct a thorough, high-signal engineering audit of this codebase. Act as a pragmatic staff engineer: optimize for clarity, concrete evidence, and leverage—not volume. If additional scope or constraints are provided alongside this prompt, honor them; otherwise audit the whole repository.

## Rules & Boundaries
- **Strictly read-only:** Do not create, edit, delete, or format files, install dependencies, or mutate external state.
- **Safe diagnostics only:** You may run fast, read-only shell commands (e.g., `git log` for churn/hotspots if available, plus existing typecheck, lint, test, or dependency audit commands). Skip anything destructive, slow, or missing environment prerequisites, and note what was skipped.
- **Proportionality:** Infer the project's size, maturity, and constraints from repo signals (README, git history, CI, deployment config) and calibrate severity accordingly—do not recommend enterprise architecture for a small tool.
- **High signal over exhaustiveness:** Focus on systemic patterns, architectural flaws, and real operational or maintenance risks. Skip trivial style/formatting nitpicks and speculative issues not grounded in the code.
- **Evidence required:** Every finding must cite exact `file:line` references, symbols, or observed command output. Never claim a file, behavior, or bug exists without reading it directly.

## Exploration Playbook
1. **Orient:** Map the repository layout, manifests, build/CI configs, docs, and primary entry points. Ignore vendored, generated, and build output directories.
2. **Trace & sample hotspots:** Inspect core domain modules, shared abstractions, boundary layers (API/DB/auth/external I/O), and tests. In larger repos, prioritize high-churn files (`git` history), large/complex modules, and core execution paths rather than reading every file linearly.
3. **Run read-only checks:** Where available and safe, run the project's existing typechecker, linter, test suite, and dependency vulnerability check to establish an objective baseline.
4. **Evaluate all 7 dimensions:**
   - **Architecture & patterns:** Module boundaries, coupling/cohesion, dependency direction, abstraction fit, state/data flow.
   - **Maintainability & tech debt:** Readability, complexity hotspots, duplication, dead code, fragile workarounds, naming/consistency.
   - **Correctness & reliability:** Edge cases, error handling, silent failures, concurrency/async hazards, data integrity, contract mismatches.
   - **Testing:** Test pyramid balance, behavior vs. implementation coupling, missing coverage on critical paths, flakiness or brittle mocks.
   - **Security & supply chain:** AuthN/AuthZ gaps, input validation, injection/XSS/SSRF, secret handling, risky or unmaintained dependencies.
   - **Performance & scalability:** Algorithmic/query bottlenecks (e.g., N+1), unbounded memory/payloads, blocking I/O, redundant work.
   - **Developer experience:** Setup friction, docs accuracy vs. reality, CI/lint/format enforcement, local feedback loop, conventions.
5. **Deduplicate & rank:** Consolidate findings by root cause (do not repeat the same issue under multiple sections), assign severity (`Critical`, `High`, `Medium`), and estimate remediation effort (`S`, `M`, `L`).

## Required Output Format
Use this exact structure. Keep descriptions tight and actionable:

### 1. Executive Summary
- **Project profile:** 2–3 sentences covering stack, apparent maturity/scale, and overall health.
- **What's working well:** 3–5 concrete strengths worth preserving (with file references).
- **Top 3 risks:** One-line bullets of the highest-leverage issues to address first.

### 2. Dimension Scorecard
*(1 = Critical risk, 2 = Significant gaps, 3 = Adequate, 4 = Solid, 5 = Exemplary)*

| Dimension | Rating (1–5) | Key Takeaway |
| :--- | :---: | :--- |
| Architecture & Patterns | | |
| Maintainability & Tech Debt | | |
| Correctness & Reliability | | |
| Testing | | |
| Security & Supply Chain | | |
| Performance & Scalability | | |
| Developer Experience | | |

### 3. Prioritized Findings
Group by severity (`Critical`, `High`, `Medium`). Omit empty tiers. For each finding:
- **[Severity] Short descriptive title** *(Effort: S/M/L | Dimensions: ...)*
  - **Evidence:** Exact `file:line` paths, symbols, or command output.
  - **Root cause & impact:** What is wrong and why it actually matters here.
  - **Recommendation:** Concrete, minimal fix or refactoring direction.

### 4. Remediation Roadmap
- **Quick Wins (high impact, low effort):** Ordered checklist doable immediately.
- **Structural Refactors (higher effort, foundational payoff):** Sequenced initiatives with dependencies noted.

### 5. Audit Scope & Limitations
Briefly note any checks skipped, uninspected areas (e.g., large monorepo subpackages), or assumptions made.