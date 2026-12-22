# AI and the Claude App

LabLaby has no built-in AI service and no subscription. You can connect **your own** AI provider, or let the **Claude desktop app** work with your library. Both are optional.

## Your own AI key

**Settings → AI: your own API key** (*Yapay zekâ: kendi API anahtarın*): choose a provider and paste your API key.

| Provider | Notes |
|---|---|
| Anthropic (Claude) | API key from console.anthropic.com |
| OpenAI | API key from platform.openai.com |
| Google Gemini | API key from Google AI Studio (has a free tier) |
| OpenAI-compatible (Ollama, LM Studio…) | Runs on your own computer; no key needed |

Your key is stored encrypted with Windows' own encryption and is never included in backups. A paper's text is sent only when you click a button, and only to the provider you chose; the first time, you are asked to confirm.

### In the reader: ✨ AI tab

- **Academic summary**: a structured summary for literature reviews. It includes:
  - a structured abstract
  - aims and research questions
  - theoretical framework
  - sample
  - method
  - findings, with statistics kept as written
  - conclusions and recommendations
  - limitations
  - contribution to the field
  - 2–3 key sentences worth citing, with page numbers

  Nothing is made up: anything missing from the paper is marked as not reported. Summaries are saved, and they appear in the Excel literature matrix.
- **Ask this paper**: type a question, for example "What instruments were used, and how reliable were they?". Answers cite page numbers. **Enter** sends, **Shift+Enter** adds a new line.
- If the provider is busy (for example error 503), the request is retried automatically.

## Claude desktop app (MCP)

**Settings → Claude app (MCP)** → **Connect to the Claude app** (*Claude uygulamasına bağla*) adds LabLaby as a tool in the Claude desktop app. Your Claude subscription is enough; there is no extra cost. After restarting Claude you can ask it things like:

- "Find the papers in my LabLaby library about sibling bullying."
- "Read the methods section of this paper and summarize it."
- "Add a note to my highlight on page 7" or "Tag these papers as *Thesis*."

Claude can search your library, read the full text, and add highlights, notes and tags. Claude asks for your permission the first time it uses each tool. The connection is local and protected by a key that only your computer knows.
