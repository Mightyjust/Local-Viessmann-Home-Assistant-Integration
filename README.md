# Viessmann Local Heating Assistant für Home Assistant

Home-Assistant-Integration für das lokale Gateway [Local-Viessmann-Optolink-Home-Assistant](https://github.com/Mightyjust/Local-Viessmann-Optolink-Home-Assistant). Ohne Cloud, ohne Viessmann-Konto, ohne MQTT. Die Integration spricht nur mit dem Gateway auf dem Raspberry Pi, nicht direkt mit der Heizung.

**Voraussetzung:** Das Gateway läuft und ist erreichbar (Installation siehe dessen Repository).

## Installation über HACS

1. HACS öffnen, Menü oben rechts, **Benutzerdefinierte Repositories**.
2. Adresse `https://github.com/Mightyjust/Local-Viessmann-Home-Assistant-Integration` eintragen, Kategorie **Integration**.
3. „Viessmann Local Heating Assistant“ herunterladen, Home Assistant neu starten.
4. Einstellungen, Geräte und Dienste, Integration hinzufügen, „Viessmann Local Heating Assistant“. Einzugeben sind Adresse und Port des Gateways (Standard 8080) und der API-Token. Der Token steht im Dashboard des Gateways unter System, oder in `data/api_token` auf dem Raspberry Pi.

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
| Zahlen und Auswahl (Soll, Betriebsart) | **Nur**, wenn im Gateway `writes.enabled: true` gilt und der Datenpunkt im Profil geprüft ist. Sonst gibt es sie nicht. |

Ein Wert, der veraltet oder ungültig ist (zum Beispiel bei unterbrochener Verbindung zur Heizung), erscheint als „nicht verfügbar“, nie als alter Wert. Das Gateway wird alle 15 Sekunden aus seinem Cache abgefragt; das belastet die Heizung nicht zusätzlich.

## Grenzen dieser Version

- Keine `climate`- und `water_heater`-Entitäten. Sie kommen, sobald das Schreiben an der echten Heizung getestet ist.
- Getestet ist die Integration bisher nur gegen eine simulierte Antwort des Gateways, noch nicht in einer echten Home-Assistant-Instanz (siehe Changelog).
