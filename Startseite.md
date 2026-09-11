[English](Home) | **Deutsch**

# ioBroker.yamaha Wiki

Willkommen im **yamaha**-Wiki. Dieser Adapter steuert netzwerkfähige Yamaha-Audiogeräte — AV-Receiver, Stereo-Receiver, MusicCast-Lautsprecher, Soundbars und CD-Receiver — und ersetzt die beiden älteren Adapter `yamaha` und `musiccast` durch einen einzigen.

## Was diesen Adapter unterscheidet

Dein Gerät spricht womöglich **drei verschiedene Protokolle**, und der Adapter nutzt sie **alle gleichzeitig** auf einem Objektbaum:

| Protokoll | Wird genutzt von | Was es beisteuert |
|---|---|---|
| **YNCA** | Netzwerk-AV-Receiver von ca. 2010 bis 2020 | die Steuer-Basis: Ein/Aus, Lautstärke, Eingänge, Klangprogramme, Zonen |
| **MusicCast** | jedes MusicCast-Gerät (ca. ab 2015) | Medienwiedergabe, Tuner, CD, Multiroom, sofortige Push-Meldungen |
| **XML** | Geräte von vor ca. 2010 | der Weg für die klassische Generation |

Jeder Datenpunkt wird von dem Protokoll bedient, das ihn am besten meldet — du musst nichts auswählen und nicht wissen, welches gerade aktiv ist. Unter `info.transports.*` siehst du, was geantwortet hat.

## Themen

- **[Umstieg](Umstieg)** — von yamaha 0.5.x, von `musiccast` oder von einem früheren 2.x. **Fang hier an, wenn du eines davon schon nutzt.**
- **[Einrichtung](Einrichtung)** — Gerät finden, von Hand eintragen, was beim ersten Start passiert
- **[Protokolle](Protokolle)** — warum dein Gerät mehr oder weniger kann als ein anderes
- **[Datenpunkte](Datenpunkte)** — was im Objektbaum steht und wo du es findest
- **[Geräte](Geraete)** — welche Yamaha-Geräte funktionieren und was die jeweilige Klasse kann
- **[Fehlersuche](Fehlersuche)** — nach Symptom sortiert

Die kurze Nutzerdokumentation liegt außerdem beim Adapter und wird im Admin bei den Instanz-Einstellungen angezeigt.

## Hilfe bekommen

Fehlermeldungen und Wünsche als [GitHub-Issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues). Bitte immer die **Adapter-Version** und den **genauen Modellnamen** deines Geräts angeben — das Verhalten unterscheidet sich zwischen den Generationen erheblich.
