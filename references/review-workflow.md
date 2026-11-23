# Review Workflow — checking pages for mistakes and unverified claims

Lint is the compiler: it checks what a program can check (broken anchors, tables, citation timestamps, page length). A **review** is the colleague who reads for meaning: does the source say this, and does it say it this strongly? Run it after an ingest on what the ingest changed, or on request on a whole page.

The wiki's `AGENTS.md` owns the **policy**: which pages are reviewed, when, which findings the writer may fix alone, how far verification may go (local sources only, or the web too), and where the record lives. This workflow owns the **process**.

## Roles

- **Writer**: the agent that wrote or maintains the page (usually the main session). It sets the scope, answers every finding, makes the edits and does the bookkeeping.
- **Reviewer**: a fresh agent with **no conversation context** and **no write access**. It sees the page, the diff and the sources, and returns findings.

The reviewer's independence is the point. A writer rereading its own page reads what it meant, not what it wrote: a claim that widened while being compressed, or a quote that lost its attribution in an edit, looks right to the agent who made the change. So do not hand the reviewer your reasoning for why the claims are right. Hand it the claims and the sources.

## 1 · Scope (writer)

- **Never reviewed** (no `reviewed:` in frontmatter): the whole page.
- **Reviewed before**: the diff since the commit the last review read, `git diff <reviewed-commit>..HEAD -- <page>`. Review the changed lines in their context; unchanged text is out of scope unless a change contradicts it.
- **After an ingest**: commit the ingest first, then one reviewer call covering every reviewable page the ingest changed. The review reads **committed** text, so the commit it read can be recorded.

## 2 · Brief the reviewer (writer)

Give it: the page paths; the scope (whole page, or a commit range per page); where the sources are (the page's `raw:` frontmatter, the source pages it cites); and the path of the schema file. Nothing else.

## 3 · Review (reviewer)

Read the schema file's review policy first. Then, for each claim in scope, ask the questions below. **Open the source at the cited location** (the transcript cue, the PDF page, the section) rather than judging from memory: a citation that exists is not a citation that supports.

| # | Failure | What to check |
|---|---|---|
| 1 | **Stronger than the source** | Did a hedge drop, did "some" become "all", did one checked case become a general rule? |
| 2 | **Attribution lost or wrong** | Is a paper's claim stated as fact? Is the lecture, a paper and the wiki's own reading kept apart? |
| 3 | **Unsourced and unlabelled** | A claim with no citation and no label saying it is the wiki's reading or general knowledge. |
| 4 | **Labelled as unverified** | "general knowledge", "not ingested", "abstract only", "unchecked", "the wiki's reading": can it be checked now, within the policy's verification limits? |
| 5 | **Citation doesn't support it** | The cited location says something else, or less. |
| 6 | **Absence claimed too early** | "never", "not covered", "still unnamed" about a series that is still being read. |
| 7 | **A source's error repeated as fact** | A lecture slip or a slide error stated on the page as true. |
| 8 | **Conflicts with another page** | The page disagrees with a page it links to, or that links to it. |
| 9 | **Arithmetic and worked examples** | Recompute every number. |

**Verify in this order:** local sources first (`raw/` transcripts and PDFs, the wiki's source pages); the web only where the policy allows, and then say which URL and what it said. If a claim cannot be checked, say so and say why; do not guess a verdict.

**Return** one row per finding:

| Field | Content |
|---|---|
| id | R1, R2, … |
| where | `page:line` |
| claim | the sentence, quoted |
| verdict | ⚠ stronger than the source · ❌ wrong · ❓ unsourced or unchecked · 🔁 conflicts with `[[page]]` |
| severity | **blocking**: a reader would learn something wrong · **fix**: the meaning is right but scope, credit or citation is off · **nit**: wording only |
| evidence | source, location, and what it actually says |
| suggested fix | one line |

Then: how many claims were checked and found fine, and which claims could not be checked, with the reason. Style is a nit unless it changes meaning.

## 4 · Respond (writer)

Every finding gets exactly one answer: **fixed**, **declined** (with the reason), or **raised with the user**. Which kinds the writer settles alone is the policy's call.

- **Check the reviewer's evidence before acting on it.** A reviewer can be wrong. If the source does not say what the finding claims, decline it and give the reason.
- Fixes follow the wiki's usual rules: a source's error goes to whatever audit-trail note the schema names, never onto a page the reader reviews from.
- A fix can introduce the same failures. Reread each changed sentence against its source.

## 5 · Record (writer)

- Frontmatter: `reviewed: YYYY-MM-DD` and `reviewed-commit: <sha>`, the commit the reviewer read.
- The findings table with the answers, where the schema says the record goes.
- A log entry, action `review`.
- Lint, then commit (and push, if the wiki's schema says to).

## What to report to the user

Counts by verdict and severity; what was fixed; the raised items, each phrased as a question; what could not be checked. Keep the list of fixes short; the record holds the detail.
