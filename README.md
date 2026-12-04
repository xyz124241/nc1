# NeptunCore (ein Plugin, ein Quellcode)

Baut **eine** JAR: `target/NeptunCore.jar` (GitHub: Actions -> Build NeptunCore -> Artifacts).

Module (alle in `plugins/NeptunCore/config.yml` ein-/ausschaltbar, Neustart noetig):
neptun (Spawn/Homes/RTP), worth, ah, trade, social, unknownkiller, minisk, chatitem,
messages (/nm), whitelist (/ncw), access, book, chat, crates, guard, tab, simpleverse, worlds.

Hinweise
- `worlds` ist standardmaessig AUS (ueberschneidet sich mit `simpleverse`).
- Bei doppelten Befehlen (/spawn, /lobby, /setspawn) gewinnt das Modul, das zuerst startet:
  neptun -> simpleverse -> worlds.
- Daten alter Einzel-Plugins (plugins/NeptunAccess usw.) werden beim ersten Start automatisch kopiert.
- Alte Einzel-JARs (NeptunAccess, NeptunBook, NeptunChat, NeptunCrates, NeptunGuard, NeptunTab,
  NeptunWorlds, SimpleVerse, NeptuneMessages, NeptuneCommandWhitelist) muessen entfernt werden.

## Neu (Welten, Tab, Extras)
- **Clans** (/clan) und **Pets** (/np) sind jetzt Module in NeptunCore (config.yml -> modules). NeptunExtras wird nicht mehr gebraucht.
- **Tab** (plugins/NeptunCore/tab/config.yml): Gruppen (LuckPerms), Prefix + Sortierung in der Tab-Liste, Header/Footer und Sidebar pro Gruppe und pro Welt.
- **SimpleVerse Welt-Ordner** (plugins/NeptunCore/simpleverse/worlds/<name>/): Welt-Ordner dort ablegen, `/mv scan`, danach `/sv <name>`.
  `<name>_nether` und `<name>_end` gehoeren automatisch zu `<name>` (gleicher Chat, Inventar, Op, Gamemode).


## NeptunCore – Welten, TAB, Guard und Whitelist

### Welten aus dem Singleplayer importieren
1. Minecraft-Weltordner aus `saves/<Weltname>` entpacken (nicht nur `region` kopieren).
2. Den kompletten Weltordner mit `level.dat`, `region`, `datapacks` und ggf. `DIM-1` / `DIM1` nach
   `plugins/NeptunCore/simpleverse/worlds/<Weltname>/` kopieren.
3. Im Spiel oder in der Konsole `/mv scan` ausführen.
4. Mit `/sv <Weltname>` in die importierte Welt wechseln.

Der Importer kopiert die Welt in das passende Server-Weltformat. Bei vorhandenen `DIM-1` und `DIM1`
werden Nether und Ende als eigene Welten registriert. Alternativ kann eine Welt, die bereits im
Server-Weltverzeichnis liegt, mit `/mv import <Weltname> [normal|nether|end]` importiert werden.
Vor dem Import immer ein Backup der Welt anlegen. Nicht gleichzeitig denselben Weltordner auf dem
Server und im Importordner bearbeiten.

### Neue Welten
- `/mv create <name> <normal|void> [seed]`
- `/mv import <name> [normal|nether|end]`
- `/mv load <name>` und `/mv unload <name>`
- `/mv list`, `/mv info [name]`, `/mv scan`

Der Import übernimmt Weltdateien und vorhandene Datapacks, soweit sie im kopierten Weltordner liegen.
Minecraft-Versionen und Server-Versionen müssen zu den Weltdateien passen.

### TAB und Scoreboard je Welt
Die Datei `plugins/NeptunCore/modules/tab/config.yml` (je nach Installationslayout auch
`plugins/NeptunCore/modules/tab/config.yml`) enthält:
- `worlds.<welt>.header.lines`
- `worlds.<welt>.footer.lines`
- `worlds.<welt>.sidebar.title`
- `worlds.<welt>.sidebar.lines`
- optional `worlds.<welt>.groups.<rang>...` für welt- und rangspezifische Anzeigen.

Nach Änderungen `/ntab reload` ausführen. Beim Laden einer neuen Welt legt NeptunTab automatisch einen leeren Eintrag
unter `worlds.<weltname>` an. Dort kannst du anschließend eigene Header, Footer und Scoreboards
eintragen. Ohne individuelle Zeilen greift die Standardanzeige. `sidebar.enabled: false`
schaltet das Scoreboard global aus.

### NeptunGuard / Regionsschutz
`/nguard` öffnet die Weltregeln-GUI. `/nguardregion` öffnet die Regionsverwaltung,
`/nguardregion wand` gibt das Auswahlwerkzeug und `/nguardregion worlds` öffnet die Weltübersicht.
Die Regions-GUI verwaltet Flags; Rang-Bypasses werden in der Flag-Tabelle per Shift-Klick gepflegt.
Damit kann pro Region bzw. Welt festgelegt werden, welche LuckPerms-Gruppen oder Permission-Nodes
eine gesperrte Aktion weiterhin ausführen dürfen.

### NeptunWhitelist – Owner-Schutz
Die Whitelist startet standardmäßig mit `enabled: false`. Die Konsole kann den Owner-Rang setzen:
`ncw owner <LuckPerms-Gruppe>` (oder `ncw owner none`). Danach kann nur ein Spieler mit genau
diesem konfigurierten Owner-Rang die Admin-Verwaltung übernehmen. Die Konsole bleibt immer
berechtigt. Ein bloßer OP-Status bzw. `ncw.admin` allein genügt nicht.
Kritische Rechte wie `*`, `bukkit.*`, `minecraft.*`, `luckperms.*`, `op`, `deop`,
`minecraft.command.op`, `minecraft.command.deop`, `ncw.admin` und `neptun.admin` sind zusätzlich
für normale Rang-Manager gesperrt.

### Build
Das Projekt verwendet Maven und Java 21. Lokal bauen mit:
`mvn -B -ntp clean package`

Der CI-Fehler in `NeptunWhitelist.java` wurde behoben, indem die im Lambda verwendeten
Schleifenvariablen vor dem Erzeugen der Callbacks in finale lokale Variablen kopiert werden.
