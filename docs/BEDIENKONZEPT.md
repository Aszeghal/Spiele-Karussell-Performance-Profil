# Bedienkonzept

## Spielstart

1. Im Karussell Spiel auswählen. Quellenbadge und lokale Spielerzahl bleiben sichtbar.
2. SELECT öffnet wie bisher die Hilfe des Spiels, nicht direkt die Diagnose.
3. Bei ungetestetem lokalen Spiel ist die Erstdiagnose verpflichtend.
4. Bei bereits getestetem lokalem Spiel läuft der normale Start ohne Diagnose, außer der Wiederholungs-Haken ist gesetzt.
5. Mit aktiver Diagnose: Spiel starten, 2 Minuten Karenzzeit, dann messen. Die Standardmessdauer beträgt 15 Minuten (17 Minuten ab Spielstart).
6. Die Diagnose endet ohne Eingriff ins Spiel. Bei Spielende vor Abschluss werden die bislang erhobenen Daten als unvollständig archiviert. Fehlgeschlagene Messung darf den Spielstart nicht verhindern.

GFN-Spiele werden ohne Diagnose gestartet. Keine zusätzliche Streaming-Analyse.

## Hilfe-Seite
- Spieleranzahl: 1–6, direkt mit Controller auswählbar; bestehende Anzeige erhalten, kein separater Spielerzahlfilter.
- Checkbox: Erneuten Performance-Test durchführen.
- Messdauer: per Cursor/Steuerkreuz in 5-Minuten-Schritten ändern, Standard 15 Minuten.
- Karenzzeit: 2 Minuten (fest).
- Vorschlag: Dauer dauerhaft speichern; erfolgreichen Wiederholungstest durch Rücksetzen des Hakens quittieren.
- Profilübersicht: Auflösung, Messungsanzahl, Gesamtmesszeit, Ø FPS und 1 % Low, Bewertung je Auflösung.

## Cover-Indikatoren

| Farbe | Bedeutung (vorläufig) |
| --- | --- |
| Dunkelgrün | Optimal, Ziel stabile 60 FPS |
| Hellgrün | Gut, Ziel stabile 30 FPS |
| Gelb | Spielbar mit Einschränkungen |
| Orange | Eingeschränkt, häufige Einbrüche oder niedrige FPS |
| Grau | Ungetestet / keine gültigen Messdaten |
| Blau | Cloud/GFN – keine lokale Bewertung |

Farbpunkt neben Auflösungslabel in einer oberen Ecke des Covers. Verschiedene Bewertungen bei 720p und 1080p werden parallel sichtbar. Bei gleicher Bewertung genügt die höchste getestete Auflösung; alte Messdaten bleiben vollständig bestehen. Die tatsächlichen Schwellen sind erst nach den Praxistests festzulegen (nicht nur anhand von Durchschnitts-FPS).

Fiktives Beispiel: Victor Vran auf NANO – gelb 720p, orange 1080p. Keine reale Messung.
