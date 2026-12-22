# Troubleshooting and FAQ

### "Windows protected your PC" when installing
The app is not code-signed yet. Click **More info → Run anyway**.

### "Check for updates" says it cannot find `latest.yml`
A new release has just been published and its files are still being built, which takes about 5–10 minutes. Try again a little later.

### The update downloaded but did not install
Click **Restart and install** (*Yeniden başlat ve kur*) in the corner notice or in Settings. If that does not work, quit from the tray icon (**Quit**) and start LabLaby again.

### Windows search or the Start menu still shows "PaperLab"
LabLaby was called *PaperLab Desktop* before version 0.8. Since 0.8.8, old shortcuts are replaced automatically when the app starts. Windows search may show the old name for a while; restarting the computer refreshes it. If you pinned the app to the taskbar, unpin it and pin it again.

### The reader feels slow
Update to the latest version first; 0.8.4–0.8.5 made the reader much faster. If it is still slow, press **Ctrl+Shift+P** in the reader, scroll, zoom and select a bit, click **Copy** and send the text with **✉ Feedback**.

### A paper got the wrong DOI or the wrong name
Since 0.8.6, DOIs are checked against the PDF's title, and existing papers were rechecked once in the background. You can also **refresh the reference** from a paper's menu, or type a name yourself; names you type are never changed.

### A card says "PDF missing" (*PDF yok*)
- **"PDF missing · not found in folder":** the file was deleted or moved outside the LabLaby folder. Your highlights and notes are kept. Put the file back into the LabLaby folder and click **⟳ Scan folder**, or delete the entry.
- **"PDF missing · from Scholar":** the paper is in your extension reading list, but you have not downloaded its PDF yet.

### A PDF I downloaded was not moved into LabLaby
Only academic PDFs are moved automatically. Drag the file onto the LabLaby window, or drop it into the LabLaby folder and press **F5**. **Recent downloads** (*Son indirmeler*) in the sidebar shows why each file was or was not moved.

### Where is my data?

| What | Where |
|---|---|
| PDFs | `Desktop\LabLaby\…`, or the folder you chose |
| Library (entries, highlights, notes) | `%APPDATA%\PaperLab Desktop\library.json` |
| Settings | `%APPDATA%\PaperLab Desktop\settings.json` |
| Full-text index | `%APPDATA%\PaperLab Desktop\fulltext\` (rebuilt if deleted) |
| OCR results | `%APPDATA%\PaperLab Desktop\ocr\` |
| Extension data | In Chrome's own storage |

The data folder keeps its old name so that nothing was lost when the app was renamed.

### How do I send feedback?
Use **✉ Feedback** in the desktop app (sidebar, **Settings → About**, or the tray menu) or in the extension's reading list. An email draft opens with your version details. You can also open a [GitHub issue](https://github.com/furk8n/LabLaby/issues).
