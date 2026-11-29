# Museum der Überlieferung

Dieses eigenständige Repository enthält einen begehbaren Three.js-Quellenraum zur **Ermittlungsakte 80/44-AF · Anne Frank**. Die Ausstellung besteht bewusst nur aus einem Tisch mit einem aufgeschlagenen, blätterbaren Aktenbuch und einem aufrecht stehenden, schematischen Skelett als Hinweis auf die Grenzen historischer Quellen.

## Nutzung

Die statische Website liegt in `index.html`. Die fünf aus der beigefügten PDF gerenderten Aktenblätter liegen unter `assets/akte/seite-1.png` bis `assets/akte/seite-5.png`; die PDF bleibt unter `assets/akte/Ermittlungsakte_80-44_AF.pdf` erhalten. Alle Seiten werden vor dem Eintritt vorgeladen. Erst wenn der Besucher zum Tisch geht und das geschlossene 3D-Buch anklickt, fährt die Kamera weich in den Lesemodus. Dort werden die beiden Seitenhälften animiert um den Buchrücken umgeblättert. Eigene Seiten können über das `pages`-Array in `index.html` eingesetzt werden.

Zum lokalen Testen genügt beispielsweise:

```bash
python3 -m http.server 4173
```

Danach `http://localhost:4173/` öffnen. Three.js wird über CDN geladen.

## Quellenhinweis

Die Darstellung der Aktenblätter ist eine schulische Rekonstruktion beziehungsweise Aufbereitung und kein Archivoriginal. Die Seiten enthalten die jeweiligen Quellen- und Bestandsangaben der Ermittlungsakte. Das Skelett ist eine schematische Three.js-Darstellung und kein historisches Objekt.
