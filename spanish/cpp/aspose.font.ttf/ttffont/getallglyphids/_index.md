---
title: "Aspose::Font::Ttf::TtfFont::GetAllGlyphIds método"
linktitle: "GetAllGlyphIds"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Ttf::TtfFont::GetAllGlyphIds método. Devuelve una matriz de todos los identificadores de glif, disponibles en la fuente. El identificador de glif es un número único para un glif, que depende del tipo de fuente. El identificador de glif de una fuente TTF puede ser una instancia de la clase (GlyphStringId) o de la clase (GlyphUInt32Id). La dirección de glif por nombre (cadena) es compatible con fuentes TTF mediante el mapeo de la tabla Post. En caso de que haya una fuente CFF dentro, se utilizan las estructuras CFF para direccionar los glif por nombre en C++."
type: docs
weight: 1700
url: /es/cpp/aspose.font.ttf/ttffont/getallglyphids/
---
## TtfFont::GetAllGlyphIds method


Devuelve una matriz de todos los identificadores de glif, disponibles en el [Font](../../../aspose.font/font/). El identificador de glif es un número único para un glif, que depende del tipo de fuente. El identificador de glif de una fuente TTF puede ser una instancia de la clase ([GlyphStringId](../)) o de la clase ([GlyphUInt32Id](../)). La dirección de glif por nombre (cadena) es compatible con fuentes TTF mediante el mapeo de la tabla Post. En caso de que haya una [Font](../../../aspose.font/font/) CFF dentro, se utilizan las estructuras CFF para direccionar los glif por nombre.

```cpp
System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> Aspose::Font::Ttf::TtfFont::GetAllGlyphIds() override
```


### ReturnValue

Identificadores de glif.

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
