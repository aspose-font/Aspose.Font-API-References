---
title: "Aspose::Font::TtfTables::TtfNameTable::UpdateName method"
linktitle: "UpdateName"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfNameTable::UpdateName method. Uppdaterar namn i post(er) som är relaterade till specificerad plattform (kombination av platformId och platformSpecificId), kategori (nameId) och språk (languageId) i C++."
type: docs
weight: 1000
url: /sv/cpp/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable::UpdateName method


Uppdaterar namn i post(er) som är relaterade till den angivna plattformen (kombinationen av platformId och platformSpecificId), kategori (nameId) och språk (languageId).

```cpp
void Aspose::Font::TtfTables::TtfNameTable::UpdateName(TtfNameTable::PlatformId platformId, uint16_t platformSpecificId, TtfNameTable::NameId nameId, uint16_t languageId, const System::String &newName)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| platformId | TtfNameTable::PlatformId | Plattformsidentifierare |
| platformSpecificId | uint16_t | Plattformspecifik kodningsidentifierare |
| nameId | TtfNameTable::NameId | Namnet identifierare, logisk strängkategori, specificerad av [NameId](../nameid/)‑enumerationen |
| languageId | uint16_t | Språkidentifierare |
| newName | const System::String\& | Nytt namn eller ny strängdata |

## Se även

* Enum [PlatformId](../platformid/)
* Enum [NameId](../nameid/)
* Class [String](../../../system/string/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
