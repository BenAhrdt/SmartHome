# Licht - Bereichssynchronisierung

Dieser Blueprint synchronisiert ein Quelllicht mit allen Home-Assistant-
Lichtern eines Zielbereichs. Ein-/Ausschalten, Helligkeit und
Farbtemperatur werden übertragen.

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBenAhrdt%2FSmartHome%2Fmain%2FHome%2520Assistant%2FBlueprints%2FLicht-Bereichssynchronisierung%2FLicht-Bereichssynchronisierung.yaml)

## Eingaben

- **Quelllicht**: die `light`-Entität, deren Zustand maßgeblich ist
- **Zielbereich**: der Bereich mit den zu synchronisierenden Lampen

Das Quelllicht wird bei den Aktionen ausgeschlossen. Dadurch funktioniert der
Blueprint auch dann, wenn das Quelllicht selbst dem Zielbereich zugeordnet ist.
Die Automation reagiert auch auf reine Attributänderungen wie Helligkeit oder
Farbtemperatur.

- [Licht-Bereichssynchronisierung.yaml](Licht-Bereichssynchronisierung.yaml)
