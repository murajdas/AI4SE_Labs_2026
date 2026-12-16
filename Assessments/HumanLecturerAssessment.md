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

# Week 05 Designing
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1.5b
- Commentary: nice that you inquired about technologies/patterns you did not fully understand; do not hesitate to confront the LLM's proposals with contradictions or edge cases, e.g. how would such system handle sudden spikes in usage? how difficult would it be to migrate to a different platform? how difficult to delagate a part of the system to an outsourced developer?

## Task 2
- Awarded: 1.5b
- Commentary: cool reaiterations, e.g. about diagram format, comparison table, requirements mapping

## Task 3
- Awarded: 2b
- Commentary: good that you were able to observe you needed somewhat less effort with the skill; in general, it should relieve you of writing detailed prompts for tasks you have done before; the shortcomings, e.g. some items in checklist skipped can be improved by refining the skill, maybe communicating some items differently, in a different section or with different wording - one never knows, what exactly will work in specific harness/LLM/problem context; skills can also be tempered with deterministic runnable code for checks (e.g. detecting the second mermaid diagram) - the LLM can re-iterate and fix such issues even without user involvement; explicit requirements for traceability, revision, quality check in the skill are nice; note that e.g. the ADR template can be provided to skill as a separate file if you'd prefer that; the habit of storing completed (complex) tasks/sessions as skills and reusing them can help you create your own personal toolbox you can rely on

# Week 06 Implementation
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 0.5b
- Commentary: CLI commands are the most reasonable option here, so nice; nice touch about the .git cleanup

## Task 2
- Awarded: 1b
- Commentary: AST-aware chunking with fallback to size-based approach is a great choice here; you mention you tried also pure size-based approach - why did you drop it? (I believe you made the right choice in the end, you just do not explicitly state what lead you to it - one students compared both and pure size-based worked better in their case); the extra rules are nicely considerate of 'edge cases'; also cool that you explicitly accept also non-code files

## Task 3
- Awarded: 1b
- Commentary: TF-IDF is an okay choice (hashing 'trick' is a nice addition), but an embedder model (even if a small one) would let you try something 'new'; same about storage - a vector database would have been more interesting; you mention lexical understanding being limitation of your approach - one might argue that learnt embeddings, LLMs etc. are based on statistics, so they basically do not understand the text more than your TF-IDF - they just have better probability of providing relevant output

## Task 4
- Awarded: 0.5b
- Commentary: cosine for vector similarity is the default, but usually also the best, so nice

## Task 5
- Awarded: 1b
- Commentary: nice that your setup worked for most cases; and that you analyse failing cases and explicitly name their causes

## Bonus 1
- Awarded: 1b
- Commentary: you are very correct about deterministically identifying dependencies of the code in question being more precise; and RAG can add extra information or conventions that could not be deterministically identified; same for structured chunking; repair and validation loops are a nice touch

# Week 08 Dissecting
- Awarded: 6b out of 5b
- Commentary: task 8 - great catch about not letting your agent get away with its claims without your manual verification; task 10 - an in-IDE solution would be more comfortable - but I'm assuming that's limited by what is free and what paid? Cross-check across models is a good practice, maybe the free Copilot may be useful at least for 'boring' trivial coding subparts? in ideal world, an IDE with LiteLLM or laternative deployment offering different models from different vendors might speed up your specific workflow much better by spawnining subagents

## Task 1 - System prompt
- Awarded: 0.5b

## Task 2 - Slash command
- Awarded: 0.5b

## Task 3 - AGENTS.md
- Awarded: 0.5b

## Task 4 - Profile / mode
- Awarded: 0.5b

## Task 5 - Skill
- Awarded: 0.5b

## Task 6 - Subagents
- Awarded: 0.5b

## Task 7 - MCP tools
- Awarded: 0.5b

## Task 8 - Rules
- Awarded: 0.5b

## Task 9 - Stored configuration
- Awarded: 1b

## Task 10 - Bonus: typical LLM workflow
- Awarded: 1b
