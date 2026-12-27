---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphById método"
linktitle: "GetGlyphById"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphById método. Devuelve el glifo por su id de glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una fuente TTF puede ser una instancia de la clase (GlyphStringId) o de la clase (GlyphUInt32Id). La dirección de glifos por nombre (cadena) está soportada para fuentes TTF mediante el mapeo de la tabla Post. En caso de que haya una fuente CFF dentro, se utilizan las estructuras CFF para direccionar los glifos por nombre en C++."
type: docs
weight: 1800
url: /es/cpp/aspose.font.ttf/ttffont/getglyphbyid/
---
## TtfFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Devuelve el glifo por su id de glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de TTF [Font](../../../aspose.font/font/) puede ser una instancia de la clase ([GlyphStringId](../)) o de la clase ([GlyphUInt32Id](../)). La dirección de glifos por nombre (cadena) está soportada para fuentes TTF mediante el mapeo de la tabla Post. En caso de que haya una [Font](../../../aspose.font/font/) CFF dentro, se utilizan las estructuras CFF para direccionar los glifos por nombre.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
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
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const System::String\&) method


Devuelve el glifo por nombre de glifo. La dirección de glifos por nombre (cadena) está soportada para fuentes TTF mediante el mapeo de la tabla Post. En caso de que haya una [Font](../../../aspose.font/font/) CFF dentro, se utilizan las estructuras CFF para direccionar los glifos por nombre.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::String &glyphName)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphName | const System::String\& | Identificador de cadena de glifo. |

### ReturnValue

Glifo.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const uint32_t\&) method


Devuelve el glifo por ID de glifo.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const uint32_t &id)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | const uint32_t\& | Índice de glifo. |

### ReturnValue

Glifo.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
