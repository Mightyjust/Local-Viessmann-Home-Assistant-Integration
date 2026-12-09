# Viessmann Local Heating Assistant für Home Assistant

Home-Assistant-Integration für das lokale Gateway [Local-Viessmann-Optolink-Home-Assistant](https://github.com/Mightyjust/Local-Viessmann-Optolink-Home-Assistant). Ohne Cloud, ohne Viessmann-Konto, ohne MQTT. Die Integration spricht nur mit dem Gateway auf dem Raspberry Pi, nicht direkt mit der Heizung.

**Voraussetzung:** Das Gateway läuft und ist erreichbar (Installation siehe dessen Repository).

## Installation über HACS

1. HACS öffnen, Menü oben rechts, **Benutzerdefinierte Repositories**.
2. Adresse `https://github.com/Mightyjust/Local-Viessmann-Home-Assistant-Integration` eintragen, Kategorie **Integration**.
3. „Viessmann Local Heating Assistant“ herunterladen, Home Assistant neu starten.
4. Läuft das Gateway im selben Netz, erscheint es unter Einstellungen, Geräte und Dienste als „Entdeckt“ (nur den API-Token eingeben). Sonst von Hand: Einstellungen, Geräte und Dienste, Integration hinzufügen, „Viessmann Local Heating Assistant“. Einzugeben sind Adresse und Port des Gateways (Standard 8080) und der API-Token. Der Token steht im Dashboard des Gateways unter System, oder in `data/api_token` auf dem Raspberry Pi.

Von Hand geht es auch: den Ordner `custom_components/viessmann_local` in das Konfigurationsverzeichnis von Home Assistant kopieren und neu starten.

Wird der Token im Dashboard geändert, fragt Home Assistant nach dem neuen Token.

## Entitäten

| Entität | Hinweis |
|---|---|
| Sensoren Außen-, Kessel-, Vorlauf-, Warmwasser-, Abgastemperatur | Messwerte, Klasse Temperatur |
| Brennerlaufzeit | Stunden, aus dem Zähler der Regelung |
| Binärsensoren Brenner, Pumpen, Störung | Brenner wird aus der Laufzeit abgeleitet (Attribut `derived`) |
| Verbindung zur Heizung | Diagnose: ob das Gateway die Regelung erreicht |
| Heizöl und Energieinhalt (berechnet) | Nur, wenn im Gateway ein Öldurchsatz konfiguriert ist. Berechnung, keine Messung. Für das Energie-Dashboard geeignet. |
| Brennerstarts | Standardmäßig deaktiviert, die Bedeutung des Zählers ist noch nicht am Display bestätigt |
| Sollwerte, Betriebsart, Heizkurve | Diagnose-Sensoren (teils standardmäßig deaktiviert) |
| Zahlen und Auswahl (Soll, Betriebsart, Party-Temperatur) | **Nur**, wenn im Gateway `writes.enabled: true` gilt und der Datenpunkt im Profil geprüft ist. Sonst gibt es sie nicht. |
| Schalter Partybetrieb, Sparbetrieb | Gleiche Bedingung. Party und Sparbetrieb schließen sich in der Regelung gegenseitig aus. |
| Sensor „Zeitprogramm Heizung M2“ und „Zeitprogramm Warmwasser“ | Zustand: die Schaltzeiten von heute. Attribute: alle sieben Tage (`mo` bis `so`), `writable`. |
| Binärsensor „Ferienprogramm“ | An, solange das Ferienprogramm läuft (Abreisetag bis Rückreisetag). Attribute `set`, `start_date`, `end_date`. |

Ein Wert, der veraltet oder ungültig ist (zum Beispiel bei unterbrochener Verbindung zur Heizung), erscheint als „nicht verfügbar“, nie als alter Wert. Das Gateway wird alle 15 Sekunden aus seinem Cache abgefragt; das belastet die Heizung nicht zusätzlich.

## Dienste

Alle drei Dienste schreiben nur, wenn das Gateway Schreiben freigegeben hat. Das Gateway prüft die Eingabe, schreibt und liest zurück. Bei einer Ablehnung zeigt Home Assistant die Meldung der Heizung an.

| Dienst | Ziel | Felder |
|---|---|---|
| `viessmann_local.set_schedule` | Sensor „Zeitprogramm …“ | `days` (`mo`, `di`, `mi`, `do`, `fr`, `sa`, `so`), `slots` (bis 4 Fenster mit `on` und `off`, 10-Minuten-Raster, 00:00 bis 24:00, aufsteigend, ohne Überlappung). Eine leere Liste schaltet den Tag aus. |
| `viessmann_local.set_holiday` | Binärsensor „Ferienprogramm“ | `start_date` (Abreisetag), `end_date` (Rückreisetag, nicht in der Vergangenheit, höchstens 366 Tage) |
| `viessmann_local.clear_holiday` | Binärsensor „Ferienprogramm“ | keine |

Beispiel (Heizung werktags früh und abends):

```yaml
service: viessmann_local.set_schedule
target:
  entity_id: sensor.heizung_zeitprogramm_heizung_m2
data:
  days: [mo, di, mi, do, fr]
  slots:
    - {on: "06:00", off: "08:00"}
    - {on: "17:00", off: "22:00"}
```

## Grenzen dieser Version

- Keine `climate`- und `water_heater`-Entitäten. Sie kommen, sobald das Schreiben an der echten Heizung getestet ist.
- Getestet ist die Integration mit automatischen Tests (Home-Assistant-Testumgebung gegen ein simuliertes Gateway), noch nicht in einer laufenden Home-Assistant-Instanz. Ein Zirkulationsprogramm gibt es nicht: Die unterstützte Anlage hat keine Zirkulationspumpe.

## Lizenz

GNU General Public License, Version 3 (GPL-3.0), siehe `LICENSE`. Copyright (C) 2026 Mighty.
