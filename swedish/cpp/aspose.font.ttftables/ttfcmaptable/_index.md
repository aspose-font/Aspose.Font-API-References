---
title: "Aspose::Font::TtfTables::TtfCMapTable-klass"
linktitle: "TtfCMapTable"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfCMapTable-klass. Representerar \"cmap\"-tabell i TTF-typsnittsfilen i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.ttftables/ttfcmaptable/
---
## TtfCMapTable class


Representerar "cmap"-tabell i TTF-[Font](../../aspose.font/font/)-filen.

```cpp
class TtfCMapTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Nested classes

* Class [TtfCMapSubtableDescription](./ttfcmapsubtabledescription/)
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [FindUnicodeTable](./findunicodetable/)() | Söker och returnerar unicode CMap. Om det finns en ucs-4 CMap returneras den först; annars returneras någon unicode CMap som kan hittas. |
| static [get_Tag](./get_tag/)() | Hämtar tabelltagg. |
| [GetAllSubtables](./getallsubtables/)() | Returnerar alla undertabeller från CMap-tabellen. |
| [GetPlatformTables](./getplatformtables/)(uint16_t, uint16_t) | Returnerar CMap-under-tabeller för planformId och platformSpecificId. |
## Se även

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
