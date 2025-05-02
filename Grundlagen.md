# Grundlagen zur Bildsegmentierung und Thresholding

Diese Seite sammelt die theoretischen und methodischen Grundlagen, die für unser Projekt zur Otsu-Segmentierung relevant sind.

---

## 1. Was ist Thresholding?

Thresholding (Schwellwertverfahren) ist eine einfache, aber effektive Methode der Bildsegmentierung. Ziel ist es, Pixel in zwei Klassen (z. B. Vordergrund und Hintergrund) anhand ihrer Grauwertintensität zu trennen.

- **Globales Thresholding:** Ein einziger Schwellenwert für das ganze Bild.
- **Lokales/Adaptives Thresholding:** Schwellenwert variiert je nach Bildbereich.

---

## 2. Grauwert-Histogramm

Ein Histogramm beschreibt die Häufigkeit der Grauwertintensitäten eines Bildes.

- Bei bimodalen Histogrammen (zwei Häufigkeitsgipfel) ist Thresholding besonders effektiv.
- Histogramme sind die Grundlage vieler Schwellenwert-Verfahren, z. B. Otsu.

---

## 3. Das Otsu-Verfahren

Das Otsu-Verfahren (1979) ist eine automatische Methode zur Bestimmung des optimalen Schwellenwerts.

### Idee:
Maximiere die **interklassige Varianz** (zwischen Vordergrund und Hintergrund), um die Trennung zu optimieren.

### Formelüberblick:
- Interklassige Varianz:   
  σ_b² = ω₀ (μ₀ − μ_T)² + ω₁ (μ₁ − μ_T)²

- Ziel: Finde das `k`, das σ_b² maximiert.

(Wir erklären dies genauer im Codeabschnitt.)

---

## 4. Evaluationsmetriken

Um die Qualität der Segmentierung zu bewerten, können verschiedene Metriken eingesetzt werden:

- **Accuracy:** Anteil korrekt klassifizierter Pixel.
- ...

---

## 5. Vergleich mit anderen Methoden (optional)

Weitere Methoden der Schwellenwertsetzung:
- Manuell gesetzter Schwellenwert
- Otsu (global)
- Adaptive Methoden (lokal)
- Active Masks
- Seeded Watershed

(Details je nach Zeit & Interesse.)

---

## 6. Weiterführende Ressourcen

- Otsu, N. (1979): A Threshold Selection Method from Gray-Level Histograms.
- ....

---

*Diese Seite wird im Verlauf des Projekts erweitert.*
