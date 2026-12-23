[English](Datapoints) | **Deutsch**

# Datenpunkte

## Brauche ich diese Seite?

Lies weiter, wenn du einen bestimmten Datenpunkt suchst, Skripte von einer älteren Version umziehst
oder wissen willst, wofür ein Ordner da ist.

## Wie der Baum aufgebaut ist

Jeder Receiver wird **ein Geräte-Knoten**. Darunter liegen thematische Ordner. Ein voll ausgestatteter
AV-Receiver mit drei Zonen bekommt einen großen Baum, eine Soundbar einen kleinen, weil der Adapter
**nur anlegt, was das Gerät bestätigt**.

```
yamaha.0.<Modell>-<Ende der Seriennummer>   z. B. yamaha.0.rx-v6a-1a2b
├── power · volume · mute · input · soundProgram · sleep      ← der Verstärker-Kern
├── info.*          Modell, Firmware, IP, Verbindung, Protokolle
├── player.*        was läuft, Transport, Blättern, Quellen
├── tuner.*         Band, Frequenz, Presets, RDS, DAB
├── sound.*         Klang, Surround, Equalizer, Signal-Info
├── multiroom.*     Zonen 2/3/4, Party-Modus, MusicCast-Gruppen
├── scene.*         Szenen-Aufruf und Szenen-Liste
├── hdmi.*          HDMI-Ausgänge, Lippensynchronisation
├── remote.*        die Bildschirm-Fernbedienung (Cursor, Menü)
└── advanced.*      Setup-Ebene: Maximallautstärke, Lautsprecher
```

Zonen wiederholen dieselbe Form: `multiroom.zone2.volume`, `multiroom.zone2.volumeUp`,
`multiroom.zone2.volumeDown`, `multiroom.zone2.muteLevel`, `multiroom.zone2.player.artist` und so
weiter. Ihre Namen tragen die Zone („Zone 2 Stumm“), so wie ein Listenplatz Liste und Platz nennt („Favoriten 3:
Name“) und das Preset einer Quelle die Quelle — keine zwei Datenpunkte eines Geräts heißen gleich. Was für das ganze
Gerät gilt (Party-Modus, Master-Power, die MusicCast-Gruppe), steht direkt
in `multiroom`.

## Der Verstärker-Kern — nie abschaltbar

Sechs Datenpunkte, direkt unter dem Geräte-Knoten, und die brauchen die meisten Skripte. Sie lassen sich
nicht abschalten; ein Gerät bekommt die, die es hat — ein Lautsprecher hat kein Klangprogramm, manche
Soundbar keinen Sleep-Timer.

| Datenpunkt | Was er macht |
|---|---|
| `power` | ein / aus |
| `volume` | wie laut, **in der Skala, die dein Receiver selbst anzeigt** — siehe Kasten unten |
| `mute` | stumm ja/nein — auch ja, solange der Receiver nur leiser stellt (−20 / −40 dB) |
| `input` | die Quelle; das Auswahlmenü trägt die Namen, die **du** den Buchsen am Gerät gegeben hast — auf jedem Protokoll, und eine Umbenennung am Gerät erscheint im laufenden Betrieb |
| `soundProgram` | das Klangprogramm / der DSP-Modus |
| `sleep` | Einschlaf-Timer — ein Auswahlmenü mit den festen Stufen des Receivers (Off, 30 min … 120 min), auf jedem Receiver gleich |

Daneben, wo das Gerät sie hat:

| Datenpunkt | Was er macht |
|---|---|
| `yamaha.0.<device>.volumeUp` · `yamaha.0.<device>.volumeDown` | ein Schritt lauter oder leiser, für eine Taste |
| `yamaha.0.<device>.muteLevel` | ganz stumm oder das Absenken um −20 / −40 dB, lesbar und schreibbar |
| `zoneName` | der eigene Name der Zone, wie der Receiver ihn speichert; Schreiben benennt die Zone am Gerät selbst um, höchstens 9 Zeichen |

> **Zu `volume`:** der Datenpunkt trägt das, was der Receiver anzeigt — Dezibel bei einem Receiver mit
> Dezibel-Anzeige, sonst seine eigene Zahlen-Skala, und der Bereich ist das, was dieser Receiver
> annimmt. Zonen können sich voneinander unterscheiden, weil der Receiver sie je Zone meldet. Willst
> du lieber 0–100 % (das erwarten die meisten VIS-Widgets), schalte **Lautstärke als 0–100 %** ein —
> im Anlegen-/Bearbeiten-Dialog der Karte dieses Receivers, dort wo auch Name und Adresse stehen; die
> Karte zeigt dann einen Lautsprecher mit Prozentzeichen und die aktuelle Lautstärke als „42 %", du siehst es also ohne etwas zu öffnen. Dann
> trägt jeder Lautstärke-Datenpunkt dieses Receivers in jeder Zone einen Prozentwert. Der Schalter
> gehört dem Gerät: dass ein Receiver Prozent zeigt, sagt nichts über die anderen.

Ein Wert, den du schreibst, wird bestätigt (`ack`), sobald das Gerät ihn zurückmeldet. Lehnt das
Gerät ihn ab, zeigt der Datenpunkt wieder den Wert des Geräts, und das Log sagt, warum.

Auswahllisten zeigen ihre Werte in deiner ioBroker-Sprache — „Pausiert“, „Nicht stumm“, „UKW“. Was
ein Skript liest und schreibt, bleibt der Wert darunter (`0`, `Off`, `FM`); nur Namen, die das Gerät
oder du vergeben habt (Eingänge, Szenen, Klangprogramme), behalten die Wörter des Geräts.

## `info` — was der Adapter über das Gerät weiß

`info.model`, `info.firmware`, `info.ip`, `info.connection` (ist das Gerät erreichbar) und
`info.transports.ynca` / `.yxc` / `.xml` — welche Protokolle geantwortet haben. Siehe
[Protokolle](Protokolle).

## `player` — was gerade läuft

**Ein Block je Zone**, und er beschreibt immer das, was diese Zone gerade hört — egal ob das der
Tuner, Spotify, ein Server oder das CD-Laufwerk ist. Du musst nicht je Quelle woanders nachsehen.

- **Läuft gerade:** `player.artist`, `player.album`, `player.track`, `player.albumArt` (die
  Webadresse des Titelbilds), `player.source` (der Name des Eingangs, z. B. `NET RADIO`)
- **Transport:** `player.playback` (die ioBroker-Codes: 0 Pause, 1 Play, 2 Stop), `player.next`,
  `player.prev`, `player.repeat` (0 aus, 1 einer, 2 alle), `player.shuffle` — Wiederholen und Zufall
  sind schreibbar, wo das Gerät sie annimmt; auf einem Receiver von vor 2010 zeigt der Block bei einer
  Radioquelle auch `player.station`
- **Zeiten:** `player.elapsedTime` und `player.totalTime` als **Zahl in Sekunden** (für Widgets),
  `player.elapsedTimeText` und `player.totalTimeText` als lesbarer Text (`1:23`)
- **Blättern:** `player.browse.*` spiegelt das Medien-Menü des Geräts — acht sichtbare Zeilen,
  `selectLine` wirkt wie OK auf der Fernbedienung, `path` läuft mit einem Schreibvorgang einen ganzen
  Pfad ab, z. B. `Bookmarks>Radio Paradise`; auf MusicCast-Geräten spielt `player.browse.playLine` einen ganzen
  Ordner ab (ein Album, eine Playlist), wo das Gerät es erlaubt
- **Je Quelle:** `player.netPlayer.*` (Favoriten, zuletzt gehört, Playlisten, dazu `player.netPlayer.playError` /
  `player.netPlayer.playMessage` — die eigene Meldung des Geräts, warum etwas nicht spielt), `player.cd.*` (das
  Laufwerk, auch auf MusicCast-Receivern mit CD-Laufwerk), `player.bluetooth.*` (Kopplung), `player.airplay.*`, und auf Receivern mit YNCA ein Block je
  Netzwerkquelle — `player.netRadio.*`, `player.server.*`, `player.usb.*`, `player.napster.*`, `player.spotify.*`:
  `preset` ruft den gespeicherten Favoriten der Quelle per Nummer ab, `presetSave` speichert, was gerade spielt,
  `player.netRadio.bookmark` merkt den Sender vor
- **Listen als einzelne Datenpunkte:** jeder Favorit, jeder zuletzt gehörte Eintrag und jede Playlist
  ist ein eigener Ordner — `player.netPlayer.favourites.1.name` / `.input`,
  `player.netPlayer.recentItems.1.name` und `player.netPlayer.recentItems.1.input`,
  `player.netPlayer.playlistNames.1.name` — neben der JSON-Liste, ein
  Skript liest also einen Wert statt zu zerlegen. `player.netPlayer.presetSave` und
  `player.netPlayer.presetClear` speichern und löschen einen Favoriten, `player.netPlayer.playErrorText`
  sagt in Worten, warum etwas nicht spielt — mit den Worten des Geräts, wo es welche liefert, `player.netPlayer.playPosition` springt im Titel,
  `player.netPlayer.queueLength` / `player.netPlayer.queuePosition` sagen, wo in der Warteschlange es steht, und
  `player.netPlayer.queueTracks.1.name` … trägt je einen Titel der Warteschlange

## `tuner` — Radio

Ein Band, eine Frequenz, ein Preset für AM, FM und DAB: `tuner.band`, `tuner.frequency` (immer in
kHz), `tuner.preset`, dazu `tuner.presetUp` / `presetDown` / `presetSave` und `tuner.presetClear`,
`tuner.searchUp` und `tuner.searchDown` (nächsten Sender suchen) und `tuner.presets` als JSON-Liste. Jeder
gespeicherte Sender ist auch ein eigener Ordner — `tuner.storedStations.fm.1.name` / `.frequency` /
`.band` (je Band ein Ordner, wo das Gerät sie je Band führt, z. B. `tuner.storedStations.dab.1.name`,
`tuner.storedStations.dab.1.frequency`, `tuner.storedStations.dab.1.band`). Die RDS-Texte stehen in `tuner.rdsService` / `rdsText` / `rdsTextB` / `rdsProgramType` —
nur die, die der Tuner wirklich liefert. Was wirklich DAB-spezifisch ist (Service, Ensemble, DLS,
Qualität, Suchlauf), liegt unter `tuner.dab.*`, mit `tuner.dab.serviceUp` / `tuner.dab.serviceDown` zum
Weiterschalten der Services. Bei DAB lässt sich die Frequenz nicht schreiben; ein Schreibversuch
zeigt wieder den aktuellen Wert.

## `sound` — Klang und Verarbeitung

Klangregelung (`sound.bass`, `sound.treble`, `sound.subwooferTrim`, `sound.balance`, dazu
`sound.toneMode`, wo das Gerät zwischen automatischem und manuellem Klang umschaltet), der Equalizer
unter `sound.equalizer.*`, Dialog (`sound.dialogueLevel`, `sound.dialogueLift`), die
Verarbeitungs-Schalter (`sound.direct`, `sound.pureDirect`, `sound.enhancer`, `sound.extraBass`,
`sound.adaptiveDrc`, `sound.clearVoice`, `sound.surroundDecoder`, `sound.surround3d`), die
MusicCast-Link-Einstellungen (`sound.linkControl`, `linkAudioDelay`, `linkAudioQuality`) und — auf
MusicCast-Geräten — das aktuelle Audio-Signal unter `sound.signal.*` (Format, Bitrate, Abtastrate).
Beschreibbar ist jeder davon, wo das Gerät einen Weg zum Setzen meldet. Bässe und Höhen sind auf jedem
Protokoll Dezibel; auf einem reinen MusicCast-Gerät behält `sound.subwooferTrim` die eigenen Stufen des
Geräts, weil die Größe einer Stufe je Modell anders ist und keine Spezifikation sie nennt.
`sound.adaptiveDrc` ist ein Schalter.

MusicCast-Geräte, die sie melden, bieten außerdem `sound.surroundAI` und für Auro-3D `sound.auro3dMode`,
`sound.auroMaticPreset` und `sound.auroMaticStrength`. `sound.contentsDisplay` schaltet die Titelinformationen im
Display des Geräts. `hdmi.videoPreset` wählt eines der im Receiver gespeicherten Video-Presets.

Bei Receivern von 2008 bis 2011, die diese Funktionen nicht selbst nennen, fragt der Adapter jede einzeln ab — Klangregelung,
Pure Direct, Adaptive DRC, CINEMA DSP 3D, Dialoganhebung, Party-Modus, Video-Preset — und legt den Datenpunkt nur an, wenn der
Receiver antwortet.

## `multiroom` — Zonen und Gruppen

- **Zonen:** `multiroom.zone2` … `zone4`, jede mit eigenem Power, Eingang, Szenen und Player-Block (eine
  Zone ohne Medien-Eingang bekommt keinen Player-Block), Zone 2 und 3 auch mit Lautstärke und Stummschalten. Zone 4 ist bewusst dünn — Power, Eingang, Sleep und Szenen
  ist alles, was irgendein Modell dort anbietet.
- **Alle Zonen auf einmal:** `multiroom.masterPower`, `multiroom.party`, `multiroom.partyVolumeUp` /
  `Down`
- **Zone B:** `multiroom.zoneB.*` auf Receivern mit einer zweiten Lautsprecher-Zone — benannt wie jede
  Zone (`power`, `mute`, `volume`, `zoneName`), dazu `volumeSync`, wo das Gerät es anbietet
- **MusicCast-Gruppe:** `multiroom.group.*` — Rolle (Server, Client oder keine, so wie die Gruppe
  wirklich ist), Name (beschreibbar), `multiroom.group.status` (baut auf, läuft, löst auf), verbundene
  Geräte, `linkDevice` und `leave` zum Bilden und Auflösen von Gruppen. Beim Verbinden wird die
  beitretende Zone auf MusicCast Link geschaltet; der Aufbau kann ein paar Minuten dauern, `status`
  sagt, wann die Gruppe läuft. Eine Client-Zone, die von MusicCast Link wegschaltet, verlässt die Gruppe.

## Die kleineren Ordner

| Ordner | Was drin ist |
|---|---|
| `scene` | `scene.recall` (beschreibbar per Nummer oder Titel; eine Szene ohne Titel zeigt ihre Nummer), `scene.list` als JSON mit allen Plätzen und je Szene mit Titel ein Datenpunkt: `scene.title1`, `scene.title2`, `scene.title3`, `scene.title4` … |
| `clock` | Uhr und Wecker der MusicCast-Radiowecker: Zeitabgleich, 12-/24-Stunden-Anzeige und der Wecker — schreibbar, wo das Gerät es annimmt |
| `hdmi` | die HDMI-Ausgänge und Standby-Through |
| `remote` | `remote.cursor` und `remote.menu` — die Bildschirm-Fernbedienung: hoch, runter, links, rechts, OK, zurück, Home; Zonen mit eigener Fernbedienung tragen sie unter `multiroom.zone2.remote.*` |
| `advanced` | Werte der Setup-Ebene: `advanced.maxVolume`, Lautsprecher-Einstellungen (`advanced.speakers.*`, Lautsprecher A/B, Muster), `advanced.irSensor`, `advanced.displayBrightness`, Auto-Standby |

## Ganze Gruppen abschalten

In den Instanz-Einstellungen gibt es den Abschnitt **Datenpunkte**: Wiedergabe & Browsen, Tuner,
Multiroom, HDMI, Szenen, Klang, Erweitert, Uhr & Wecker. Eine abgeschaltete Gruppe wird aus dem Baum
entfernt und gar nicht erst abgefragt, was auch den Start beschleunigt. Der Verstärker-Kern bleibt
immer.

## Ein erwarteter Datenpunkt fehlt?

Fast immer hat das Gerät die Fähigkeit nicht — siehe [Geräte](Geraete) und [Protokolle](Protokolle).
Hat dein Gerät sie eindeutig, mach bitte ein
[Issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) auf, mit Modellname,
Adapter-Version und dem Inhalt von `info.transports.*`.
