[English](Datapoints) | **Deutsch**

# Datenpunkte

## Brauche ich diese Seite?

Lies weiter, wenn du einen bestimmten Datenpunkt suchst, Skripte von einer älteren Version umziehst
oder wissen willst, wofür ein Ordner da ist.

## Wie der Baum aufgebaut ist

Jeder Receiver wird **ein Geräte-Knoten**. Darunter liegen thematische Ordner. Ein voll ausgestatteter
AV-Receiver mit drei Zonen landet bei rund 230 Datenpunkten — eine Soundbar bei einem Bruchteil
davon, weil der Adapter **nur anlegt, was das Gerät bestätigt**.

```
yamaha.0.<dein Receiver>
├── power · volume · mute · input · soundProgram · sleep      ← der Verstärker-Kern
├── info.*          Modell, Firmware, IP, Verbindung, Protokolle
├── player.*        was läuft, Transport, Blättern, Quellen
├── tuner.*         Band, Frequenz, Presets, RDS, DAB
├── sound.*         Klang, Surround, Equalizer, Signal-Info
├── multiroom.*     Zonen 2/3/4, Party-Modus, MusicCast-Gruppen
├── scene.*         Szenen-Aufruf und Szenen-Liste
├── hdmi.*          HDMI-Ausgänge, Lippensynchronisation
├── remote.*        die Bildschirm-Fernbedienung (Cursor, Menü)
└── advanced.*      Setup-Ebene: Maximallautstärke, Eingangsnamen, Lautsprecher
```

Zonen wiederholen dieselbe Form: `multiroom.zone2.volume`, `multiroom.zone2.player.artist` und so
weiter. Was für das ganze Gerät gilt (Party-Modus, Master-Power, die MusicCast-Gruppe), steht direkt
in `multiroom`.

## Der Verstärker-Kern — immer vorhanden

Sechs Datenpunkte, direkt unter dem Geräte-Knoten. Die gibt es auf jedem Gerät, und sie sind die, die
du in 90 % aller Skripte brauchst.

| Datenpunkt | Was er macht |
|---|---|
| `power` | ein / aus |
| `volume` | wie laut, **in der Skala, die dein Receiver selbst anzeigt** — siehe Kasten unten |
| `mute` | stumm ja/nein |
| `input` | die Quelle; das Auswahlmenü trägt die Namen, die **du** den Buchsen am Gerät gegeben hast |
| `soundProgram` | das Klangprogramm / der DSP-Modus |
| `sleep` | Einschlaf-Timer in Minuten |

> **Zu `volume`:** der Datenpunkt trägt das, was der Receiver anzeigt — Dezibel bei einem Receiver mit
> Dezibel-Anzeige, sonst seine eigene Zahlen-Skala, und der Bereich ist das, was dieser Receiver
> annimmt. Zonen können sich voneinander unterscheiden, weil der Receiver sie je Zone meldet. Willst
> du lieber 0–100 % (das erwarten die meisten VIS-Widgets), schalte **Lautstärke als 0–100 %** ein —
> im Anlegen-/Bearbeiten-Dialog der Karte dieses Receivers, dort wo auch Name und Adresse stehen; die
> Karte zeigt dann einen Lautsprecher mit Prozentzeichen und die aktuelle Lautstärke als „42 %", du siehst es also ohne etwas zu öffnen. Dann
> trägt jeder Lautstärke-Datenpunkt dieses Receivers in jeder Zone einen Prozentwert. Der Schalter
> gehört dem Gerät: dass ein Receiver Prozent zeigt, sagt nichts über die anderen. (Bis 2.8.0 war es
> eine einzelne Instanz-Einstellung für alle; ein Update behält für jeden Receiver, was er hatte.)

## `info` — was der Adapter über das Gerät weiß

`info.model`, `info.firmware`, `info.ip`, `info.connection` (ist das Gerät erreichbar) und
`info.transports.ynca` / `.yxc` / `.xml` — welche Protokolle geantwortet haben. Siehe
[Protokolle](Protokolle).

## `player` — was gerade läuft

**Ein Block je Zone**, und er beschreibt immer das, was diese Zone gerade hört — egal ob das der
Tuner, Spotify, ein Server oder das CD-Laufwerk ist. Du musst nicht je Quelle woanders nachsehen.

- **Läuft gerade:** `player.artist`, `player.album`, `player.track`, `player.albumArt`,
  `player.source`
- **Transport:** `player.playback` (Play/Pause/Stop), `player.next`, `player.previous`,
  `player.repeat`, `player.shuffle`
- **Zeiten:** `player.elapsedTime` und `player.totalTime` als **Zahl in Sekunden** (für Widgets),
  `player.elapsedTimeText` und `player.totalTimeText` als lesbarer Text (`1:23`)
- **Blättern:** `player.browse.*` spiegelt das Medien-Menü des Geräts — acht sichtbare Zeilen,
  `selectLine` wirkt wie OK auf der Fernbedienung, `path` läuft mit einem Schreibvorgang einen ganzen
  Pfad ab, z. B. `Bookmarks>Radio Paradise`
- **Je Quelle:** `player.netPlayer.*` (Favoriten, zuletzt gehört, Playlisten), `player.cd.*` (das
  Laufwerk), `player.bluetooth.*` (Kopplung), `player.airplay.*`

## `tuner` — Radio

Ein Band, eine Frequenz, ein Preset für AM, FM und DAB: `tuner.band`, `tuner.frequency` (immer in
kHz), `tuner.preset`, dazu `tuner.presetUp` / `presetDown` / `presetSave` und `tuner.presets` als
JSON-Liste. Die RDS-Texte stehen in `tuner.rdsService` / `rdsText` / `rdsProgramType`. Was wirklich
DAB-spezifisch ist (Service, Ensemble, DLS, Qualität, Suchlauf), liegt unter `tuner.dab.*`.

## `sound` — Klang und Verarbeitung

Klangregelung (`sound.bass`, `sound.treble`, `sound.subwooferTrim`, `sound.balance`), der Equalizer
unter `sound.equalizer.*`, die Verarbeitungs-Schalter (`sound.direct`, `sound.pureDirect`,
`sound.enhancer`, `sound.extraBass`, `sound.adaptiveDrc`, `sound.clearVoice`,
`sound.surroundDecoder`) und — auf MusicCast-Geräten — das aktuelle Audio-Signal unter
`sound.signal.*` (Format, Bitrate, Abtastrate).

## `multiroom` — Zonen und Gruppen

- **Zonen:** `multiroom.zone2` … `zone4`, jede mit eigenem Power, Lautstärke, Eingang und
  Player-Block. Zone 4 ist bewusst dünn — Power, Eingang, Sleep und Szenennamen ist alles, was
  irgendein Modell dort anbietet.
- **Alle Zonen auf einmal:** `multiroom.masterPower`, `multiroom.party`, `multiroom.partyVolumeUp` /
  `Down`
- **MusicCast-Gruppe:** `multiroom.group.*` — Rolle (Server/Client), Name, verbundene Geräte,
  `linkDevice` und `leave` zum Bilden und Auflösen von Gruppen

## Die kleineren Ordner

| Ordner | Was drin ist |
|---|---|
| `scene` | `scene.recall` (beschreibbar per Nummer oder Titel) und `scene.list` als JSON mit allen Plätzen |
| `hdmi` | die HDMI-Ausgänge und Standby-Through |
| `remote` | `remote.cursor` und `remote.menu` — die Bildschirm-Fernbedienung: hoch, runter, links, rechts, OK, zurück, Home |
| `advanced` | Werte der Setup-Ebene: `advanced.maxVolume`, `advanced.inputNames.*`, Lautsprecher-Einstellungen, Auto-Standby |

## Ganze Gruppen abschalten

In den Instanz-Einstellungen gibt es den Abschnitt **Datenpunkte**: Wiedergabe & Browsing, Tuner,
Multiroom, HDMI, Szenen, Klang, Erweitert, Uhr & Wecker. Eine abgeschaltete Gruppe wird aus dem Baum
entfernt und gar nicht erst abgefragt, was auch den Start beschleunigt. Der Verstärker-Kern bleibt
immer.

## Ein erwarteter Datenpunkt fehlt?

Fast immer hat das Gerät die Fähigkeit nicht — siehe [Geräte](Geraete) und [Protokolle](Protokolle).
Hat dein Gerät sie eindeutig, mach bitte ein
[Issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) auf, mit Modellname,
Adapter-Version und dem Inhalt von `info.transports.*`.
