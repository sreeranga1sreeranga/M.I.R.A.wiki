# 🔄 Supported Formats Matrix & Power Tools

M.I.R.A. dynamically detects the active file type and populates the radial segments with appropriate conversion targets or contextual utility tools.

---

## 📂 Single File Conversion Matrix

| Category | Source Extensions | Convert Targets (Default Mode) | Power Tools (`Spacebar` Mode) |
| :--- | :--- | :--- | :--- |
| **Spreadsheets** | `.xlsx`, `.xls`, `.csv`, `.tsv` | `JSON`, `CSV`, `XLSX`, `HTML`, `PDF`, `TXT` | `SORT A-Z`, `DEDUPE`, `SUMMARY`, `COPY TXT` |
| **Documents & Web** | `.docx`, `.doc`, `.rtf`, `.txt`, `.md`, `.html`, `.htm`, `.mhtml` | `PDF`, `DOCX`, `TXT`, `HTML`, `RTF` | `SUMMARY`, `UPPERCASE`, `CLEAN TXT`, `COPY TXT` |
| **Presentations** | `.pptx`, `.ppt` | `PDF`, `PNG`, `TXT`, `HTML` | `EXTRACT TXT`, `SLIDE 1 PNG`, `COPY TXT` |
| **PDF Documents** | `.pdf` | `DOCX`, `TXT`, `HTML`, `JPG`, `PNG` | `SPLIT PAGES`, `SUMMARY`, `ALL PAGES PNG`, `COPY TXT` |
| **Structured Data** | `.json` | `CSV`, `XLSX`, `HTML`, `PDF`, `TXT` | `SUMMARY`, `BEAUTIFY`, `MINIFY`, `COPY TXT` |
| **Raster Images** | `.png`, `.jpg`, `.jpeg`, `.webp`, `.heic`, `.tiff`, `.bmp` | `PNG`, `JPG`, `WEBP`, `HEIC`, `TIFF`, `BMP`, `PDF` | `ADD BG`, `COMPRESS`, `GRAYSCALE`, `STRIP EXIF` |

---

## 🛠️ Power Tools Breakdown

* **`ADD BG` (Studio Frame)**: Opens a glossy framing studio with interactive padding and border-radius sliders, rendering gradient cards around screenshots.
* **`SORT A-Z`**: Sorts spreadsheet records alphabetically by first column without modifying headers.
* **`DEDUPE`**: Removes duplicate rows while preserving column sequence.
* **`SUMMARY`**: Computes record counts, word counts, character statistics, and preview snippets.
* **`BEAUTIFY` / `MINIFY`**: Formats JSON with 2-space indentation or compacts it into a single line.
* **`SPLIT PAGES`**: Bursts multi-page PDF documents into individual page PDFs.
* **`COMPRESS`**: Reduces image file size by applying 50% explicit JPEG compression.
* **`COPY TXT`**: Extracts document/table text straight into system clipboard without writing a file.

---

## 📦 Multi-File Batch Operations

When you select multiple files simultaneously in Finder or Explorer, M.I.R.A. switches to **Batch Mode**:

| Selection Type | Available Radial Actions | Result |
| :--- | :--- | :--- |
| **Multiple PDFs** | `MERGE PDFS`, `BATCH TXT`, `BATCH PNG`, `ZIP ARCHIVE` | Combines all PDFs into `Merged_<timestamp>.pdf` or batch converts each page. |
| **Multiple Images** | `COMBINE PDF`, `BATCH PNG`, `BATCH JPG`, `BATCH WEBP`, `STRIP EXIF`, `ZIP ARCHIVE` | Merges images into a single presentation PDF or batch converts formats. |
| **Mixed / Other Files** | `ZIP ARCHIVE`, `BATCH PDF`, `BATCH TXT` | Compresses all items into a single `.zip` archive or batch converts text documents. |
