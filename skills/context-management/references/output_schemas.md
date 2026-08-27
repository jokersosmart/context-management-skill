# Output Schemas

Use a stable schema when multiple chunks or agents must be merged. Keep values concise and preserve source locations.

## Chunk summary

```text
chunk_id: {{id}}
scope: {{chapter_or_range}}
main_findings:
- finding: {{finding}}
  evidence: {{short_quote_or_fact}}
  source_location: {{page_section_timestamp_or_filename}}
  confidence: high | medium | low | unverified
relevance_to_task: {{why_it_matters}}
contradictions:
- {{conflict_or_none}}
open_questions:
- {{question_or_none}}
next_action: {{action}}
```

## Merged analysis

```text
overall_question: {{question}}
coverage: {{chunks_or_sources_used}}
consensus_findings:
- finding: {{finding}}
  supporting_sources: {{source_locations}}
  confidence: high | medium | low
conflicting_findings:
- claim_a: {{claim}}
  claim_b: {{claim}}
  source_locations: {{locations}}
  resolution: {{resolved_or_unresolved}}
important_unknowns:
- {{unknown}}
implications: {{task_relevant_implications}}
recommended_next_step: {{action}}
```

## Evidence index

```text
claim_id: {{id}}
claim: {{claim}}
source: {{document_or_url}}
location: {{page_section_timestamp_line_or_commit}}
quotation_or_data: {{short_supporting_excerpt}}
claim_type: direct_statement | calculation | inference | assumption
verification_status: verified | partially_verified | unverified | contradicted
limitations: {{limitations_or_none}}
```

## Milestone state

```text
current_goal: {{goal}}
fixed_rules:
- {{rule}}
current_version: {{version_or_none}}
decisions:
- decision: {{decision}}
  rationale: {{reason}}
completed:
- {{item}}
in_progress:
- {{item}}
open_questions:
- {{question}}
risks:
- {{risk}}
relevant_sources:
- {{source}}
next_action: {{action}}
```

## Sub-agent result

```text
agent_role: {{role}}
scope: {{scope}}
answer: {{compact_answer}}
key_evidence:
- {{evidence_and_location}}
uncertainties:
- {{uncertainty}}
conflicts:
- {{conflict_or_none}}
handoff_to_coordinator: {{next_action}}
```

## Compression test

Before accepting a summary, verify that it still contains:

1. the task goal;
2. the latest authoritative decisions;
3. constraints and non-goals;
4. evidence locations for important claims;
5. unresolved questions and uncertainty;
6. the next action.

If removing a sentence could change the next action, final answer, safety, correctness, or traceability, keep it or replace it with a more compact equivalent.
