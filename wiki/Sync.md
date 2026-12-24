# Sync

## Extension ↔ desktop app

| In the extension | In the desktop app | Direction |
|---|---|---|
| Read / To read | *Okuduklarım* / *Okuyacaklarım* folder | Both ways |
| Short note (40 characters) | Note | Both ways |
| Colored tags (Thesis, Exam…) | Colored chips, "My tags" filter | Both ways (create, rename, recolor or delete them on either side) |
| Quote notebook | Highlights in the PDF | Both ways |
| Deleting an entry | The tag and note are removed | Both ways |
| "PDF · 6 highlights" badge on Scholar | Whether the PDF is on your computer, and how many highlights it has | Desktop → extension |

Changes appear on the other side within seconds, and within a minute at most. If the same thing changed on both sides, the newer change wins.

Papers are matched by the extension's own key, then DOI, then Scholar ID, then title. A PDF downloaded from a publisher site therefore still lands on the right Scholar entry.

## Between your computers

- **Extension:** your reading list, tags and notes sync through Chrome sync (your Google account).
- **Desktop app, easiest way (0.10+): Settings → Google sync → Sign in with Google** (*Google ile senkron → Google ile giriş yap*) on each computer. Tags, notes, highlights, reading progress and AI summaries are stored in a hidden app folder in your own Google Drive. PDFs go to a visible **LabLaby** folder in your Drive; you can turn this off. Computers can be open at the same time. LabLaby can only access the files it created, not the rest of your Drive. **Sign out** stops syncing; **Delete cloud data** removes the copies.
- **Desktop app, alternative (cloud folder):** move the LabLaby folder into Google Drive, OneDrive or Dropbox (**Settings → Folders**) and turn on syncing between computers. Each computer writes its own file, so there are no conflicts, and highlights, notes and OCR results travel with the folder.
  While this is on, scanning never deletes entries, so a deletion on another computer has time to reach the cloud.

## Backup

- **Desktop:** **Settings → Backup** (*Yedek al*) creates one file containing your library, highlights and notes. **Restore backup…** (*Yedeği geri yükle*) reads it back.
- **Extension:** **Backup** (JSON) and **Restore** in the reading list's settings.
