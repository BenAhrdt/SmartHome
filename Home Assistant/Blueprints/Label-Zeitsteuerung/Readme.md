# Label-Zeitsteuerung

Der Blueprint [Label-Zeitsteuerung.yaml](Label-Zeitsteuerung.yaml) bildet eine
jährlich wiederkehrende, funktionale Schaltgruppe ab. Der Zustand-Helfer wird
gesetzt und schaltet anschließend alle Entitäten, die mit dem ausgewählten
Label versehen sind.

Voraussetzung ist Home Assistant 2026.11 oder neuer.

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBenAhrdt%2FSmartHome%2Fmain%2FHome%2520Assistant%2FBlueprints%2FLabel-Zeitsteuerung%2FLabel-Zeitsteuerung.yaml)

## Grundprinzip

- `Hauptfreigabe` muss für automatische Einschaltungen aktiv sein.
- Wenn das Datumsfenster aktiv ist, werden automatische Ein- und Ausschaltungen
  nur innerhalb des Fensters ausgeführt. Ein aktivierter `Datums-Bypass`-Helfer
  erlaubt beide Richtungen auch außerhalb des Fensters.
- Einschalt- und Ausschaltbedingungen können unabhängig voneinander komplett
  aktiviert oder deaktiviert werden.
- Jede Ein- und Ausschaltbedingung kann auf beliebige Wochentage begrenzt
  werden. Fehlt das Wochentagsfeld in einer älteren Automation, gilt die
  Bedingung weiterhin an allen sieben Tagen.
- Die Mindest-Einschaltzeit verhindert standardmäßig eine Einschaltung, wenn
  die nächste aktive Ausschaltbedingung innerhalb von 10 Minuten liegt. Der
  Wert kann geändert oder mit 0 Sekunden deaktiviert werden.
- Wenn ein Bereich deaktiviert ist, bleiben manuelle Änderungen am
  Zustand-Helfer weiterhin wirksam.
- Das Datumsfenster kann deaktiviert werden. Dann werden keine Datumshelfer
  benötigt.
- Wenn das Datumsfenster deaktiviert ist, wird auch kein Bypass-Helfer benötigt.
- Bei aktivem Datumsfenster werden nur Monat und Tag der beiden
  `input_datetime`-Helfer ausgewertet. Jahresübergreifende Bereiche wie
  15.11. bis 15.01. funktionieren automatisch.
- Über `Zeitabhängige Label-Ausnahmen` können Entitäten während eines eigenen
  Datumsfensters aus der Zielmenge ausgenommen werden. Das Ziel-Label bleibt
  dabei unverändert; nur die Entitäten, die zusätzlich ein gerade aktives
  Ausnahme-Label tragen, werden übersprungen. Mehrere Ausnahmen sind möglich.
- Der Zustand-Helfer ist ein `input_boolean`. Eine manuelle Änderung wird
  unmittelbar auf das Ziel-Label übertragen.
- Innerhalb des gültigen Zeitraums schalten aktivierte Ausschaltbedingungen auch
  aus, wenn die Hauptfreigabe inzwischen entzogen wurde.
- Ausschaltzeitpunkte werden innerhalb des gültigen Zeitraums nachgeholt, wenn
  der Minutenlauf den exakten Zeitpunkt verpasst hat und der Zustand-Helfer
  bereits vorher eingeschaltet war. Eine manuelle Einschaltung nach dem
  Ausschaltzeitpunkt bleibt wirksam.

## Schaltmöglichkeiten

Einschalt- und Ausschaltbedingungen werden jeweils als beliebig erweiterbare
Liste angelegt. In jeder Zeile werden die gültigen Wochentage und ein Auslöser
ausgewählt. Bei „Feste Uhrzeit“ erscheint nur die Uhrzeit; bei einem
Astro-Auslöser erscheint nur die Verschiebung. Die Astro-Auslöser sind in der
Auswahl nach Tagesverlauf sortiert. Nicht passende Felder werden ausgeblendet.

Der Wochentag bezieht sich auf den lokalen Kalendertag des tatsächlichen
Schaltzeitpunkts, bei Astro-Auslösern also einschließlich des eingestellten
Versatzes.

Die einzelnen Einträge innerhalb eines Bereichs wirken als ODER-Verknüpfung.
Es reicht also beispielsweise Sonnenuntergang **oder** 05:00 Uhr, um den
Zustand einzuschalten. Die Hauptfreigabe und das Datumsfenster sind zusätzliche
Voraussetzungen für automatische Einschaltungen.

Unterstützte Astro-Zeitpunkte sind Sonnenaufgang, Ende Sonnenaufgang, Beginn
Sonnenuntergang, Sonnenuntergang, Morgendämmerung (Dawn), Abenddämmerung
(Dusk), solarer Mittag und solare Mitternacht. „Ende Sonnenaufgang“ und
„Beginn Sonnenuntergang“ entsprechen dabei den zusätzlichen ioBroker-/SunCalc-
Ereignissen `sunriseEnd` und `sunsetStart`; sie werden in Home Assistant aus
der Sonnenhöhe berechnet. „Sonnenaufgang“ bezeichnet den Beginn, „Sonnenuntergang“
das Ende des jeweiligen Ereignisses. Verschiebungen können vor, genau zu oder
nach dem Ereignis liegen.

Für die ursprüngliche Weihnachtsbeleuchtungslogik werden beispielsweise diese
Zeilen angelegt:

- Einschalten: 05:00 Uhr
- Einschalten: Beginn Sonnenuntergang, kein Versatz
- Ausschalten: Ende Sonnenaufgang, kein Versatz
- Ausschalten: 23:59 Uhr

Mit einer Mindest-Einschaltzeit von 10 Minuten wird um 05:00 Uhr nicht
eingeschaltet, wenn „Ende Sonnenaufgang“ bereits um 05:09 Uhr eintritt.

## Beispiel für eine Label-Ausnahme

Eine Automation für `Indirekte Beleuchtung` kann weiterhin alle Entitäten mit
diesem Ziel-Label schalten. Zusätzlich wird unter `Zeitabhängige
Label-Ausnahmen` eine Regel angelegt:

- Ausnahme-Label: `Weihnachtsbeleuchtung`
- Startdatum: `15.11.`
- Enddatum: `15.01.`

Während dieses Zeitraums werden überlappende Entitäten von der indirekten
Automation ausgelassen. Andere Entitäten mit `Indirekte Beleuchtung` werden
weiterhin ein- und ausgeschaltet. Außerhalb des Zeitraums werden wieder alle
Entitäten des Ziel-Labels geschaltet.
