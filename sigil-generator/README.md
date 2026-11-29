# Sigil-Generator

Eine kleine, eigenständige Web-App (eine einzige `index.html`, kein Server, keine Abhängigkeiten) zum Erstellen von Sigilen aus einer Absicht — zum Abzeichnen auf Papier.

## Nutzung

1. `index.html` im Browser öffnen (doppelklicken genügt — funktioniert komplett offline).
2. Absicht eingeben (Präsens, positiv), z. B. „Ich will ruhig und klar bleiben.“
3. Die App reduziert den Text auf die einzigartigen Buchstaben (Doppelte entfernen, Umlaute vereinfachen, Füllwörter optional weglassen — alles zuschaltbar). Einzelne Buchstaben lassen sich durch Antippen entfernen/zurückholen.
4. Zwei Methoden, je 3 Varianten:
   - **Methode I — Raster:** Buchstaben verstreut in einem 6×6-Raster, der Pfad verbindet sie in der Reihenfolge der Absicht.
   - **Methode II — Kreisrose:** Buchstaben auf einem Kreis, der Pfad schwingt immer wieder durch die Mitte.
5. „Auswählen“ öffnet das große **Koordinatenblatt** (helles Druckblatt) mit:
   - Hilfslinien (Raster A–F / 1–6 bzw. Kreis mit Markierungen P1, P2, …)
   - Beschriftung der Wegpunkte mit Buchstabe + Koordinate
   - Wegpunktliste zum Ablesen
   - **Drucken** (nur das Blatt, ohne App-Oberfläche) und **SVG-Download**
6. „Andere Varianten würfeln“ erzeugt neue, andere Muster. Gleiche Eingabe + gleiche Würfelrunde = gleiches Ergebnis (deterministisch).

## Übertragen auf Papier

Punktliste ablesen → Punkte auf das Blatt setzen (gleiche Rastergröße bzw. Kreis) → in einem Zug verbinden → Hilfslinien wegradieren und nach Geschmack stilisieren.
