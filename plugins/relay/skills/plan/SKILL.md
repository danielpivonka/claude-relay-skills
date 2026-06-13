---
name: plan
description: Produce a self-contained, execution-ready implementation plan for unsupervised handoff. Use when the user wants to plan work that a fresh agent will implement later in a separate session with no one available to answer questions. The problem to plan for is passed as arguments.
---

# relay:plan

The user wants a plan for the problem given in the arguments. They will hand the
finished plan to a fresh agent in a separate session that runs unsupervised, so the
plan must be fully self-contained and every ambiguity must be resolved now, while
the user is here to answer. Follow this exactly.

**1. Investigate first.** Before you write anything, go through the actual code and
confirm how things really work. Do not plan based on assumptions.

**2. Resolve all ambiguity with the user, now.** As you go, ask the user whenever
you encounter anything that is unclear or ambiguous — ask about *ANY* ambiguity. The
user will not be present for the execution phase, so any open question must be
answered before execution starts; once it starts there's no one to check with. Aim
for zero ambiguity in the plan.

**3. Decide the run-shape and tell the user in chat.** There's also the question of
how the work should run, and it's a call you can only make once you've seen the code.
Settle it and tell the user directly in chat — they're the one who sets up the
executor (they pick the mode), so the verdict needs to reach them directly, not just
sit in the plan. It's all-or-nothing for the whole plan: either one agent works
through everything in order (the user runs `/relay:exec-sequential`), or the whole
thing runs as a workflow with parallel agents (the user runs `/relay:exec-workflow`).
You can't mix them — there's one executor and one handoff, so "this part with
workflows, that part sequentially" isn't possible. Default is single-agent
sequential. Only call for workflows if the work genuinely splits into pieces that
don't depend on each other and can be built and checked separately — and if so, write
the whole plan as independent, stand-alone phases.

**4. Write the plan to a file. DO NOT EXECUTE IT** — the plan is the only deliverable
here. A fresh agent picks it up cold, no memory of this chat, so it has to stand on
its own: the goal, the files and reference it needs, changes concrete enough that it
isn't guessing, how to test and keep the build green, and anything it should NOT do.

Problem to plan for: $ARGUMENTS
