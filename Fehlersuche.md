[English](Troubleshooting) | **Deutsch**

# Wenn etwas nicht geht

Sortiert nach dem, was du siehst — nicht nach Ursachen. Jeder Eintrag nennt zuerst das Symptom.

## „Mein Receiver wird nicht gefunden"

Die Netzwerksuche erreicht nur Geräte im **selben Netzsegment** wie ioBroker, und nur Geräte, die
sich überhaupt melden.

1. **Ein Receiver von vor ca. 2010 meldet sich nie.** Trag ihn von Hand ein: Instanz-Einstellungen →
   **+** → IP-Adresse eingeben. Das ist für diese Generation der normale Weg, kein Notbehelf.
2. **Mehrere Netzwerkkarten?** Stell in den Instanz-Einstellungen die **Netzwerkschnittstelle** auf
   die, die im selben Netz wie der Receiver liegt. Sonst geht die Suche womöglich über die falsche
   Karte raus.
3. **Receiver in einem anderen Subnetz oder VLAN?** Die Suche geht nicht über die Grenze. Von Hand
   eintragen.
4. **Ist er überhaupt erreichbar?** Ping den Receiver vom ioBroker-Host aus. Scheitert das, ist es
   ein Netzwerk-Problem und kein Adapter-Problem.

Gib jedem Receiver eine **feste Adresse** im Router. Der Adapter erkennt ein Gerät an seiner Identität
und folgt einem Adresswechsel, solange er läuft — ein Gerät, das umzieht während der Adapter steht,
wird erst von der nächsten Suche wieder eingefangen.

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
- **nur `xml` ist `true`:** diese Generation muss abgefragt werden. Das **XML-Abfrageintervall** in
  den Instanz-Einstellungen bestimmt wie oft (Vorgabe 60 Sekunden). Verkleinere es, wenn du schnellere
  Reaktion willst — jedes Mal wird das Gerät aber auch wirklich gefragt.

## „Der erste Start dauert ewig"

Das ist so gewollt, einmalig. Der Adapter fragt den Receiver Funktion für Funktion, was er kann — in
dem Tempo, das die Yamaha-Spezifikation verlangt. Bei einem Receiver ist das etwa eine halbe Minute.
Das Ergebnis wird je Gerät gemerkt, der nächste Start ist schnell.

Neu gefragt wird, wenn sich Modell oder Firmware ändern oder ein Adapter-Update die Fragerei selbst
ändert — der Update-Dialog sagt dir, wenn das passiert.

## „Der Lautstärke-Wert ist nicht der, den ich erwarte"

Seit 2.8.0 trägt `volume` die Skala, die **dein Receiver selbst anzeigt**. Bei einem Receiver mit
Zahlen-Anzeige ist das `0 … 97` ohne Einheit, bei Dezibel-Anzeige etwa `-80,5 … 16,5 dB`. Zonen können
sich voneinander unterscheiden.

Erwartet dein Widget oder Skript 0–100, schalte im Bearbeiten-Dialog der Karte dieses Receivers
**Lautstärke als 0–100 %** ein. Dann trägt jeder Lautstärke-Datenpunkt in jeder Zone einen
Prozentwert — der Adapter rechnet in beide Richtungen um.

Beachte: ein Minimum/Maximum an einem ioBroker-Datenpunkt **blockiert keinen Schreibvorgang**. Es
erzeugt nur eine Warnung im Log, der Wert geht trotzdem ans Gerät. Der Schalter ist die eigentliche
Lösung.

## „Eine Zone reagiert nicht"

1. Ist die Zone eingeschaltet? `multiroom.zoneN.power`.
2. Antwortet das Gerät für diese Zone überhaupt? Hat die Zone keine Datenpunkte, hat das Gerät sie
   nicht bestätigt.
3. Zone 4 bietet auf jedem Modell Power, Eingang, Sleep und Szenennamen — mehr nicht. Das liegt am
   Gerät.

## „Zwei Adapter streiten sich um meinen Receiver"

Hast du neben diesem noch den `musiccast`-Adapter installiert, sprechen beide dasselbe Gerät an.
Lösche die `musiccast`-Instanz — siehe [Umstieg](Umstieg).

## „Ich habe ein Gerät gelöscht und es kommt wieder" (ab der Version nach 2.11.0)

Löschen ist jetzt endgültig. Der Löschknopf auf einer Karte fragt zuerst und sagt, was mit dem Gerät
geht: alle seine Datenpunkte, ihre Historie und jede Visualisierungs-Bindung. Ein per Netzsuche
gefundenes Gerät steht danach auf der Ausschlussliste — keine Suche nimmt es wieder auf, bis du es
wieder zulässt:

- **+ Hinzufügen** über seine IP-Adresse, oder
- **Ausgeschlossene Geräte…** über der Geräteliste öffnen, anhaken, und die nächste Suche nimmt es
  wieder auf.

Ein von Hand eingetragenes Gerät verschwindet mit einem Neustart der Instanz aus der Liste — das ist
der eine Schreibvorgang, ohne den die Admin nicht auskommt.

Bis 2.11.0 konnte das Löschen tatsächlich rückgängig gehen: ein von Hand eingetragenes Gerät kam auf
keine Ausschlussliste, die nächste Suche fand es wieder. Aktualisieren, dann noch einmal löschen.

## „Mein Receiver hat eine neue IP-Adresse" (ab der Version nach 2.11.0)

Der Adapter kennt einen Receiver an seiner Seriennummer, nicht an seiner Adresse. Ein gefundenes
Gerät und die aus dem Vorgänger-Adapter übernommene Zeile (ihr Name ist eine IP-Adresse) folgen dem
Receiver von selbst an die neue Adresse — meist innerhalb von Sekunden, weil ein Receiver sich beim
Start im Netz meldet, spätestens durch die Suche, die ein Verbindungsabriss auslöst (etwa 20
Sekunden). Die Objekte bleiben, wo sie sind.

Ein von Hand eingetragenes Gerät bleibt an der getippten Adresse. Sieht die Suche es woanders
antworten, sagt das Log es einmal (`… answers at 192.168.1.20 now, the device table says
192.168.1.10`) — Karte bearbeiten und die neue Adresse eintragen.

Der Hörer für diese Meldungen nutzt den UDP-Port 1900, geteilt mit jedem anderen UPnP-Dienst auf dem
ioBroker-Rechner. Kann er den Port nicht nutzen, steht eine Warnung `SSDP listener unavailable` im
Log, und der Adapter findet Adresswechsel nur noch über seine periodische Suche.

Bis 2.11.0 fiel ein Adresswechsel erst auf, wenn das letzte Protokoll aufgegeben hatte (bei einem
MusicCast-Receiver bis zu 15 Minuten) plus fünf Minuten Pause — und für ein Gerät aus der
Gerätetabelle nie.

## Hilfe bekommen

Mach ein [Issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) auf und gib
immer an:

1. den **genauen Modellnamen** deines Geräts,
2. die **Adapter-Version**,
3. den Inhalt von `<gerät>.info.transports.*`,
4. den passenden Teil des ioBroker-Logs — stell die Instanz vorher auf Log-Stufe `debug`, erzeuge das
   Problem, stell sie danach zurück.
