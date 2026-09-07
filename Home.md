# Vivid Wiki 📚

> **🤖 Diese Seite wird automatisch gepflegt** (Wiki-Sync-Guard in der Vivid-CI).
> Die vollständige, immer aktuelle Dokumentation lebt im Repo:
> [docs/user-guide.md](https://github.com/thoser666/Vivid/blob/develop/docs/user-guide.md) —
> alle Wiki-Inhalte werden daraus generiert. **Nicht direkt hier editieren** (Änderungen werden überschrieben).

## Inhalte

| Seite | Inhalt |
|---|---|
| [Bedienungsanleitung (DE)](https://github.com/thoser666/Vivid/blob/develop/docs/user-guide.md) | Vollständiges Handbuch auf Deutsch |
| [User Guide (EN)](https://github.com/thoser666/Vivid/blob/develop/docs/user-guide.en.md) | English user guide |
| [Guide utilisateur (FR)](https://github.com/thoser666/Vivid/blob/develop/docs/user-guide.fr.md) | Guide en français |
| [AI-Chat-Bot](https://github.com/thoser666/Vivid/blob/develop/docs/ai-chat-bot.md) | Bot-Befehle, Betriebsmodi, KI-Setup |

## Alle Bot-Befehle (Auto-Sync aus `BotCommandProcessor.dispatch()`)

> Generiert am 2026-09-07 · Source of Truth: [`BotCommandProcessor.kt`](https://github.com/thoser666/Vivid/blob/develop/feature-chat/src/main/java/com/vivid/feature/chat/bot/BotCommandProcessor.kt) · CI-Guard: [`check_bot_commands_doc.sh`](https://github.com/thoser666/Vivid/blob/develop/scripts/check_bot_commands_doc.sh)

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
| `!fix` | Owner | Auto-fixbare Probleme beheben |
| `!filter <name>` | Owner | Video-Effekt umschalten/anzeigen |
| `!boost` | Owner | Low-Light-Boost umschalten |
| `!battery` / `!akku` | Owner | Akkustand anzeigen |
| `!lut <name?>` | Owner | 3D-LUT-Preset wechseln |
| `!colorspace <name?>` | Owner | Color-Space wechseln |
| `!poll <frage> \| <A> \| <B> [\| <C> [\| <D>]]` | Owner | Chat-Umfrage starten (2–4 Optionen) |
| `!vote <nummer\|text>` | Alle | Stimme in der aktiven Umfrage abgeben |
| `!pollend` / `!endpoll` | Owner | Umfrage beenden + Ergebnis bekanntgeben |
| `!testalert <type>` | Owner | Test-Alert für das Overlay |
| `!torch` | Owner | Taschenlampe umschalten |
| `!ban <user>` | Owner | Viewer verbannen |
| `!timeout <user> <min?>` | Owner | Viewer timeouten |
| `!delete <count?>` | Owner | Nachrichten löschen |

> **PREFIX-Scope** (Koexistenz): `!v!help`, `!v!uptime`, … (Präfix `v` = Standard).
> Befehle sind case-insensitive und können mitten in der Nachricht stehen (`@vividbot !help`).

## Warum keine eigenen Wiki-Artikel?

Damit Doku **niemals veraltet**: Das Repo hat CI-Guards, die garantieren, dass
jeder Bot-Befehl aus dem Code in **allen drei Sprachen** des Handbuchs
dokumentiert ist (`scripts/check_bot_commands_doc.sh` im Pre-Push-Gate + CI).
Das Wiki spiegelt genau diese Inhalte — eine zweite zu pflegende Kopie würde
das Drift-Problem zurückbringen.

Weitere Links: [README](https://github.com/thoser666/Vivid#readme) ·
[Releases](https://github.com/thoser666/Vivid/releases) ·
[Issues](https://github.com/thoser666/Vivid/issues) ·
[Discussions](https://github.com/thoser666/Vivid/discussions) ·
[Privacy](https://github.com/thoser666/Vivid/blob/develop/PRIVACY.md)
