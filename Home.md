<!-- 🤖 AUTO-GENERIERT von scripts/sync_wiki.sh — NICHT im Wiki editieren.
     Änderungen bitte in docs/user-guide.md (Source of Truth) machen. -->

# Vivid Wiki 📚

**Mobile IRL-Streaming-App** — Android-Umsetzung von [Moblin](https://github.com/eerimoq/moblin).

Die vollständige Dokumentation lebt im Repo und wird hierher gespiegelt:

| Sprache | Handbuch (Repo) | Wiki-Seite |
|---|---|---|
| 🇩🇪 Deutsch | [docs/user-guide.md](https://github.com/thoser666/Vivid/blob/develop/docs/user-guide.md) | Quick-Reference unten ↓ |
| 🇬🇧 English | [docs/user-guide.en.md](https://github.com/thoser666/Vivid/blob/develop/docs/user-guide.en.md) | [User-Guide-EN](https://github.com/thoser666/Vivid.wiki/User-Guide-EN) |
| 🇫🇷 Français | [docs/user-guide.fr.md](https://github.com/thoser666/Vivid/blob/develop/docs/user-guide.fr.md) | [User-Guide-FR](https://github.com/thoser666/Vivid.wiki/User-Guide-FR) |
| 🤖 Bot | [docs/ai-chat-bot.md](https://github.com/thoser666/Vivid/blob/develop/docs/ai-chat-bot.md) | — |

Weiteres: [README](https://github.com/thoser666/Vivid#readme) · [Tutorials](https://github.com/thoser666/Vivid/tree/develop/docs/tutorials) · [FAQ](https://github.com/thoser666/Vivid/blob/develop/docs/faq/common-issues.md) · [Troubleshooting](https://github.com/thoser666/Vivid/tree/develop/docs/troubleshooting) · [Sentry-Ops](https://github.com/thoser666/Vivid.wiki/Sentry-Ops) · [Releases](https://github.com/thoser666/Vivid/releases) · [Issues](https://github.com/thoser666/Vivid/issues)

---

## Quick-Reference: Alle Bot-Befehle

| Befehl | Wer? | Wirkung |
|---|---|---|
| `!help` / `!commands` / `!hilfe` | Alle | Verfügbare Befehle anzeigen |
| `!uptime` | Alle | Stream-Dauer anzeigen |
| `!tts` | Owner | Chat-Vorlesen (Text-to-Speech) an/aus |
| `!bot` | Alle | Bot-Info anzeigen |
| `!song` / `!nowplaying` | Alle | Aktueller Titel (Media-Player) |
| `!next` / `!skip` | Owner + Mod | Nächster Titel |
| `!pause` | Owner + Mod | Wiedergabe pausieren |
| `!play` | Owner + Mod | Wiedergabe fortsetzen |
| `!prev` / `!previous` | Owner + Mod | Vorheriger Titel |
| `!start` / `!go-live` | Owner | Stream starten |
| `!stop` / `!end` | Owner | Stream stoppen |
| `!diag` / `!status` | Owner | Diagnose-Lauf |
| `!ask <frage>` | Owner | Frage an die Owner-KI |
| `!testalert <type>` | Owner | Test-Alert für das Overlay |
| `!torch` | Owner | Taschenlampe umschalten |
| `!fix` | Owner | Auto-fixbare Probleme beheben |
| `!filter <name>` | Owner | Video-Effekt umschalten/anzeigen |
| `!boost` | Owner | Low-Light-Boost umschalten |
| `!battery` / `!akku` | Owner | Akkustand anzeigen |
| `!lut <name?>` | Owner | 3D-LUT-Preset wechseln |
| `!colorspace <name?>` | Owner | Color-Space wechseln |
| `!poll <frage> \| <A> \| <B> [\| <C> [\| <D>]]` | Owner | Chat-Umfrage starten (2–4 Optionen) |
| `!vote <nummer\|text>` | Alle | Stimme in der aktiven Umfrage abgeben |
| `!pollend` / `!endpoll` | Owner | Umfrage beenden + Ergebnis bekanntgeben |
| `!ban <user>` | Owner | Viewer verbannen |
| `!timeout <user> <min?>` | Owner | Viewer timeouten |
| `!delete <count?>` | Owner | Nachrichten löschen |

---

> 🔄 **Dieser Wiki-Inhalt wird automatisch synchronisiert** (Workflow
> `automation-wiki-sync.yml`): Bei jeder Änderung an den Handbüchern oder am
> Bot-Code werden alle Seiten (Home, User-Guide-EN, User-Guide-FR) aus dem
> Repo neu generiert. Der CI-Guard `check_bot_commands_doc.sh` stellt sicher,
> dass jeder Bot-Befehl aus dem Code in allen drei Handbuch-Sprachen
> dokumentiert ist — das Wiki kann also nicht veralten. **Direkte Wiki-Edits
> werden beim nächsten Sync überschrieben.**
