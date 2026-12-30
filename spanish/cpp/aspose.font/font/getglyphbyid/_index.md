---
title: "Método Aspose::Font::Font::GetGlyphById"
linktitle: "GetGlyphById"
second_title: "Aspose.Font para C++"
description: "Método Aspose::Font::Font::GetGlyphById. Devuelve el glifo por su id de glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. GlyphId es un objeto derivado. Por ejemplo: el id de Type1''s es un nombre de glifo, instancia de la clase (GlyphStringId). El id de TTF''s es un índice entero, instancia de la clase (GlyphUInt32Id) en C++."
type: docs
weight: 1700
url: /es/cpp/aspose.font/font/getglyphbyid/
---
## Font::GetGlyphById method


Devuelve el glifo por su id de glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. GlyphId es un objeto derivado. Por ejemplo: el id de [Type1](../../../aspose.font.type1/)'s es un nombre de glifo, instancia de la clase ([GlyphStringId](../)). El id de TTF es un índice entero, instancia de la clase ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Font::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identificador de glifo. |

### ReturnValue

Glifo.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
