# Datenformat – Entwurf

## Identität und Ablage

Profile werden nach stabiler Geräte-ID, stabiler Spiel-ID und tatsächlicher Spielauflösung getrennt. Bei wesentlicher Hardwareänderung neue Messgeneration anlegen, alte archivieren. Grafikdetails werden bewusst nicht erfasst und können die Streuung erhöhen.

```text
performance/
  NANO/
    victor-vran/
      1280x720/
        profil.json
        protokolle/
      1920x1080/
        profil.json
        protokolle/
  Mintbook-Duo/
  OMEN/
```

Der lokale Speicherort ist noch festzulegen. Individuelle Protokolle nicht in das öffentliche GitHub-Repository übernehmen. Rechnerkennungen und Spiel-IDs sollen portabel und nicht von veränderlichen Titeln allein abhängig sein.

## Messdaten

Je Messung eine eindeutige ID, Zeitstempel, Rechner- und Spiel-ID, Messgeneration, tatsächliche Spielauflösung, Messdauer, Status und Messwerkzeug. Zusätzlich, soweit zuverlässig verfügbar:
- Durchschnitts-FPS, Framezahl, Frametimes, 1 % Low.
- CPU-/GPU-Auslastung, Temperaturen, gegebenenfalls Takt und Hinweise auf Drosselung.
- RAM/Swap, Hardware und Treiber.

Datierte TXT-Protokolle lesbar erhalten; geeignete Rohdaten für die Aggregation separat maschinenlesbar archivieren. Fehlende Werte als nicht verfügbar speichern (nicht null FPS). Kein Überschreiben der Einzelmessungen.

Desktopauflösung gilt nicht automatisch als Spielauflösung. Bei unbekannter Auflösung manuelle Zuordnung anbieten oder vorläufig getrennt speichern. Wechsel während der Messung sauber getrennt erfassen oder aus der automatischen Zusammenführung ausschließen.

## Zusammenführung

- Nur gültige Messungen mit demselben Profil-Schlüssel und derselben Hardwaregeneration vereinen.
- Durchschnitts-FPS nach Messzeit gewichten; bevorzugt Gesamtframezahl / Gesamtmesszeit in Sekunden. Nur vergleichbare FPS-Messungen verwenden.
- 1 % Low nach einheitlicher Definition aus den vereinten geeigneten Frametime-Rohdaten neu berechnen, nicht aus gemittelten 1-%-Low-Werten. Ohne geeignete Rohdaten keine unbelegte Angabe erzeugen.
- Temperatur-Maxima nicht durch Mittelung verlieren.
- Messungsanzahl, Gesamtmesszeit, Ergebniswerte und Bewertungsstatus in profil.json zusammenfassen. Teilmessungen archivieren; Mindestgültigkeit erst anhand realer Daten bestimmen.
- Profil nach jedem gültigen Test neu berechnen. Doppelte Messungs-ID nicht erneut aggregieren. Alte Auflösungen und Rohdaten dauerhaft behalten.

JSON ist als einfacher Cache vorgeschlagen; Schema-Version, Feldnamen und Rohdatenformat werden bei V1.0/V1.2 festgelegt. Die gemeinsame Datenstruktur bleibt unabhängig vom Linux- oder Windows-Messwerkzeug.
