# Label-Zeitsteuerung

Der Blueprint [Label-Zeitsteuerung.yaml](Label-Zeitsteuerung.yaml) bildet eine
jährlich wiederkehrende, funktionale Schaltgruppe ab. Der Zustand-Helfer wird
gesetzt und schaltet anschließend alle Entitäten, die mit dem ausgewählten
Label versehen sind.

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FBenAhrdt%2FSmartHome%2Fblob%2Fmain%2FHome%2520Assistant%2FBlueprints%2FLabel-Zeitsteuerung.yaml)

## Grundprinzip

- `Hauptfreigabe` muss für automatische Einschaltungen aktiv sein.
- `Datums-Bypass` übergeht nur das Datumsfenster.
- Einschalt- und Ausschaltbedingungen können unabhängig voneinander komplett
  aktiviert oder deaktiviert werden.
- Wenn ein Bereich deaktiviert ist, bleiben manuelle Änderungen am
  Zustand-Helfer weiterhin wirksam.
- Das Datumsfenster kann deaktiviert werden. Dann werden keine Datumshelfer
  benötigt.
- Bei aktivem Datumsfenster werden nur Monat und Tag der beiden
  `input_datetime`-Helfer ausgewertet. Jahresübergreifende Bereiche wie
  15.11. bis 15.01. funktionieren automatisch.
- Der Zustand-Helfer ist ein `input_boolean`. Eine manuelle Änderung wird
  unmittelbar auf das Ziel-Label übertragen.
- Wenn Ausschaltbedingungen aktiviert sind, schalten sie immer aus, auch wenn
  die Freigabe inzwischen entzogen wurde.

## Schaltmöglichkeiten

Der Morgenmodus kann deaktiviert werden oder zwischen einer festen Uhrzeit,
einem Sonnenaufgangs-Offset, dem späteren Zeitpunkt aus beiden und der
ursprünglichen Prüfung „feste Uhrzeit nur bei ausreichend entferntem
Sonnenaufgang“ wählen. Zusätzlich kann bei Sonnenuntergang eingeschaltet
werden.

Die einzelnen Trigger innerhalb eines aktivierten Bereichs wirken als
ODER-Verknüpfung. Es reicht also beispielsweise Sonnenuntergang **oder** die
feste Morgenzeit, um den Zustand einzuschalten. Die Hauptfreigabe und das
Datumsfenster sind zusätzliche Voraussetzungen für automatische
Einschaltungen.

Zum Ausschalten können unabhängig voneinander eine feste Uhrzeit,
Sonnenaufgang und Sonnenuntergang mit jeweils eigenem Offset aktiviert werden.

Für die ursprüngliche Weihnachtsbeleuchtungslogik wären beispielsweise der
Morgenmodus „feste Uhrzeit mit Sonnenaufgangsprüfung“ mit 05:00 Uhr und zehn
Minuten Mindestrestzeit, Sonnenuntergang zum Einschalten, Sonnenaufgang zum
Ausschalten und 23:59 Uhr als Ausschaltzeit passende Einstellungen.
