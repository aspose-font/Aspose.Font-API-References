---
title: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence class. Объявляет набор глифов, которые должны обрабатываться как единый блок при формировании текста для шрифтов OTL в C++."
type: docs
weight: 400
url: /ru/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


Объявляет набор глифов, которые должны обрабатываться как единый блок при формировании текста для шрифтов OTL.

```cpp
class IOtlGlyphSequence : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | Количество всех глифов. |
| virtual [get_Glyphs](./get_glyphs/)() | Получает коллекцию всех глифов. |
| virtual [idx_get](./idx_get/)(int32_t) | Получает [OtlContextGlyphData](../otlcontextglyphdata/) по указанному индексу. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Устанавливает [OtlContextGlyphData](../otlcontextglyphdata/) по указанному индексу. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | Вставляет коллекцию элементов типа [OtlContextGlyphData](../otlcontextglyphdata/) по указанному индексу. |
| virtual [RemoveAt](./removeat/)(int32_t) | Удаляет глиф по указанному индексу. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Обновляет данные контекста глифа по указанному индексу. |
## См. также

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
