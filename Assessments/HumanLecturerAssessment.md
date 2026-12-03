# Assessment by human lecturer

# Week 03 Prompting
- Awarded: 1b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1b
- Commentary: prompting in Slovak is interesting, I like it; for alternative ways of prompting, look up CoT, ToT, think tags, few-shot; prompts are formulated properly to corresponding frameworks, althought they seem to solve a different task

## Task 2
- Awarded: 0b
- Commentary: in PROMPTY.pdf file, there is some histogram of keywords in dataset, but not what we were going for with a report

## Task 3
- Awarded: 0b
- Commentary: nothing submitted 

## Task 4
- Awarded: 0b
- Commentary: nothing submitted

# Week 04 Requirements
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 5b
- Commentary: glossary, summary, and generation notes are nice addition in output document; I see a lot of batch size, iteration and worker variables at the top of script - nice that you explicitly extract such values and enable relatively easy configuration (one extra step would be extracting them to JSON or .config file); the report nicely explains design choices; Jaccard deduplicates, LLM merges, _apply_groups validation - this plays nicely together; MAX_GROUP nicely prevents large groups; chunking and paralelization are nice additions (as seen also in the configurable values)
- Breakdown:

| SPEC | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| ANS1. At least 3 agentic (LLM-invoking) nodes | Yes | 0.4 | |
| ANS2. At least 1 deterministic (non-AI) node | Yes | 0.4 | |
| ANS3. At least 1 feedback loop | Yes | 0.4 | |
| ANS4. At least 3 different LLM models | Yes | 0.4 | |
| ANS5. Implemented in Python's LangGraph framework | Yes | 0.4 | |
| OS1. Single structured document | Yes | 0.33 | |
| OS2. Unique identification of each requirement | Yes | 0.33 | |
| OS3. No (semantically) duplicate requirements | Yes | 0.33 | |
| OS4. Tracing - for each requirement, from which input documents was it derived? | Yes | 0.33 | |
| OS5. Each requirement should have a short descriptive name and a paragraph-long explanation | Yes | 0.33 | |
| OS6. Each requirement should have assigned its priority; priority scale should be explained in the document | Yes | 0.33 | |
| OS7. Consistency across requirements - consistent language and vocabulary, no semantically contradictive/conflicting requirements | Yes | 0.33 | |
| OS8. Completeness - Make sure not to ignore requirements from the input documents | Yes | 0.33 | |
| OS9. Blacklist - if an identified requirement is discarded because it is confiting, or nonsensical, it should also be recorded in separate section with explanation why it was discarded | Yes | 0.33 | |
