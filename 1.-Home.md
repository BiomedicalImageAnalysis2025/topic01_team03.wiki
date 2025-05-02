# Ziel des Projekts
## Projektüberblick

Dieses Projekt entstand im Rahmen des **Bioinformatik-Seminars (Sommersemester 2025)** an der Universität Heidelberg. Unsere Gruppe (**Biomedical Image Analysis – Gruppe 3: Otsu Thresholding**) hat sich mit der Implementierung und Anwendung der klassischen Otsu-Segmentierungsmethode beschäftigt.

### Zielsetzung

Das Hauptziel unseres Projekts ist es, **einen eigenen Python-basierten Algorithmus zur automatischen Bildsegmentierung auf Basis von Otsu Thresholding zu entwickeln**. Dabei sollen keine fertigen Thresholding-Funktionen wie `cv2.threshold(..., cv2.THRESH_OTSU)` verwendet werden. Vielmehr soll das Verfahren auf Basis des Originalartikels von Nobuyuki Otsu (1979) selbstständig programmiert und auf geeignete Bilddaten angewendet werden.

### Kontext

Otsu Thresholding ist eine weit verbreitete Methode zur **automatischen Segmentierung von Graustufenbildern**, die besonders in der biomedizinischen Bildverarbeitung eingesetzt wird. Sie basiert auf der **Maximierung der interklassigen Varianz**, um einen optimalen Schwellenwert zur Trennung von Vordergrund und Hintergrund zu bestimmen.
