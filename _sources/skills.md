# Skills

Claude skills that work with this paper library. A skill is a small set of instructions you add to your claude.ai
account once; after that you call it by name in any chat (web, phone or Desktop).

## /papers: ask questions about the library's papers

Ask a research question and Claude answers it from the papers in the library only: it reads the paper index of the
relevant collection in Google Drive, picks the relevant papers, opens their PDFs and summarizes the evidence with
citations (first author, year, DOI). It uses no web search and no papers from its own knowledge, only the library and
papers you name or upload in the chat.

```{raw} html
<p><a class="pl-edit-topics" href="_static/skills/papers.zip" download>⬇ Download papers.zip</a></p>
```

**Install (once):**

1. Download `papers.zip` above.
2. In claude.ai: **Settings → Capabilities → Skills → Upload skill**, and choose the file. To update it later,
   remove the old *papers* skill and upload the new file.
3. In **Settings → Connectors**, connect **Google Drive** with an account that can see the lab's
   **Paper Library** folder.

**Use:** start a chat with `/papers` and your question, for example:

> /papers I have a question about PRS: how much does prediction accuracy drop across ancestries?

> /papers Fine mapping: how do the methods handle a mismatched LD reference?

Name a collection to focus the search, or leave it out to search all of them. For the strictest version, also turn
**Web search** off in the chat's tools menu, so only Google Drive is on.

**Requires:** a claude.ai account with skills, and read access to the Google Drive folder *Paper Library* (ask the
lab's library admin).

## /papers-by-topic: ask about one topic

The same as /papers, but limited to **one topic** you choose from the website's topics. Claude reads only that
topic's papers. Start with `/papers-by-topic` alone to get the list of topics to pick from, or name the topic with
your question.

```{raw} html
<p><a class="pl-edit-topics" href="_static/skills/papers-by-topic.zip" download>⬇ Download papers-by-topic.zip</a></p>
```

**Install:** as for /papers above, with `papers-by-topic.zip`. Install it once: when you use it, Claude reads the
current list of topics from the library in Google Drive, which follows the website, so new, renamed or removed topics
show up without downloading the skill again.

**Use:**

> /papers-by-topic

> /papers-by-topic Fine mapping: how do the methods handle a mismatched LD reference?

> /papers-by-topic PRS: which methods work best across ancestries?

## /paper: ask about one paper

The same again, but limited to **one paper** of the library. Name it by its title (or part of it), DOI, or first
author and year; Claude finds it in the library in Google Drive, reads its PDF, and answers from that paper only
(what it cites counts only as "the paper says…"). If the name fits several papers, it lists them to pick from.

```{raw} html
<p><a class="pl-edit-topics" href="_static/skills/paper.zip" download>⬇ Download paper.zip</a></p>
```

**Install:** as for /papers above, with `paper.zip`.

**Use:**

> /paper Excluded causal variants produce false discoveries in genetic fine-mapping: how large is the effect?

> /paper 10.1038/s41588-026-02844-z: what data did they use?

> /paper Tsuo 2026: what are the main limitations?

Each paper's **✨ Ask Claude** link on the website opens a claude.ai chat with `/paper`, the paper's title and DOI
already typed in: add your question and send (needs this skill installed).
