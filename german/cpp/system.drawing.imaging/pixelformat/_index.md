---
title: "System::Drawing::Imaging::PixelFormat enum"
linktitle: "PixelFormat"
second_title: "Aspose.Font für C++"
description: "System::Drawing::Imaging::PixelFormat enum. Gibt das Farbdatensatzformat eines Pixels in C++ an."
type: docs
weight: 2600
url: /de/cpp/system.drawing.imaging/pixelformat/
---
## PixelFormat enum


Gibt das Farbdatenformat eines Pixels an.

```cpp
enum class PixelFormat
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| Indexed | 65536 | Gibt an, dass die Pixeldaten farbindizierte Werte enthalten, was bedeutet, dass sie ein Index zu Farben in der Systemfarbtabelle sind. |
| Gdi | 131072 | Gibt an, dass die Pixeldaten GDI‑Farben enthalten. |
| Alpha | 262144 | Gibt an, dass die Pixeldaten Alphawerte enthalten, die nicht vorab multipliziert sind. |
| PAlpha | 524288 | Gibt an, dass die Pixeldaten vorab multiplizierte Alphawerte enthalten. |
| Extended | 1048576 | Reserviert. |
| Canonical | 2097152 | Gibt das Pixel-Format von 32 Bit pro Pixel mit 24‑Bit Farbtiefe und einem 8‑Bit Alphakanal an. |
| Undefined | 0 | Gibt an, dass das Pixel-Format undefiniert ist. |
| DontCare | 0 | Das Pixel-Format ist nicht angegeben. |
| Format1bppIndexed | n/a | Gibt an, dass das Pixel-Format 1 Bit pro Pixel indizierte Farbe ist. |
| Format4bppIndexed | n/a | Gibt an, dass das Pixel-Format 4 Bit pro Pixel indizierte Farbe ist. |
| Format8bppIndexed | n/a | Gibt an, dass das Pixel-Format 8 Bit pro Pixel indizierte Farbe ist. |
| Format16bppGrayScale | n/a | Gibt an, dass das Pixel-Format 16 Bit pro Pixel beträgt. Die Farbinformation gibt 65536 Graustufen an. |
| Format16bppRgb555 | n/a | Gibt an, dass das Pixel-Format 16 Bit pro Pixel beträgt, mit je 5 Bit für die roten, grünen und blauen Komponenten, und das verbleibende Bit wird nicht verwendet. |
| Format16bppRgb565 | n/a | Gibt an, dass das Pixel-Format 16 Bit pro Pixel beträgt, mit 5 Bit für die rote, 6 Bit für die grüne und 5 Bit für die blaue Komponente. |
| Format16bppArgb1555 | n/a | Gibt an, dass das Pixel-Format 16 Bit pro Pixel beträgt, mit je 5 Bit für die roten, grünen und blauen Komponenten und 1 Bit für Alpha. |
| Format24bppRgb | n/a | Gibt an, dass das Pixel-Format 24 Bit pro Pixel beträgt, mit je 8 Bit für die roten, grünen und blauen Komponenten. |
| Format32bppRgb | n/a | Gibt an, dass das Pixel-Format 32 Bit pro Pixel beträgt, mit je 8 Bit für die roten, grünen und blauen Komponenten, und die verbleibenden 8 Bit werden nicht verwendet. |
| Format32bppArgb | n/a | Gibt an, dass das Pixel-Format 32 Bit pro Pixel beträgt, mit je 8 Bit für die roten, grünen und blauen Komponenten und 8 Bit für Alpha. |
| Format32bppPArgb | n/a | Gibt an, dass das Pixel-Format 32 Bit pro Pixel beträgt, mit je 8 Bit für die roten, grünen und blauen Komponenten und 8 Bit für Alpha. Die roten, grünen und blauen Komponenten sind gemäß dem Alpha-Wert vorvervielfacht. |
| Format48bppRgb | n/a | Gibt an, dass das Pixel-Format 48 Bit pro Pixel beträgt, mit je 16 Bit für die roten, grünen und blauen Komponenten. |
| Format64bppArgb | n/a | Gibt an, dass das Pixel-Format 64 Bit pro Pixel beträgt, mit je 16 Bit für die roten, grünen und blauen Komponenten und 16 Bit für Alpha. |
| Format64bppPArgb | n/a | Gibt an, dass das Pixel-Format 64 Bit pro Pixel beträgt, mit je 16 Bit für die roten, grünen und blauen Komponenten und 16 Bit für Alpha. Die roten, grünen und blauen Komponenten sind gemäß dem Alpha-Wert vorvervielfacht. |
| Format32bppCMYK | n/a | Gibt an, dass das Pixel-Format 32 Bit pro Pixel beträgt, mit je 8 Bit für die Cyan-, Magenta-, Gelb- und Schwarzkomponenten. |
| Max | 16 | Der maximale Wert dieses Enums. |

## Siehe auch

* Namespace [System::Drawing::Imaging](../)
* Library [Aspose.Font for C++](../../)
