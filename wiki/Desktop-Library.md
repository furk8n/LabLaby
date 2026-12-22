# Desktop App: Library

## How PDFs get in

- **Downloads are caught automatically.** When you download a PDF in Chrome, the extension tells the desktop app which paper it belongs to. Downloads from other browsers are caught by watching your *Downloads* folder.
- Only academic PDFs are moved. The app decides using the source site, the DOI and typical sections such as *Abstract*, *Keywords* and *References*. Other PDFs stay where they are; you can still add them by hand.
- **Drag and drop** a PDF onto the window, or **drop it into the LabLaby folder** in File Explorer.
- The app reads the title and DOI from the PDF, fetches the full reference from Crossref and names the file accordingly.

## The LabLaby folder

```
Desktop\LabLaby\
├── Thesis\
│   ├── Okuyacaklarım\      ← to read
│   └── Okuduklarım\        ← read
├── Positive psychology\
│   └── …
└── Etiketsiz\              ← untagged
```

- **Tags are folders.** Creating a folder in File Explorer creates a tag; moving a file to another folder changes its tag and status.
- A paper with several tags lives in the folder of its first tag. The other tag folders get a shortcut to it.

## File names

- Default format: **`Author (Year) - Title.pdf`**, for example `Belen ve Tanrıkulu (2023) - Kardeş Zorbalığı ve Akran Zorbalığı.pdf`. Three or more authors become `Belen vd.` Settings also offer a title-only format.
- Each word starts with a capital letter. Small words (*and, of, ve, ile*) stay lowercase, acronyms (*SEM, PDR, COVID-19*) stay uppercase, and Turkish *İ/ı* is handled correctly.
- Leftover web encodings such as `%20` are decoded.
- **Rename names…** (*Adları düzenle*) previews new names for all files before applying them.
- A name you type yourself is locked and never changed again. Renaming a file in File Explorer also locks it.

## Scan folder

Click **⟳ Scan folder** (*Klasörü tara*) above the library, or press **F5**. The app also watches the folder by itself; the button makes it check immediately and shows a summary of what changed:

| You did this in File Explorer | LabLaby does this |
|---|---|
| Dropped a new PDF into the folder | Adds it, reads its title and DOI, and names it |
| Moved a file to another tag or status folder | Updates its tag and status |
| Renamed a file | Recognizes it by its content, so no duplicate is created and highlights are kept |
| Deleted a file | Removes the entry. If it had highlights, notes or an AI summary, the entry is kept and marked **PDF missing** (*PDF yok*) |
| Restored a file from the Recycle Bin | Brings the entry back with its highlights and notes |

If the LabLaby folder cannot be found, for example because a disk is unplugged or a cloud folder is not available yet, nothing is treated as deleted.

## Deleting

**Delete** (*Sil*) on a card, or select several papers and delete them together. You are asked to confirm first. The PDF goes to the **Recycle Bin**, and its tag shortcuts and any empty folders are removed. Restoring the file from the Recycle Bin brings the paper back.

## Finding things

- **Search** box: titles, authors, notes and highlights. Click a result to jump straight to that highlight.
- **Full-text search** inside every PDF, with page and sentence.
- **Filters**: *All*, *To read*, *Read*, *PDF not downloaded* (*PDF'i inmemiş*), your tags, and the colored tags from the extension.
- **Possible duplicates** (*Olası kopyalar*): papers with the same DOI or title can be merged. The same PDF downloaded twice is not added again.
- **Reading progress and weekly goal**: each card shows how far you have read; the sidebar shows your reading time and finished papers this week.

## DOIs and references

The DOI is taken only from the PDF's metadata and its first pages; the reference list at the end is never used. Before the reference is applied, the title on Crossref is compared with the PDF, so a paper is never named after another paper. You can refresh a paper's reference at any time from its menu: **Refresh reference (Crossref)** (*Künyeyi yeniden al*).
