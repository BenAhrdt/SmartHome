# Licht - Bereichssynchronisierung

Dieser Home-Assistant-Blueprint synchronisiert ein Quelllicht mit allen
Licht-Entitäten eines Zielbereichs. Er ist für ein Masterlicht gedacht, das
beispielsweise aus ioBroker, Matter oder einer anderen Integration nach Home
Assistant gebridged wurde.

Die Richtung der Synchronisierung ist immer:

```text
Quelllicht -> Blueprint-Automation -> alle Lichter im Zielbereich
```

Das Quelllicht ist nicht Teil einer Rücksynchronisierung. Änderungen an einer
Ziellampe werden also nicht zum Masterlicht zurückgeschrieben.

## Was wird synchronisiert?

Der Blueprint überträgt:

- Ein- und Ausschalten
- Helligkeit über das Home-Assistant-Attribut `brightness` (0 bis 255)
- Farbtemperatur über `color_temp_kelvin`
- bei älteren Entitäten alternativ `color_temp`; dieser Mired-Wert wird in
  Kelvin umgerechnet

Nicht Bestandteil dieses Blueprints sind RGB-/HS-Farben, Effekte, Profile,
Flash, individuelle Übergangszeiten oder eine Zwei-Wege-Synchronisierung.

Der Blueprint eignet sich besonders dann, wenn eine einzelne Entität als
Bedienoberfläche oder Master für mehrere Lampen in einem Raum dienen soll.

## Konkreter Anwendungsfall Treppenhaus

Für die aktuelle Treppenhaus-Konfiguration wird die Automation so angelegt:

| Eingabe | Auswahl |
| --- | --- |
| Quelllicht | `light.treppenhausbeleuchtung_treppenhausbeleuchtung` |
| Zielbereich | `Treppenhaus` |

Die Entity-ID wird nur in der erzeugten Automation gespeichert. Sie muss nicht
in der Blueprint-Datei geändert werden. Dadurch bleibt der Blueprint für
andere Räume und andere Masterlichter wiederverwendbar.

## Blueprint importieren

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FBenAhrdt%2FSmartHome%2Fmain%2FHome%2520Assistant%2FBlueprints%2FLicht-Bereichssynchronisierung%2FLicht-Bereichssynchronisierung.yaml)

Alternativ kann die YAML-Datei manuell aus dem Repository übernommen werden:

- [Blueprint auf GitHub öffnen](https://github.com/BenAhrdt/SmartHome/blob/main/Home%20Assistant/Blueprints/Licht-Bereichssynchronisierung/Licht-Bereichssynchronisierung.yaml)
- [Blueprint als Raw-YAML](https://raw.githubusercontent.com/BenAhrdt/SmartHome/main/Home%20Assistant/Blueprints/Licht-Bereichssynchronisierung/Licht-Bereichssynchronisierung.yaml)

Nach dem Import wird aus dem Blueprint eine normale Home-Assistant-Automation
erstellt. Der Blueprint ist nur die Vorlage; die konkrete Auswahl von
Quelllicht und Zielbereich erfolgt bei der Erstellung der Automation.

## Voraussetzungen

- Home Assistant muss die Quellentität als `light.*` bereitstellen.
- Der Zielraum muss als Home-Assistant-Bereich angelegt sein.
- Die zu synchronisierenden Lampen müssen diesem Bereich zugeordnet sein.
- Für Helligkeit und Farbtemperatur müssen Quell- und Ziellicht die jeweiligen
  Funktionen unterstützen.
- Die Blueprint-Datei setzt Home Assistant 2024.6.0 oder neuer voraus.

Eine reine `switch.*`-Entität reicht nur für Ein/Aus. Sie besitzt keine
Lichtattribute wie `brightness` oder `color_temp_kelvin` und kann diese daher
nicht als Masterwerte liefern.

## Automation anlegen

1. Den Importbutton oben verwenden oder den Blueprint in Home Assistant
   importieren.
2. Unter **Einstellungen -> Automationen & Szenen -> Automationen** eine neue
   Automation aus **Licht - Bereichssynchronisierung** erstellen.
3. Als **Quelllicht**
   `light.treppenhausbeleuchtung_treppenhausbeleuchtung` auswählen.
4. Als **Zielbereich** `Treppenhaus` auswählen.
5. Die Automation speichern und aktivieren.

Die Namen im Auswahlfeld sind die lesbaren Namen aus Home Assistant. Für die
Konfiguration zählt intern die Entity-ID beziehungsweise die Area-ID, nicht
der sichtbare Anzeigename.

## Blueprint-Eingaben

### Quelllicht

Der Selector erlaubt nur Entitäten aus der Domain `light`. Dieses Licht ist der
Master und löst die Automation bei Zustands- oder Attributänderungen aus.

Das Quelllicht darf dem Zielbereich zugeordnet sein. Es wird bei den Aktionen
ausgeschlossen, damit die Synchronisierung nicht ihr eigenes Masterlicht
erneut verändert.

### Zielbereich

Der Area-Selector wählt einen Home-Assistant-Bereich. Ein Zielbereich ist
dynamisch: Wird später eine weitere Lampe diesem Bereich zugeordnet, gehört sie
automatisch zum Ziel der Automation. Umgekehrt wird eine Lampe außerhalb des
Bereichs nicht synchronisiert.

Für die Bereichsauswahl gelten die Home-Assistant-Zuordnungen. Eine nur am
Gerät, an einer anderen Area oder gar nicht zugeordnete Entität kann daher ein
anderes Ergebnis liefern als erwartet. Versteckte Entitäten werden bei
Bereichszielen ebenfalls nicht wie sichtbare Lampen behandelt.

## Auslöser und Datenfluss

Der Blueprint verwendet einen State-Trigger auf genau dem ausgewählten
Quelllicht. Er ist absichtlich ohne `from` und `to` definiert.

Das bedeutet:

- Ein Wechsel von `off` nach `on` löst aus.
- Ein Wechsel von `on` nach `off` löst aus.
- Eine Änderung nur an `brightness` löst aus.
- Eine Änderung nur an `color_temp_kelvin` löst aus.
- Ein Wechsel nach `unknown` oder `unavailable` wird durch die Bedingung nicht
  weiterverarbeitet.

Das bloße Speichern oder Aktivieren der Automation führt keine einmalige
Synchronisierung aus. Es muss danach ein echter Zustands- oder Attributwechsel
am Quelllicht stattfinden.

## Verhalten im Detail

| Ereignis am Quelllicht | Aktion des Blueprints | Ergebnis |
| --- | --- | --- |
| Zustand `off` | `light.turn_off` auf dem Zielbereich | Alle Ziellampen gehen aus |
| Zustand `on`, Helligkeit und Temperatur vorhanden | `light.turn_on` mit beiden Werten | Ziellampen werden eingeschaltet und angepasst |
| Zustand `on`, nur Helligkeit vorhanden | `light.turn_on` mit `brightness` | Helligkeit wird übertragen |
| Zustand `on`, nur Temperatur vorhanden | `light.turn_on` mit `color_temp_kelvin` | Farbtemperatur wird übertragen |
| Zustand `on`, keine Attribute vorhanden | `light.turn_on` ohne Zusatzwerte | Ziellampen werden mit ihren bisherigen Werten eingeschaltet |
| Zustand `unknown` oder `unavailable` | keine Aktion | Vorübergehende Bridge-/Geräteausfälle schalten nichts um |

### Einschalten

Beim Einschalten wird zuerst geprüft, welche Attribute am Quelllicht vorhanden
sind. Dadurch wird kein künstlicher Wert wie Helligkeit `0` oder eine
Farbtemperatur `0` an die Ziellampen gesendet, wenn das Quelllicht die
Eigenschaft nicht anbietet.

### Helligkeit

Home Assistant verwendet für `brightness` einen Bereich von 0 bis 255. Der
Blueprint überträgt den am Quelllicht gemeldeten Wert direkt. Eine Prozentanzeige
im Dashboard wird von Home Assistant in diesen Wertebereich umgerechnet.

### Farbtemperatur

Aktuelle Entitäten melden normalerweise `color_temp_kelvin`. Einige ältere
Entitäten melden `color_temp` als Mired-Wert. Der Blueprint verwendet Kelvin,
und rechnet den älteren Wert nach dieser Beziehung um:

```text
Kelvin = 1.000.000 / Mired
```

Eine Ziellampe kann den Wert trotzdem ablehnen oder begrenzen, wenn er außerhalb
ihrer technischen Min-/Max-Grenzen liegt. Bei unterschiedlichen Lampen im
gleichen Bereich kann daher nicht garantiert werden, dass jede Lampe denselben
physikalischen Wert übernimmt.

### Unterschiedliche Fähigkeiten der Ziellampen

Eine reine Ein/Aus-Lampe kann Bestandteil des Bereichs sein. Sie kann dann
Ein/Aus synchronisieren, aber keine Helligkeit oder Farbtemperatur umsetzen.
Dimmbare Lampen ohne Farbtemperatur übernehmen die Helligkeit. Lampen mit
Farbtemperatur übernehmen beide Werte, sofern sie den jeweiligen Wert
unterstützen.

## Laufzeitverhalten und Rückkopplungsschutz

Die Automation läuft mit `mode: restart`. Wenn während einer laufenden Aktion
ein neuer Wert vom Quelllicht kommt, wird der alte Lauf beendet und der neue
Wert verarbeitet. Das verhindert, dass ein älterer Sliderwert nach einem
neueren Wert noch nachträglich auf die Lampen geschrieben wird.

Das Quelllicht wird bei jedem `light.turn_on` und `light.turn_off` über
`target.exclude` ausgenommen. Das ist wichtig, wenn die Quelle selbst dem
Zielbereich `Treppenhaus` zugeordnet ist. Die Automation verteilt dann Werte an
die anderen Lichter, verändert aber nicht erneut ihr eigenes Masterlicht.

Die Synchronisierung ist trotzdem bewusst einseitig. Wenn eine Ziellampe
manuell verändert wird, wird diese Änderung nicht zur Quelle zurückkopiert.
Bei der nächsten Änderung des Quelllichts wird der Wert der Quelle wieder auf
die Ziellampen verteilt.

## Zusammenspiel mit der Flurbeleuchtung

Die bestehende Automation [Flurbeleuchtung](https://github.com/BenAhrdt/SmartHome/blob/main/Home%20Assistant/Blueprints/Flurbeleuchtung/Flurbeleuchtung.yaml)
kann weiterhin den Bereich `Treppenhaus` schalten. Der
Bereichssynchronisierungs-Blueprint ist eine zusätzliche Ebene:

- Die Flurbeleuchtung schaltet den Bereich abhängig von Bewegung, Helligkeit,
  Zeit, Freigaben und Kalenderzuständen.
- Das Quelllicht liefert die gemeinsamen Helligkeits- und
  Farbtemperaturwerte.
- Die Bereichssynchronisierung verteilt Änderungen des Quelllichts auf die
  Lampen im Bereich.

### Wichtig für das Quelllicht

Wenn die Flurbeleuchtung auch das Quelllicht ein- und ausschalten soll, muss
das Quelllicht selbst dem von der Flurbeleuchtung verwendeten Lichtbereich
zugeordnet sein. Ist es einem anderen Bereich zugeordnet, schaltet die
Flurbeleuchtung es nicht automatisch mit.

Das Quelllicht wird nur in dieser Synchronisierungsautomation ausgeschlossen.
Die bestehende Flurbeleuchtung darf es weiterhin als Teil ihres Lichtbereichs
schalten. Dadurch kann das Bewegungslicht den Master einschalten; der Blueprint
überträgt anschließend die aktuellen Masterwerte auf die übrigen Lampen.

### Warum eine separate Automation?

Die Flurbeleuchtung enthält die Bewegungs-, Helligkeits-, Zeit- und
Kalenderlogik. Die Bereichssynchronisierung enthält ausschließlich die
Master-zu-Bereich-Verteilung. Beide Aufgaben bleiben dadurch unabhängig und
können getrennt getestet oder später für andere Räume wiederverwendet werden.

## Was der Blueprint nicht macht

- Er ersetzt keine Bewegungs- oder Zeitautomation.
- Er startet beim Home-Assistant-Neustart nicht automatisch eine neue
  Synchronisierung, wenn das Quelllicht bereits unverändert `on` ist.
- Er liest keine RGB-, HS- oder XY-Farbwerte ein.
- Er synchronisiert keine Effekte, Profile, Flash-Zustände oder Übergangszeiten.
- Er synchronisiert nicht von Ziellampen zurück zum Quelllicht.
- Er steuert keine `switch.*`-Entität als Quelllicht.
- Er kann eine Lampe außerhalb des ausgewählten Bereichs nicht erreichen.

## Prüfen und testen

### 1. Entity-ID und Attribute kontrollieren

Unter **Entwicklerwerkzeuge -> Zustände** die Quellentität öffnen. Für den
Treppenhausfall muss dort mindestens diese Entität existieren:

```text
light.treppenhausbeleuchtung_treppenhausbeleuchtung
```

Erwartet werden:

- Zustand `on` oder `off`
- `brightness` für die Helligkeit, falls dimmbar
- `color_temp_kelvin` für die Farbtemperatur
- bei älteren Entitäten eventuell `color_temp`

Wenn die Entität dort als `switch.*` erscheint, muss zuerst eine geeignete
`light.*`-Entität aus der Bridge bereitgestellt werden.

### 2. Zielbereich kontrollieren

In **Einstellungen -> Bereiche, Zonen & Etagen -> Treppenhaus** prüfen, ob alle
gewünschten Lampen dem Bereich zugeordnet sind. Eine Lampe in einem anderen
Bereich wird durch den Bereichszielwert nicht erreicht.

### 3. Funktionstest

Den Test in dieser Reihenfolge durchführen:

1. Quelllicht ausschalten und prüfen, ob alle Ziellampen ausgehen.
2. Quelllicht einschalten und prüfen, ob alle Ziellampen einschalten.
3. Helligkeit am Quelllicht deutlich verändern, zum Beispiel von 30 % auf
   80 %.
4. Farbtemperatur deutlich verändern, zum Beispiel von warm nach kalt.
5. Eine Ziellampe manuell verändern und beobachten, dass die Quelle dadurch
   nicht verändert wird.
6. Das Quelllicht erneut verändern und prüfen, dass der neue Masterwert wieder
   auf die Ziellampen verteilt wird.

Bei Problemen die Automation öffnen und unter **Ablaufverfolgungen** prüfen,
ob sie ausgelöst wurde, welcher Trigger vorlag und welche Attribute Home
Assistant beim Auslösen gesehen hat.

## Fehlerbehebung

### Die Automation reagiert gar nicht

- Prüfen, ob die Automation aktiviert ist.
- Prüfen, ob als Quelllicht wirklich eine `light.*`-Entität ausgewählt ist.
- Prüfen, ob die Entity-ID noch stimmt und nicht `unavailable` ist.
- Einen echten Zustands- oder Attributwechsel auslösen; das Speichern der
  Automation allein startet keine Synchronisierung.
- Die Ablaufverfolgung der Automation öffnen. Gibt es keinen Lauf, hat der
  State-Trigger keinen passenden Zustandswechsel gesehen.

### Ein/Aus funktioniert, aber die Helligkeit nicht

- Prüfen, ob das Quelllicht ein `brightness`-Attribut besitzt.
- Prüfen, ob die Ziellichter dimmbar sind.
- Bei Gruppen- oder Bridge-Entitäten kontrollieren, ob die Helligkeit an der
  `light.*`-Entität und nicht nur an einer separaten Sensor-Entität anliegt.
- Prüfen, ob die Bridge den neuen Helligkeitswert tatsächlich an Home
  Assistant meldet. Der Blueprint kann nur Werte weitergeben, die als
  Zustandsattribut ankommen.

### Die Farbtemperatur wird nicht übernommen

- Prüfen, ob das Quelllicht `color_temp_kelvin` oder `color_temp` meldet.
- Prüfen, ob die Ziellichter Farbtemperatur unterstützen.
- Prüfen, ob der Wert innerhalb des von den Ziellichtern unterstützten
  Bereichs liegt.
- Prüfen, ob das Licht eventuell nur RGB-Farbe, aber kein variables Weißlicht
  unterstützt. RGB und Farbtemperatur sind unterschiedliche Lichtfunktionen.

### Nur einige Lampen reagieren

- Prüfen, ob alle Lampen wirklich dem ausgewählten Bereich zugeordnet sind.
- Prüfen, ob eine Lampe versteckt oder deaktiviert ist.
- Prüfen, ob die betroffene Lampe `unavailable` ist.
- Die Lampe einzeln über **Entwicklerwerkzeuge -> Aktionen** testen.

### Das Quelllicht wird nicht von der Flurbeleuchtung geschaltet

Das Quelllicht liegt dann wahrscheinlich nicht im von der Flurbeleuchtung
verwendeten Zielbereich. Entweder wird es diesem Bereich zugeordnet oder die
Flurbeleuchtung muss um ein separates Ziellicht ergänzt werden.

### Das Licht flackert oder Werte wirken verzögert

- Prüfen, ob mehrere Automationen gleichzeitig dieselben Ziellampen steuern.
- Prüfen, ob die Bridge bei jedem Slider-Schritt viele Zwischenwerte meldet.
- Die Ablaufverfolgungen beider Automationen vergleichen.
- `mode: restart` verarbeitet den jeweils letzten Start; die eigentliche
  Verzögerung kann dennoch in der Bridge oder im Funknetz entstehen.

## Technische Referenz

Der Blueprint enthält zwei Eingaben:

| Eingabe | Selector | Verwendung |
| --- | --- | --- |
| `source_light` | Entity, Domain `light` | Trigger und Masterwerte |
| `target_area` | Area | Ziel für alle Lichtaktionen |

Der Ablauf im Blueprint ist:

1. State-Trigger auf `source_light`.
2. Nur `on` und `off` werden verarbeitet.
3. Bei `off`: `light.turn_off` für `target_area`, Quelle ausgeschlossen.
4. Bei `on`: vorhandene Helligkeit und Farbtemperatur lesen.
5. `light.turn_on` für `target_area`, Quelle ausgeschlossen.
6. Bei schnellen Folgeänderungen den vorherigen Lauf mit `mode: restart`
   ersetzen.

Quellcode und Referenzen:

- [Blueprint-Datei im Repository](https://github.com/BenAhrdt/SmartHome/blob/main/Home%20Assistant/Blueprints/Licht-Bereichssynchronisierung/Licht-Bereichssynchronisierung.yaml)
- [Home Assistant: State-Trigger](https://www.home-assistant.io/triggers/state/)
- [Home Assistant: Automation-Ziele](https://www.home-assistant.io/docs/automation/targets/)
- [Home Assistant: `light.turn_on`](https://www.home-assistant.io/actions/light.turn_on/)
- [Home Assistant: Light-Integration](https://www.home-assistant.io/integrations/light/)

## Änderungsverlauf

- **2026-12-22:** Vollständige Dokumentation des Blueprints mit konkreter
  Konfiguration, Datenfluss, Laufzeitverhalten, Flurbeleuchtung,
  Grenzfällen, Diagnose und technischer Referenz.
