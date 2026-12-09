# Changelog

## 0.4.3
- Der Hilfe-Link (?) und der Fehler-Link zeigen jetzt auf das Integrations-Repository statt auf das Gateway-Repository.

## 0.4.2
- Neu: eigenes Icon und Logo (Ordner `brand`), das Home Assistant ab 2026.3 direkt aus der Integration laedt.

## 0.4.1
- Beim manuellen Einrichten sucht die Integration kurz im Netz und sagt, wenn sie ein Gateway gefunden hat. Adresse und Port sind dann schon eingetragen.

## 0.4.0
- Neu: `climate`-Entität für den Heizkreis (Heizen/Aus, Solltemperatur, Voreinstellungen Eco und Party) und `water_heater`-Entität für das Warmwasser (Ist- und Solltemperatur).
- Der Name ist jetzt "Viessmann Local Heating Integration". Jede Version wird als GitHub-Release veroeffentlicht, damit HACS die Versionsnummer statt eines Commit-Hashes zeigt.

## 0.3.0
- Neu: automatische Erkennung des Gateways im Netz (mDNS). Nur der Token ist noch einzugeben. Ändert sich die IP-Adresse, wird der Eintrag selbst aktualisiert.

## 0.2.0
- Lizenz: GPL-3.0.
- Neu: Schalter für Partybetrieb und Sparbetrieb, Party-Temperatur als Zahl.
- Neu: Sensoren für die Zeitprogramme Heizung und Warmwasser (Schaltzeiten von heute, ganze Woche als Attribute) und Dienst `set_schedule` zum Ändern.
- Neu: Binärsensor Ferienprogramm mit den Diensten `set_holiday` und `clear_holiday`.
- Entfernt: Zirkulationspumpe (die Anlage hat keine).

## 0.1.0
- Erste Version: Sensoren (Temperaturen, Brennerlaufzeit, berechneter Ölverbrauch), Binärsensoren (Brenner, Pumpen, Störung, Verbindung), Config-Flow mit Neu-Authentifizierung.
- Zahlen und Auswahl für Sollwerte und Betriebsart nur, wenn das Gateway Schreiben freigegeben hat.
