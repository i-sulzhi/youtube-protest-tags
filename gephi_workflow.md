# Gephi workflow — between Section 11 and Section 12

The notebook delegates heavy graph visualisation and community detection
to **Gephi** rather than performing them in Python. This document describes
the manual round-trip required between Section 11 (which writes a bipartite
graph to GEXF) and Section 12 (which reads back a categorised graph).

The round-trip is intentional: it mirrors how the pipeline is run in
practice and isolates the modularity-based partition as an inspectable
artefact rather than burying it in a notebook cell.

---

## 1. Prerequisites

- **Gephi** ≥ 0.10 — <https://gephi.org/users/download/>
- The output of Section 11 of `YouTube_protest_tags_Portfolio.ipynb`,
  which is written to:

  ```
  outputs/1bi_selected.gexf
  ```

  (≈ 20 MB; 21,687 video nodes + 1,000 tag nodes + 190,795 edges on the
  shipped data.)

---

## 2. Steps in Gephi

### 2.1 Import the bipartite graph

1. **File → Open** → select `outputs/1bi_selected.gexf`.
2. In the import dialog: graph type **Undirected**, edges merge strategy
   **Sum** (preserves co-occurrence weights), keep self-loops **off**.
3. Confirm the *Data Laboratory* tab shows two node types — videos
   (`bipartite=0`, `type=video`) and tags (`bipartite=1`, `type=tag`).

### 2.2 Layout (optional, only for visual inspection)

The notebook does *not* depend on the Gephi layout — it only uses the
community labels added below. If you do want a readable visualisation,
follow the reviewer's recommendation:

- **Layout → Circular** (group by `type` to keep videos and tags on
  separate rings), then
- **Layout → Edge Bundling** to suppress the "hairball" appearance.

Force-directed layouts (Force Atlas 2, OpenOrd) are also available but
will produce the dense-cloud rendering the reviewer flagged. Use them
only for exploratory zoom-in, not for figures.

### 2.3 Community detection

1. **Statistics → Modularity** — run with:
   - **Randomize**: on
   - **Use weights**: on
   - **Resolution**: 1.0 (default)
2. Note the resulting modularity score and the number of communities.
3. Re-run a few times with different random seeds to see how stable the
   partition is — this is the qualitative version of the consensus
   clustering listed under Section 13.4 *Future work*.
4. In *Data Laboratory*, confirm that nodes now carry a
   `Modularity Class` column.

### 2.4 Export back to Python

1. **File → Export → Graph file…** → choose **GraphML (`.graphml`)**.
2. Save as:

   ```
   outputs/protest_related_videos_72_community.graphml
   ```

   (the filename can be anything; if you change it, update the
   `graph_file` line at the top of Section 12 — currently the path is
   built from `OUTPUTS_DIR` and that filename.)
3. In the export dialog, keep **all** node and edge attributes — Section
   12 reads `Modularity Class` and the temporal attributes (`year`,
   `month`, `time_index`, `published_date`) added during Section 8.

---

## 3. Optional: missing-videos file

Section 12 also expects a plain-text list of *YouTube* IDs that failed to
download from the API, used to cross-tabulate categorised videos against
data-collection artefacts. The format is one ID per line, e.g.:

```
abc123XYZ_-
def456GHI_-
...
```

Save as `outputs/errors.txt` (or override via the `OUTPUTS_DIR`
environment variable). If the file is absent, the relevant cells in
Section 12 print a warning and skip — they do not raise.

---

## 4. Returning to the notebook

With `outputs/protest_related_videos_72_community.graphml` (and optionally
`outputs/errors.txt`) in place, re-run **Section 12 only** of the notebook.
Cells that depend on `G` (the categorised graph) will now execute; cells
that also depend on `missing_file` will execute only if `errors.txt` is
present.

The Section 12 cells produce:

- a per-community video heatmap by year / month;
- the August 2020 cohort (Belarusian protest onset);
- a categorised GEXF (`outputs/categorized_protest_graph.gexf`) suitable
  for further inspection in Gephi;
- a comprehensive statistics DataFrame summarising community-level tag
  inventories.

---

## 5. Caveats

- **Modularity sensitivity.** The partition produced by step 2.3 is one
  plausible community assignment; it depends on the random seed, the
  resolution parameter, and Gephi's particular Louvain implementation.
  Findings derived from a single partition should be reported as such.
- **Reproducibility.** Because the round-trip is manual, exact
  reproducibility requires recording the Gephi version, the modularity
  random seed (Gephi does not expose this directly — re-running and
  noting the modularity score is the closest proxy), and the export
  options chosen above.
- **Bipartite handling.** Gephi's modularity treats the input as an
  ordinary undirected weighted graph; it does not perform bipartite-aware
  community detection. For a bipartite-aware alternative, see the
  *Future work* note in notebook Section 13.4.
