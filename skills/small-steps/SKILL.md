---
name: small-steps
description: Plan a large task, then implement it in very small reviewable steps (one test plus minimal code per step, stop after each).
disable-model-invocation: true
---

# Small steps: plan first, then one tiny step at a time

The user wants to understand every change. Speed is less important than clarity.

## Phase 1: Plan

1. Collect facts before you write the plan. Read the sources. Do not guess.
   - The requirement: ticket, standard, or the user's text.
   - The current code: what exists, and also what is missing. Search for the missing parts separately.
   - The legacy or reference implementation, if the project has one (see project instructions).
   - Deploy and infra configs that the change touches, if they are cloned locally.
   - Each proposed library: read its source and check what it really does.
2. Write the plan to a file. Use the project's location for temporary docs. Put the task key in the file name.
3. Plan sections:
   - Goal. Scope: what is in and what is out.
   - Current state, with `file:line`.
   - Decisions. Give the reason for each. Also list the rejected options and why they were rejected.
   - Work order (copy the rules of Phase 2).
   - Steps, grouped into stages with letters and numbers (A1, A2, B1, ...).
   - Deploy and verification.
   - Open questions.
4. Step rules:
   - One step changes one behavior: one test and the minimal code for it. The diff is a few dozen lines.
   - For every step, specify how to verify it and the observable result that proves it is done. Name the check and what it should demonstrate (for example, "the new test passes and confirms that an expired token returns HTTP 401"). For steps without a new test, name an existing check or a concrete manual check and its expected result.
   - If you expect the test to pass at once, write this in the step. Then the step is only a test.
   - A wiring step without a new test is allowed only when other steps already cover the path.
   - Put test infrastructure (fixtures) in its own first step.
5. Keep the plan current. After each user answer, update the plan, remove closed questions, and write where a fact came from.
6. Do not write code in this phase. Wait until the user tells you to start.

## Phase 2: Execute

Do only the next step.

1. Say which step it is and what it changes, in one or two sentences.
2. Write the test. Run it. Show that it fails and explain why. If it passes, say that the behavior already exists.
3. Write the minimal code that makes the test pass. Run only the affected tests, then the project's formatters and type checks.
4. Stop. Show the diff. Explain what changed and why, in plain words, with `file:line`. Report what the check actually showed and whether it matched the planned result.
5. Wait for "дальше" / "next". Do not start the next step yourself. Do not commit unless the user asks.
6. If the step grows larger than planned, stop before you write the code and propose a split.
7. If the plan is wrong, say so and propose a plan update. Do not change direction silently.
8. Mark a step finished in the plan only when the check confirms the expected result. If the check could not run or did not match, report that and leave the step open.

Answer in the user's language.
