# STROMLAB · Prop Designer

**V0.3 DEV – interaktive Material- und Konstruktionsvorschau · Stromschlag Productions**

Ein eigenständiger Browsereditor für gelaserte, mehrlagige MDF-Requisiten. Der erste Prototyp verwendet native SVG-Geometrie und läuft ohne Server, API oder Build-Schritt. Alle Maße sind Millimeter. `index.html` kann lokal geöffnet werden; für GitHub Pages die Quelle `main` / `/(root)` wählen.

## Enthalten

- Grundplatte und zusätzliche MDF-Auflagen, Position, Abmessungen, Farbe, Stärke, Eckenradius
- Elementeditor mit Raster, Ziehen, exakten X/Y-Maßen, Zentrierung, Drittelpositionen, Kopieren, Rückgängig/Wiederholen
- Lüftungsgenerator mit Live-Schiebereglern für Abmessungen, Anzahl, Steg und Rand (gekoppelt oder getrennt für links/rechts und oben/unten), horizontaler oder vertikaler Ausrichtung; präzise Zahlenfelder und berechnete Schlitzmaße
- Rundbohrung, Langloch, Dreifachschlitz, Fenster und Festplattenmotor; Motor-Außendurchmesser und Montagebohrung getrennt, eigene Motorvorlagen speicherbar
- Konstruktion und Materialdarstellung; visuelle Farbmuster für Plattenfarbe und Hinterlegung, eigene Farbtöne, stufenloses Weathering mit drei Presets
- Import eigener SVG-Geometrie sowie der STROMLAB-Kandidatenbibliothek (JSON); lokale Speicherung, Projekt-Export/Import
- Einzelplatten-SVG und einfache automatische Anordnung auf rechteckigen Materialbögen; A3, 6 mm Rand und 3 mm Teilabstand voreingestellt. Nur ganze platzierte Platten werden exportiert. Bei nicht passenden Teilen wird der Bogenexport gesperrt.

## Grenzen dieser Fassung

Entwicklungsprototyp, noch kein freigegebenes Fertigungsprogramm. Die initialen Motor- und Displaymaße sind Beispiele und müssen am realen Bauteil gemessen werden. Der Export enthält Konturkoordinaten, keine Laserleistung, Geschwindigkeit oder Schnittspaltkorrektur. Die Prüfung kontrolliert rechteckige Plattengrenzen, keine vollständigen Konturkollisionen, Schraubenpassungen oder Mindeststege. Rechteckige Bögen und Reststücke sind möglich, unregelmäßige Restflächen, automatische Drehung, freie Polygonkonturen, Explosionsansicht und ausgefeilte Materialvorschau folgen später. Importierte SVGs werden auf unterstützte geometrische Elemente reduziert; Text, Bilder, CSS, Filter und komplexe Referenzen werden nicht übernommen. SVG und Gravier-/Schnittzuordnung im Laserprogramm kontrollieren. Die originalen persönlichen LightBurn-Projekte und Bibliotheksdateien bleiben privat und werden lokal importiert.

## Weitere Entwicklung

Die Motor-Bibliothek soll reale Exemplare mit gemessener Außenkontur, Montagebohrung, Einbautiefe und Platzbedarf berücksichtigen. Später: Display-/Schalterprofile, automatische Gruppenanordnung mit Mindestabständen, unterschiedliche Farbprofile, freie Restholzflächen, durchgängige Konturprüfung, Montageansicht, Offline-PWA und erweiterbare Bauteilbibliothek.

Das Original-Stromschlag-Audio-Logo stammt aus der bestehenden Stromschlag-Productions-Homepage und ist für die lokale Ausführung eingebettet.
