# Repository-Konsolidierung

Stand: 2026-06-08

## Hauptkopie

Dieses Repository ist die aktive Hauptkopie fuer Growatt-Datenerfassung, lokale Energieplattform-Logik und vorbereitete Growatt-Integration:

- Repository: `Thomash100/Growatt_Dat`
- Branch: `main`
- HEAD: `f31a731`
- Lokaler Status: sauber

## Abgrenzung

- Home-Assistant-Kuehlgeraet-Cockpit gehoert in `Thomash100/ha-kuehlgeraet-cockpit`.
- Aquarium-/weitere Home-Assistant-Integrationen werden erst nach geklaertem Hauptrepository angebunden.
- EVCC bleibt als eigener technischer Bereich getrennt, kann aber ueber die Energieplattform-Roadmap eingebunden werden.

## Sicherheitsregeln

- Keine Growatt-Zugangsdaten, MQTT-Zugangsdaten, Home-Assistant-Secrets, Tokens, `.env`, Datenbankdateien oder Logs committen.
- Lokale Altordner nur als Archiv verwenden und nicht parallel weiterentwickeln.

## Naechste Schritte

- Offene Altkopien suchen und bei Bedarf als Archiv kennzeichnen.
- Roadmap fuer Growatt, EVCC und Home-Assistant-Anbindungen zentral abstimmen.
- HA-Aquarium-Repositorynamen oder Zugriff klaeren.
