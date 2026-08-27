# Patchwright — AI Code Reviewer & Bug-Fixing Agent

A working MVP where an agent reviews code, fixes it, and then checks its
own fix before presenting it — a real ReAct-style loop, not a single
one-shot generation.

## How to run it
Open `patchwright-code-reviewer.html` in any browser. No install, no
server. It loads with a sample buggy JavaScript file (an off-by-one loop,
a max-finder that breaks on all-negative input, etc.) so it works
immediately — click "Run agent review."

## Why this is agentic, not just "call the API once"

Three separate, genuinely sequential model calls, each depending on the
last one's output:

**1. REASON — Analyze**
The agent is instructed to *only* identify issues, not fix anything yet.
This separation matters: a model asked to "find and fix bugs" in one
breath tends to silently patch things without clearly stating what was
wrong. Splitting it forces an explicit, inspectable list of issues first.

**2. ACT — Fix**
The second call receives the original code *and* the issue list from
step 1, and is asked to rewrite the code to resolve exactly those issues
while preserving intent and style.

**3. OBSERVE — Self-verify**
The third call is a genuine self-critique: given the original issues and
the proposed fix, the agent judges — honestly, not rhetorically — whether
each issue is actually resolved, and flags anything the fix might have
broken. This is the step most "AI code fixer" demos skip, and it's the
one that actually earns the word "agent": the system checks its own work
instead of trusting its first draft.

## The diff view
A from-scratch LCS (longest common subsequence) line-diff is computed in
plain JavaScript to render the classic red/green unified diff — no
library, fully inspectable, and it's what lets you see at a glance
exactly what the agent changed and why.

## The Agent Trace panel
The live, typed-out log on the right is not decorative — it's the literal
sequence of REASON / ACT / OBSERVE steps as they happen, so a reviewer
watching the demo can see the reasoning process, not just a final answer
appearing.

## Design decisions worth defending in interview
- Three separate API calls instead of one combined prompt: slower, but
  each step is independently inspectable and the verification step can
  genuinely catch a bad fix instead of rubber-stamping it.
- Structured JSON responses at every step, so the UI never has to
  guess-parse free text.
- Self-verification is asked to be honest about failure ("resolved:
  false" is a valid, expected output), not just to say everything's fine.

## What I'd add with more time
- Actually running the code (e.g. against provided test cases) in a
  sandboxed step, rather than relying on the model's static judgment.
- A loop-back: if verification returns "needs_revision," automatically
  re-run the fix step with the verifier's notes instead of stopping.
- Multi-file review, not just a single pasted snippet.
- Language-aware static analysis (linting) as a cheap first pass before
  the model call, to ground REASON in real tooling output too.
