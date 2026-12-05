# Graph Viewer

A generalized graph visualization tool for COMP 220: it draws a directed or
undirected graph (optionally edge-weighted) **entirely from the URL**, so a
single link can illustrate any graph concept — graphs, digraphs, trees,
forests, DAGs, bipartite graphs, cuts, paths, cycles — from the course's
glossary pages, quizzes, and assignments. Companion to the SCC Explorer
(`Professor-Jeff/scc-explorer`) and KS Dojo (`Professor-Jeff/ks-dojo`), and
styled to match them.

**Live:** https://professor-jeff.github.io/graph-viewer/

## URL format

```
?e=<edge list>&n=<vertices>&d=1&layout=force|circle|layer&title=...&hl=...&hle=...&labels=...&seed=...
```

| Parameter | Meaning |
|---|---|
| `e=0-1,1-2,2-0` | Edge list. `u-v` is an edge; `u>v` a directed edge. A third number is the weight: `0-1-7` or `0-1:7` (use `:` for negative or decimal weights, e.g. `0-1:-2.5`). Self-loops (`3-3`) allowed. Comma-separated. |
| `n=8` | Vertex count (optional; grown to fit the edges — lets you show isolated vertices). |
| `d=1` | Directed graph; also implied when any edge uses `>`. |
| `hl=0,2` | Highlight vertices. |
| `hle=0-1,1-2` | Highlight edges. |
| `layout=` | `force` (default), `circle`, or `layer` (left-to-right by longest path; DAGs only, falls back to force). |
| `seed=3` | Varies the force layout; same URL always draws the same picture. |
| `title=...` | Caption shown under the page title (and in the tab title). |
| `comment=...` | A note shown in a callout above the drawing — documents what the link illustrates. It belongs to the posted link: *Re-layout* keeps it, *Draw* (a new graph) clears it. |
| `embed=1` | Compact view for iframes: just the comment, badges and drawing, plus an "Open full size" link. Pair with `<iframe loading="lazy">` inside a `<details>` for click-to-load embeds (e.g. in Canvas). |
| `labels=S,A,B,T` | Vertex labels in order; `labels=alpha` gives A, B, C, … |

## The page

- **Badges** computed from the graph itself: directed/undirected, weighted,
  connected / number of components, acyclic (tree, forest, DAG), bipartite,
  strongly connected (digraphs), self-loops.
- **Drawing**: force-directed layout (same algorithm family as the KS Dojo),
  deterministic per URL; vertices are draggable; reciprocal arcs curve apart;
  weight labels sit on the edges.
- **Builder**: edit the edge list, N, and directedness on the page; **Draw**
  updates the picture and the URL; **Copy link** hands you the share link.
- **Examples** on the page cover each graph family in the Q6/Q7 definitions.

Everything is one dependency-free `index.html`; GitHub Pages serves `main`.
