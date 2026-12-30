---
title: "Aspose::Font::TtfTables::TtfNameTable::UpdateNamesByNameId metod"
linktitle: "UpdateNamesByNameId"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfNameTable::UpdateNamesByNameId metod. Väljer alla poster som är relaterade till den logiska strängkategorin, specificerad av parametern nameId och uppdaterar namn‑fältet (strängdata) i dessa poster. Fält som är relaterade till plattform (platformID, Platform-specific encoding ID) och språk (Language ID) påverkas inte av denna metod. Endast namnsträngdata ersätts med ett nytt namn. Använd denna metod med försiktighet, eftersom den kommer att ersätta originalnamn för alla plattformar och språk som är relaterade till nameId. Det kan skapa konflikter i fall där originalnamn hade olika värden, eftersom ersättningsoperationen ändrar alla dessa värden till ett nytt gemensamt. Och detta nya värde kan ha en logisk inkonsekvens med vissa plattformar och språk. Denna metod är användbar i fall där originalnamnet har en enda representation för alla plattformar och språk, till exempel när namnsträngdata är på engelska i C++."
type: docs
weight: 1100
url: /sv/cpp/aspose.font.ttftables/ttfnametable/updatenamesbynameid/
---
## TtfNameTable::UpdateNamesByNameId method


Väljer alla poster som är relaterade till den logiska strängkategorin, specificerad av parametern nameId, och uppdaterar namnfältet (strängdata) i dessa poster. Fält relaterade till plattform (platformID, Platform-specific encoding ID) och språk (Language ID) påverkas inte av denna metod. Endast namnsträngdata ersätts med ett nytt namn. Använd denna metod med försiktighet, eftersom den kommer att ersätta originalnamnen för alla plattformar och språk som är relaterade till nameId. Det kan skapa konflikter i fall där originalnamnen hade olika värden, eftersom ersättningsoperationen ändrar alla dessa värden till ett enda nytt. Och detta nya värde kan ha en logisk inkonsekvens med vissa plattformar och språk. Metoden är användbar i fall där originalnamnet har en enda representation för alla plattformar och språk, till exempel när namnsträngdata är på engelska.

```cpp
void Aspose::Font::TtfTables::TtfNameTable::UpdateNamesByNameId(TtfNameTable::NameId nameId, const System::String &newName)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| nameId | TtfNameTable::NameId | Namnet identifierare, logisk strängkategori, specificerad av [NameId](../nameid/)‑enumerationen |
| newName | const System::String\& | Nytt namn eller ny strängdata |

## Se även

* Enum [NameId](../nameid/)
* Class [String](../../../system/string/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
