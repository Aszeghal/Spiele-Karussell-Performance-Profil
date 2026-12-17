# Abnahme- und Testplan

## Referenzmessungen

NANO, 8 GB RAM: Victor Vran zunächst in 1280 × 720, danach in 1920 × 1080. Jeweils 2 Minuten Karenzzeit und 15 Minuten Messung. Mindestens eine Wiederholungsmessung mit gleicher Auflösung. Zusätzlich ein leichtes lokales Spiel wie Broforce. Einzel- und Couch-Koop-Betrieb nach Bedarf testen. Keine erwarteten FPS als Messergebnisse ausgeben.

## Prüffälle

| Fall | Erwartetes Ergebnis |
| --- | --- |
| Ungetestetes lokales Spiel | Diagnose automatisch aktiv |
| Getestetes Spiel ohne Haken | Normaler Spielstart ohne Diagnose |
| Getestetes Spiel mit Haken | Erneute Diagnose; bei Erfolg Haken zurücksetzen |
| Dauerwahl | Controller ändert Messzeit in 5-Minuten-Schritten; Karenzzeit bleibt 2 Minuten |
| SELECT | Hilfe öffnet unverändert |
| Lokaler Multiplayer | Spielerzahl 1–6 wählbar, Anzeige vorhanden |
| GFN | Spielstart ohne lokale Messung |
| Ablauf der Messzeit | Diagnose beendet sich, Spiel läuft weiter |
| Frühes Spielende | Teilprotokoll gespeichert, ungültige Daten verfälschen kein Profil |
| Fehlendes Messwerkzeug | Kein blockierter Spielstart, keine erfundenen Messwerte |
| Mehrere gültige Messungen, gleiche Auflösung | Aggregation korrekt, alle Originalprotokolle bleiben |
| 720p / 1080p | Getrennte Profile; unterschiedliche Ergebnisse sichtbar |
| Unbekannte oder wechselnde Auflösung | Keine Verwechslung mit Desktopauflösung; Zuordnung oder getrennte Ablage |
| Zwei Rechner | Profile trotz gleicher Spiel-ID voneinander unabhängig |
| Geänderte Hardware | Neue Messgeneration; alte Messdaten bleiben erhalten |
| Gleiche Bewertung in zwei Auflösungen | Höchste getestete Auflösung am Cover, beide Profile verfügbar |
| Unterschiedliche Bewertung | Beide Auflösungsindikatoren am Cover sichtbar |
| Wiederholte Datenübernahme | Dieselbe Messung zählt nicht doppelt |

Regression: bestehende Suche, Quellenbadges, lokale Spieleranzeige, Controller-Bedienung, Schließen beim Spielstart und Doppelstartschutz bleiben funktionsfähig.

Performance: Messung darf den NANO möglichst wenig belasten. Overhead und thermische Stabilität in der Praxis prüfen; keine aufwendigen Ladebildschirm-/Menüfilter. Schwellenwerte erst anhand echter Messungen definieren.

## Sicherung

Nach bestätigter Abnahme Commit und möglichst Versions-Tag festhalten. Diese Dokumentation ist ein Konzeptstand, kein Nachweis funktionierender Software.
