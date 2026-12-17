# Guetzli-Picker

Interaktive 3D-Simulation einer Roboterzelle: Ein Delta-Roboter sortiert Choco-Petit-Beurre-Guetzli lagerichtig in Blister (Ordnungszustand OZ 2/1 → 3/3).

## Funktionen

- **3D-Zelle** (three.js): zwei Förderbänder mit Antrieben, Kamera mit Ringlicht & Vision-HUD, Delta-Roboter mit Faltenbalg-Sauger und Vakuumschlauch, Deckelstation, Versandkarton, Schaltschrank mit Signalsäule, Ausschussbehälter
- **Rückwärtstransformation**: geschlossene Lösung der Parallelkinematik, Achswerte live angezeigt
- **Conveyor Tracking**: Greifen und Ablegen laufen synchron mit dem Band, die TCP-Bahn wird eingeblendet
- **Endkontrolle**: Eine zweite Kamera prüft jeden Blister vor der Deckelstation (alle Fächer belegt, kein Guetzli verrutscht). Beanstandete Blister schiebt ein Pneumatikschieber über eine Rutsche auf den Prüfplatz; dort werden sie von Hand geprüft und kommen in die Kiste für die Nacharbeit
- **Verpackung**: Übergaberutsche mit Stopper vom Band in den Versandkarton, Kartonaufrichter mit Vakuumgreifer und Heissleim, Klappenfalter und Klebebandkopf
- **Palettieren**: Eine Person mit körperlicher Einschränkung nimmt die fertigen Kartons von der Rollenbahn und stapelt sie auf die Palette; ein aktives Rücken-Exoskelett entlastet sie beim Heben und in vorgebeugter Haltung. Ein FTS holt die volle Palette ab und bringt eine leere
- **Leistungskennzahlen**: Picks/min, volle bzw. unvollständige Blister, Bruch, verpasste Guetzli, Verlaufsdiagramm, dazu Endkontrolle (i. O. / beanstandet / Nacharbeit), Kartons und Paletten
- **Wirtschaftlichkeit**: statische Amortisationsrechnung Roboter vs. Handarbeit mit einstellbaren Annahmen

## Starten

Es braucht keinen Build-Schritt. `index.html` im Browser öffnen oder lokal ausliefern:

```bash
npx serve .
```

three.js r128 liegt lokal in `vendor/`, die Simulation funktioniert deshalb auch offline.

## Bedienung

- Regler rechts: Robotergeschwindigkeit, Zufuhr, Bandgeschwindigkeiten, Bruchanteil, Ablagefehler (verrutschte Guetzli), Ablagewinkel
- Ansichten: Perspektive, Nahaufnahme, Endkontrolle, Linienende, Draufsicht, Front, Rundflug; mit der Maus drehen und zoomen
- Unten links: Kamerabild der Bildverarbeitung
