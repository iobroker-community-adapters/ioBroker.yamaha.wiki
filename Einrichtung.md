[English](Setup) | **Deutsch**

# Einrichtung

Die Kurzfassung steht in der [Adapter-Dokumentation](https://github.com/iobroker-community-adapters/ioBroker.yamaha/blob/master/docs/de/README.md), die im Admin angezeigt wird. Diese Seite erklärt, was darunter passiert — nützlich, wenn etwas nicht so aussieht, wie du es erwartest.

## Brauche ich diese Seite?

Lies weiter, wenn ein Gerät nicht gefunden wurde, wenn nur ein Teil deines Receivers auftaucht, oder
wenn du verstehen willst, warum der erste Start eine Weile dauert.

## Was beim ersten Start passiert

1. **Suche** — der Adapter schickt eine Netzwerksuche (SSDP) los und fragt jedes antwortende Gerät,
   wer es ist. Geräte, die du von Hand eingetragen hast, starten sofort und warten nie auf die Suche.
2. **Alle drei Protokolle werden parallel versucht** — YNCA, MusicCast und XML. Was antwortet, wird
   genutzt; ein Protokoll, das stumm bleibt, taucht einfach nicht auf.
3. **Das Gerät wird gefragt, was es kann.** Das ist der Teil, der bei einem Receiver Zeit kostet: der
   Adapter fragt Funktion für Funktion. Rechne beim Erstkontakt mit etwa **einer halben Minute**.
4. **Das Ergebnis wird je Gerät gemerkt.** Der nächste Start nutzt es und ist schnell. Das Gedächtnis
   wirft sich von selbst weg, wenn sich Modell oder Firmware ändern — oder wenn ein Adapter-Update
   die Fragerei selbst ändert.

## Welches Protokoll nutzt mein Gerät?

Sieh unter `<gerät>.info.transports.*` nach — ein Schalter je Protokoll, `true` wenn es geantwortet
hat:

| Was du siehst | Was es bedeutet |
|---|---|
| nur `ynca: true` | ein Netzwerk-AV-Receiver, etwa 2010–2020, ohne MusicCast |
| `ynca: true` + `yxc: true` | ein MusicCast-AV-Receiver — der Normalfall ab ca. 2015 |
| nur `yxc: true` | ein Lautsprecher, eine Soundbar oder ein CD-Receiver |
| nur `xml: true` | ein Receiver von vor ca. 2010 |
| alles `false` | das Gerät hat gar nicht geantwortet — siehe [Fehlersuche](Fehlersuche) |

Du wählst nie ein Protokoll aus. Jeder Datenpunkt wird von dem bedient, das ihn am besten meldet, und
ein Wert, den du schreibst, geht an das Protokoll, das ihn wirklich setzen kann. Mehr dazu auf
[Protokolle](Protokolle).

## Geräte, die nicht automatisch gefunden werden

Ein Receiver von vor etwa 2010 antwortet auf keine Netzwerksuche und **muss** mit seiner IP-Adresse
von Hand eingetragen werden. Dasselbe gilt immer dann, wenn das Gerät in einem anderen Netzsegment
sitzt als ioBroker, denn die Suche überschreitet keine Subnetz-Grenzen.

Gib einem von Hand eingetragenen Receiver eine **feste Adresse** im Router — einer getippten Adresse
kann der Adapter nicht folgen. Ein gefundenes Gerät erkennt er an seiner Seriennummer und folgt ihm,
wenn sich seine Adresse ändert.

## Gefundene Geräte, eingetragene Geräte und die Karten

Wie eingetragene und gefundene Geräte nebeneinander laufen, was die Einstellung **Netzsuche nach
Geräten** bewirkt und was die Gerätekarten zeigen und bearbeiten lassen, gehört zur Einrichtung — es
steht in der [Adapter-Dokumentation](https://github.com/iobroker-community-adapters/ioBroker.yamaha/blob/master/docs/de/README.md). Darunter gilt eine Regel: **Die Objekt-Id ist das
Modell des Geräts und das Ende seiner Seriennummer** (`rx-v6a-1a2b`), einmal festgelegt und nie
geändert — was du eintippst, ist der Anzeigename; eine Umbenennung kostet dich also nie Datenpunkte,
Verläufe oder VIS-Verknüpfungen. Jedes Gerät trägt seinen Platz in der Liste in seinem eigenen
Geräteobjekt; ein Gerät auf seiner Karte hinzufügen, ändern oder löschen startet deshalb nichts neu.

## Die Einstellung „XML-Abfrageintervall (Sekunden)"

Das XML-Protokoll meldet Änderungen nicht von selbst, deshalb fragt der Adapter sie in Abständen ab —
standardmäßig alle 60 Sekunden, einstellbar von 30 bis 300. Bei Receivern von vor 2010 betrifft das alle
Werte; bei Receivern, die auch YNCA oder MusicCast sprechen, nur die wenigen Datenpunkte, die XML liefert,
alles andere kommt sofort.

## Die Einstellung „Netzwerk-Interface"

Diese Einstellung bestimmt, welche Netzwerkkarte der Adapter nutzt — die **Suche**, jede Verbindung zu
einem Receiver und den MusicCast-Ereignisport. Wenn du mehrere Netzwerkkarten hast und die Suche nichts
findet, ist das Benennen der richtigen Karte hier meist die Lösung. Eine Adresse, die dieser Rechner
nicht hat, wird mit einer Warnung im Log übergangen, und der Adapter nutzt jede Karte. Der daneben
angezeigte MusicCast-Ereignisport ist vom Protokoll festgelegt und lässt sich nicht ändern.
