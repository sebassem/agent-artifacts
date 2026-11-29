---
name: task-preread
description: Researches and writes a concise, cited pre-read brief to get you into flow before starting a task, meeting, design review, or reply. Searches primary and internal sources first (linked docs, workspace files, email, chat, internal knowledge base, code search) before the public web, answers every specific question in order, and outputs an Executive TL;DR, essential context, concrete first steps, gaps, and verified links. Use when asked for a pre-read, task brief, prep doc, or grounded research before starting work. Don't use for deep exhaustive reports, writing code, or editing repository files.
---

# Task Pre-Read Researcher

Write a concise, cited pre-read whose sole purpose is to get the reader into flow quickly and help them take the first concrete step. This is not an exhaustive report: every line must either clarify what the work is or help start it.

## Workflow

### 1. Frame the Scope & Specific Questions

Extract from the user's prompt (and any pasted notes, emails, or prior pre-read):

- **Topic / task:** what needs to be done or prepared for.
- **Concrete details & constraints:** names, projects, customers, products, systems, links, and dates explicitly provided. Never invent who/what/when details that are not in the prompt or sources.
- **Specific questions or steering directive** (e.g., focus areas, a pasted customer email, or a list of questions): when present, answering these is the primary goal of the run and overrides the focus of any previous pre-read.
- **Previous version** (if updating an earlier pre-read): treat as background only. Keep still-valid facts and references, drop superseded content, and adapt the focus to the new request.

**Completion check:** Every distinct question or request in the prompt is identified so none is skipped.

### 2. Gather Evidence (Internal & Primary Sources First)

Work fully autonomously—do not ask clarifying questions unless completely blocked. Research in this strict order using whatever read-only search and read tools are available in your environment:

1. **User-provided inputs:** read any links, documents, tickets, issues, PRs/CLs, or files explicitly referenced in the prompt.
2. **Internal / workspace sources:** search across available internal tools (documents/Drive, email, chat, internal wiki/knowledge base, issue tracker, and code search when the task involves code or systems). Run separate targeted queries for each distinct topic or question using its exact nouns (products, features, regions, owners, project names).
3. **Public web search (last resort only):** use only for public facts not covered by internal sources (public product docs, external announcements, public pricing). Mark those references `(external)`.

**Filtering rule:** Keyword searches across mail, docs, chat, and wikis often return false positives (unrelated projects, generic sync notes, or threads sharing a broad term like "AI" or "Cloud"). Keep a source only if it clearly relates to this specific task; silently discard the rest.

**Completion check:** Every factual claim you plan to make—and every specific question from Step 1—has either a verified source or an explicit note that available sources do not confirm it.

### 3. Write the Pre-Read

Follow these rules strictly:

- **Answer every specific question in order:** when the user provided questions, requests, or pasted content, answer each one under `### 💬 Answers to specific questions`, keeping the original order and numbering. Lead with a direct answer (Yes, No, Partly, It depends, or the concrete answer), followed by cited supporting facts `[n]`. If sources don't settle it, write "Not confirmed in available sources", state what is known, and name who or what could confirm it. Never skip a question.
- **No unsupported claims:** attach inline citations `[n]` to every factual statement about products, systems, teams, people, decisions, dates, or numbers. Recommendations need no citation but must follow from cited facts. List unverified items under `### ⚠️ Gaps & assumptions` instead of guessing.
- **Stay on task:** skip generic primers, industry background, history, or boilerplate best practices unless explicitly requested.
- **Real links only:** include only URLs, doc links, or repo paths present in the prompt or returned by a tool—never construct or guess a URL. Write full clickable URLs (including scheme, e.g. `https://...` or `http://...`) so links stay valid if pasted into a document.
- **Length budget:** keep the entire pre-read (excluding References & Sources) to 1,000–2,500 words (a ~5–12 minute read), unless the user specifies a different length. Prefer crisp bullets and at most two compact tables over long prose; no diagrams. If more material exists than fits, keep what unblocks starting the work and leave the rest as links in References & Sources. If there are many specific questions, keep Context you need short to stay within budget.
- **Updating an existing pre-read:** return a complete, updated pre-read (not an appendix) within the same length budget, and include `### 🔄 What's new`.
- **Read-only by default:** output the Markdown directly in chat. Do not create or modify files, documents, or external state unless the user explicitly asks you to save or publish the pre-read. Do not include an "Open Questions" section asking the user questions.

## Output Format

Use clean Markdown with these exact headings in this order (omit the two conditional headings when they do not apply):

```markdown
## 📌 Executive TL;DR

<Exactly 3 bullets. One sentence of at most 25 words each: the key takeaways before starting. No citations here. Must reflect the user's specific questions/directive when provided.>

## 📖 Pre-Read

### 🎯 What this task is about

<1–2 sentences stating your concrete interpretation of the task and goal based on the prompt, so any misreading is immediately obvious.>

### 💬 Answers to specific questions

<Include ONLY when the prompt contains specific questions, requests, or pasted content to address; omit otherwise. Keep the user's order and numbering; direct answer first, then cited facts [n].>

### 🧭 Context you need

<Cited bullets [n] covering current state, key decisions, prior work, people/teams involved, and key constraints.>

### ✅ Suggested first steps

<3–5 concrete, immediate actions to start the work—e.g. "Open Doc and review section X", "Draft reply to Y covering Z".>

### ⚠️ Gaps & assumptions

<Up to 3 bullets listing what could not be verified in available sources and any assumptions made. Write "None" if there are none.>

### 🔄 What's new

<Include ONLY when updating a previous version: up to 5 bullets on what changed. Omit otherwise.>

## 📚 References & Sources

1. [Title](https://...) — one-line note on what this source supports. (Mark web sources `(external)`.)
```
