# Viessmann Local Heating Integration für Home Assistant

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Mightyjust&repository=Local-Viessmann-Home-Assistant-Integration&category=integration)

Home-Assistant-Integration für das lokale Gateway [Local-Viessmann-Optolink-Home-Assistant](https://github.com/Mightyjust/Local-Viessmann-Optolink-Home-Assistant). Ohne Cloud, ohne Viessmann-Konto, ohne MQTT. Die Integration spricht nur mit dem Gateway auf dem Raspberry Pi, nicht direkt mit der Heizung.

**Voraussetzung:** Das Gateway läuft und ist erreichbar (Installation siehe dessen Repository).

## Installation über HACS

Am schnellsten geht es mit dem Knopf oben: Er öffnet dein Home Assistant mit diesem Repository in HACS (HACS muss schon installiert sein). Oder von Hand:

1. HACS öffnen, Menü oben rechts, **Benutzerdefinierte Repositories**.
2. Adresse `https://github.com/Mightyjust/Local-Viessmann-Home-Assistant-Integration` eintragen, Kategorie **Integration**.
3. „Viessmann Local Heating Integration“ herunterladen, Home Assistant neu starten.
4. Läuft das Gateway im selben Netz, erscheint es unter Einstellungen, Geräte und Dienste als „Entdeckt“ (nur den API-Token eingeben). Sonst von Hand: Einstellungen, Geräte und Dienste, Integration hinzufügen, „Viessmann Local Heating Integration“. Einzugeben sind Adresse und Port des Gateways (Standard 8080) und der API-Token. Der Token steht im Dashboard des Gateways unter System, oder in `data/api_token` auf dem Raspberry Pi.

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

### Thermostat und Warmwasser

| Entität | Was sie zeigt und ändert |
|---|---|
| `climate.heizung_heizkreis_m2` | **Heizen** und **Aus** (Aus ist die Betriebsart „Nur Warmwasser“: Heizung aus, Warmwasser und Frostschutz laufen weiter). Solltemperatur normal (10 bis 30 °C). Voreinstellungen: Keine, **Eco** (Sparbetrieb) und **Party**. Während Party zeigt und ändert die Solltemperatur die Party-Raumtemperatur. Die Aktion „Heizen“ oder „Leerlauf“ folgt der Heizkreispumpe. |
| `water_heater.heizung_warmwasser` | Ist- und Solltemperatur (30 bis 60 °C). Der Zustand zeigt „heating“ (Ladepumpe läuft), „idle“ oder „off“. |

Die Regelung bleibt bei der Viessmann-Steuerung: Die Entitäten verändern nur Sollwerte und Betriebsarten, genau wie das Display. Das Warmwasser hat bewusst keinen Ein/Aus-Schalter, denn „Aus“ wäre auf dieser Anlage die Betriebsart des ganzen Heizkreises („Abschaltbetrieb“). Die Entitäten ändern nur, wenn am Gateway Schreiben eingeschaltet und der Wert freigegeben ist. Sonst sind sie nur lesend.

## Grenzen dieser Version

- Getestet ist die Integration mit automatischen Tests (Home-Assistant-Testumgebung gegen ein simuliertes Gateway). Die Schreibzugriffe selbst sind am Display der echten Heizung geprüft. Ein Zirkulationsprogramm gibt es nicht: Die unterstützte Anlage hat keine Zirkulationspumpe.
- Das Thermostat hat keine Ist-Raumtemperatur, weil die Anlage keinen Raumfühler hat.

## Lizenz

GNU General Public License, Version 3 (GPL-3.0), siehe `LICENSE`. Copyright (C) 2026 Mighty.
