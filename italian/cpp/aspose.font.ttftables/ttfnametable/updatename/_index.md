---
title: "Aspose::Font::TtfTables::TtfNameTable::UpdateName metodo"
linktitle: "UpdateName"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::TtfTables::TtfNameTable::UpdateName method. Aggiorna il nome nei record(s) che sono correlati alla piattaforma specificata (combinazione di platformId e platformSpecificId), categoria (nameId) e lingua (languageId) in C++."
type: docs
weight: 1000
url: /it/cpp/aspose.font.ttftables/ttfnametable/updatename/
---
## TtfNameTable::UpdateName method


Aggiorna il nome nei record relativi alla piattaforma specificata (combinazione di platformId e platformSpecificId), categoria (nameId) e lingua (languageId).

```cpp
void Aspose::Font::TtfTables::TtfNameTable::UpdateName(TtfNameTable::PlatformId platformId, uint16_t platformSpecificId, TtfNameTable::NameId nameId, uint16_t languageId, const System::String &newName)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| platformId | TtfNameTable::PlatformId | Identificatore della piattaforma |
| platformSpecificId | uint16_t | Identificatore di codifica specifico per la piattaforma |
| nameId | TtfNameTable::NameId | Identificatore del nome, categoria di stringa logica, specificata dall'enumerazione [NameId](../nameid/). |
| languageId | uint16_t | Identificatore della lingua |
| newName | const System::String\& | Nuovo nome o nuovi dati di stringa |

## Vedi anche

* Enum [PlatformId](../platformid/)
* Enum [NameId](../nameid/)
* Class [String](../../../system/string/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
