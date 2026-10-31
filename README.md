# Memro plugin

Create flashcards from photos, notes or a topic and save them straight to your [Memro](https://memro.link) account, ready to study with spaced repetition.

This is an [Agent Plugin](https://agent-plugins.org): a `plugin.json` manifest, one remote MCP server and one skill. It works in Grok, Cursor and other hosts that load Agent Plugins.

| Part | File |
|---|---|
| Manifest | `plugin.json` |
| Remote MCP server | `mcp.json` → `https://memro.link/api/mcp` (Streamable HTTP, OAuth 2.1 with dynamic client registration and PKCE) |
| Skill | `skills/flashcards/SKILL.md` |
| Logo | `assets/logo.png` |

## Tools

| Tool | What it does | Access |
|---|---|---|
| `create_flashcard_set` | Saves a new flashcard set to your account | write (additive) |
| `add_flashcards` | Appends cards to one of your own sets, skipping duplicates | write (additive) |
| `list_flashcard_sets` | Lists your sets with title and card count | read-only |
| `get_flashcard_guidelines` | Returns Memro's rules for good flashcards | read-only |

The plugin cannot delete or edit cards and has no access to learning progress or account details. You sign in once with your Memro account and can disconnect at any time at https://memro.link/verbinden.

## Try it

- "Create 10 flashcards about the water cycle in Memro."
- "Turn these words into flashcards in Memro: niño de la calle – Straßenkind, vertedero – Müllhalde."
- "Which flashcard sets do I have in Memro?"

## Links

- Website: https://memro.link
- Privacy policy: https://memro.link/datenschutz
- Terms: https://memro.link/nutzungsbedingungen
- Support: memro@fcrw.cc

The Memro app itself is a hosted service; this repository contains the open-source plugin package that connects AI assistants to it.

License: MIT
