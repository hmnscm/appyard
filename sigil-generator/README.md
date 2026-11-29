# Sigillen-Werkstatt

Eine kleine, eigenständige Web-App (eine einzige `index.html`) zum Erstellen von Sigilen nach der klassischen Methode — Absicht eintippen, Koordinaten ablesen, von Hand auf Papier zeichnen.

## Nutzung

1. `index.html` im Browser öffnen — oder direkt online: **https://hmnscm.github.io/appyard/sigil-generator/**
2. **Absicht** eintippen (Präsens, positiv). Füllwörter (ich, bin, und …) und doppelte Buchstaben werden automatisch entfernt — beides ist abschaltbar.
3. **Muster wählen:**
   - **Raster** — das Alphabet liegt fest geordnet in einem Zahlenraster (A–Z). Die 4 Varianten ändern die Rasterbreite (5, 6, 4, 7 Spalten) und damit die Form.
   - **Kreis** — das Alphabet liegt auf einem Kreis mit 26 Punkten. Die 4 Varianten ändern die Schrittweite (1, 3, 5, 7) und mischen so die Buchstabenreihenfolge.
4. Große Zeichnung rechts zeigt das Sigil: Hilfsraster und Beschriftung zuschaltbar.
5. **Aufs Papier übertragen** — der Abschnitt unten erklärt Schritt für Schritt:
   - Raster: Spalten/Zeilen selbst zeichnen, Punkte nach Koordinaten `(Spalte|Zeile)` setzen, verbinden. Am ersten Punkt ein Kreis, am letzten ein Querstrich.
   - Kreis: Kreis zeichnen, in 26 gleiche Abschnitte teilen (je 13,8°), Punkte nach Nummer setzen, verbinden.
   - Die Wegpunktliste und das Alphabet-Layout lassen sich per Knopf **kopieren**.
6. **Drucken** — der Knopf erzeugt eine einseitige Druckansicht (Zeichnung, Alphabet-Layout, Koordinatenliste). Das funktioniert nur in der eigenständigen Seite, nicht in eingebetteten Vorschauen.
7. Oben wechselst du zwischen **Werkstatt** und **Ritual**. Der Ritual-Reiter führt in sieben abhakbaren Schritten durch das Verfahren (Absicht, Zeichnen, Vorbereiten, Gnosis, Abschuss, Loslassen, Handeln). Bei der Gnosis stehen vier Wege zur Wahl: Stille, Bewegung, Fixieren, Höhepunkt. Der Stand der Häkchen wird lokal im Browser gespeichert.
8. Der Reiter **Zeichen** zeigt Schritt für Schritt, wie man Pentagramm, Pentakel, Hexagramm und Chaosstern von Hand zeichnet, mit kurzer Erklärung der Bedeutung. Dazu gibt es einen Hinweis zu den überlieferten Siegeln von Geistern und Dämonen (mit Quellenlinks, ohne Nachzeichnung).
9. Der Reiter **Malen** ist eine Zeichenfläche für Touch und Maus. Als Vorlage dienen die eigene Sigille aus der Werkstatt, die Zeichen aus dem Reiter Zeichen oder ein leeres Blatt. Es gibt Stiftstärken, zwei Farben, Rückgängig und Löschen. Das Bild lässt sich drucken oder als PNG speichern (Speichern und Drucken funktionieren nur in der eigenständigen Seite).
10. Der Reiter **Spiel** ist ein Malen nach Zahlen. Die Punkte werden in der Reihenfolge der Zahlen angetippt, ein falscher Punkt bedeutet "Nicht geschafft" (oder 3 Leben als leichtere Variante). Es gibt vier Stufen: Pentagramm, Pentagramm mit Spitze unten, Hexagramm und die eigene Sigille. Auf Wunsch sind die Zahlen versteckt, dann hilft ein Tipp-Knopf.

Gleiche Absicht + gleiches Muster = gleiches Sigil — alles ist deterministisch, kein Zufall. Die Absicht wird lokal im Browser gespeichert.

## Technik

- Reines HTML/CSS/JS, keine Abhängigkeiten außer Google Fonts (lädt automatisch nach; offline funktioniert die App trotzdem).
- Heller/dunkler Modus folgt automatisch der Systemeinstellung.
- Getestet: Buchstabenreduktion, Raster- und Kreisgeometrie, Determinismus.
