---
title: "Aspose::Font::Glyphs::IGlyphAccessor class"
linktitle: "IGlyphAccessor"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Glyphs::IGlyphAccessor class. Define la funcionalidad para recuperar los identificadores de glifos especificados y los glifos en C++."
type: docs
weight: 1000
url: /es/cpp/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor class


Define la funcionalidad para recuperar los identificadores de glifos especificados y los glifos.

```cpp
class IGlyphAccessor : public virtual System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | [Glyph](../glyph/) especificación del tipo de id. |
| virtual [GetAllGlyphIds](./getallglyphids/)() | Devuelve todos los ids de glifos, disponibles en el [Font](../../aspose.font/font/). El id del [Glyph](../glyph/) es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de [Type1](../../aspose.font.type1/) es un nombre de glifo, instancia de la clase ([GlyphStringId](../glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([GlyphUInt32Id](../glyphuint32id/)). |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<GlyphId\>\&) | Devuelve el glifo por su id. El id del [Glyph](../glyph/) es un número único para un glifo, que depende del tipo de fuente. [GlyphId](../glyphid/) - objeto derivado. Por ejemplo: el id de [Type1](../../aspose.font.type1/) es un nombre de glifo, instancia de la clase ([GlyphStringId](../glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([GlyphUInt32Id](../glyphuint32id/)). |
| virtual [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) | Obtenga la representación de los glifos para el texto. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
