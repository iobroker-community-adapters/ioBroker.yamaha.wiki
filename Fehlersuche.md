[English](Troubleshooting) | **Deutsch**

# Wenn etwas nicht geht

Sortiert nach dem, was du siehst — nicht nach Ursachen. Jeder Eintrag nennt zuerst das Symptom.

## „Mein Receiver wird nicht gefunden"

Die Netzwerksuche erreicht nur Geräte im **selben Netzsegment** wie ioBroker, und nur Geräte, die
sich überhaupt melden.

1. **Ein Receiver von vor ca. 2010 meldet sich nie.** Trag ihn von Hand ein: Instanz-Einstellungen →
   **+** → IP-Adresse eingeben. Das ist für diese Generation der normale Weg, kein Notbehelf.
2. **Mehrere Netzwerkkarten?** Stell in den Instanz-Einstellungen das **Netzwerk-Interface** auf
   die, die im selben Netz wie der Receiver liegt. Die Suche und jede Verbindung zu einem Receiver
   nutzen dann diese Karte; sonst geht die Suche womöglich über die falsche raus.
3. **Receiver in einem anderen Subnetz oder VLAN?** Die Suche geht nicht über die Grenze. Von Hand
   eintragen.
4. **Ist er überhaupt erreichbar?** Ping den Receiver vom ioBroker-Host aus. Scheitert das, ist es
   ein Netzwerk-Problem und kein Adapter-Problem.

Gib einem von Hand eingetragenen Receiver eine **feste Adresse** im Router — einer getippten Adresse
kann der Adapter nicht folgen. Ein gefundenes Gerät erkennt er an seiner Seriennummer und folgt ihm,
wenn sich seine Adresse ändert.

## „Mir fehlt die Hälfte meines Receivers"

Der Adapter legt **nur an, was das Gerät bestätigt**. Ein fehlender Datenpunkt ist fast immer ein
Gerät, das die Fähigkeit nicht hat.

1. Sieh unter `<gerät>.info.transports.*` nach — siehe [Protokolle](Protokolle). Ein Gerät, das nur
   über ein Protokoll antwortet, gibt dir weniger.
2. Prüf, ob du die Gruppe abgeschaltet hast: Instanz-Einstellungen → **Datenpunkte**. Eine
   abgeschaltete Gruppe wird aus dem Baum entfernt.
3. Zone 2/3/4 erscheinen nur, wenn das Gerät für sie antwortet.

Sicher, dass dein Gerät es kann? Mach ein
[Issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) auf — mit Modellname,
Adapter-Version und dem Inhalt von `info.transports.*`.

## „Werte aktualisieren sich erst nach einer Weile"

Sieh wieder auf `info.transports.*`:

- **`ynca` oder `yxc` ist `true`:** das Gerät meldet Änderungen von selbst, Werte sollten sofort da
  sein. Wenn nicht, schau im ioBroker-Log nach Verbindungsabbrüchen.
- **Das Log sagt „MusicCast events are not arriving“:** das Gerät hat etwas geändert, und seine
  Meldung ist nie bei ioBroker angekommen — meist ein weiteres MusicCast-Programm auf demselben
  Rechner oder ioBroker in einem Container, der die Meldungen nicht hereinlässt. Der Adapter fragt das
  Gerät dann regelmäßig ab und liest jeden Schreibvorgang zurück; Werte kommen also verspätet, nicht
  falsch. „MusicCast events arrive again“ im Log heißt: die sofortigen Meldungen sind zurück.
- **nur `xml` ist `true`:** diese Generation muss abgefragt werden. Das **XML-Abfrageintervall** in
  den Instanz-Einstellungen bestimmt wie oft (Vorgabe 60 Sekunden). Verkleinere es, wenn du schnellere
  Reaktion willst — jedes Mal wird das Gerät aber auch wirklich gefragt.

## „Der erste Start dauert ewig"

Das ist so gewollt, einmalig. Der Adapter fragt den Receiver Funktion für Funktion, was er kann — in
dem Tempo, das die Yamaha-Spezifikation verlangt. Bei einem Receiver ist das etwa eine halbe Minute.
Das Ergebnis wird je Gerät gemerkt, der nächste Start ist schnell.

Neu gefragt wird, wenn sich Modell oder Firmware ändern oder ein Adapter-Update die Fragerei selbst
ändert.

## „Der Lautstärke-Wert ist nicht der, den ich erwarte"

`volume` trägt die Skala, die **dein Receiver selbst anzeigt**: eine Zahl ohne Einheit bei einem
Receiver, der in eigenen Schritten zählt, Dezibel bei einem mit Dezibel-Anzeige. Der Bereich ist der,
den dieser Receiver meldet, und Zonen können sich voneinander unterscheiden.

Erwartet dein Widget oder Skript 0–100, schalte im Bearbeiten-Dialog der Karte dieses Receivers
**Lautstärke als 0–100 %** ein. Dann trägt jeder Lautstärke-Datenpunkt in jeder Zone einen
Prozentwert — der Adapter rechnet in beide Richtungen um.

Beachte: ein Minimum/Maximum an einem ioBroker-Datenpunkt **blockiert keinen Schreibvorgang**. Es
erzeugt nur eine Warnung im Log, der Wert geht trotzdem ans Gerät. Der Schalter ist die eigentliche
Lösung.

## „Im Log steht: device refused …"

Der Receiver selbst hat genau diesen Befehl abgelehnt — ein Wert außerhalb dessen, was er annimmt,
oder eine Funktion, die er im jetzigen Zustand nicht anbietet (Bereitschaft, anderer Eingang, andere
Zone). Der Datenpunkt zeigt wieder den Wert des Geräts. Ein MusicCast-Gerät nennt seinen Grund, zum
Beispiel `Guarded` für „im jetzigen Zustand nicht möglich“.

## „Eine Zone reagiert nicht"

1. Ist die Zone eingeschaltet? `multiroom.zoneN.power`.
2. Antwortet das Gerät für diese Zone überhaupt? Hat die Zone keine Datenpunkte, hat das Gerät sie
   nicht bestätigt.
3. Zone 4 hat Power, Eingang, Sleep, ihre Szenen und einen Player-Block — keine Lautstärke und kein
   Stummschalten, auf keinem Modell. Das liegt am Gerät.

## „Zwei Adapter streiten sich um meinen Receiver"

Hast du neben diesem noch den `musiccast`-Adapter installiert, sprechen beide dasselbe Gerät an.
Lösche die `musiccast`-Instanz — siehe [Umstieg](Umstieg).

## „Ich habe ein Gerät gelöscht und es kommt wieder"

Löschen ist endgültig. Der Löschknopf auf einer Karte fragt zuerst und sagt, was mit dem Gerät
geht: alle seine Datenpunkte. Was mit Datenpunkten geschieht, die du aufzeichnest, und mit ihren
aufgezeichneten Daten, bestimmen die zwei Löschoptionen in den Einstellungen. Ein per Netzsuche
gefundenes Gerät steht danach auf der Ausschlussliste — keine Suche nimmt es wieder auf, bis du es
wieder zulässt:

- **+ Hinzufügen** über seine IP-Adresse, oder
- **Ausgeschlossene Geräte…** über der Geräteliste öffnen, anhaken, und die nächste Suche nimmt es
  wieder auf.

## „Mein Receiver hat eine neue IP-Adresse"

Der Adapter kennt einen Receiver an seiner Seriennummer, nicht an seiner Adresse. Ein gefundenes
Gerät und die aus dem Vorgänger-Adapter übernommene Zeile (ihr Name ist eine IP-Adresse) folgen dem
Receiver von selbst an die neue Adresse, meist innerhalb von Sekunden. Die Objekte bleiben, wo sie
sind.

Ein von Hand eingetragenes Gerät bleibt an der getippten Adresse. Sieht die Suche es woanders
antworten, sagt das Log es einmal (`… answers at 192.168.1.20 now, the device table says
192.168.1.10`) — Karte bearbeiten und die neue Adresse eintragen.

## Hilfe bekommen

Mach eine [Gerätemeldung](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues/new?template=device-support.yml) auf und häng
einen **Diagnosebericht** an: Instanz-Einstellungen → Reiter **Experte** → Receiver wählen →
**Diagnosebericht erstellen**. Der Adapter liest den Receiver über jedes Protokoll, das er spricht — nur
lesend, nichts wird geändert — und speichert eine Datei mit dem, was er kann, was er antwortet, seinen
Datenpunkten und den letzten Logzeilen des Adapters, debug eingeschlossen. Adressen, Seriennummern,
Netz-, Raum- und Eingangsnamen werden durch Platzhalter ersetzt, bevor die Datei den Adapter verlässt, auch bei
einem Receiver, der gerade nicht verbunden ist; der Adapter schreibt nichts auf die Festplatte und hält den Bericht nur
im Speicher, bis dein Browser ihn hat. In der Datei sagt
`complete`, ob das Lesen bis zum Ende lief, und `failed` nennt die Fragen, auf die der Receiver nicht
geantwortet hat. Der Bericht braucht eine laufende Instanz — der Reiter sagt es, wenn sie gestoppt ist.

Der Bericht zeigt auch, was **davor** geschah — er hilft also auch bei einem Receiver, der gerade aus ist: was jedes
Protokoll in den letzten Minuten gesendet und empfangen hat, die letzten Befehle mit dem Protokoll, das sie
übernommen hat (und warum ein anderes versucht wurde), seit wann der Receiver offline ist und warum jedes Protokoll
aufgehört hat, und wer bei der letzten Verbindung welchen Datenpunkt bedient hat. Der Adapter hält das nur im
Speicher — nach einem Neustart der Instanz ist es leer, also den Bericht vor dem Neustart erstellen.

Beschreib dann, was du getan und was du erwartet hast. Ohne Bericht gib den **genauen Modellnamen**, die
**Adapter-Version**, den Inhalt von `<gerät>.info.transports.*` und den passenden Teil des ioBroker-Logs
an — stell die Instanz vorher auf Log-Stufe `debug`, erzeuge das Problem, stell sie danach zurück.
