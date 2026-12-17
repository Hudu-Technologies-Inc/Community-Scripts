# Hudu Files Migration

Migrate files from a Windows folder, drive, or network share into Hudu. The tool recreates your source folder structure in a Company KB or Central KB, converts supported documents into articles, and attaches the originals when upload succeeds.


## What it does

- Recreates the selected drive or folder and its subfolders in Hudu.
- Converts supported documents and spreadsheets into KB articles. PDFs can be converted as formatted text and images, rendered pages, or plain text.
- Adds an optional **Source file** callout at the top of each article. Expand **File Information** at the bottom to see the original path, file details, and checksum when available.
- Uses LibreOffice to attach a generated PDF alongside the original for supported documents. You can build the article from the original document or the generated PDF.
- Offers **One PDF page per spreadsheet sheet** for Excel exports. Visio `.vsd` and `.vsdx` files can also be exported to PDF.
- Sends standalone images to a company’s Photos library, either alongside KB articles or as Photos-only.
- Supports filename filters, extension rules, repeat migrations, and safe stop.

## Requirements

- 64-bit Windows 11 or newer, or Windows Server 2019 or newer with Desktop Experience.
- A Hudu HTTPS URL and an API key with access to the destination.
- Read access to the source files and folders under the Windows account running the tool.
- A writable folder for the EXE and its working files. The launcher checks prerequisites and may prompt for administrator approval to install them.

## Run your first migration

1. Download the ZIP, extract it to a writable folder, and launch the EXE.
2. Enter your Hudu URL and API key on **Configure**, then click **Test key and load companies**.
3. Start with a small folder and a test company. Select **Company KB** for that company or **Central KB** for shared documentation. Use **Drive**, **Folder**, or enter a network path such as `\\server\share\Documentation`.
4. Choose a **PDF conversion** mode. **Formatted text + images** is a good starting point for readable, selectable content. Choose **Rasterized** when page layout matters most or **Plain text** for searchable text.
5. If you want a PDF copy of supported Office files, turn on **Export native documents to PDF**. Leave **Article conversion source** on **native** to build articles from the original documents, or choose **pdf** to build them from the exported copies.
6. Open **Summary** and review the source, destination, filters, and extension rules. Click **Start migration**, then follow the progress on **Run**.
7. After the pilot, open a few articles in Hudu. Verify the folder placement, open the attachments, and expand **File Information**. Check the run results before migrating a larger source.

## Limits and reruns

- **Uploads above 100 MB** are skipped by default, with file details recorded in Hudu. Enable **Allow files above 100 MB** only on a self-hosted instance configured to accept larger uploads.
- **Conversion depends on the source file.** Scanned or complex PDFs may fall back to rendered pages. Damaged or unsupported documents can produce a file-information article with the original attachment. Rendered PDF previews include up to 100 pages.
- **One PDF page per spreadsheet sheet** includes hidden sheets and ignores workbook print ranges. Use standard export when those print settings matter.
- **Hudu Photos requires a company destination.** Photos-only sends standalone images to Photos without creating KB articles for them. Other files still migrate to the KB.
- **For repeat runs**, use **Update matching articles** with **filehash** to skip rewriting unchanged content. Turn updates off to preserve existing articles and attachments. Use **none** only when you intend to rebuild matching articles, since it can replace manual edits.

## Troubleshooting

| If this happens | What to check |
|---|---|
| The connection check fails | Confirm the HTTPS URL, API key, destination access, and network connectivity from the machine running the tool. |
| A network source cannot be opened | Open the same path in File Explorer under the same Windows account. Try the full UNC path if the drive letter is unavailable. |
| An attachment is skipped or rejected | Check the file size, the GUI upload setting, and the actual limit on the destination instance. |
| An article shows a conversion warning | Open the original or generated PDF from the article. Review the item’s warning in `endresults.json` for the conversion outcome. |
| You need to stop a migration | Use **Stop migration**. The worker finishes the current operation where possible and saves its progress. |
| The app fails to start | Read the startup message and open the report or log path it provides. Follow any prerequisite or restart instructions before retrying. |

Click **Open run folder** to find `endresults.json` for the summary and per-item outcomes, `errors.json` when errors or a safe stop were recorded, `migration.log` for progress and API activity, and `results.jsonl` for checkpoints.