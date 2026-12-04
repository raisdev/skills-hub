---
name: rass-warehouse
description: Use when the user asks about RASS Data Warehouse records: projects, awards, subawards, deliverables, sponsors, COI, IRB, protocols, NFAs, departments or contacts, for example "find projects for PI ...", "what is the status of OSP number ...", "subawards under ...", "deliverables due this month", or mentions RASS, the warehouse or an OSP number.
---

# RASS warehouse

Answer from the `rass` MCP connector, not from memory. The tools are read-only.

## When to use

Any question about a record the RASS warehouse holds. Not for questions about policy or regulation (use the eCFR or knowledge-base plugins), and not for changing data, which these tools cannot do.

## Steps

1. If you do not know the resource or column names, call `rass_schema` first. With no argument it lists the resources; with a resource it lists columns, filter keys and sort keys.
2. Prefer `rass_list` with filters over `rass_query`. Start with the default columns and a small `limit`; add `fields` only for the columns the question needs.
3. Use `rass_view` for one full record once you have its id or an alternate id such as an OSP number.
4. Use `rass_query` only when filters cannot express the question. It takes one read-only SELECT or WITH and stops at 500 rows.
5. If a filter key is rejected, the error lists the valid ones. Use one of those; do not guess.

## Reporting results

- Say the data can be up to 24 hours old when the answer is about a current status or a recent change.
- If a result carries a notice that rows were cut off, say so and offer a narrower filter. Never present a cut-off list as complete.
- Quote values as returned. Do not round budgets or reformat dates unless asked.
- Cite the resource and the key you searched on, so the user can check it.

## Hand off to a person when

- The user needs an official figure or a decision. The warehouse is a copy, not the system of record.
- A tool says "authentication failed": the user's token is wrong or expired, so point them to RAIS.
- A tool says "warehouse unreachable" twice in a row: give the correlation id and send the user to RAIS.
- The records involve COI or IRB and the user is unsure they should handle them: suggest checking with the owning office first.
