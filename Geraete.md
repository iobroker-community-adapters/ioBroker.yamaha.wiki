[English](Devices) | **Deutsch**

# Geräte

Es gibt in diesem Adapter **keine Liste unterstützter Modelle**, und das ist Absicht. Er fragt jedes
Gerät, was es kann, und baut den Objektbaum aus der Antwort. Ein Modell, das nie jemand getestet hat,
funktioniert — solange es eines der drei Protokolle spricht.

## Brauche ich diese Seite?

Lies weiter, wenn du wissen willst, was deine Geräteklasse kann, oder warum ein erwarteter Datenpunkt
fehlt.

## Was die einzelnen Klassen mitbringen

| Klasse | Beispiele | Protokolle | Was du bekommst |
|---|---|---|---|
| **AV-Receiver** | RX-V, RX-A, RX-S, TSR, HTR, CX-A | YNCA, ab ca. 2015 auch MusicCast | alles: Zonen, Surround, HDMI, Szenen, Tuner, Medien |
| **Stereo-Receiver / Verstärker** | R-N, WXA, WXC, A-S, NP, XDA | MusicCast, ältere YNCA | kein Surround, kein HDMI — diese Datenpunkte erscheinen gar nicht erst |
| **Funk-Lautsprecher** | MusicCast 20/50, WX, ISX | MusicCast | Wiedergabe, Multiroom, einen Tuner nur, wo das Modell einen hat (z. B. ISX); eine Zone |
| **Soundbar** | YSP, YAS, ATS, SR-B | MusicCast | Wiedergabe, Klangprogramme; eine Zone |
| **CD-Receiver / Netzwerkplayer** | CRX, MCR, CD-NT | MusicCast | Wiedergabe samt CD-Laufwerk |
| **Receiver vor ca. 2010** | RX-V ab etwa 2008 | XML | Ein/Aus, Lautstärke, Eingang, Klangprogramm, Klangregelung und die Klang-Schalter, auf die der Receiver antwortet, was gerade läuft, das Menü der Netzwerkquellen; ein älterer Dialekt mit weniger Detail |

## Warum der Receiver deines Nachbarn andere Datenpunkte hat

Zwei Receiver desselben Alters können sich unterscheiden, weil der Adapter **nur anlegt, was das
Gerät bestätigt**. Ein paar Fälle, die regelmäßig Fragen auslösen:

- **Zonen.** Zone 2, 3 und 4 erscheinen nur, wenn das Gerät für sie antwortet. Zone 4 ist die kleine:
  Power, Eingang, Sleep, ihre Szenen und der Player-Block für das, was sie spielt — keine Lautstärke und kein
  Stummschalten, auf keinem Modell.
- **Eingänge.** Das Auswahlmenü enthält die Liste, die dein Receiver meldet, nicht einen Katalog von
  allem, was Yamaha je ausgeliefert hat. Buchsen, die du am Gerät oder in der MusicCast-App
  umbenannt hast, erscheinen unter **deinem** Namen — auch eine spätere Umbenennung, bei der
  nächsten Verbindung; geschrieben wird darunter weiter der Protokollwert, damit Skripte nicht
  brechen. Der Name des Geräts selbst folgt der App genauso.
- **Klangprogramme.** Dasselbe Prinzip — die Liste kommt vom Gerät.
- **Tuner.** DAB, FM, AM und HD Radio sind getrennte Fähigkeiten. Ein Gerät ohne DAB hat keinen
  Ordner `tuner.dab`.

## Geräte mit mehreren Zonen

Jede Zone bekommt ihren eigenen Ordner unter `multiroom.zoneN` mit eigenem Power, Lautstärke, Eingang
und Player-Block. Was für das ganze Gerät gilt — Party-Modus, Master-Power, die MusicCast-Gruppe —
steht direkt in `multiroom` und ist mit „(alle Zonen)" gekennzeichnet.

## Hilf uns, dein Gerät besser zu unterstützen

Fehlt ein Datenpunkt, den dein Gerät eindeutig hat, mach ein
[Issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) auf mit:

1. dem **genauen Modellnamen** und der Adapter-Version,
2. dem Inhalt von `<gerät>.info.transports.*`,
3. dem, was das Gerät auf seinem eigenen Display oder in der App für die fehlende Sache anzeigt.

Das reicht meist, um zu unterscheiden, ob das Gerät die Fähigkeit meldet und der Adapter sie falsch
liest — oder ob das Gerät sie nie erwähnt.
