---
title: "System::Drawing::CopyPixelOperation‑Aufzählung"
linktitle: "CopyPixelOperation"
second_title: "Aspose.Font für C++"
description: "System::Drawing::CopyPixelOperation‑Aufzählung. Gibt an, wie die Quellfarbe bei einer Pixelkopieroperation mit der Ziel­farbe kombiniert wird, um in C++ eine Endfarbe zu erhalten."
type: docs
weight: 3000
url: /de/cpp/system.drawing/copypixeloperation/
---
## CopyPixelOperation enum


Gibt an, wie die Quellfarbe bei einer Pixelkopieroperation mit der Zielfarbe kombiniert wird, um eine endgültige Farbe zu erhalten.

```cpp
enum class CopyPixelOperation
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| NoMirrorBitmap | n/a | Das Bitmap ist nicht gespiegelt. |
| Schwärze | 66 | Der Zielbereich wird gefüllt, indem die Farbe mit Index 0 in der physischen Palette verwendet wird. |
| NotSourceErase | 1114278 | Die Quell- und Zielfarben werden ODER-verknüpft und die resultierende Farbe wird dann invertiert. |
| NotSourceCopy | 3342344 | Der Quellbereich wird invertiert und anschließend in das Ziel kopiert. |
| SourceErase | 4457256 | Die invertierten Farben des Zielbereichs werden mit den Farben des Quellbereichs UND-verknüpft. |
| DestinationInvert | 5570569 | Der Zielbereich ist invertiert. |
| PatInvert | 5898313 | Die Farben des aktuell im Zielgeräte-Kontext ausgewählten Pinsels werden mit den Farben des Ziels XOR-verknüpft. |
| SourceInvert | 6684742 | Die Farben von Quell- und Zielbereichen werden XOR-verknüpft. |
| SourceAnd | 8913094 | Die Farben von Quell- und Zielbereichen werden UND-verknüpft. |
| MergePaint | 12255782 | Die Farben des invertierten Quellbereichs werden mit den Farben des Zielbereichs ODER-verknüpft. |
| MergeCopy | 12583114 | Die Farben des Quellbereichs werden mit den Farben des ausgewählten Pinsels des Zielgeräte-Kontexts UND-verknüpft. |
| SourceCopy | 13369376 | Der Quellbereich wird direkt in den Zielbereich kopiert. |
| SourcePaint | 15597702 | Die Farben des Quell- und Zielbereichs werden ODER-verknüpft. |
| PatCopy | 15728673 | Der aktuell im Zielgeräte-Kontext ausgewählte Pinsel wird in das Ziel-Bitmap kopiert. |
| PatPaint | 16452105 | Die Farben des aktuell im Zielgeräte-Kontexts ausgewählten Pinsels werden mit den Farben des invertierten Quellbereichs ODER-verknüpft. Das Ergebnis dieser Operation wird mit den Farben des Zielbereichs ODER-verknüpft. |
| Whiteness | 16711778 | Der Zielbereich wird mit der Farbe mit Index 1 in der physischen Palette gefüllt. |
| CaptureBlt | 1073741824 | [Windows](../../system.windows/) die über dem Anwendungsfenster geschichtet sind, werden im resultierenden Bild einbezogen. |

## Siehe auch

* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
