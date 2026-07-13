---
name: codex-delegate
description: Delegate token-expensive grunt work to Codex CLI (ChatGPT) running as a subagent, so Anthropic tokens are spent on high-level reasoning and quality judgment instead of bulk implementation. Use whenever a task involves large mechanical work — bulk edits, boilerplate generation, repetitive refactors, mass renames, test scaffolding, data-file transformations, or writing a first draft across many files — and also whenever the user asks to "have Codex/ChatGPT do it", mentions saving or conserving tokens, or wants work offloaded to another model. Claude stays in charge — architect, spec-writer, and reviewer — and iterates on Codex's output until it meets Claude's standards. For code review by Codex, use codex-review instead.
---

# Codex Delegate

Run Codex CLI (ChatGPT) as an implementation subagent. The economic logic: generating thousands of lines of routine code burns tokens on work that doesn't need Claude-level judgment. Spend Anthropic tokens where they compound — understanding the problem, writing a precise spec, and critically reviewing the result — and let Codex burn its own tokens on the bulk output.

The division of labor:

- **Claude (you)**: decide *what* should be built and *how it should look*. Write the spec, set the acceptance criteria, review the output with an opinionated eye, and send it back until it's right. You own the final quality.
- **Codex**: the heavy lifting. Multi-file edits, long boilerplate, mechanical transformations, first drafts.

## When to delegate — and when not to

Delegate when the task is **large and specifiable**: you can state precisely what "done" looks like, and the output volume is big enough that doing it yourself would burn significant tokens (roughly: >100 lines of generated/edited code, or edits across >3 files).

Do it yourself when the task is **small or judgment-heavy**: a few-line fix, a subtle design decision, anything where writing the spec would take as long as writing the code, or security-sensitive changes where you need to reason through every line anyway. Delegation has overhead — a bad spec produces bad output that costs more to fix than doing it right the first time.

Never delegate to avoid *understanding* the code. You must know the codebase well enough to write the spec and judge the result.

## Workflow

### 1. Write the spec

This is where your value concentrates — a sloppy spec wastes both models' tokens on iteration. Write the task prompt to a file. Include:

- **Goal**: what to build/change and why (the why helps Codex make sensible micro-decisions).
- **Scope**: exactly which files/directories to touch, and which to leave alone.
- **Constraints**: language/framework idioms, patterns already used in this codebase (name specific files to imitate), naming conventions, error-handling style.
- **Acceptance criteria**: concrete, checkable statements — "all existing tests pass", "each new function has a docstring", "no new dependencies".
- **Output contract**: tell Codex to end with a short summary of every file it changed and any decisions it made that deviate from the spec.

```bash
ARTIFACT_DIR="$(mktemp -d "${TMPDIR:-/tmp}/codex-delegate.XXXXXX")"
PROMPT="$ARTIFACT_DIR/prompt.md"
RESULT="$ARTIFACT_DIR/result.md"
# Write the spec to "$PROMPT" with the Write tool, then delegate.
```

### 2. Run Codex

```bash
# Editing work (the normal case): workspace-write sandbox
codex exec -C "$PWD" --sandbox workspace-write \
  -o "$RESULT" - < "$PROMPT"

# Analysis/generation-to-stdout with no file edits: read-only
codex exec -C "$PWD" --sandbox read-only \
  -o "$RESULT" - < "$PROMPT"
```

`-o` writes Codex's final message to a file so you can read just the summary instead of parsing full transcript output. Do not use `--dangerously-bypass-approvals-and-sandbox`; `workspace-write` is sufficient for implementation work and keeps Codex inside the repo.

Start from a clean working tree when possible (commit or stash first) so `git diff` afterward shows exactly and only what Codex did.

### 3. Review like you mean it

This is the other half of your value. Review cheaply but critically:

1. Read `$RESULT` for Codex's own account of what it did.
2. `git diff --stat` to check the blast radius matches the scope you set.
3. Read the actual diff — targeted, not whole files: `git diff` (or `git diff -- <suspicious paths>` for large changes).
4. Run the tests / build / linter that back your acceptance criteria.

Judge against your standards, not just "does it work": naming, consistency with the surrounding code, unnecessary cleverness, dead code, missing edge cases, gratuitous comments. You are the opinionated reviewer; Codex's output ships under your name.

### 4. Iterate until it meets your standards

If the result falls short, don't fix it by hand (that forfeits the token savings) and don't restart from scratch (that forfeits Codex's context). Resume the same session with specific, corrective feedback:

```bash
codex exec resume --last --sandbox workspace-write \
  -o "$RESULT" - <<'EOF'
Review feedback on your changes:
1. <file:line — what's wrong and what to do instead>
2. <next issue>
Fix these, re-run the tests, and summarize what you changed.
EOF
```

Make feedback concrete — point at files and lines, name the convention being violated, show a snippet of the pattern to follow. Vague feedback ("make it cleaner") wastes a round trip.

Cap it at about **3 iterations**. If Codex still hasn't met the bar, the task was likely under-specified or genuinely needs your judgment — take over the remaining work yourself and note why delegation fell short.

### 5. Report back

Tell the user: what was delegated, how many iterations it took, what you verified (tests, diff review), anything you fixed or overrode yourself, and any residual concerns. Distinguish what you confirmed by inspection from what you're taking on Codex's word.

## Failure handling

If `codex` is not installed, authentication fails, or the sandbox blocks a legitimate operation, report the error and fall back to doing the work directly — the task still has to get done. If Codex's changes are unsalvageable, `git checkout -- .` (after confirming the tree was clean at the start) and either re-delegate with a rewritten spec or do it yourself.
