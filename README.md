# Tennis-Check

Vorbereitung vor Training, Spiel und Turnier: Aufwärmen, Technik, Taktik und mentale Vorbereitung zum Durchgehen am Platz.
Läuft unter `https://thmsbauer1.github.io/tennis-check/` und lässt sich auf dem Handy über „Zum Home-Bildschirm“ wie eine App installieren. Funktioniert nach dem ersten Öffnen auch ohne Netz.

## Bereiche

- **Profile Thomas / Philip:** eigene Haken, Fokuspunkte, Sätze und eigener Belag je Profil.
- **Training oder Spiel & Turnier:** Im Spielmodus kommt der Matchplan dazu (Stärke, Plan A/B, Fokus-Wort, Ablauf am Spieltag, Taktik-Grundregeln, Tasche packen).
- **Belag:** Sand, Hartplatz, Rasen oder Teppich (Halle) färbt die App um, mit kurzem Spieltipp je Belag.
- **Aufwärmen:** Ü50-Programm (ca. 17 Min., Waden, Achillessehne, Schulter) und spielerisches Kinderprogramm (ca. 10 Min.), jede Übung mit Timer.
- **Technik:** acht Schläge Phase für Phase (Rückhand je Profil einhändig oder beidhändig), Merkwort, typischer Fehler mit Korrektur. Bis zu drei Punkte als „Fokus heute“.
- **Taktik & Spielzüge:** 15 animierte Spielzüge auf dem Platz, Basis bis Fortgeschritten, inkl. Doppel. Markieren, was sitzt.
- **Mental:** Affirmationen zum Abschalten und fürs Spiel (Erwachsene/Kinder), eigene Sätze, Atemübung 4-6, Kino im Kopf, Routine zwischen den Punkten, Merksätze.

„Neuer Durchgang“ setzt die Haken zurück, Fokus, Sätze und „sitzt“ bleiben.
Gespeichert wird im Browser des jeweiligen Geräts (localStorage).

## Dateien

- `index.html` – die App (alles in einer Datei)
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png` – Installation als App
- `sw.js` – Offline-Cache (erst Netz, sonst gespeicherte Version)

## Inhalte ändern

Übungen, Schläge, Spielzüge und Sätze stehen als Listen oben im Skript von `index.html`:
`WARM_ADULT`, `WARM_KID`, `STROKES`, `TACT`, `AFF_ADULT`, `AFF_KID`, `MERK`, `BAG`.
Spielzüge nutzen Platzkoordinaten in Metern: x 0–10,97 (links nach rechts), y 0–23,77 (gegnerische Grundlinie bis eigene Grundlinie), Netz bei y 11,885.
