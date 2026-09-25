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

## Von Hand eingetragene und gefundene Geräte nebeneinander

Beide laufen zusammen: die laufende Menge ist die Vereinigung deiner Liste und der Geräte, die die Suche
gefunden hat, und eine Einstellung entscheidet, ob überhaupt gesucht wird:

| **Netzsuche nach Geräten** | Was passiert |
|---|---|
| _Automatisch (solange die Liste leer ist)_ — die Vorgabe | sucht, solange du nichts eingetragen hast; eine Liste, die nur die aus dem alten Adapter übernommene Zeile enthält, gilt als leer |
| _Immer_ | sucht zusätzlich zu den eingetragenen Geräten — Mischbetrieb |
| _Nie_ | nur deine Liste, keine Suche |

**Ein gefundenes Gerät, nach dem nicht mehr gesucht wird, behält seinen Objektbaum**: seine Datenpunkte
bleiben mit ihrer Historie stehen und werden nur als offline gekennzeichnet, und eine Zeile im Log sagt,
warum das Gerät still ist. Endgültig entfernt es allein der Löschknopf auf seiner Karte — was Löschen
tut und wie ein Gerät wieder zugelassen wird, steht in der [Fehlersuche](Fehlersuche).

## Die Gerätekarten

**Jede Karte zeigt ein Lautsprecher-Symbol** für die Lautstärke: mit eingeschaltetem **Lautstärke als 0–100 %**
ein Lautsprecher mit Prozentzeichen und darunter die aktuelle Lautstärke der Hauptzone, sonst der Lautsprecher
allein — so siehst du auf einen Blick, welche Skala die Lautstärke-Datenpunkte eines Receivers tragen.

**Jede Karte lässt sich bearbeiten**, auch eine gefundene — Name, Adresse und der Prozent-Schalter. Zwei
Dinge sind dabei wichtig:

- Gibst du einem gefundenen Receiver im Router eine **feste Adresse** und trägst sie ein, **wandert** das
  Gerät in deine Liste. Ab da gilt es als von Hand eingetragen und die Suche lässt es in Ruhe. Das ist
  der vorgesehene Weg — und der Grund, warum die Adresse eines gefundenen Geräts überhaupt änderbar ist.
- **Die Objekt-Id ist das Modell des Geräts und das Ende seiner Seriennummer** (`rx-v6a-1a2b`), und sie
  ändert sich nie, egal was du tippst — was du tippst, wird der Anzeigename. Umbenennen kostet dich also
  nie die Datenpunkte, ihre Historie oder deine VIS-Bindungen. Zwei Geräte desselben Modells bekommen
  zwei Ids; ein Gerät, das keine Seriennummer meldet, heißt nach seinem Modell (`rx-v473`, `rx-v473-2`).

## Die Einstellung „Netzwerkschnittstelle"

Diese Einstellung bestimmt, über welche Netzwerkkarte die **Suche** rausgeht. Wenn du mehrere
Netzwerkkarten hast und die Suche nichts findet, ist das Benennen der richtigen Karte hier meist die
Lösung. Der daneben angezeigte MusicCast-Ereignisport ist vom Protokoll festgelegt und lässt sich nicht
ändern.
