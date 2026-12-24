---
title: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class. Deklariert eine Menge von Glyphs, die beim Shaping von Text für OTL-Schriften in C++ als ein einziger Block behandelt werden sollen."
type: docs
weight: 400
url: /de/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


Deklariert eine Menge von Glyphen, die beim Shaping von Text für OTL‑Schriften als ein einzelner Block behandelt werden sollen.

```cpp
class IOtlGlyphSequence : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | Anzahl aller Glyphs. |
| virtual [get_Glyphs](./get_glyphs/)() | Gibt die Sammlung aller Glyphs zurück. |
| virtual [idx_get](./idx_get/)(int32_t) | Gibt die [OtlContextGlyphData](../otlcontextglyphdata/) am angegebenen Index zurück. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Setzt die [OtlContextGlyphData](../otlcontextglyphdata/) am angegebenen Index zurück. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | Fügt eine Sammlung von Elementen des Typs [OtlContextGlyphData](../otlcontextglyphdata/) an dem angegebenen Index ein. |
| virtual [RemoveAt](./removeat/)(int32_t) | Entfernt das Glyph am angegebenen Index. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Aktualisiert Glyph-Kontextdaten am angegebenen Index. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
