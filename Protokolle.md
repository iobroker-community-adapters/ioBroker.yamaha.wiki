[English](Protocols) | **Deutsch**

# Protokolle — warum dein Gerät mehr oder weniger kann als ein anderes

## Brauche ich diese Seite?

Lies weiter, wenn du dich wunderst, warum ein anderer Yamaha Datenpunkte zeigt, die deiner nicht hat,
warum manche Werte sofort aktuell sind und andere verzögert, oder was dir `info.transports.*` sagt.

Du musst nie ein Protokoll auswählen. Das regelt der Adapter. Diese Seite erklärt nur, was dahinter
steckt.

## Yamaha hat über fünfzehn Jahre drei Steuerwege gebaut

Jeden davon gibt es noch in Geräten da draußen, und sie können unterschiedlich viel:

| | **XML** | **YNCA** | **MusicCast** |
|---|---|---|---|
| Geräte | vor ca. 2010 | Netzwerk-AV-Receiver ca. 2010–2020 | alles ab ca. 2015 |
| Ein/Aus, Lautstärke, Mute, Eingang | ✅ | ✅ | ✅ |
| Klangprogramme | ✅ | ✅ | ✅ |
| Zonen 2/3/4 | ✅ | ✅ | ✅ |
| Tuner (FM/AM) | eingeschränkt | ✅ | ✅ |
| DAB | — | ✅ | ✅ |
| Was gerade läuft (Interpret, Album, Cover) | ✅ | eingeschränkt | ✅ |
| Im Medien-Menü blättern | ✅ | ✅ | ✅ |
| CD-Laufwerk | — | — | ✅ |
| Multiroom-Gruppen | — | — | ✅ |
| Meldet Änderungen von selbst | — | ✅ | ✅ |

„Meldet Änderungen von selbst" ist das, was du im Alltag merkst: bei MusicCast und YNCA bekommt der
Adapter Bescheid, wenn sich am Gerät etwas ändert. Ein reines XML-Gerät muss in Abständen gefragt
werden — was du am Receiver selbst umstellst, erscheint dort also verzögert.

## Dein Gerät spricht eins bis drei davon — und der Adapter nutzt alle

Der Adapter sucht sich nicht eines aus und ignoriert den Rest. Er verbindet sich über alles, was
antwortet, und baut daraus **einen** Objektbaum. Jeder Datenpunkt wird von dem Protokoll bedient, das
ihn am besten meldet, und ein Wert, den du schreibst, geht über das, welches ihn wirklich setzen
kann.

Deshalb bekommst du bei einem MusicCast-AV-Receiver am meisten: YNCA liefert die Steuer-Basis,
MusicCast legt Medien, Tuner-Details und Multiroom obendrauf.

## Wenn eines davon nicht mehr antwortet

Der Adapter lernt **einmal**, welches Protokoll welchen Datenpunkt bedient, und behält das — ein
Receiver ändert nicht, was er kann. Fällt ein Protokoll aus, oder alle, weil der Receiver stromlos
ist, ändert sich kein Datenpunkt: nichts wird neu geschrieben, keine Liste geleert, nichts wandert zu
einem anderen Protokoll.

Ein Wert, den du schreibst, während das zuständige Protokoll nicht verbunden ist, oder den der
Receiver darüber ablehnt, geht über ein anderes Protokoll, das ihn **gleich** versteht — gleicher Typ,
gleiche Einheit, gleiche Werte. Gibt es keines, wird er nicht gesendet. Ein Tastendruck oder ein
Schritt wird nie ein zweites Mal gesendet.

## Wann der Adapter den Receiver neu einliest

Nach einem Adapter-Update und nach einem Firmware-Update des Receivers. Bei einem Firmware-Update steht
im Log `new firmware found (alt → neu) — reading the receiver again, this can take a few minutes` und
danach die gewohnte `ready`-Zeile. Eingelesen wird bei eingeschaltetem Receiver — bis dahin bleibt
jeder Datenpunkt, wie er ist. Nur dieses Einlesen darf einen Datenpunkt entfernen, den der Receiver
nicht mehr hat.

## Welche sind bei deinem Gerät aktiv?

Sieh unter `<gerät>.info.transports.*` nach — ein Schalter je Protokoll, `true` wenn es geantwortet
hat:

| Was du siehst | Was du hast |
|---|---|
| nur `ynca` | ein Netzwerk-AV-Receiver, etwa 2010–2020, ohne MusicCast |
| `ynca` + `yxc` | ein MusicCast-AV-Receiver — der Normalfall ab ca. 2015 |
| `ynca` + `yxc` + `xml` | ein Receiver, der alle drei spricht; du bekommst alles |
| nur `yxc` | ein Lautsprecher, eine Soundbar oder ein CD-Receiver |
| nur `xml` | ein Receiver von vor ca. 2010 |
| alles `false` | das Gerät hat nicht geantwortet — siehe [Fehlersuche](Fehlersuche) |

## Was fehlt, wenn ein Gerät nur eines spricht

- **Nur XML:** kein DAB, kein Multiroom. Werte werden abgefragt, am
  Gerät vorgenommene Änderungen erscheinen also verzögert. Den Abstand stellst du mit dem
  **XML-Abfrageintervall** in den Instanz-Einstellungen ein.
- **Nur MusicCast (Lautsprecher, Soundbar, CD-Receiver):** keine Surround-Verarbeitung, kein HDMI,
  meist eine Zone. Das liegt am Gerät, nicht am Adapter.
- **Nur YNCA:** kein Cover, keine Multiroom-Gruppen, und das Medien-Menü ist schlichter.

Ein fehlender Datenpunkt ist fast immer ein Gerät, das die Fähigkeit nicht hat — der Adapter legt nur
an, was das Gerät bestätigt. [Geräte](Geraete) geht die Klassen durch.
