---
name: export-pdf
description: Exports a single response, full chat transcript, or structured content (including tables and base64/data-URI images) to a formatted PDF on Android via Print-to-PDF or direct file download. Use when the user asks to export, save, print, or download a reply or conversation as a PDF.
---

# Export to PDF

When the user asks to export, save, print, or download content or the conversation as a PDF:

1. Pick the `scope`:
   - `"single"`: Only the latest response or specified text.
   - `"transcript"`: The full conversation in chronological order.
2. Pick the `mode` (default to `"both"` so both actions appear in the card):
   - `"print"`: Open the Android print/save-as-PDF sheet right away.
   - `"download"`: Build and download a `.pdf` file directly.
   - `"both"`: Show the preview card with buttons for both options.
3. Call `run_js` (leave `script name` unset so it defaults to `index.html`) with `data` set to a JSON string matching this shape:
   - `title` (string): Document heading (for example `"Chat Export"`).
   - `scope` (string): `"single"` or `"transcript"`.
   - `mode` (string): `"print"`, `"download"`, or `"both"`.
   - `messages` (array): Ordered entries, each with:
     - `role` (string): `"User"` or `"Assistant"`.
     - `content` (string): Markdown or plain text, including Markdown tables (`| col | col |`).
     - `images` (optional array of strings): Base64 image data URIs (`data:image/...;base64,...`) from that turn.
