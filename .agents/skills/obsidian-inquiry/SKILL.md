---
name: obsidian-inquiry
description: Query and synthesize the connected Obsidian LLM Wiki while preserving provenance and authorization boundaries. Use when the user explicitly invokes $obsidian-inquiry or asks to answer, compare, explain, or investigate a question using existing Wiki knowledge. Default to a read-only, chat-only answer; write to the vault only when the user explicitly asks to save, file, archive, or persist the answer. Do not use for processing a new Inbox source; use obsidian-ingest instead.
---

# Obsidian Inquiry

Answer questions from the connected `LLM Wiki` without changing the vault by default. Treat the project's `AGENTS.md` and `README.md` as the authoritative operating contract.

## Start

1. Read `AGENTS.md` and `README.md` in the project folder.
2. Read `index` and the latest entry in `log` from the connected Obsidian vault. If they are not available on disk, read them through the Obsidian application.
3. Inspect `00_Inbox` for new source names without processing any newly discovered source.
4. Identify the user's question, requested scope, and freshness needs. Make the smallest reasonable assumptions and state any assumption that materially affects the answer.

## Select the evidence scope

Use the narrowest scope that can answer the question:

- `existing-wiki` by default: search `index` and relevant `1_Wiki` pages.
- `include-inbox` only when the user asks to consult raw Inbox material or the question explicitly depends on it. Keep Inbox files immutable and label claims from un-ingested sources accordingly.
- `include-web` when the user requests current verification or when an important claim is time-sensitive. Prefer primary official documentation, repositories, or papers.

Do not silently turn a query into an Ingest. If answering requires full processing of a new Inbox source, explain the boundary and offer `$obsidian-ingest`.

## Answer

1. Search existing Wiki pages before raw sources or the web.
2. Build the answer around the user's question rather than summarizing every retrieved note.
3. Distinguish clearly among:
   - claims already recorded in the Wiki;
   - claims from raw or un-ingested sources;
   - independently verified current facts;
   - the agent's synthesis or inference.
4. Name the relevant Wiki notes used and surface disagreement, uncertainty, stale claims, and missing evidence.
5. When the evidence requires it, organize the answer into three explicit layers:
   - **established knowledge**: claims supported by the current evidence, with scope and provenance;
   - **candidate interpretations or hypotheses**: plausible but unsettled explanations, clearly separated from established knowledge;
   - **unresolved questions or missing evidence**: what remains unknown and what evidence could advance it.
6. Treat semantic matches, cross-page links, and apparent answers to older questions as candidate relationships until the evidence supports a stronger status. Never close an open branch or overwrite a conflicting position based on similarity alone.
7. Give the answer in chat. Do not edit the vault, `index`, `log`, or Inbox by default, even when the answer appears durable.
8. When the result may deserve long-term preservation, say so briefly and wait for an explicit request to save it.

## Persist only with explicit authorization

Enter write mode only when the user explicitly asks to save, file, archive, write, or persist the answer in the Wiki. A request merely to answer, research, compare, explain, or investigate is not write authorization.

When write mode is authorized:

1. Prefer updating an existing page over creating a duplicate.
2. Preserve source-level provenance and label agent synthesis separately.
3. Update `index` only when navigation or the knowledge map changes.
4. Record the filed query in `log`.
5. Run the local lint required by `AGENTS.md`; fix only safe structural issues.
6. Report exactly what was changed.

Never edit, move, or delete a file in `00_Inbox`.

## Invocation examples

- `用 $obsidian-inquiry 回答：Structure-First Agent Workflow 和 Capability Routing 有什么关系？`
- `用 $obsidian-inquiry 查询 Wiki，并结合官方资料确认这个项目现在是否仍然活跃。`
- `把刚才的回答写入 Wiki。`
