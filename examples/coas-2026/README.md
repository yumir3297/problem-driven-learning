# COAS 2026 — a real course run

This folder is not a specification demo. It is the actual output of one course, produced with this skill against a real lecture series.

## What it is

A computer organization course taught from **Null & Lobur, *The Essentials of Computer Organization and Architecture*** (Chapters 1–5), in Chinese, covering lectures 1–13 of the term.

The learner's question tree is in `_learning-map.json`; the visual map is `00 问题地图.canvas`; the entry note is `00 学习总览.md`.

## Shape

- 8 branches, 24 nodes: how a machine is put together, what is "规定" vs "实现", data representation, digital logic, stored program and instruction sets, memory organization, performance, and technology evolution.
- 5 nodes are taught (`explained`), 17 are planned, 1 is deferred. Statuses are honest: `explained` means taught, not mastered; nothing here is marked `verified`, because the learner has not been assessed yet.
- Every note is derived from named slides, e.g. `COAS_12.pdf` pages 9–22, and carries the source reference at the bottom.

## Notable content decisions

- The problem tree was **compared against five authoritative sources** before being fixed — Null & Lobur, Patterson & Hennessy, Stallings, Berkeley CS61C and 唐朔飞. `_来源对照.md` records the comparison and what each question is based on.
- The root question is *"一句 `a = a + 1;` 从源码到结果，机器里发生了什么？"*, not a single I/O event, because that is what every intro chapter actually aims at.
- Two slide defects are recorded rather than silently copied: a generation date that contradicts the rest of the deck, and a slide whose title says "general-purpose machine" while its body describes Babbage's special-purpose Difference Engine.

## How to read it

Open this folder as an Obsidian vault (or copy it into one). Wikilinks are vault-relative and resolve from the folder root. `00 问题地图.canvas` opens as a Canvas; note that Obsidian renders embedded canvases as shapes only, without card text.

The lecture PDFs themselves are **not** included — only the notes derived from them.
