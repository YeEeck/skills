---
name: fast-it
description: Build the smallest runnable prototype for a software feature, module, requirement slice, or uncertain idea, optimize for rapid handoff and visible feedback, and defer nonessential hardening, documentation, and test coverage until iterative use has produced useful evidence.
---

# Fast IT

Use this skill when the user is exploring an idea, debugging, racing a deadline, or iterating on an existing software system. The target may be a whole application, but more often it is one feature, module, integration, workflow, bug hypothesis, or requirement slice. The immediate goal is to put something usable in front of a person quickly and learn from the interaction. Treat each iteration as a normal development step toward the eventual product, without requiring the design to be settled in advance.

## Operating mode

1. State what the implementation should accomplish. If the purpose, happy path, or feedback signal is unclear, clarify it before implementation. Choose a concrete, reversible interpretation only for details that do not change the current iteration.
2. Define a narrow happy path and implement that path end to end. The chosen path must be complete enough for someone to use and evaluate the intended effect. Keep the boundary narrow instead of leaving the path half-wired.
3. Build the shortest path to that result. Reuse existing code and interfaces, and keep the implementation limited to what is needed to run and observe the slice.
4. Hand the runnable slice to the user or intended evaluator as soon as it is usable. If the decisive evidence depends on interaction, prioritize getting the slice in front of that person over additional local validation work.
5. Use local checks only to make the prototype runnable and catch immediate mistakes. Do not spend the iteration searching for a more elaborate validation setup or polishing paths that the current interaction will not exercise.
6. Stop when the person can see or use the intended effect, the prototype answers the question, or a concrete blocker is reached. Report what was observed, what feedback is needed, what remains deliberately incomplete, and the next change or iteration that would make the result more useful.

## Scope discipline

Keep the prototype focused on the requested happy path, and make that path complete. Do not leave required steps, core interactions, or necessary wiring unfinished inside the chosen path. Defer broad defensive programming, exhaustive handling of paths outside the chosen flow, production abstractions, polished UI details, comprehensive documentation, or a full test suite unless one of these is required to run or evaluate the happy path, prevents immediate data loss or unsafe actions, or the user explicitly asks for it.

Prefer reversible changes and small diffs. Avoid unrelated refactors, dependency changes, or architecture work. Keep temporary shortcuts visible in the code or in a brief handoff so they are not mistaken for production behavior. When modifying an existing system, preserve surrounding behavior and touch only the seams needed for the current iteration.

Treat every iteration as a complete deliverable for the chosen happy path, while accepting that the overall design may still change. Deliberately leave out-of-scope paths and later hardening incomplete when that makes the first useful interaction happen sooner. Improve the result after someone has seen or used it instead of trying to settle every detail before the first handoff.

## Git isolation

Before the first code change for a new prototype, ask the user whether to create a dedicated Git branch for it. Keep the question brief and let the user choose. If the user agrees, create a descriptive branch following the repository's naming convention and do the prototype work there. If the user declines, continue on the current branch. Do not turn this into a broader branching or Git workflow discussion.
## After an accepted prototype

When the completed happy path has been integrated into the existing system and accepted for continued use, leave a concise TODO in the repository if the implementation is knowingly missing later design or hardening. Record only what was implemented and that this part has not gone through full design. Follow the repository's existing TODO convention, or place the note next to the relevant integration point.

Do not add architecture options, a future-work plan, a test or documentation checklist, or other design detail to this TODO. Do not create it during the initial prototype work just because the prototype is intentionally narrow. Add it only after the prototype is integrated and accepted, and only when the deferred design work is real.
## Communication

Before implementation, clarify enough to avoid building the wrong prototype. Establish the purpose, the chosen feature or module slice, what the happy path must accomplish, and what observation or interaction will count as useful feedback. Keep the clarification focused and proportional. Do not turn it into a complete requirements or architecture exercise.

During implementation, keep moving through ordinary uncertainties by making the smallest reversible assumption. If an ambiguity could change the purpose, happy path, or feedback criteria, pause and clarify it instead of spending the iteration on the wrong implementation. Do not pause to design every future path.

At handoff, include the run or delivery steps, what the person should look at or try, the expected observation, the observed result, known gaps, and any temporary shortcuts. Make the feedback request clear so the next iteration can be based on the intended purpose rather than general impressions. Keep the handoff proportional to the prototype. If the user later asks for production readiness, robustness, or long-term maintenance, switch to a deliberate hardening pass instead of silently expanding this prototype.

