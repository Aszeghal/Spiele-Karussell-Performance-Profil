# Spiele-Karussell – Performance-Profil

Ein eigenständiges, erweiterbares Diagnosemodul für das [Spiele-Karussell](https://github.com/Aszeghal/spiele-karussell). Es soll eine lokal gespeicherte Spiele-Kompatibilitätsdatenbank aufbauen – durch ganz normales Spielen statt durch gesonderte Benchmark-Sitzungen.

**Status:** v0.1.0 – Konzeptstand (17.12.2026); noch keine Implementierung oder gemessenen Spielergebnisse.

## Funktionsumfang

- Automatische Erstdiagnose bei ungetesteten lokalen Spielen.
- Optionaler Wiederholungstest in der bestehenden SELECT-Hilfe-Seite.
- 2 Minuten Karenzzeit, danach standardmäßig 15 Minuten Messung; Dauer in 5-Minuten-Schritten einstellbar.
- Datierte TXT-Protokolle, maschinenlesbare Messdaten und Zusammenführung gleichartiger Messungen.
- Separate Profile pro Rechner, Spiel und tatsächlicher Spielauflösung.
- Farbpunkt und Auflösung auf dem Thumbnail; bis zu sechs lokale Spieler in der bestehenden Spieleranzeige.
- GFN bleibt zunächst von lokalen Leistungsmessungen ausgenommen.
- Keine aufwendige Erkennung von Menüs oder Ladebildschirmen; kein Erfassen der Grafikdetails.

## Zielplattformen

1. ZOTAC ZBOX CI520 nano (Linux Mint, 8 GB RAM) – Erstentwicklung.
2. ASUS Zenbook Duo UX482EG (Linux Mint) – zweite Linux-Testplattform.
3. HP OMEN (Windows) – optionale spätere Erweiterung.

Die Messwerkzeuge sind plattformspezifisch; das Datenformat soll plattformneutral sein.

## Dokumentation

- [Roadmap](ROADMAP.md)
- [Bedienkonzept](docs/BEDIENKONZEPT.md)
- [Datenformat](docs/DATENFORMAT.md)
- [Testplan](docs/TESTPLAN.md)
- [Änderungsverlauf](CHANGELOG.md)

## Entwicklung

Vor Änderungen den funktionierenden Stand des Hauptprojekts sichern. Jede erfolgreich abgenommene Entwicklungsstufe wird per Git-Commit und möglichst per Versions-Tag festgehalten. Diagnosefehler dürfen das Spielen nicht verhindern. Keine individuellen Messprotokolle oder personenbezogenen Systemdaten ins öffentliche Repository übernehmen.

**So wenig Technik wie nötig, so viel Erkenntnis wie möglich.**
