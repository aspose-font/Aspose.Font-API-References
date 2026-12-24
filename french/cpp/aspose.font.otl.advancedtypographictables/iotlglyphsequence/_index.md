---
title: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class. Déclare un ensemble de glyphes qui doivent être traités comme un bloc unique lors du façonnage du texte pour les polices OTL en C++."
type: docs
weight: 400
url: /fr/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


Déclare un ensemble de glyphes qui doivent être traités comme un bloc unique lors du façonnage du texte pour les polices OTL.

```cpp
class IOtlGlyphSequence : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | Nombre total de glyphes. |
| virtual [get_Glyphs](./get_glyphs/)() | Obtient la collection de tous les glyphes. |
| virtual [idx_get](./idx_get/)(int32_t) | Obtient le [OtlContextGlyphData](../otlcontextglyphdata/) à l'index spécifié. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Définit le [OtlContextGlyphData](../otlcontextglyphdata/) à l'index spécifié. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | Insère une collection d'éléments de type [OtlContextGlyphData](../otlcontextglyphdata/) à l'index spécifié. |
| virtual [RemoveAt](./removeat/)(int32_t) | Supprime le glyphe à l'index spécifié. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Met à jour les données du contexte du glyphe à l'index spécifié. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
