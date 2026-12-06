# Flurbeleuchtung

Diese Blueprint-Automation schaltet die Beleuchtung eines Home-Assistant-
Bereichs abhängig von Bewegung, Helligkeit, Freigaben, Zeitgrenzen und
Kalendereinträgen.

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FBenAhrdt%2FSmartHome%2Fblob%2Fmain%2FHome%2520Assistant%2FFlurbeleuchtung%2FBlueprints%2FFlurbeleuchtung.yaml)

## Blueprint

- [Flurbeleuchtung.yaml](Blueprints/Flurbeleuchtung.yaml)
- [Blueprint in GitHub öffnen](https://github.com/BenAhrdt/SmartHome/blob/main/Home%20Assistant/Flurbeleuchtung/Blueprints/Flurbeleuchtung.yaml)

## Benötigte Eingaben

- ein Home-Assistant-Bereich mit den relevanten Bewegungs-/Präsenzsensoren
- ein Home-Assistant-Bereich mit den zu schaltenden Lampen; dieser darf vom
  Bewegungsbereich abweichen
- Putzfrau- und Kinder-Kalender
- Ruhemodus-Zustand als `input_boolean`; der Kinder-Kalender schaltet ihn
  automatisch ein und aus, manuelle Übersteuerung bleibt möglich
- Helligkeitssensor in Lux
- Helligkeitsschwellwert als `input_number`
- `aktiv`, `bypass` und zunächst `zustand` als `input_boolean`
- Normal- und Ruhemodus-Start- und Endzeit als `input_datetime` mit Uhrzeit
- ein dedizierter interner `input_boolean`-Bewegungsmarker

Der Putzfrau-Kalender schaltet die Bereichsbeleuchtung während des aktiven
Termins dauerhaft ein, ohne den Wert von `aktiv` zu verändern. Der
Kinder-Kalender synchronisiert den Ruhemodus-Helfer. Der Blueprint verwendet
anschließend ausschließlich den Zustand dieses Helfers, sodass er während
eines aktiven Kalendereintrags manuell deaktiviert oder außerhalb des
Kalenders manuell aktiviert werden kann. Start- und Endezeiten müssen jeweils
am selben Tag liegen.
