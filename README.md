# Educational Content Update Audit

Find outdated instructions across a lesson video, a short reel and a PDF handout after a process changes. This n8n workflow gives the course editor a review list with a quote and a suggested timestamp or page. The editor decides what to change.

**Example** — A course used to tell learners to email a report. Reports now go through a portal. An editor can check all three materials in one submission and focus on the places that still recommend email.

## Workflow screenshot

![Original Arabic workflow in the n8n editor](screenshot.jpg)

> **Note:** The screenshot shows the original Arabic workflow. The downloadable workflow is fully translated into English.

## How it works

1. An authenticated n8n form collects the change, three files and optional links to published copies. The workflow analyzes uploads. Links serve as references only.
2. A Code node checks the instructions, file names, sizes and signatures. A loop processes one asset at a time.
3. Gemini examines each video. For the PDF, n8n extracts text by page and checks completeness before sending page text to Gemini.
4. The workflow filters mentions of the new instruction and passing references. It checks each PDF quote against the cited page, validates timestamp format and removes duplicate findings within the asset.
5. The Data Table node matches rows by findingKey. A final summary reports the audit ID, materials processed, suggested edits and review count.

The form, node labels and result statuses are in English. Keep node names intact because expressions refer to them.

## Setup

Use an n8n installation with authenticated forms, Data Tables, PDF extraction and the Google Gemini nodes included in [workflow.json](workflow.json). You need permission to execute the workflow and access to a Gemini model that supports video and text.

1. Import **workflow.json** into a new workflow. Leave it unpublished during setup.
2. Create a Google Gemini credential in n8n and select it in both Gemini nodes. The export selects **models/gemini-3.1-flash-lite**. Check availability in your account before testing.
3. Create a Data Table named **13 Content Review** in the same n8n project. Add the following columns as **String** fields. The final two are for manual tracking.

| Purpose | Column names |
| --- | --- |
| Identity | findingKey, auditId, course |
| Change | oldInstruction, newInstruction |
| Material | asset, fileName, sourceUrl |
| Finding | location, evidence, reason, status |
| Editor notes | correctionState, reviewerNotes |

4. Open **Save Review Findings**, select your table and check the twelve mapped fields. Keep **Upsert** with findingKey as the match field. Leave the two editor fields unmapped. A new execution creates a new audit ID, so resubmitting the same files creates another audit.
5. Start the form trigger in test mode while signed in. Use synthetic materials first. Inspect the output of the table node and the final summary. The table write is simulated outside production. **Gemini calls can still transmit data and incur charges.**
6. After checking permissions and results, publish in your own instance if persistent writes are needed. Submit through the production form and confirm the rows in the table.

## Input limits

| Field | Requirement |
| --- | --- |
| Course | Required, up to 160 characters retained |
| Old and new instructions | Distinct text, minimum 8 and 5 characters respectively, up to 1,000 retained per field |
| Lesson and reel | One MP4 each, up to 8 MiB per file |
| Handout | One text PDF, up to 8 MiB, 25 pages and 60,000 extracted characters. Each page needs readable text. |
| Published links | Optional HTTP or HTTPS reference for each asset |

## Try a synthetic audit

Use **Report submission** as the course. Enter **Email the report to the instructor** as the old instruction and **Upload the report through the portal** as the replacement. Prepare three small files. The following illustrates expected behavior, not recorded model output.

| Material | Example content | Expected review result |
| --- | --- | --- |
| Lesson | Recommends email around 00:18 | Suggested edit near 00:18 |
| Reel | Only recommends the portal | No outdated instruction detected |
| Handout | Recommends email on page 2 | Suggested edit if the quote matches page 2 |

## Reading results

| Status | Editor action |
| --- | --- |
| Suggested update | Check the quote and context. Video times are approximate. |
| No match found | No matching recommendation was detected. Spot-check important materials. |
| Needs review | Review the reason, inspect the material or retry after fixing the input or service issue. |

The workflow examines up to eight proposed findings per asset and flags overflow for review. It does not edit or republish course materials. Scanned pages require separate text extraction. A valid timestamp format cannot confirm what was said at that time.

## Project files

- [Project summary](PROJECT_SUMMARY.md) includes the processing flow.
- [Security policy](SECURITY.md) covers uploads, credentials and execution logs.
- [.env.example](.env.example) lists setup references. Configure integrations in n8n.
- [MIT license](LICENSE)

## Validation

The original template was tested with synthetic materials. The sanitized export was checked locally for graph consistency and representative decision paths. A fresh import with live credentials and real course materials still needs verification.


