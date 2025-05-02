# 🧠 Code-Struktur

In diesem Abschnitt dokumentieren wir die interne Struktur unseres Codes zur Otsu-Segmentierung. Ziel ist es, die Lesbarkeit und Wartbarkeit des Projekts zu verbessern.

---

## Übersicht der Module

```plaintext
.
├── otsu.py            # Hauptskript zur Bildsegmentierung
├── utils.py           # Hilfsfunktionen für Histogramme, Visualisierung etc.
├── evaluation.py      # (optional) Metriken zur Ergebnisbewertung
├── images/            # Beispielbilder zur Segmentierung
└── output/            # Ergebnisbilder
