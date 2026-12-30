---
title: "Aspose::Font::TtfTables::TtfHeadTable-klass"
linktitle: "TtfHeadTable"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfHeadTable-klass. Representerar \\\"head\\\"-tabellen i TTF‑fontfilen i C++."
type: docs
weight: 700
url: /sv/cpp/aspose.font.ttftables/ttfheadtable/
---
## TtfHeadTable class


Representerar \"head\"-tabellen i TTF‑[Font](../../aspose.font/font/) filen.

```cpp
class TtfHeadTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_CheckSumAdjustment](./get_checksumadjustment/)() const | Hämtar uint32 checkSumAdjustment. För att beräkna: sätt den till 0, beräkna kontrollsumman för 'head'-tabellen och placera den i tabellkatalogen, summera hela fonten som uint32 och lagra sedan B1B0AFBA - sum. Kontrollsumman för 'head'-tabellen blir inte fel. Det är OK. |
| [get_Created](./get_created/)() const | Hämtar longDateTime för det skapade internationella datumet. |
| [get_Flags](./get_flags/)() const | Hämtar uint16-flaggor. |
| [get_FontDirectionHint](./get_fontdirectionhint/)() const | Hämtar int16 fontDirectionHint. 0 Blandade riktade glyfer; 1 Endast starkt vänster‑till‑höger glyfer; 2 Som 1 men innehåller också neutrala; -1 Endast starkt höger‑till‑vänster glyfer; -2 Som -1 men innehåller också neutrala. |
| [get_FontRevision](./get_fontrevision/)() const | Hämtar fast fontRevision som satts av fonttillverkaren. |
| [get_GlyphDataFormat](./get_glyphdataformat/)() const | Hämtar int16 glyphDataFormat 0 för aktuellt format. |
| [get_IndexToLocFormat](./get_indextolocformat/)() const | Hämtar int16 indexToLocFormat 0 för korta offset, 1 för långa. |
| [get_LowestRecPPEM](./get_lowestrecppem/)() const | Hämtar uint16 lowestRecPPEM minsta läsbara storlek i pixlar. |
| [get_MacStyle](./get_macstyle/)() const | Hämtar uint16 macStyle. |
| [get_MagicNumber](./get_magicnumber/)() const | Hämtar uint32 magicNumber som är satt till 0x5F0F3CF5. |
| [get_Modified](./get_modified/)() const | Hämtar longDateTime modifierat internationellt datum. |
| static [get_Tag](./get_tag/)() | Hämtar tabelltagg. |
| [get_UnitsPerEM](./get_unitsperem/)() const | Hämtar uint16 unitsPerEm intervall från 64 till 16384. |
| [get_Version](./get_version/)() const | Fixad version 0x00010000 om (version 1.0). |
| [get_XMax](./get_xmax/)() const | Hämtar FWord xMax för alla glyfbegränsningsrutor. |
| [get_XMin](./get_xmin/)() const | Hämtar FWord xMin för alla glyfbegränsningsrutor. |
| [get_YMax](./get_ymax/)() const | Hämtar FWord yMax för alla glyfbegränsningsrutor. |
| [get_YMin](./get_ymin/)() const | Hämtar FWord yMin för alla glyfbegränsningsrutor. |
## Se även

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
