# Trim Workflow — when a page outgrows its budget

Use this when a page has grown past the length the wiki's schema allows. Triggers: "this page is too long", "trim X", "easier to reread the source than this page", or a non-empty *Pages over their length budget* section in the lint report.

The wiki's `AGENTS.md` owns the **budgets and page shapes** (this workflow reads them there; it does not define them). What this workflow owns is the **process**.

## When it runs

- **On request** — "trim X", "this page is too long".
- **Periodically** — after a series closes, or when `lint_wiki.py`'s *Pages over their length budget* section lists a page above the schema's trim trigger.
- **Never mid-series without asking.** A page still accumulating parts carries provisional "not yet" entries that a later part may pay off; cutting them deletes the deferral. Ask first.

## The process

### 1 · Measure with lint, not `wc`

Run the wiki's lint and read its *length budget* section. It applies the wiki's thresholds and skips the sections the schema says don't count (link lists such as `## Related` and `## Sources`), so its number is the one the budget means.

### 2 · Grep inbound anchors before renaming or moving a heading

```bash
grep -rn '<slug>#' wiki/
```

Every `[[slug#Heading]]` into the page breaks silently when the heading changes. Overview pages, maps and sibling pages are the usual culprits. Also search for prose that cites a heading by name (`§"Heading"`), which no lint checks. Keep headings that other pages cite byte-identical, or repoint every link in the same commit. Lint's *Broken heading anchors* check confirms.

### 3 · Trim a concept page: move, don't delete

It is the page the reader reviews from. **Move, don't delete.** A deletion-only trim loses summaries that exist nowhere else in the wiki, and git history keeps the old text where no reader reviews from it. Decide per section:

| The section is… | Do |
|---|---|
| already covered on another page | shrink it to a one-line pointer, `[[page#Heading]]` |
| unique, and belongs here | compress it in place |
| unique, and big enough to stand alone | move it to a new sibling concept page and leave a one-line pointer |

The trimmed page becomes a **hub**. Propose the table and let the user choose the target length before cutting. A new sibling page must still meet the wiki's bar for a page of its own (typically 2+ sources, or central to the topic). Before moving a section, run step 2's grep — and also search for prose references to the heading by name (`§"Heading"`), which no lint checks; keep headings that other pages cite byte-identical. *(First used on a 3,468-word framework page: two sections became sibling pages, persistence and streaming detail shrank to pointers at pages that already owned it, and the hub landed at ~1,700 words with nothing lost.)*

**After cutting, check that the answers are still there.** Lint proves an anchor still exists, not that the answer is still under it. For each review question (on a map, or anywhere else) that links into the trimmed page, read the question against the new text; if a cut took its answer, restore the answer, as a plain statement. Also grep for prose elsewhere that describes what you removed by name (`the page's "…" caveat`), and reread every sentence you shortened that makes a claim: compression is where a claim quietly widens its scope or loses its attribution.

The audit layer is still cut, not moved to a sibling: the long notation paragraph (→ threads note), printed tallies, a `## Sources` bullet that re-narrates the source, slide embeds duplicated from the map. Reordering *is* allowed on a concept page (it is forbidden on a source page, where errata are the record).

### 4 · Re-compress a source page

A source page over its budget is brought back to the shape the schema defines for it. What is not teaching (errata, predictions and their scores, notation tables, running tallies, capture notes) moves to the audit-trail note the schema names, so the record survives; the page keeps only what a reader reviews from, with pointers into the concept pages.

### 5 · Bookkeep, lint, commit

Index (pass the **existing** title verbatim — an "added" line means a duplicate), log, hot.md rewrite, lint (anchors, tables, budgets), commit with the before/after word counts, push.

## What to report to the user

Before/after word counts per page; which sections moved to which pages and which became pointers; anything compressed away rather than moved; anything you chose not to cut and why. Ask them to read one trimmed page before trimming the next batch.
