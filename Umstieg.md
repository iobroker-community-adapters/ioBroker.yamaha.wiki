[English](Upgrade) | **Deutsch**

# Umstieg

> ### ⚠️ Zuerst lesen, wenn du auch den `musiccast`-Adapter nutzt
>
> **Deinstalliere den `musiccast`-Adapter, BEVOR du updatest.** Nicht danach — vorher.
>
> Dieser Adapter ersetzt `musiccast`. Wenn beide weiterlaufen, sprechen zwei Adapter denselben
> Receiver an: beide fragen ihn ab, beide schalten ihn, und du hast zwei Objektbäume, die für
> dieselbe Sache verschiedene Werte zeigen. Lösche die `musiccast`-Instanz im ioBroker-Admin, dann
> update.

## Welcher Fall bist du?

| Du nutzt aktuell | Weiter bei |
|---|---|
| `yamaha` 0.5.x (der alte Adapter) | [Von yamaha 0.5.x](#von-yamaha-05x) |
| `musiccast` | [Von musiccast](#von-musiccast) |
| `yamaha` 1.x, 2.x oder 3.0 | [Von 1.x, 2.x oder 3.0](#von-1x-2x-oder-30) |

---

## Von yamaha 0.5.x

### Worauf du dich einstellen musst

**Jeder Datenpunkt hat einen neuen Pfad.** Skripte, VIS-Bindungen, Alexa-/Google-Verknüpfungen und
Aufzeichnungen, die auf die alten Pfade zeigen, funktionieren nicht mehr. Das ist kein Fehler, den
man wegkonfigurieren kann — der alte Baum ist weg.

**Du bekommst sechs Dialoge hintereinander.** Der Adapter meldet jede Baum-Änderung seit deiner
Version: je einen für 1.0.0, 2.0.0, 2.2.0, 2.8.0, 3.0.0 und 3.1.0. Bestätige alle sechs. Sie sagen
dasselbe wie diese Seite.

**Deine IP-Adresse wird übernommen.** Der alte Adapter hatte ein Gerät in den Einstellungen, der neue
hat eine Geräteliste. Die Adresse wandert beim ersten Start von selbst hinüber — du musst sie nicht
neu eintragen. Diese Zeile gilt als übernommen, nicht als getippt: der Adapter folgt dem Receiver zu
einer neuen Adresse und lässt die Netzsuche für ihn an. Soll deine Liste allein bestimmen, stell die
Netzsuche auf **Nie**; der Löschknopf auf der Karte entfernt das Gerät endgültig.

**Die alten Datenpunkte werden gelöscht, nicht liegen gelassen.** Der Ordner `system`, die flachen
Ordner `zone2`/`zone3`/`zone4` und alles darunter verschwinden beim ersten Start. Der Adapter lässt
keine Leichen zurück.

### Geh in dieser Reihenfolge vor

1. **Schreib auf, was du benutzt.** Öffne deine Skripte und VIS-Ansichten und notiere, welche
   yamaha-Datenpunkte darin vorkommen. Das ist der einzige Schritt, den du nicht nachholen kannst —
   nach dem Update ist der alte Baum weg und du kannst nicht mehr nachsehen, was dort stand.
2. **Deinstalliere `musiccast`**, falls vorhanden (siehe Kasten oben).
3. **Update den Adapter** im ioBroker-Admin.
4. **Warte den ersten Start ab.** Der Adapter fragt deinen Receiver Funktion für Funktion, was er
   kann — in dem Tempo, das die Yamaha-Spezifikation erlaubt. Bei einem Receiver dauert das etwa eine
   halbe Minute. Starte ihn zwischendurch nicht neu.
5. **Sieh dir den neuen Baum an.** Dein Receiver ist jetzt ein Geräte-Knoten mit thematischen
   Ordnern. Such die Datenpunkte aus Schritt 1 an ihrem neuen Platz — siehe
   [Datenpunkte](Datenpunkte).
6. **Zieh deine Skripte und Ansichten nach.**

### Wo was hingewandert ist

| Der alte Adapter hatte | Jetzt |
|---|---|
| alles flach unter der Instanz | ein Geräte-Knoten je Receiver, darunter thematische Ordner |
| `system.*` | aufgeteilt: Modell und Firmware nach `info`, HDMI nach `hdmi`, Lautsprecher nach `advanced` |
| `zone2` · `zone3` · `zone4` | `multiroom.zone2` · `multiroom.zone3` · `multiroom.zone4` |
| je Quelle ein Block Wiedergabe-Zustände | EIN `player`-Block je Zone, der zeigt was gerade läuft |
| `Commands` · `Realtime` | weg — die normalen Datenpunkte sind direkt beschreibbar |

Ein vollständiger Gang durch die Gruppen steht auf der Seite [Datenpunkte](Datenpunkte).

### Wenn du zurück willst

Installiere 0.5.4 erneut über den ioBroker-Admin (Adapterliste → yamaha → Versionsauswahl). Der neue
Baum bleibt als Leiche stehen; lösche das Objekt `yamaha.0` im Objektbrowser, bevor du die alte
Version startest, sonst hast du beide.

---

## Von musiccast

`musiccast` und `yamaha` sind zwei verschiedene Adapter mit zwei verschiedenen Namensräumen
(`musiccast.0.…` gegenüber `yamaha.0.…`). Es gibt keine automatische Übernahme, und dieser Adapter
fasst den anderen nie an — den Umzug machst du selbst.

1. **Installiere `yamaha`** und lass die Geräteliste leer. Der Adapter findet MusicCast-Geräte im
   Netz von selbst.
2. **Sieh dir den neuen Baum an.** Alles, was dein MusicCast-Gerät kann, steht unter
   `yamaha.0.<gerät>`. Ist dein Gerät zusätzlich ein AV-Receiver, bekommst du jetzt deutlich mehr als
   vorher, weil der Adapter zusätzlich YNCA mit ihm spricht.
3. **Zieh Skripte und Ansichten** auf die neuen Pfade um — siehe [Datenpunkte](Datenpunkte).
4. **Lösche die `musiccast`-Instanz.** Nicht vor diesem Schritt, damit du vergleichen kannst — aber
   lass sie nicht dauerhaft laufen: zwei Adapter an einem Gerät kommen sich in die Quere.

## Von 1.x, 2.x oder 3.0

Ganz normal updaten. Der Adapter meldet jede Baum-Änderung mit einem Dialog und räumt hinter sich
auf. Sechs Änderungen sind es wert, sie zu kennen:

- **2.2.0** — `player.elapsedTime` und `player.totalTime` wurden Zahlen in Sekunden. Die lesbare Form
  (`1:23`) steht seither in `player.elapsedTimeText` und `player.totalTimeText`.
- **2.8.0** — `volume` trägt jetzt die Skala, die dein Receiver selbst anzeigt, und der Bereich ist
  das, was der Receiver annimmt. Auf einem MusicCast-Receiver mit Zahlen-Anzeige ändert das den Wert:
  wo ein Skript bisher `-39` geschrieben hat, schreibt es jetzt `41,5`. Die Datenpunkte
  `actualVolume`, `actualVolumeMode` und `inputText` fallen weg; `volume` und `input` tragen dieselbe
  Auskunft. Erwartet dein Widget 0–100, schalte im Bearbeiten-Dialog der Karte dieses Receivers
  **Lautstärke als 0–100 %** ein.
- **3.0.0** — jedes Gerät bekommt einmalig eine neue Objekt-Id: sein Modell und das Ende seiner
  Seriennummer, zum Beispiel `yamaha.0.rx-v6a-1a2b` statt `yamaha.0.Yamaha_RX-V6a` oder
  `yamaha.0.B_ro`. Der Adapter zieht den ganzen Baum selbst um — Werte, Aufzeichnungs-Einstellungen,
  Räume, Funktionen und Aliase gehen mit, aufgezeichnete Verläufe laufen in ihrer bisherigen Reihe
  weiter. Ein Gerät, das beim Update aus ist, zieht beim nächsten Start um, nachdem es geantwortet
  hat; das Log nennt jeden Umzug. Skripte, VIS-Ansichten und andere Adapter, die die alten Ids
  verwenden, brauchen die neuen. Danach nicht auf 2.x zurückgehen: 2.x leitet die Id wieder aus dem
  Namen ab, ein gefundenes Gerät und eine vom alten Adapter übernommene Zeile bekämen einen zweiten,
  leeren Baum neben dem umgezogenen.
- **3.1.0** — `player.playback` folgt dem ioBroker-Standard: `0` Pause, `1` Play, `2` Stop (bis 3.0:
  `0` Play, `1` Stop, `2` Pause). Ein Skript, das die Zahl vergleicht, braucht die neuen Codes; eines,
  das `player.play` / `pause` / `stop` drückt, ist nicht betroffen. `player.source` zeigt auch auf
  MusicCast-Geräten den Namen des Eingangs (`NET RADIO`, `Spotify`), wo bisher die MusicCast-Kennung
  (`net_radio`) stand.
- **3.3.0** — jeder Datenpunkt sieht gleich aus, egal welches Protokoll ihn bedient.
  `sound.adaptiveDrc` ist ein Schalter (`Auto` → `true`; ein Skript, das `Auto` schreibt, funktioniert
  weiter). `sleep` ist auf jedem Receiver ein Auswahlmenü — auf einem reinen MusicCast-Gerät standen
  bisher Minuten darin (`30` → `30 min`). Bässe und Höhen sind überall Dezibel. Die Datenpunkte
  `advanced.inputNames.*` fallen weg: die Eingangsnamen sind die Beschriftungen des `input`-Auswahlmenüs,
  auf jedem Protokoll. Der Name von Zone B zieht von `multiroom.zoneB.name` nach
  `multiroom.zoneB.zoneName`, wie bei jeder Zone. Der erste Start liest jeden Receiver neu ein, das kann
  je Receiver ein paar Minuten dauern.
- **3.5.0** — braucht js-controller 8.0.2 und Admin 8.3.27 oder neuer. Die Geräteliste zieht aus den Instanz-Einstellungen in die Geräteobjekte: ein Gerät auf
  seiner Karte hinzufügen, ändern oder löschen startet den Adapter nicht mehr neu. Der erste Start zieht
  die Liste um und startet einmal neu. Danach nicht auf 3.4.0 oder älter zurückgehen: diese Versionen finden eine leere
  Geräteliste und löschen die Bäume der eingetragenen und der seit dem Update gefundenen Geräte.
  Datenpunkte der Zonen 2 bis 4 und der Zone B tragen ihre Zone im Namen („Zone 2 Stumm“, die Ids
  bleiben), `advanced.yncaPort` fällt weg, und der erste Start liest jeden Receiver neu ein. Bekommt ein Gerät seine
  neue Id, ziehen Aliase darauf mit. Was mit einem aufgezeichneten Datenpunkt
  geschieht, den der Adapter nicht mehr anbietet, ist jetzt eine Einstellung: **Datenpunkte mit Aufzeichnung löschen**.

## Kommst du nicht weiter?

[Fehlersuche](Fehlersuche) deckt die üblichen Symptome ab. Steht dein Problem nicht dabei, mach ein
[Issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) auf — mit
Adapter-Version, genauem Modellnamen und dem, was du siehst.
