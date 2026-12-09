# Changelog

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
