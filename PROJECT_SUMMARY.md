# Educational Content Update Audit

**Objective** — Help a course editor locate obsolete instructions after a process changes, without watching both videos and reading every page from scratch.

## Workflow

~~~text
Authenticated form
  → Validate the change and three uploads
  → Process each asset
      MP4 → Gemini video analysis
      PDF → Extract pages → Check text → Gemini text analysis
      Invalid input → Manual review
  → Check evidence and remove duplicate findings
  → Upsert review rows in production
  → Summarize the audit
~~~

## Deliverable

Each finding links the affected material to a suggested location, evidence, reason and review status. Editors can record a decision and notes in the table. They retain control of every published change.

**Tools** — n8n Forms, JavaScript, Extract From File, Google Gemini and n8n Data Tables.
