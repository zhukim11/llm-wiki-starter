---
name: obsidian-ingest
description: Process a user-specified source from the connected Obsidian LLM Wiki Inbox through source-bounded analysis, a concise user-judgment checkpoint, optional risk-triggered GrillMe pressure testing, durable knowledge filing, index and log maintenance, and linting. Use when the user explicitly invokes $obsidian-ingest or asks to ingest, process, digest, or compile a specific Inbox note into the Wiki. Keep the source immutable, stop for discussion before writing, and never process a merely discovered Inbox source without explicit direction.
---

# Obsidian Ingest

Convert a specified raw source into durable, interlinked Wiki knowledge through a discussion-gated workflow. Treat the project's `AGENTS.md` and `README.md` as the authoritative operating contract.

## Start

1. Read `AGENTS.md` and `README.md` in the project folder.
2. Read `index` and the latest entry in `log` from the connected Obsidian vault. If they are not available on disk, read them through the Obsidian application.
3. Inspect `00_Inbox` for source names without processing any newly discovered source.
4. Require an explicitly identified Inbox source. Resolve minor title ambiguity from the vault; ask the user only when multiple materially different sources remain possible.
5. Keep every Inbox source immutable. Never edit, move, rename, or delete it.
6. Do not load GrillMe by default. Load and execute the repository dependency `.agents/skills/grill-me/SKILL.md` only when the escalation conditions in State 2 apply. If escalation is required but the real Skill is unavailable, stop and report the missing dependency instead of substituting an approximate interview.

Prefer one source at a time. Process a small batch only when the user explicitly requests it and the sources are closely related; analyze each source independently before synthesis.

## State 1: source selected

Read the complete specified source and establish:

- source identity and path;
- source type and date when available;
- central claims and supporting evidence;
- viewpoints, assumptions, limitations, implications, and distinct dimensions;
- living projects or time-sensitive claims that may need verification.

Do not edit the Wiki during this state.

## State 2: discussion pending

1. Independently produce a concise source map: central claims, evidence quality, assumptions, limitations, implications, promotional or uncertain language, time-sensitive facts, candidate conflicts with existing Wiki knowledge, and a proposed retention emphasis. This analysis is the Agent's work, not a questionnaire for the user.
2. Present the source map before writing and ask only the adaptive, high-information questions that genuinely require user judgment, such as personal relevance, preferred emphasis, contested interpretation, exclusions, or whether a candidate relationship is worth preserving. Do not use a fixed question count, section-by-section prompts, or an exhaustive decision tree.
3. Verify facts that can be checked from the source, filesystem, official documentation, repositories, or other available evidence. Do not ask the user to supply facts the agent can verify.
4. Allow the user to answer “不知道”, reject a recommendation, preserve ambiguity, stop, or ask to proceed. Unknowns and disagreements may remain explicit in the Wiki; do not invent the user's position or make closure a completion requirement.
5. Escalate to the real GrillMe protocol only when the user explicitly requests it, when filing would change the Wiki's core methods, rules, permissions, or semantic boundaries, or when multiple interdependent user decisions would produce materially different knowledge structures. Ordinary source interpretation, evidence checking, and retention triage do not qualify.
6. When escalation applies, completely read and execute the repository GrillMe Skill. Use its decision tree only for the high-coupling decision surface that triggered escalation, not automatically for every source claim or section. The user may stop or direct the workflow to proceed based on the discussion so far.
7. Record the user's emphasis, interpretation, disagreements, exclusions, and unresolved points throughout the discussion.
8. Keep solution exploration separate from source ingest. Treat architectures, tool recommendations, and implementation ideas introduced only by the agent as conversational unless the user explicitly asks to preserve them separately with non-source provenance.
9. Stop before any Wiki write until the source map has been shown and the discussion has materially established what should be retained, or the user explicitly asks to proceed from the current map. A separate page-plan approval is not required after that gate.

When resuming in a later turn, reconstruct the source map, user judgments, unresolved points, and any escalated decision branches from the named source and conversation. Do not restart the discussion unless the source or requested emphasis changed.

## State 3: ready to file

Enter this state after the discussion is complete or the user explicitly directs the workflow to proceed based on the discussion so far.

1. Re-read relevant existing Wiki pages before choosing page boundaries.
2. Organize by durable topics rather than creating one page per source or question.
3. Prefer updating an existing page over creating a duplicate.
4. Preserve per-source provenance. Separate source claims, independently verified facts, user interpretation, promotional language, uncertainty, and time-sensitive snapshots.
5. For important current or architectural claims about a living project, verify against primary official documentation or repositories when practical. Use verification to confirm, qualify, contradict, or time-stamp the source—not to expand the ingest with unrelated best practices.
6. Create or update the warranted summary, concept, project, method, comparison, synthesis, or open-question pages.
7. Update `index` to keep the knowledge map navigable.
8. Append an Ingest entry to `log` describing the source, user emphasis, created or updated pages, verification, qualifications, source boundary, and lint result.
9. Run the local lint required by `AGENTS.md`. Check links, orphan risk, duplicate concepts, provenance, uncertainty, time-sensitive claims, and page scope; automatically fix only safe structural issues.
10. Report what was created or updated and confirm that the Inbox original remained unchanged.

If the source concerns a living GitHub repository, finish by asking whether the user wants it added to `PROJECT_WATCH.md`. Never add it automatically. Record a repository subpath when only one monorepo component is in scope.

## Hard boundaries

- Never process a source merely because it appears in `00_Inbox`.
- Never write Wiki pages before the discussion gate.
- Never turn Agent-verifiable analysis into user interview work.
- Never invoke GrillMe merely because a source is substantive. When escalation applies, use the real protocol rather than a “GrillMe-style” approximation.
- Never treat agent-generated extrapolation as a source claim.
- Never copy the raw source wholesale into derived pages.
- Never create a project page during monitoring for a source that has not completed this Ingest workflow.

## Invocation examples

- `用 $obsidian-ingest 处理 00_Inbox/Offer Toolkit。`
- `用 $obsidian-ingest 摄取 Inbox 里的两篇 Hermes Agent 文章，分别分析后再综合。`
- `继续刚才的 $obsidian-ingest，按我们讨论的重点写入 Wiki。`
