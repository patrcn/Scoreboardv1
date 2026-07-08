# SurvivalScoreboard (1.21)

Ein Paper/Spigot-Plugin mit animiertem Sidebar-Scoreboard:

```
        Survival          <- Titel, glüht &6 <-> &e

✪ Münzen: 12.345
★ Stars: 42
⚔ Kills: 7
☠ Tode: 2
⚷ Keyall: 47:12
⌛ Spielzeit: 12h 34m

     𝙎𝙀𝙍𝙑𝙀𝙍.𝙉𝙀𝙏          <- Footer, gleicher Glow-Effekt
```

## ⚠️ Wichtige Einschränkung: Spielerkopf im Scoreboard

Du hattest gefragt, ob hinter `SERVER.NET` im Footer noch ein **Spielerkopf**
angezeigt werden kann. Das geht mit dem Sidebar-Scoreboard **technisch nicht** –
das ist keine Einschränkung dieses Plugins, sondern eine feste Grenze des
Minecraft-Clients selbst:

- Spielerkopf-Icons rendert der Client **nur in der Tab-Liste** (die Liste, die
  beim Drücken von TAB erscheint), dort automatisch neben jedem Spielernamen.
- Im Sidebar-Scoreboard (rechter Rand des Bildschirms) gibt es diese Funktion
  im Client-Rendering schlicht nicht – auch andere große Netzwerke (Hypixel
  etc.) können dort keine Köpfe zeigen, aus genau diesem Grund.

**Alternative**, falls dir das wichtig ist: Ich kann dir stattdessen die
Tab-Liste (Header/Footer) mit demselben Glow-Effekt einrichten – dort wird der
Kopf automatisch vom Client neben dem Namen angezeigt. Sag einfach Bescheid,
falls du das zusätzlich willst.

## Installation

### Variante A: Automatisch über GitHub bauen lassen (empfohlen)

Du brauchst dafür **kein Java/Maven auf deinem eigenen PC** – GitHub baut die
`.jar` für dich in der Cloud:

1. Erstelle ein neues Repository auf GitHub (kann public oder private sein).
2. Lade diesen kompletten Ordner dort hoch (per GitHub Web-Upload, Git-Befehle,
   oder GitHub Desktop – wie du magst).
3. Gehe im Repository auf den Reiter **"Actions"**. Dort läuft automatisch der
   Workflow **"Build Plugin"** (dauert ca. 1 Minute).
4. Ist der Lauf grün/fertig, klicke ihn an → ganz unten bei **"Artifacts"**
   findest du **SurvivalScoreboard** zum Download – das ist deine fertige `.jar`.

**Für einen "richtigen" Release-Download-Link** (z.B. zum Teilen mit anderen):
```
git tag v1.0.0
git push origin v1.0.0
```
Das löst automatisch den Workflow **"Release Plugin"** aus, der ein GitHub
Release mit der `.jar` als Anhang erstellt – landet dann bei dir unter dem
Reiter **"Releases"** im Repository.

Jedes Mal, wenn du danach Code änderst und pushst, baut GitHub automatisch
eine neue Version – du musst nie wieder selbst `mvn` ausführen.

### Variante B: Selbst lokal bauen

1. Voraussetzung: Java 17+, Maven, ein Paper- oder Spigot-Server 1.21.
2. Im Projektordner bauen:
   ```
   mvn clean package
   ```
3. Die entstandene Datei `target/SurvivalScoreboard.jar` in den `plugins`-
   Ordner deines Servers legen und den Server neu starten.

## Was du noch anpassen solltest

- **Coins & Stars**: Aktuell in `PlayerData.java` nur im Arbeitsspeicher
  gespeichert (Testkommandos `/coins <spieler> <menge>` und
  `/stars <spieler> <menge>`, Berechtigung `survivalboard.admin`, Standard: OP).
  Für echten Betrieb solltest du das an deine Economy (z.B. Vault) oder deine
  eigene Datenbank anschließen.
- **Kills/Tode**: Werden direkt aus den Minecraft-Statistiken gelesen
  (`Statistic.PLAYER_KILLS`, `Statistic.DEATHS`). Falls du stattdessen auch
  Mob-Kills mitzählen willst, in `BoardManager.java` zusätzlich
  `Statistic.MOB_KILLS` addieren.
- **KeyAll-Timer**: Läuft global für alle Spieler gleich, startet nach Ablauf
  automatisch wieder bei 1 Stunde. Was beim Ablauf passieren soll (z.B. allen
  Spielern einen Key geben), trägst du in `KeyAllTimer.tickSecond()` an der
  markierten `TODO`-Stelle ein.
- **Zentrierung**: Minecraft zentriert Scoreboard-Texte nicht automatisch.
  `GlowUtil.center()` schätzt die Pixelbreite und füllt mit Leerzeichen auf –
  das sieht gut aus, ist aber eine Annäherung. Falls es bei dir leicht
  schief wirkt, den Wert `140` (Zielbreite) in `BoardManager.java` etwas
  hoch- oder runterdrehen.

## Dateien

- `SurvivalBoardPlugin.java` – Plugin-Start, Tasks, Testkommandos
- `BoardManager.java` – baut/aktualisiert das Scoreboard pro Spieler
- `GlowUtil.java` – Farbverlauf-Berechnung + Zentrierung
- `KeyAllTimer.java` – globaler 1-Stunden-Countdown
- `PlayerData.java` – einfache Coins/Stars-Speicherung
- `JoinListener.java` – vergibt das Scoreboard beim Beitreten
