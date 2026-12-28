---
title: "Aspose::Font::TtfTables::TtfNameTable::AddName metod"
linktitle: "AddName"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfNameTable::AddName metod. Lägger till en post i tabellen. Strängdatakategori som ska läggas till anges av namn‑parametern i C++."
type: docs
weight: 300
url: /sv/cpp/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable::AddName method


Lägger till en post i tabellen. Strängdatakategori som ska läggas till anges av *name* parameter.

```cpp
void Aspose::Font::TtfTables::TtfNameTable::AddName(TtfNameTable::NameId nameId, TtfNameTable::PlatformId platformId, int32_t platformSpecificId, int32_t languageId, const System::String &name)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| nameId | TtfNameTable::NameId | Namnet identifierare, logisk strängkategori, specificerad av [NameId](../nameid/)‑enumerationen |
| platformId | TtfNameTable::PlatformId | Plattformsidentifierare |
| platformSpecificId | int32_t | Plattformspecifik kodningsidentifierare. Använd värde från någon av dessa uppräkningar – [UnicodePlatformSpecificId](../unicodeplatformspecificid/), [MacPlatformSpecificId](../macplatformspecificid/), [MSPlatformSpecificId](../msplatformspecificid/). Vilken uppräkning som ska användas bestäms av kontext (*platformId*‑parametern). |
| languageId | int32_t | Språkidentifierare. Använd värde från [MSLanguageId](../mslanguageid/) eller [MacLanguageId](../maclanguageid/) uppräkningarna beroende på kontext, definierat av *platformId*‑parametern. |
| namn | const System::String\& | Faktisk strängdata |

## Se även

* Enum [NameId](../nameid/)
* Enum [PlatformId](../platformid/)
* Class [String](../../../system/string/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
