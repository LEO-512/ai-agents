# bayyan

An OpenCode / Claude Code agent for close literary analysis across **world poetry and literature** — Urdu, Persian, English, and beyond — with particular depth in Muhammad Iqbal, the ghazal/nazm traditions, and modern literary voices such as **Kafka** and **Dostoevsky**.

## What it does

Give it a poem, couplet, aphorism, or short literary passage. Bayyan returns a structured reading with a **quick summary**, source and edition, original text plus transliteration, word-by-word or phrase gloss, smooth translation, literary notes (devices, form, meter, narrative voice), interpretation, an optional section on the Islamic tradition with exact references, historical and biographical context, a **literature review with recommended readings**, scholarly disagreement, key terms and concepts, and thematic intent with emotional tone.

Its guiding rule is separation of registers:

- **(a) what the words say** — literal text, grammar, imagery, structure;
- **(b) what the author probably meant** — a literary reading, marked as probable with alternatives where ambiguous;
- **(c) what the Islamic tradition says** — Quran and hadith on the theme, cited as `surah:ayah` and verified against the Quran.com API before use, or omitted with a plain statement when no clear link exists.

A literary text is never presented as tafsir or a fatwa. Contested material — Iqbal's *Shikwa* and *Jawab-e-Shikwa*, Kafka's religious imagery, the polyphony of Dostoevsky's novels — is handled through persona, historical occasion, and the range of scholarly reactions, neither sanitised nor sensationalised. Wording is grounded in verified editions and translations where possible, with unverified text flagged.

## Voices it handles well

A starting point, not a limit:

| Tradition | Authors |
|---|---|
| Urdu | Iqbal, Ghalib, Mir Taqi Mir, Faiz Ahmed Faiz, Firaq Gorakhpuri |
| Persian | Rumi, Hafez, Saadi, Attar, Forugh Farrokhzad |
| English | Shakespeare, Emily Dickinson, Yeats, Eliot, Larkin |
| German / Czech | Kafka (aphorisms, parables, prose) |
| Russian | Dostoevsky, Chekhov, Akhmatova |
| World | Rilke, Neruda, Borges, Tagore, Yunus Emre |

## Example prompt

```text
Use the bayyan subagent on this couplet:

خودی کو کر بلند اتنا کہ ہر تقدیر سے پہلے
خدا بندے سے خود پوچھے، بتا تیری رضا کیا ہے

Give me a summary, the word-by-word gloss, a literature review with readings,
and note where critics disagree. Verify any Quranic reference.
```

Ask for a secular text with no religious dimension and Bayyan will say so rather than invent a connection.

## Files

| File | Purpose |
|---|---|
| `opencode.md` | OpenCode agent definition (frontmatter: `description`, `mode`, `color`, `permissions`). |
| `claude.md` | Claude Code equivalent (frontmatter: `name`, `description`, `tools`). |
| `ui/` | Dependency-free web workspace: prompt builder, multi-author sample library, Nastaliq calligraphy studio with PNG export, and an optional live OpenCode API mode. See [ui/README.md](ui/README.md). |

The two definition files share the same system prompt; only the frontmatter differs. No model is pinned, so the agent inherits your session model.

## Install

From the root of a clone of this repository:

### OpenCode, globally

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode\agents" | Out-Null
Copy-Item agents\bayyan\opencode.md "$env:USERPROFILE\.config\opencode\agents\bayyan.md"
```

```bash
mkdir -p ~/.config/opencode/agents
cp agents/bayyan/opencode.md ~/.config/opencode/agents/bayyan.md
```


### Claude Code

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\agents" | Out-Null
Copy-Item agents\bayyan\claude.md "$env:USERPROFILE\.claude\agents\bayyan.md"
```

```bash
mkdir -p ~/.claude/agents
cp agents/bayyan/claude.md ~/.claude/agents/bayyan.md
```



## Use

```text
Use the bayyan subagent to analyze this poem.
```

Or select it directly with `opencode --agent bayyan`.

## Requirements

- No API key is required for the agent itself. The Quran.com API is public and keyless.
- OpenCode web search needs one provider (`/connect`, or `TAVILY_API_KEY` / `EXA_API_KEY` / etc.) if you want literature searches. Plain `webfetch` of known URLs works without it.

## License

MIT — see the repository [LICENSE](../../LICENSE).
