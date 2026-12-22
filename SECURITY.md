# Security Policy

## Access and credentials

Keep the form restricted to authenticated n8n users with execution permission. Restrict access to the results table and execution history. Set up Gemini in the n8n credential manager. Never paste an API key into a prompt, workflow file or screenshot.

## Data handling

Video uploads and extracted PDF text can reach Google Gemini, including during test runs. Obtain permission to process course materials and remove student information, private links and confidential examples. Use synthetic files for demonstrations.

The table contains filenames, links, instructions and quotes. Execution records may also retain binary uploads and model responses. Configure retention and deletion for both locations. Treat links, uploaded text and generated suggestions as untrusted. Verify evidence before editing a course.

## Before sharing

Inspect any new export for credentials, webhook identifiers, instance metadata, table references and pinned examples. Check screenshots for private URLs, user names and input data. Rotate exposed credentials immediately.

## Reporting

Contact the repository owner privately with a redacted description and reproduction steps. Keep sensitive materials out of public issues.
