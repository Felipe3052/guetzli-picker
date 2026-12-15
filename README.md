# Guetzli-Picker

Interaktive 3D-Simulation einer Roboterzelle: Ein Delta-Roboter sortiert Choco-Petit-Beurre-Guetzli lagerichtig in Blister (Ordnungszustand OZ 2/1 → 3/3).

## Funktionen

- **3D-Zelle** (three.js): zwei Förderbänder, Kamera mit Bildverarbeitung, Delta-Roboter mit Drehachse und Schwenkmodul, Ausschussbehälter
- **Rückwärtstransformation**: geschlossene Lösung der Parallelkinematik, Achswerte live angezeigt
- **Conveyor Tracking**: Greifen und Ablegen laufen synchron mit dem Band, die TCP-Bahn wird eingeblendet
- **Leistungskennzahlen**: Picks/min, volle bzw. unvollständige Blister, Bruch, verpasste Guetzli, Verlaufsdiagramm
- **Wirtschaftlichkeit**: statische Amortisationsrechnung Roboter vs. Handarbeit mit einstellbaren Annahmen

## Starten

Es braucht keinen Build-Schritt. `index.html` im Browser öffnen oder lokal ausliefern:

```bash
npx serve .
```

three.js r128 liegt lokal in `vendor/`, die Simulation funktioniert deshalb auch offline.

## Bedienung

- Regler rechts: Robotergeschwindigkeit, Zufuhr, Bandgeschwindigkeiten, Bruchanteil, Ablagewinkel
- Ansichten: Perspektive, Draufsicht, Front; mit der Maus drehen und zoomen
- Unten links: Kamerabild der Bildverarbeitung
