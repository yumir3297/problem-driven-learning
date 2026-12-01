# Goal and recursive problem map

## Plan before teaching

A root goal describes what the learner can build, explain, prove or decide, with explicit scope, assumptions and a testable outcome. Example: build a minimal stored-program computer that reads input, performs arithmetic, saves results and outputs them. Do not confuse a representative logical design sequence with historical invention.

Decompose each goal into necessary questions. Ask "what must be true for this parent to work?" and "what stops us from doing it now?" until each leaf is small enough for one coherent unit. Include constraints, trade-offs and integration questions; do not merely relabel chapter titles. Cover supplied syllabus requirements, listing material-to-node mappings and deferred material. If a prerequisite lies outside scope, mark it rather than silently skipping it.

## Canonical state and route

Maintain one machine-readable UTF-8 JSON state file named _learning-map.json in a new subject folder, with schema_version: 1, goal, acceptance, scope, current_id, and nodes. Each node has stable id (e.g. Q1.2; root Q0), parent (null for root), question, acceptance, depends_on (array of node IDs), order (unique positive integer for non-root; root 0), note (Vault-relative path), status (planned, in_progress, explained, verified, deferred), and optional evidence. Root and branch notes are integration checkpoints; visit child units before completing their parent. Dependency edges mean prerequisite, not parenthood. Use a stable topological learning route: prerequisites first, ties in sensible sibling order. Check no duplicate IDs or paths, missing references, cycles in prerequisites or parent chain, or prerequisite after dependent in the leaf route. Shared prerequisites link to one canonical node; don't duplicate its lesson.

"Explained" means taught, not mastered. "Verified" requires learner evidence appropriate to the criterion (correct application/explanation, transfer if required). Deferred nodes state why and never count as verified. Update current_id and status at natural boundaries. Persist changes without replacing unrelated user files. A new question may be a clarification within an existing node or a new child/dependency; preserve original wording in its relevant note. Keep stable IDs and existing file paths. Use spare numeric slots (010, 020...) for insertions; if space runs out use a sortable suffix or update explicit route links, never silently rename old notes.

## Visual deliverables

At lesson start, show a question-only Mermaid graph (parent-child solid arrows, dependencies labeled dashed), and numbered route. If the tree is large, provide a complete scoped overview and expand crowded branches separately; do not dump answers. Example:
~~~mermaid
flowchart TD
 Q0["制造一台能执行程序的计算机"] --> Q1["如何进行计算？"]
 Q0 --> Q2["如何存储信息？"]
 Q0 --> Q3["如何执行指令？"]
 Q1 --> Q11["如何表示数字？"]
 Q1 --> Q12["如何实现加法？"]
 Q11 -. 前置 .-> Q12
 Q2 -. 前置 .-> Q3
~~~
Ask the learner to redraw independently in a blank Excalidraw file via the plugin UI; compare their map to the reference if shared. Never programmatically overwrite a hand-drawn file or claim to have created an Excalidraw document without checking it. After the lesson, invite a recall drawing with solution labels.

When filesystem access exists, create 00 学习总览.md, 00 问题地图.canvas and planned question notes, alongside _learning-map.json. Use official json-canvas and obsidian-markdown skills when installed; otherwise follow https://jsoncanvas.org/spec/1.0/. Canvas contains nodes and edges arrays. Use unique string IDs, integer coordinates and positive dimensions, file nodes pointing to real Vault-relative files, and edges with valid fromNode/toNode. Use layout with clear levels, no overlapping cards; label dependency edges "前置" and hierarchy edges "子问题". Use a text node for the goal only if no root note exists. Write only a new map or update a clearly AI-owned map after reading it; preserve user edits or save a separate proposed map. Validate JSON, node/edge references, link targets and layout; read back. If no write tools, output Mermaid and planned note content; clearly label unsaved.

## Closing a branch

For each child: explain current purpose → obstacle → solution → principle → example → optional precise definition and test. Return to parent with gained capability and remaining blockers. At integration, run an end-to-end example that uses the actual children, not a list of definitions. Root closure requires evidence against root acceptance; unresolved prerequisites remain visible.
