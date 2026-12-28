---
title: "System::Drawing::CopyPixelOperation enum"
linktitle: "CopyPixelOperation"
second_title: "Aspose.Font för C++"
description: "System::Drawing::CopyPixelOperation enum. Anger hur källfärgen i en pixelkopieringsoperation kombineras med destinationsfärgen för att resultera i en slutgiltig färg i C++."
type: docs
weight: 3000
url: /sv/cpp/system.drawing/copypixeloperation/
---
## CopyPixelOperation enum


Anger hur källfärgen i en pixelkopieringsoperation kombineras med mål­färgen för att resultera i en slutgiltig färg.

```cpp
enum class CopyPixelOperation
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| NoMirrorBitmap | n/a | Bitmapen är inte speglad. |
| Blackness | 66 | Destinationsområdet fylls genom att använda färgen med index 0 i den fysiska paletten. |
| NotSourceErase | 1114278 | Käll- och destinationsfärgerna OR-as och den resulterande färgen inverteras sedan. |
| NotSourceCopy | 3342344 | Källområdet inverteras och kopieras sedan till destinationen. |
| SourceErase | 4457256 | De inverterade färgerna i destinationsområdet AND-as med färgerna i källområdet. |
| DestinationInvert | 5570569 | Destinationsområdet är inverterat. |
| PatInvert | 5898313 | Färgerna på den för närvarande valda penseln i destinationsenhetens kontext XOR-as med färgerna i destinationen. |
| SourceInvert | 6684742 | Färgerna i käll- och destinationsregionerna är XORed. |
| SourceAnd | 8913094 | Färgerna i käll- och destinationsregionerna är ANDed. |
| MergePaint | 12255782 | Färgerna i den inverterade källregionen ORas med färgerna i destinationsregionen. |
| MergeCopy | 12583114 | Färgerna i källregionen ANDas med färgerna i den valda penseln för destinationsenhetens kontext. |
| SourceCopy | 13369376 | Källregionen kopieras direkt till destinationsregionen. |
| SourcePaint | 15597702 | Färgerna i käll- och destinationsregionerna ORas. |
| PatCopy | 15728673 | Den för närvarande valda penseln i destinationsenhetens kontext kopieras till destinationsbitmapen. |
| PatPaint | 16452105 | Färgerna i den för närvarande valda penseln i destinationsenhetens kontext ORas med färgerna i den inverterade källregionen. Resultatet av denna operation ORas med färgerna i destinationsregionen. |
| Whiteness | 16711778 | Destinationsområdet fylls genom att använda färgen med index 1 i den fysiska paletten. |
| CaptureBlt | 1073741824 | [Windows](../../system.windows/) som är lagrade ovanpå applikationens fönster inkluderas i den resulterande bilden. |

## Se även

* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
