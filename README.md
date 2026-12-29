<p align="center"><b>English</b> · <a href="README.de.md">Deutsch</a></p>

<p align="center">
  <img src="assets/logo.png" alt="Memro plugin logo" width="96" height="96">
</p>

<h1 align="center">Memro plugin</h1>

<p align="center"><b>Turn photos, notes or a topic into flashcards in your Memro account.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/EinfachRuwen/memro-plugin?style=flat-square" alt="License"></a>
  <a href="https://github.com/EinfachRuwen/memro-plugin/commits"><img src="https://img.shields.io/github/last-commit/EinfachRuwen/memro-plugin?style=flat-square" alt="Last commit"></a>
</p>

<p align="center">
  <a href="https://memro.link"><b>memro.link</b></a>
</p>

## What it does

Send your assistant a photo of a worksheet, paste your notes or vocabulary, or just name a topic. It follows Memro's guidelines for good cards (one fact per card, consistent vocabulary direction, short memory hooks) and saves the set straight to your [Memro](https://memro.link) account, ready to study with spaced repetition.

This is an [Agent Plugin](https://agent-plugins.org): a `plugin.json` manifest, one remote MCP server and one skill. It works in Grok, Cursor and other hosts that load Agent Plugins.

## Try it

- “Create 10 flashcards about the water cycle in Memro.”
- “Turn these words into flashcards in Memro: niño de la calle – Straßenkind, vertedero – Müllhalde.”
- “Which flashcard sets do I have in Memro?”

## Tools

| Tool | What it does | Access |
|---|---|---|
| `create_flashcard_set` | Saves a new flashcard set to your account | write (additive) |
| `add_flashcards` | Appends cards to one of your own sets, skipping duplicates | write (additive) |
| `list_flashcard_sets` | Lists your sets with title and card count | read-only |
| `get_flashcard_guidelines` | Returns Memro's rules for good flashcards | read-only |

> [!NOTE]
> The plugin cannot delete or edit cards and has no access to learning progress or account details. You sign in once with your Memro account (OAuth) and can disconnect at any time at [memro.link/verbinden](https://memro.link/verbinden).

## What's inside

| Part | File |
|---|---|
| Manifest | [`plugin.json`](plugin.json) |
| Remote MCP server | [`mcp.json`](mcp.json) → `https://memro.link/api/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration and PKCE) |
| Skill | [`skills/flashcards/SKILL.md`](skills/flashcards/SKILL.md) |
| Logo | [`assets/logo.png`](assets/logo.png) |

The Memro app itself is a hosted service; this repository contains the open-source plugin package that connects AI assistants to it.

## Links

[Website](https://memro.link) · [Privacy policy](https://memro.link/datenschutz) · [Terms](https://memro.link/nutzungsbedingungen) · Support: memro@fcrw.cc

## License

[MIT](LICENSE)

---

<p align="center"><sub>Like it? You can <a href="https://ko-fi.com/ruwig">support me on Ko-fi</a> ☕</sub></p>
