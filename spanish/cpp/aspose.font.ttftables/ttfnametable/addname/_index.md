---
title: "Aspose::Font::TtfTables::TtfNameTable::AddName method"
linktitle: "AddName"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::TtfTables::TtfNameTable::AddName method. Añade una entrada en la tabla. La categoría de datos de cadena a añadir se especifica mediante el parámetro name en C++."
type: docs
weight: 300
url: /es/cpp/aspose.font.ttftables/ttfnametable/addname/
---
## TtfNameTable::AddName method


Agrega una entrada en la tabla. La categoría de datos de cadena a agregar se especifica mediante el parámetro *name*.

```cpp
void Aspose::Font::TtfTables::TtfNameTable::AddName(TtfNameTable::NameId nameId, TtfNameTable::PlatformId platformId, int32_t platformSpecificId, int32_t languageId, const System::String &name)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nameId | TtfNameTable::NameId | Identificador de nombre, categoría de cadena lógica, especificado por la enumeración [NameId](../nameid/) |
| platformId | TtfNameTable::PlatformId | Identificador de plataforma |
| platformSpecificId | int32_t | Identificador de codificación específica de la plataforma. Por favor, use un valor de una de estas enumeraciones: [UnicodePlatformSpecificId](../unicodeplatformspecificid/), [MacPlatformSpecificId](../macplatformspecificid/), [MSPlatformSpecificId](../msplatformspecificid/). La enumeración a usar se define según el contexto (*platformId*  parámetro) |
| languageId | int32_t | Identificador de idioma. Por favor, use un valor de las enumeraciones [MSLanguageId](../mslanguageid/) o [MacLanguageId](../maclanguageid/) según el contexto, definido por el parámetro *platformId*. |
| nombre | const System::String\& | Datos de cadena reales |

## Ver también

* Enum [NameId](../nameid/)
* Enum [PlatformId](../platformid/)
* Class [String](../../../system/string/)
* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
