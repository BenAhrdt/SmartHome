# Licht - Bereichssynchronisierung

Dieser Blueprint synchronisiert ein Quelllicht mit allen Home-Assistant-
Lichtern eines Zielbereichs. Ein-/Ausschalten, Helligkeit und
Farbtemperatur werden übertragen.

## Eingaben

- **Quelllicht**: die `light`-Entität, deren Zustand maßgeblich ist
- **Zielbereich**: der Bereich mit den zu synchronisierenden Lampen

Das Quelllicht wird bei den Aktionen ausgeschlossen. Dadurch funktioniert der
Blueprint auch dann, wenn das Quelllicht selbst dem Zielbereich zugeordnet ist.
Die Automation reagiert auch auf reine Attributänderungen wie Helligkeit oder
Farbtemperatur.

- [Licht-Bereichssynchronisierung.yaml](Licht-Bereichssynchronisierung.yaml)
