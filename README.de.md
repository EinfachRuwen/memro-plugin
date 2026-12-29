<p align="center"><a href="README.md">English</a> · <b>Deutsch</b></p>

<p align="center">
  <img src="assets/logo.png" alt="Logo von Memro plugin" width="96" height="96">
</p>

<h1 align="center">Memro plugin</h1>

<p align="center"><b>Aus Fotos, Notizen oder einem Thema werden Karteikarten in deinem Memro-Konto.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/EinfachRuwen/memro-plugin?style=flat-square" alt="License"></a>
  <a href="https://github.com/EinfachRuwen/memro-plugin/commits"><img src="https://img.shields.io/github/last-commit/EinfachRuwen/memro-plugin?style=flat-square" alt="Last commit"></a>
</p>

<p align="center">
  <a href="https://memro.link"><b>memro.link</b></a>
</p>

## Was es kann

Schick deinem Assistenten ein Foto vom Arbeitsblatt, füge deine Notizen oder Vokabeln ein oder nenn einfach ein Thema. Er hält sich an Memros Regeln für gute Karteikarten (ein Fakt pro Karte, einheitliche Vokabelrichtung, kurze Merkhilfen) und speichert das Set direkt in deinem [Memro](https://memro.link)-Konto, bereit zum Lernen mit Spaced Repetition.

Das hier ist ein [Agent Plugin](https://agent-plugins.org): ein Manifest `plugin.json`, ein entfernter MCP-Server und ein Skill. Es funktioniert in Grok, Cursor und anderen Anwendungen, die Agent Plugins laden.

## Ausprobieren

- „Erstelle 10 Karteikarten zum Wasserkreislauf in Memro.“
- „Mach aus diesen Wörtern Karteikarten in Memro: niño de la calle – Straßenkind, vertedero – Müllhalde.“
- „Welche Karteikarten-Sets habe ich in Memro?“

## Werkzeuge

| Werkzeug | Was es tut | Zugriff |
|---|---|---|
| `create_flashcard_set` | Speichert ein neues Set in deinem Konto | schreibend (nur hinzufügen) |
| `add_flashcards` | Hängt Karten an eines deiner Sets an und überspringt Doppelte | schreibend (nur hinzufügen) |
| `list_flashcard_sets` | Listet deine Sets mit Titel und Kartenzahl | nur lesend |
| `get_flashcard_guidelines` | Liefert Memros Regeln für gute Karteikarten | nur lesend |

> [!NOTE]
> Das Plugin kann keine Karten löschen oder bearbeiten und hat keinen Zugriff auf Lernfortschritt oder Kontodaten. Du meldest dich einmal mit deinem Memro-Konto an (OAuth) und kannst die Verbindung jederzeit unter [memro.link/verbinden](https://memro.link/verbinden) trennen.

## Was drinsteckt

| Teil | Datei |
|---|---|
| Manifest | [`plugin.json`](plugin.json) |
| Entfernter MCP-Server | [`mcp.json`](mcp.json) → `https://memro.link/api/mcp` (Streamable HTTP, OAuth 2.1 mit dynamischer Client-Registrierung und PKCE) |
| Skill | [`skills/flashcards/SKILL.md`](skills/flashcards/SKILL.md) |
| Logo | [`assets/logo.png`](assets/logo.png) |

Die Memro-App selbst ist ein gehosteter Dienst; dieses Repository enthält das quelloffene Plugin-Paket, das KI-Assistenten mit ihr verbindet.

## Links

[Website](https://memro.link) · [Datenschutz](https://memro.link/datenschutz) · [Nutzungsbedingungen](https://memro.link/nutzungsbedingungen) · Support: memro@fcrw.cc

## Lizenz

[MIT](LICENSE)

---

<p align="center"><sub>Gefällt's dir? Du kannst mich <a href="https://ko-fi.com/ruwig">auf Ko-fi unterstützen</a> ☕</sub></p>
