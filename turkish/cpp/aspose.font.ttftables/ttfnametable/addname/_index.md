---
title: "Aspose::Font::TtfTables::TtfNameTable::AddName metodu"
linktitle: "AddName"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::TtfTables::TtfNameTable::AddName metodu. Tabloya bir giriş ekler. Eklenecek dize veri kategorisi, C++'ta name parametresiyle belirtilir."
type: docs
weight: 300
url: /tr/cpp/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable::AddName method


Tabloya bir giriş ekler. Eklenecek dize veri kategorisi *name* parametresiyle belirtilir.

```cpp
void Aspose::Font::TtfTables::TtfNameTable::AddName(TtfNameTable::NameId nameId, TtfNameTable::PlatformId platformId, int32_t platformSpecificId, int32_t languageId, const System::String &name)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nameId | TtfNameTable::NameId | Ad tanımlayıcısı, mantıksal dize kategorisi, [NameId](../nameid/) sayımıyla belirtilir |
| platformId | TtfNameTable::PlatformId | Platform tanımlayıcısı |
| platformSpecificId | int32_t | Platforma özgü kodlama tanımlayıcısı. Lütfen aşağıdaki sayımlardan birinin değerini kullanın - [UnicodePlatformSpecificId](../unicodeplatformspecificid/), [MacPlatformSpecificId](../macplatformspecificid/), [MSPlatformSpecificId](../msplatformspecificid/). Hangi sayımın kullanılacağı, bağlam (*platformId* parametresi) tarafından belirlenir. |
| languageId | int32_t | Dil tanımlayıcısı. Lütfen bağlama bağlı olarak *platformId* parametresiyle tanımlanan, [MSLanguageId](../mslanguageid/) veya [MacLanguageId](../maclanguageid/) sayımlarından birinin değerini kullanın. |
| name | const System::String\& | Gerçek dize verisi |

## Ayrıca Bakınız

* Enum [NameId](../nameid/)
* Enum [PlatformId](../platformid/)
* Class [String](../../../system/string/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
