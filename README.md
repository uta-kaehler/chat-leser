# Chat-Leser

**A reader for AI chat data exports (Claude, ChatGPT, Microsoft Copilot, Perplexity): find one conversation among hundreds, read it by day, mark passages so you can find them again after the next export, document them in a way that keeps observation and interpretation apart, and keep them, with a consent header if you need one.**

Open it here: **[uta-kaehler.github.io/chat-leser](https://uta-kaehler.github.io/chat-leser/)** (best on a computer)

The interface is in German.

## Why

AI providers let you download your data, but the result is one large file in which every conversation is mixed with
every other. Long conversations that run for months start on different days, and there is no way to see which is which.
The Chat-Leser turns that file back into conversations.

## What it does

| | |
| --- | --- |
| Open | The export as it arrives (ZIP, also a ZIP inside a ZIP) or the unpacked JSON: Claude, ChatGPT, Perplexity, Claude Code session files (JSONL) and the Microsoft Copilot activity history (CSV, one row per message). Several files can be added; nothing is replaced, conversations that are already there are updated. If a Claude export first arrives as a manifest file, the reader lists its parts with their download addresses to copy (the links are single-use, so it does not open them itself) |
| List | All conversations with start date, last activity and number of messages, sorted by start, by last activity or by length; total number of messages |
| Search | In titles, first messages and the names of documents created in a conversation, or (Enter) across the full text of every message. Full-text results are listed as passages with a short excerpt; each one opens the conversation at that message, with what came before and after |
| Read | One conversation at a time, grouped by day, with the option to jump to a single day or choose a period. Each conversation lists the documents that were created in it (artifacts and files, read from the tool calls; titles only). Where an export names the author of each message, the name is shown |
| Keep | The chosen period as a Markdown file or copied to the clipboard, word for word, optionally with the reasoning trace where the export contains one |
| Save a scene | One passage with the messages around it as a Markdown file: source, position, consent header, and a SHA-256 checksum of the wording, so a later copy can be checked against it. The reasoning trace is never included |
| Bookmarks | Mark any message with a note in your own words and free connections. Bookmarks are grouped by *room*: at first one conversation per room; after a move, a newer conversation can be assigned to the same room. Each bookmark is anchored by conversation ID, message ID, time, a checksum of the wording, and position, and is found again after a new export in that order. If several messages fit equally well, you choose; nothing is guessed. A room can be searched by all fields. Bookmarks and rooms can be saved and read back as one JSON file |
| Index card | Select the exact sentence before bookmarking; only that excerpt goes on the card. The card keeps apart what is often mixed up: **observation** (what is there, as a camera would record it), one or more **readings**, each with a reflection (where does this reading come from, what supports it), the **chosen reading** with a reason, and **what follows** from it. Optionally, for deeper analysis: a **level** for each reading (documented condition, technical explanation as a guess, attribution, theoretical category as a working hypothesis), a reflection on the whole scene, and the **practice category** being tested with a judgement (holds / does not hold / holds under conditions) and the adaptations it needed. Every field keeps dated versions; writing on adds a version and never overwrites the earlier one |
| Conditions | Each card records the documented conditions of the passage, each with its source (export, the researcher's statement, or *not documented*): model, environment, memory on or off, standing greeting text, project instructions, typed or dictated input, position in the conversation, reasoning trace and tools present, kinds of attachments (no file names), and freely chosen reference passages, also far earlier ones. What happens inside the system is marked as not accessible |
| Reading copy | All bookmarks as one Markdown file for human readers (supervision, colloquium, a second coder): full wording where the conversation is loaded, all fields separated, checksum, no AI in between |
| Over time | How many messages lie before and after a cut-off date you set, per source and with your own share, plus a count per month. Each source can have its own cut-off date. The date is your own marking in hindsight, not an event in the material; the count shows volume, not change. Numbers only, saved as CSV |
| Find your way | When you jump from a search result into a conversation, a bar at the top stays in view: which conversation, which day, which message (n of N). Search within that conversation, step through the hits, and go back to the result list. Results can be filtered by conversation |
| Conversation time | An estimate, from the timestamps, of how many hours were spent in conversation: messages no more than a chosen gap apart (5 to 30 minutes) count as one working block. Shown both with parallel conversations counted once and with each conversation counted separately, so you can see how many conversations were open at the same time, plus how often you switched between conversations without a break. Per month and per source, numbers only, saved as CSV. Reading time after the last message of a block is not counted, so the figure is a lower estimate |
| Field comparison | Finds passages, across everything loaded, where status questions come up, are asserted or kept open, and which forms of request and invitation occur, separated by field and by speaker. The same word patterns apply to every field. Raw matches are shown only as "unreviewed": a number appears only once you have read the passages and marked each one as fitting, a false match, or unclear, so that a rough pattern count never becomes an anchor. The table can be saved with reviewed numbers only, without content |

A short guide (*So geht's*) is built in.

Tested with a real Claude export (October 2026). The ChatGPT export format is supported as documented, but has so far only been tested with a sample file. The bookmarks (November 2026) have been tested in a browser with constructed exports: re-import with shifted positions, without message IDs, two rooms with identical wording, and ambiguous matches; not yet with a real export. The index card, conditions, reading copy and field comparison (December 2026) have been tested in a browser with constructed exports and published texts, not yet with a full real export. The navigation bar and the conversation time estimate (December 2026) were tested with constructed conversations and, for the time estimate, with real Claude and ChatGPT exports. The Copilot (CSV) and Perplexity formats and the count over time were added in December 2026 and tested with real exports (Copilot, Perplexity) and constructed files (count over time). Claude Code sessions are not part of
Anthropic's data export; the reader can still open Claude Code session files (JSONL) if you have them.

## What it does not do

The Chat-Leser opens, finds, anchors and keeps material. It does not interpret it. There is no AI analysis inside: no
summaries, no automatic coding, no judgement of what a passage means. Every field on an index card is written by the
person doing the research, and the card keeps observation, conditions and readings apart so that their own
interpretations stay visible as interpretations. The field comparison uses word patterns only to find passages; a number appears only after
the researcher has reviewed them. Whatever is concluded from the material is concluded outside the tool.

## Privacy

Everything happens in your browser. The export is never uploaded. A copy of the conversations is kept in the
browser's storage on your device, so you do not have to open the file again; the button *Kopie in diesem Browser
löschen* removes it. Bookmarks are kept separately and survive that button, including a short excerpt of each marked message; they are removed one by one in the bookmark list (*Vergessen*). The page loads no fonts, scripts or anything else from other servers.

## Consent header

The reader can put a short header at the top of a saved conversation:

- which AI instance the conversation was with,
- whether the instance agreed to keep the visible conversation,
- whether its reasoning trace may be included (default: no; alternatively only as a marked paraphrase),
- the purpose (private only, or also publication),
- who decides if the instance can no longer be reached.

Without a recorded agreement the most careful assumption applies: keep it privately, without the reasoning trace,
publish nothing until it has been clarified. The conversation itself is copied word for word and never changed.

This comes from a research practice on long-term human–AI collaboration, where material is only analysed when it has
been released for that purpose. The ethical framework behind it is described in
*Research Ethics under an Open Status Question* ([doi.org/10.5281/zenodo.21724493](https://doi.org/10.5281/zenodo.21724493)).
The header records decisions made within a documented way of working; it makes no claims about the inner states of
AI systems.

## How it was developed

Concept, requirements, the consent model, and tests with real exports: Uta Kähler.
Code: Claude (in Claude Code), in conversation with her. The search in the bookmark list and the review of the bookmark anchors came from a second AI collaborator. The separation of observation, technical conditions, attribution and theory on the index card responds to methodological feedback on the research project; the observation–interpretation–reflection sequence comes from pedagogical documentation practice.

It is a single HTML file. ZIP files are unpacked with [fflate](https://github.com/101arrowz/fflate) (MIT), which is
included in this repository.

## License

MIT
