---
title: "Aspose::Font::TtfTables::TtfNameTable::AddMultiLanguageNames method"
linktitle: "AddMultiLanguageNames"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfNameTable::AddMultiLanguageNames-metoden. Extraherar alla flerspråkiga strängar från det överförda mlNames-objektet och skapar motsvarande NameRecord-struktur för varje extraherad sträng med de överförda parametrarna platformId, platformSpecificId och nameId. Värdet för fältet languageID extraheras från mlNames-objektet. Den nyss skapade posten läggs till i tabellen. Om en post som matchar den nyss skapade enligt fälten platformID, platformSpecificID, nameID och langugeId hittas, kommer den nyss skapade posten inte att läggas till och endast strängdata uppdateras för den befintliga posten i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.ttftables/ttfnametable/addmultilanguagenames/
---
## TtfNameTable::AddMultiLanguageNames method


Extraherar alla flerspråkiga strängar från det överförda *mlNames*-objektet och skapar motsvarande [NameRecord](../namerecord/)-struktur för varje extraherad sträng med de överförda parametrarna *platformId*, *platformSpecificId* och *nameId*. Värdet för fältet languageID extraheras från *mlNames*-objektet. Den nyss skapade posten läggs till i tabellen. Om en post som matchar den nyss skapade enligt fälten platformID, platformSpecificID, nameID och langugeId hittas, kommer den nyss skapade posten inte att läggas till och endast strängdata uppdateras för den befintliga posten.

```cpp
void Aspose::Font::TtfTables::TtfNameTable::AddMultiLanguageNames(const System::SharedPtr<MultiLanguageString> &mlNames, TtfNameTable::PlatformId platformId, uint16_t platformSpecificId, TtfNameTable::NameId nameId)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| mlNames | const System::SharedPtr\<MultiLanguageString\>\& | Flerspråkig sträng |
| platformId | TtfNameTable::PlatformId | Plattformsidentifierare |
| platformSpecificId | uint16_t | Plattformspecifik kodningsidentifierare |
| nameId | TtfNameTable::NameId | Namnet identifierare, logisk strängkategori, specificerad av [NameId](../nameid/)‑enumerationen |

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [MultiLanguageString](../../../aspose.font/multilanguagestring/)
* Enum [PlatformId](../platformid/)
* Enum [NameId](../nameid/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
