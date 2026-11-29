# Umsetzungskriterien

## Erledigt

- Die frühere Tagebuch-/Transportlisten-/Reliefkarten-Ausstellung ist vollständig aus der sichtbaren Szene entfernt.
- Die frühere Zeitleiste und die nicht mehr benötigten alten 3D-/Bild-/Recherche-Assets sind entfernt.
- Die Ermittlungsakte 80/44-AF liegt als fünfseitige Darstellung auf einem Tisch.
- Die fünf Aktenseiten werden vor dem Eintritt vollständig vorgeladen.
- Das geschlossene Buch ist als 3D-Objekt per Raycasting anklickbar.
- Nach dem Anklicken fährt die Kamera weich in einen separaten Lesemodus; die normale Laufsteuerung ist dort deaktiviert.
- Das geöffnete Buch besitzt zwei Seitenhälften und animiert das Umblättern um den Buchrücken.
- In Tisch-Nähe erscheint die Steuerung zum Blättern durch Blatt 1 bis 5 sowie zum Schließen des Buchs.
- Beim Schließen fährt die Kamera weich zur ursprünglichen Position zurück und aktiviert die Museumssteuerung wieder.
- Ein schematisches Skelett steht aufrecht neben dem Tisch und liegt nicht im Boden.
- Der Eintritt bleibt bis zum vollständigen Laden der Aktenseiten gesperrt.

## Technische Hinweise

Die Seite bleibt eine statische Einzeldatei mit CDN-Abhängigkeit für Three.js. Die Akten-PDF und die daraus gerenderten Seiten liegen unter `assets/akte/`. Das Skelett ist eine ausdrücklich schematische Three.js-Darstellung und kein historisches Objekt.
