# Alert Correlation and Incident Generation

Goal: correlate related alerts into actionable incidents while minimizing over-correlation (unrelated alerts grouped together) and under-correlation (related alerts separated).

## Mid-level techniques

| Technique | Purpose | Example |
| --- | --- | --- |
| Entity matching | Match shared identifiers | Same user, host, session, IP, domain, or file hash |
| Entity resolution | Resolve different identifiers to the same entity | UPN and directory object ID refer to the same user |
| Temporal correlation | Relate activity within a time window | Suspicious login followed by file access |
| Sequence matching | Match ordered behaviors | Credential dumping, lateral movement, exfiltration |
| Rule-based correlation | Combine attributes and conditions | Same user plus rare domain and suspicious process chain |
| Allowlisting / common-attribute filtering | Prevent common benign attributes from creating misleading links | Exclude a shared corporate proxy IP as a standalone correlation key |
| Risk-based alerting (RBA) | Accumulate risk from multiple signals per entity | Unusual device, privilege change, sensitive access |
| Statistical baselining | Compare activity against individual or peer-group norms | Unusually high file download volume |
| Deduplication | Consolidate repeated alerts | Repeated alerts for the same process execution |

## Advanced techniques

| Technique | Purpose | Example |
| --- | --- | --- |
| IDF (Inverse Document Frequency) | Weight rare shared attributes more than common ones | Rare domain gets more weight than corporate proxy |
| BM25 | Rank candidate related alerts using term relevance and rarity | Retrieve alerts sharing distinctive process or network attributes |
| PMI (Pointwise Mutual Information) | Measure whether attributes co-occur more often than expected | Identify unusual combinations of behaviors; require sufficient sample support |
| Weighted similarity (e.g., weighted Jaccard) | Score overlapping attributes using different weights | Compare sets of user, host, file and network attributes |
| Clustering | Group similar alerts without predefined grouping rules | Cluster alerts by entity and behavioral features |
| Sequence mining | Discover recurring activity sequences from historical data | Find recurring attack progressions |
| Supervised ML | Learn relationships from labeled alert pairs or incidents | Predict whether two alerts belong to the same incident |
| Vector embeddings | Retrieve semantically similar alerts | Find similar command-line behavior despite textual differences |
| RAG + LLM | Retrieve supporting telemetry and historical incidents for contextual reasoning | Propose evidence-backed relationships between alerts; verify against source events |

## Advanced graph-based techniques

| Technique | Purpose | Example |
| --- | --- | --- |
| Knowledge graph / provenance graph | Represent entities as nodes and typed relationships as edges (subject–predicate–object) | User authenticated to host; process created file |
| BFS / DFS (multi-hop traversal) | Find indirect relationships through intermediate entities | Connect alerts through a user, process, file and another host |
| Connected components | Group nodes connected by selected edges | Group related alerts; weak bridge edges may over-correlate |
| Weighted path search | Rank candidate paths using relationship costs or confidence | Favor specific process lineage over shared infrastructure |
| Temporal graph / causal path matching | Respect event order and relationship direction | Link authentication, execution and subsequent network activity |
| Graph community detection | Find densely connected groups of entities | Identify clusters of related activity while testing for misleading hubs |
| Graph embeddings / graph neural networks | Learn representations or predict relationships from graph structure | Rank potential alert links using labeled historical incidents |
| GraphRAG | Retrieve relevant graph neighborhoods and source evidence for LLM reasoning | Investigate multi-hop relationships and explain proposed incident links |

A graph path or rare attribute does not establish maliciousness or prove that alerts belong to the same incident. A graph database is optional; graph relationships can also be represented in other storage systems.

## Validation and tuning

- Start with simple correlation criteria and establish a baseline.
- Evaluate against independently investigated historical incidents and representative benign activity.
- Check unrelated alerts included (correlation FP), related alerts omitted (correlation FN), and relevant malicious events that never alerted (potential detection FN).
- Investigate intermediate events to identify missing attack steps.
- Measure pairwise correlation precision and recall where labels permit, incident fragmentation, incorrect merges, and SOC investigation workload.
- Tune thresholds and attributes iteratively; use held-out incidents to check generalization.
- Add advanced techniques only if measured improvements justify their operational and computational complexity.

Rarity is not the same as discriminatory power. A combination of individually benign attributes may form an effective signature, but its usefulness must be established with telemetry and testing.

The mid-level/advanced split is a practical study classification, not a universal job-level requirement.

## Update History

| Date | Action |
| --- | --- |
| 2026-12-06 | Created |
