# Chrome Extension

![Tag menu on a Scholar result](images/popover.png)

## On Google Scholar and other academic sites

Next to every result title the extension adds a small flask button:

- **Read** (*Okudum*) / **To read** (*Okuyacağım*): one click. Read papers get a green bar, papers to read a yellow one.
- **Tags**: colored tags such as *Thesis*, *Exam*, *Positive psychology*. A paper can have several.
- **Short note**: up to 40 characters; it appears right in the results.
- **Reminder**: "remind me to read this" with a date and time; Chrome shows a notification.
- **Hide what I've read** (*Okuduklarımı gizle*): a button at the bottom of the page to see only new papers.
- **Follow an author**: papers by followed authors stand out in the results.

If the [desktop app](Desktop-Library.md) is connected, results whose PDF is already on your computer show a badge such as **PDF · 6 highlights**. Clicking the title or the [PDF] link opens your local copy in the desktop app. **Ctrl+click** always opens the website. You can turn this off in the extension's settings.

**Supported sites:** Google Scholar, DergiPark, ERIC, PubMed, YÖK National Thesis Center, YÖK Akademik and ProQuest.
**Publisher article pages** (any site that has `citation_title` metadata): optional. Turn it on in the extension's settings; Chrome asks for permission once.

## Reading list

Click the LabLaby icon in the toolbar, or open the full page from it.

![Reading list](images/reading-list.png)

- Search, filter by status or tag, sort.
- Edit status, tags and notes; delete entries.
- **Backup** (JSON) and **restore**, **CSV export**, import.
- Your reading list, tags and notes sync through your Google account to every computer where you are signed in to Chrome (Chrome sync must be on).

## Quote notebook and references

![Quote notebook](images/quotes.png)

- Select text on any page, right-click → **LabLaby: save as quote** (*LabLaby: alıntı olarak kaydet*). The quote is saved with its page number, the paper's details and your comment.
- **Go to source** (*Kaynağa git*) takes you back to the exact place.
- Copy an **APA 7** reference (English or Turkish) or **BibTeX** with one click. Missing details are fetched from Crossref using the DOI or title.
- With the desktop app connected, quotes and PDF highlights match: a quote you save on the web becomes a highlight in the PDF, and your PDF highlights appear in the notebook.

Quotes are stored on the computer where you saved them (they are not part of Chrome sync).

## Feedback

In the reading list's **LabLaby** box: **✉ Send feedback** (*Geri bildirim gönder*). If the desktop app is running, it opens an email draft with the version details. Otherwise the issues page on GitHub opens.

## Permissions

What each permission is for is explained in the [privacy policy](../PRIVACY.md). In short, the extension runs only on the academic sites above, plus publisher pages if you allow them. Your data stays in your Chrome, and nothing is sent to the developer.
