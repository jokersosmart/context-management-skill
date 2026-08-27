---
name: context-management
description: Context hygiene and context-window management for long-running AI conversations and projects. Use for context overflow, context usage warnings, long documents, long chats, rolling summaries, compaction, handoff notes, external memory, selective context, conversation branching, or sub-agent delegation.
---

# Context Management

Use this skill to keep the model's working context small, relevant, traceable, and recoverable. Prefer the smallest set of high-signal information that is sufficient for the current task. Do not treat every previous message as equally important.

## Activate when

Activate when any of these conditions applies:

- The user mentions context usage, context window, context overflow, context rot, memory, compaction, or forgetting.
- A conversation or document is long, multi-stage, or likely to exceed the available context.
- The task involves research, long-form writing, codebases, transcripts, many files, repeated tool output, or multiple agents.
- The model starts repeating questions, confusing versions, ignoring constraints, or mixing unrelated topics.

## Core rules

1. **Separate signal from scratch.** Distinguish fixed requirements, current state, tentative ideas, unresolved questions, and obsolete material.
2. **Use one current source of truth.** Keep a short, current state summary instead of relying on the full chat history.
3. **Load information just in time.** Retrieve only the files, sections, evidence, or code relevant to the current subtask.
4. **Preserve traceability.** Keep source locations, filenames, page numbers, section IDs, or commit references for important claims.
5. **Compress at milestones.** Update the state summary after a meaningful decision, completed phase, or roughly 5–10 substantive turns; do not wait for the context limit.
6. **Do not fake deletion.** Saying “ignore the previous text” can reduce reliance on it, but usually does not remove it from the platform's history. Start a new conversation or use supported compaction when actual removal is needed.
7. **Do not over-engineer short tasks.** For a small request, answer directly instead of creating summaries, files, or agents.

## Information labels

Use these labels when useful:

- `【固定規則】` — stable preferences, goals, audience, constraints, or non-negotiable requirements.
- `【目前狀態】` — the latest version, progress, active assumptions, and next step.
- `【背景資料】` — context that may be needed but is not itself a decision.
- `【暫存草稿】` — exploratory ideas or unconfirmed wording; do not treat as final.
- `【待確認】` — plausible but unverified information; do not present as fact.
- `【已定案】` — confirmed decision; treat as the current authority.
- `【作廢】` — obsolete version or rejected direction; do not reuse unless explicitly requested.

When versions conflict, prefer the latest explicitly marked `【已定案】` item. If no authoritative version exists, ask or mark the conflict instead of guessing.

## Default conversation behavior

At the start of a substantial task, establish:

- the single current objective;
- the expected output and audience;
- constraints and non-goals;
- what information is authoritative;
- the next smallest useful action.

Use concise responses by default. Do not repeat the user's background, prior answers, or full tool outputs unless they are needed for the current decision. If several unrelated tasks appear in one message, separate them into distinct workstreams and identify which one is being handled now.

For an unrelated topic, either start a new conversation or state:

> This is a new topic. Do not use earlier project assumptions or unconfirmed material unless I explicitly provide it again.

## Long-content workflow

For a long document, transcript, dataset, codebase, or many files, follow this sequence:

1. **Define the task before ingestion.** State the question, output format, evaluation criteria, and what not to do.
2. **Build an index.** Record sections, filenames, page ranges, timestamps, headings, keywords, and source IDs.
3. **Partition by meaning.** Split at chapters, topics, speakers, functions, modules, or records; avoid arbitrary cuts when possible.
4. **Ingest without analysis when needed.** If the user is sending batches, acknowledge batch number only until all data arrives.
5. **Produce local summaries.** For each chunk, retain only task-relevant findings, evidence, uncertainty, and source location.
6. **Merge summaries hierarchically.** Remove duplicates, identify contradictions, and distinguish direct statements from inferences.
7. **Answer from the merged result.** Do not reload every raw chunk unless a claim needs verification.
8. **Create a handoff.** Save the goal, decisions, progress, open questions, sources, risks, and next action in a compact state document.

For highly long documents, use multiple merge levels rather than one enormous final prompt. Keep an evidence index so that important claims can be checked without reloading the whole source.

## Rolling compaction workflow

After a milestone or when context quality begins to decline:

1. Pause the main task.
2. Extract the current objective, requirements, decisions, completed work, open issues, uncertainties, evidence, and next action.
3. Remove repetition, obsolete alternatives, raw logs, and irrelevant examples from the working summary.
4. Check that every important decision has its latest version and rationale.
5. Continue from the compact summary, or start a new conversation and paste the handoff.

Do not summarize merely to make text shorter. Preserve information that changes the next action, final answer, safety, correctness, or traceability.

## Branching and external memory

Use separate conversations or saved files for distinct workstreams such as research, drafting, implementation, review, or fact-checking. Keep a small project state as the source of truth and load only relevant sections into each workstream.

Recommended files for a long project:

- `PROJECT_BRIEF` — objective, audience, scope, constraints, and non-goals.
- `DECISIONS` — confirmed choices, dates, versions, and rationale.
- `SOURCE_INDEX` — sources and locations of supporting evidence.
- `OPEN_QUESTIONS` — unresolved or unverified items.
- `HANDOFF` — current status and the next action.

Use the bundled templates when a project is long-running or will move between models or platforms.

## Sub-agent workflow

Use sub-agents only when the task can be divided into focused, relatively independent subtasks. Give each sub-agent only the information needed for its assignment. Require a compact, structured result rather than a transcript or raw tool output.

A sub-agent instruction must define:

- its exact scope and source range;
- the question to answer;
- the output fields and maximum length;
- required source locations;
- how to label uncertainty and conflicts;
- what it must not repeat or investigate.

The coordinating agent should merge sub-agent results, check conflicts and coverage, and keep only the merged findings in the main context. If every raw input and verbose sub-agent response is returned to the coordinator, sub-agents have not solved the context problem.

## Context health checks

Suggest compaction, branching, or a new conversation when any of these appears:

- the model repeats a question that was already answered;
- old and new versions are being mixed;
- constraints disappear from responses;
- the model cites an unverified assumption as fact;
- raw logs or drafts dominate the recent context;
- the current task has changed substantially;
- the context indicator is high and the task is not yet complete.

Use this diagnostic prompt:

> Check the current working context for repeated information, conflicting versions, obsolete directions, unstated assumptions, unsupported conclusions, and irrelevant tool output. Report only items that require confirmation or cleanup. Do not rewrite the whole conversation.

## Default output formats

For a milestone update, use:

```text
目前目標：
已定案：
已完成：
尚未完成：
待確認：
主要證據或來源：
風險：
下一步：
```

For a handoff, use the template in `templates/handoff.md` and keep it short enough to paste into a new conversation. For chunk analysis, use the schemas in `references/output_schemas.md`. For reusable prompts, use `references/prompt_templates.md`.

## Quality guardrails

Do not silently discard a fact that could change the result. Mark missing information as `未知` or `未確認`. Do not merge contradictory claims without explaining the conflict. Do not make a final recommendation from a chunk summary if the required evidence was not included. If the platform provides native compaction, memory, retrieval, file attachments, or context editing, use it when appropriate, but still maintain a human-readable handoff.

## References

- Anthropic, “Effective context engineering for AI agents”: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Pinecone, “Chunking Strategies for LLM Applications”: https://www.pinecone.io/learn/chunking-strategies/
