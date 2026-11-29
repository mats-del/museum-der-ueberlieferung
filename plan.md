# Integrationsplan

Das Repository verwendet eine begehbare Three.js-Szene mit Canvas-Renderer, Tastatur- und Touchsteuerung. Inhaltlich zeigt die Halle die Ermittlungsakte 80/44-AF an einer einzelnen Tischstation sowie ein aufrecht stehendes schematisches Skelett.

Die geschlossene Akte ist ein echtes prozedurales 3D-Buch aus Deckel, Papierblock und Buchkante. In Tisch-Nähe wird sie per Three.js-Raycaster angeklickt. Der Klick öffnet einen getrennten Lesemodus: Die Lauf- und Umschau-Steuerung pausiert, die Kamera fährt weich frontal an den Tisch, und zwei sichtbare Seitenhälften animieren das Umblättern um den Buchrücken. Die fünf vorgerenderten Aktenseiten werden vor dem Eintritt geladen; eigene Inhalte können über das `pages`-Array eingesetzt werden.

Die UI enthält Zurück, Weiter, Seitenanzeige und Buch schließen. Beim Schließen werden die Buchobjekte zurückgetauscht und die Kamera fährt weich zur gespeicherten Museumsposition zurück. Three.js bleibt bei Version 0.128.0; zusätzliche Bibliotheken werden nicht verwendet. Das ursprüngliche Repository `museum-der-triebev2` bleibt unverändert.
