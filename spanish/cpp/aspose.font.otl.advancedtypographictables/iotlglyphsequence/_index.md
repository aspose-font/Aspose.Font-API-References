---
title: "Clase Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font para C++"
description: "Clase Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence. Declara un conjunto de glifos que se manejarán como un bloque único al dar forma al texto para fuentes OTL en C++."
type: docs
weight: 400
url: /es/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


Declara un conjunto de glifos que deben manejarse como un bloque único durante el modelado de texto para fuentes OTL.

```cpp
class IOtlGlyphSequence : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | Recuento de todos los glifos. |
| virtual [get_Glyphs](./get_glyphs/)() | Obtiene la colección de todos los glifos. |
| virtual [idx_get](./idx_get/)(int32_t) | Obtiene el [OtlContextGlyphData](../otlcontextglyphdata/) en el índice especificado. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Establece el [OtlContextGlyphData](../otlcontextglyphdata/) en el índice especificado. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | Inserta una colección de elementos del tipo [OtlContextGlyphData](../otlcontextglyphdata/) en el índice especificado. |
| virtual [RemoveAt](./removeat/)(int32_t) | Elimina el glifo en el índice especificado. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Actualiza los datos del contexto del glifo en el índice especificado. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
