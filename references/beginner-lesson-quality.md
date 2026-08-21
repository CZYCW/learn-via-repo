# Beginner Lesson Quality Bar

Use this reference whenever the learner is A/B-level, or when they say the material is unclear, too abstract, too outline-like, or they are "lost/confused".

## Core Rule

Beginner-facing lessons must teach from observable execution to concept, then from concept to the target repo. Do not start with taxonomy, architecture names, or repo-specific abstractions before the learner has a concrete anchor.

## Required Shape for Beginner Lessons

Every beginner-facing lesson section that introduces a new concept must include:

1. **Plain-language definition**: one short sentence, no unexplained jargon.
2. **Concrete observed example**: something the learner ran, saw, or can directly inspect.
3. **Variable/state flow**: for runtime concepts, show which variable or data structure changes.
4. **Why it exists**: what would break or become confusing without it.
5. **Common confusion**: one "do not confuse X with Y" note.
6. **Repo mapping**: if mapping to the target repo, include a precise file:line. If the target repo concept has not been taught yet, label it as preview.
7. **Checkpoint with pass criteria**: ask only what was taught in this lesson or a previous lesson.

## Example: Agent Runtime Concepts

For an A/B learner studying an agent framework, do not write only:

```text
State stores messages and metadata.
Middleware handles cross-cutting concerns.
```

Write the lesson at this level:

```text
In the first loop, calculator returns 391. That value is not returned as the final answer.
It is written into ctx.messages as a tool observation.

The next model call reads ctx.messages, sees tool: "391", and then produces the final answer.
Therefore state is the run's factual record, not the model's memory.
```

For middleware, separate the four roles:

```text
Model chooses the requested tool.
Runtime dispatches the tool by name.
Tool implementation performs the work.
Middleware wraps the boundaries before/after model or tool calls.
```

## Premature Checkpoint Rule

A checkpoint fails the lesson, not the learner, if it asks about a concept before the lesson taught it.

Allowed:

```text
Preview: DeerFlow's ThreadState is the production version of ctx. We will study it later.
```

Not allowed:

```text
Checkpoint: Explain why DeerFlow uses ThreadState instead of ExecutionContext.
```

Use the second form only after the lesson has already shown:

- what the minimal state contains
- what the target repo state contains
- why the target repo needs the extra fields
- at least one code reference for both sides

## Confusion Recovery Loop

When the learner says "I don't understand", "I'm lost", "this is too abstract", "the material is not detailed", or equivalent:

1. **Pause progression**: do not advance to the next stage or next file.
2. **Identify the missing layer**:
   - syntax problem
   - variable/data-flow problem
   - concept boundary problem
   - repo-mapping problem
3. **Repair at the lowest useful layer**:
   - syntax: explain the function signature or expression directly
   - variable/data-flow: draw a value-flow table or flowchart
   - concept boundary: contrast X vs Y in 2-3 rows
   - repo-mapping: point to one precise file:line and explain one responsibility
4. **Patch generated artifacts when the artifact caused the confusion**.
5. **Ask one narrowed checkpoint**. Do not reuse the broad checkpoint that caused the confusion.

## Pass/Fail Rubric

Pass:

- The learner can explain the concept without copying terms from the lesson.
- The answer names the data that changes, not just the abstraction.
- The checkpoint asks only already-taught material.
- The next step is specific and small.

Fail:

- The lesson is mostly bullets of definitions.
- It asks target-repo-specific questions before teaching the target-repo code.
- It says "read this next" after the learner reports confusion.
- It explains middleware as a vague "pipeline" without identifying hooks or runtime dispatch.
