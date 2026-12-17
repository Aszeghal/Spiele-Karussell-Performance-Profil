# Roadmap – Performance-Profil

Planungsstand: 17.12.2026. Konzeptstand, keine Implementierung.

## Ziel

Ein eigenständiges, offline nutzbares Modul für eine automatisch wachsende, rechnerbezogene Spiele-Kompatibilitätsdatenbank. Der Anwender spielt normal; das Modul ermittelt eine praktische Leistungsorientierung für den nächsten Start.

## Entwicklungsphasen

### V1.0 – Diagnosekern (NANO)
- [ ] Native Linux-Spiele, Proton und die Startwege über Steam und Heroic (GOG/Epic) untersuchen.
- [ ] MangoHud als Kandidat für FPS/Frametimes prüfen; ergänzende Systemmesswerte mit geringem Overhead sammeln.
- [ ] 2 Minuten Karenzzeit, standardmäßig 15 Minuten Messung, danach selbstständiges Ende der Diagnose.
- [ ] Datierte TXT-Protokolle und maschinenlesbare Daten; vorzeitiges Beenden und Messfehler abfangen.
- [ ] Abnahme zunächst mit Victor Vran sowie einem einfachen Spiel wie Broforce.

### V1.1 – Karussell-Integration
- [ ] SELECT öffnet unverändert die vorhandene Hilfe-Seite.
- [ ] Maximale lokale Spielerzahl von 1 bis 6 (z. B. Astro Duel und TMNT: Shredder’s Revenge).
- [ ] Erstdiagnose automatisch bei ungetesteten lokalen Spielen; weitere Messungen standardmäßig aus.
- [ ] Aktivierbarer Haken für Wiederholungstest in der Hilfe, Dauer per Steuerkreuz in 5-Minuten-Schritten.
- [ ] Vorhandene Funktionen (Suche, Quellenbadges, Spieleranzeige, Doppelstartschutz) erhalten.
- [ ] GFN von Diagnose ausnehmen.

### V1.2 – Aggregation und Archiv
- [ ] Eigenständige Profile nach Rechner, Spiel und tatsächlicher Spielauflösung.
- [ ] Gültige Messungen gewichtet zusammenführen; 1 % Low aus geeigneten Rohdaten neu berechnen.
- [ ] Einzelprotokolle und Rohdaten dauerhaft behalten; abweichende Auflösungen nie vermischen.
- [ ] Profilzusammenfassung maschinenlesbar für schnellen Zugriff im Launcher bereitstellen.

### V1.3 – Leistungsindikatoren
- [ ] Farbpunkt mit Auflösungslabel an oberer Cover-Ecke; die bestehenden Badges und Spielerzahl bleiben.
- [ ] Mehrere Auflösungen bei unterschiedlichem Ergebnis darstellen; bei identischer Bewertung nur höchste getestete Auflösung anzeigen.
- [ ] Details und Anzahl der Messungen in der Hilfe anzeigen.
- [ ] Farbgrenzen anhand echter Messergebnisse bestimmen und validieren.

### V1.4 – Weitere Linux-Rechner
- [ ] ASUS Zenbook Duo als zweite Testplattform; Intel/NVIDIA-Konfiguration im Profil berücksichtigen.
- [ ] Gemeinsames Datenformat ohne Vermischung der Geräte.
- [ ] Geeigneten lokalen Austausch-/Synchronisationsweg ermitteln; keine externe Datenbank voraussetzen.

### V2.0 – Optionale OMEN-/Windows-Erweiterung
- [ ] Hardwareinventur und geeignete Windows-Messwerkzeuge prüfen.
- [ ] Messdaten in dasselbe plattformneutrale Schema übertragen.
- [ ] Separate OMEN-Profile in der gemeinsamen Datenbasis nutzbar machen.

## Arbeitsweise
Nach jeder nachweislich funktionierenden Stufe: Änderungen versionieren, Tests dokumentieren, geprüften Commit sichern und nach Möglichkeit mit einem Tag versehen. Erst danach weiter experimentieren. Die eigenständige Modulversion ist nicht automatisch die Version des Hauptprojekts.

## Offene technische Fragen
Tatsächliche Spielauflösung gegenüber Desktopauflösung oder internem Render-Scaling; geeignete FPS- und Frametime-Daten je Launch-Weg; Mess-Overhead speziell auf NANO; Mindestgültigkeit abgebrochener Messungen; Farbgrenzen; Austausch zwischen Rechnern. Grafikdetails werden bewusst nicht erfasst. GFN-Messungen sind nicht Bestandteil der ersten Ausbaustufen.
