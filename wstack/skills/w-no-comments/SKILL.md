---
name: w-no-comments
description: "Spawn Comment Sicko, fix accepted findings, and offer encodings for claimed constraints."
disable-model-invocation: true
---

# No comments

Spawn Comment Sicko. Act on accepted findings.

Defer to Comment Sicko's fresh perspective.

## Scope

Use the caller's files or diff. Otherwise use the current diff against the base branch, default `main`, including the working tree.

## Steps

1. Spawn `Task` with `subagent_type: "w-comment-sicko"`. Pass the scope. Pick each subagent's reasoning level for the job, per the Subagents section of the **poteto-mode** skill when present. Do not restate Comment Sicko's rules.
2. Inspect its report and diff. Reject application-code or Rust attribute edits (`#[allow]`, `#[expect]`, `#[cfg]`, `#[rustfmt::skip]`), scope escapes, exception-protected deletions (`// SAFETY:`, `# Safety`, `# Errors`, `# Panics`, doctests, `[intra-doc]` link targets, public or workspace API contracts, and proven non-typeable crypto, concurrency, FFI, or wire invariants), misstated `MUST KILL` reasons, and flags that treat kept intentional code as guilty. Reshape flags on our-code surprises stay actionable. Do not restore those comments. A keep survives only with proof it is forced externally or states a soundness, security, concurrency, or protocol invariant the type system cannot express. Audit missed scoped lint and type suppressions (`#[allow(...)]`, `#[expect(...)]`, `eslint-disable`, `@ts-ignore`, `@ts-expect-error`). Correctness, panic, cast, slicing, or safety suppressions stay actionable `MUST KILL`s. Narrow `#[expect(..., reason = "...")]` attributes on pedantic, style, false-positive, or test-double rules may stay when the `reason` is true. Restore deletions only with exact exceptions and scoped proof. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace their symbol or run `/how` or `/why` on it. If a kill is ambiguous, do not restore. If a keep is refuted or still ambiguous, delete it. Revert and rerun one rejected report with the failure named. Reject a second, report it open, and fail `/w-no-comments`.
3. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, tightening types or visibility, or using the real API. Prefer Rust type-level encodings where natural (newtypes, enums, exhaustive `match`, `#[must_use]`, `TryFrom` at boundaries). If any fix needs a broader shape, run `/architect` once for the accepted set and surrounding code, or sketch two shapes inline if `/architect` is unavailable. Stop at the sketch. Architect shapes. Step 4 implements.
4. Implement the smallest root-cause fix in scope. Remove every named workaround and every `#[allow]` or `#[expect]` attribute its fix obsoletes. Never leave `unsafe` without an accurate `// SAFETY:` proof. Eliminate the `unsafe` if in scope, or tighten its invariant and rewrite `// SAFETY:` to state the exact proof. If the root cause is out of scope, land the smallest in-scope fix and report the rest open. The **principle-fix-root-causes** and **principle-redesign-from-first-principles** skills guide intent only. Neither authorizes widening the fence nor fixing instances outside it. Never bolt on symptom guards.
5. Constraint comments say `do not remove`, `do not change wording`, `must match X`, or `talk to X before changing`. Leave keeps about things we cannot change or type-encode. Offer the cheapest in-scope encoding: newtype or enum, exhaustive `match`, `#[must_use]`, `const` assertion, `clippy.toml` (`disallowed-methods`, `disallowed-types`, `disallowed-macros`), workspace lint, runtime check, test, or CI lint. Wait for interactive approval. Unattended and eval require caller pre-approval. If approved, encode then delete. Otherwise delete, report the constraint open, and sketch out-of-scope work.
6. Verify touched Rust crates with `cargo clippy --all-targets` and `cargo test --doc` (plus targeted tests for touched behavior) so doc links, doctests, lint expectations, and fixes pass cleanly. Report the deletion count, restored comments, reruns, architect sketch, fixes, verification, encoding offers, encodings, unenforced constraints, and other open work.
