<p align="center">
  <img src="docs/icon.png" alt="Beowulf Interactive" width="88" />
</p>

# ai-edge-gallery-export-pdf

On-device PDF export Agent Skill for Google AI Edge Gallery on Android. Converts a single reply or an entire conversation into a formatted PDF locally with zero external servers or CDN dependencies.

Built by **[Beowulf Interactive](https://beowulfinteractive.co.uk)** (UK Indie Game Studio).

## Repository layout

```text
├── .gitignore
├── LICENSE
├── README.md
├── docs/
│   ├── icon.png
│   └── social-preview.png
└── export-pdf/
    ├── SKILL.md
    ├── assets/
    │   └── index.html
    └── scripts/
        └── index.html
```

- `export-pdf/scripts/index.html` runs in the background JS worker to receive the tool payload and pass it via query string.
- `export-pdf/assets/index.html` renders inside the visible chat WebView card. Both HTML files are identical.

## Installation (Android)

### Option A: Load directly from URL (Fastest)
1. Open **AI Edge Gallery > Agent Skills > Skills > (+) > Load skill from URL**.
2. Paste this URL and confirm:
   ```text
   https://TheRealBeowulf.github.io/ai-edge-gallery-export-pdf/export-pdf
   ```
3. Toggle `export-pdf` on in the **Skills** chip before sending an export prompt.

### Option B: Import local zip

1. Download `export-pdf-v1.0.0.zip` from the [Releases](../../releases) tab and extract it on your phone (for example into `/sdcard/Download/export-pdf/`).
2. Open **AI Edge Gallery > Agent Skills > Skills > (+) > Import local skill**.
3. Select the `export-pdf` folder (the directory directly containing `SKILL.md`).
4. Toggle `export-pdf` on in the **Skills** chip before sending an export prompt.

If you change anything inside `export-pdf/`, delete the skill in the app and re-import it—Edge Gallery caches an internal copy on import.

## Usage

### Scope
- **Single reply:** `"Export your last response as a PDF."` or `"Run export-pdf on this text: ..."`
- **Full chat:** `"Export our entire chat transcript as a PDF."`
- **Tables & code:** Markdown tables (`| col | col |`) and fenced code blocks render cleanly in the preview.
- **Images:** Inline base64 image data URIs (`data:image/...`) render inside the preview card.

### Export modes
By default (`mode: "both"`), the card displays two actions:

- **Print / Save as PDF** (`mode: "print"`): Opens Android's native print spooler. Choose **Save as PDF** at the top. Best option for tables, code blocks, styling, and embedded images.
- **Download .PDF File** (`mode: "download"`): Builds a multi-page PDF 1.4 file directly in JavaScript and saves it to Downloads. Works offline for plain-text exports; if a specific Android OEM WebView restricts `blob:` downloads inside an embedded frame, use the Print button next to it.

## Notes & troubleshooting

- **"No relevant skills found" on regular messages:** Agent Skills mode routes every prompt against enabled skills. Keep `export-pdf` toggled off during normal chatting and enable it only when exporting.
- **Model selection:** Smaller models (such as Gemma-4-E2B) can struggle with tool routing; **Gemma-4-E4B-it** works much more reliably, or you can prefix your prompt with `Run export-pdf on...`.

## License

MIT — © 2026 [Beowulf Interactive](https://beowulfinteractive.co.uk)
