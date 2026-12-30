---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts método"
linktitle: "MergeFonts"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts método. Combina fuentes basándose en las listas de glifos proporcionadas. Busca un código de carácter para cada glifo proporcionado y agrega el código encontrado con el glifo correspondiente al nuevo tipo de letra resultante en C++."
type: docs
weight: 100
url: /es/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) method


Combina fuentes basándose en las listas de glifos proporcionadas. Busca un código de carácter para cada glifo pasado y agrega el código de carácter encontrado con el glifo correspondiente en la fuente nueva resultante.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font1Glyphs, const System::ArrayPtr<System::SharedPtr<Glyphs::GlyphId>> &font2Glyphs, const System::String &newFontName)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font1Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Lista de glifos de la primera fuente |
| font2Glyphs | const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\& | Lista de glifos de la segunda fuente |
| newFontName | const System::String\& | Nombre deseado para la fuente resultante |

### ReturnValue

Fuente combinada

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) method


Combina fuentes basándose en las listas de códigos de caracteres proporcionadas. Para crear la fuente resultante deseada, simplemente pase los códigos de símbolos de las fuentes originales que desea incluir en la fuente resultante. Los [Glyphs](../../../aspose.font.glyphs/) relacionados con los códigos proporcionados se encontrarán automáticamente. Por ejemplo, si desea incluir en la fuente resultante los glifos relacionados con las letras A y B de la primera fuente y los glifos relacionados con las letras C y D de la segunda fuente, simplemente llame a este método así: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, \"NewFont\")**.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::ArrayPtr<uint32_t> &font1CharCodes, const System::ArrayPtr<uint32_t> &font2CharCodes, const System::String &newFontName)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font1CharCodes | const System::ArrayPtr\<uint32_t\>\& | Códigos a tomar de la primera fuente |
| font2CharCodes | const System::ArrayPtr\<uint32_t\>\& | Códigos a tomar de la segunda fuente |
| newFontName | const System::String\& | Nombre deseado para la fuente resultante |

### ReturnValue

Fuente combinada

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
## IFontCharactersMerger::MergeFonts(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) method


Esta versión del método está diseñada para los casos en que deseas establecer códigos de caracteres para los glifos en la fuente resultante de forma explícita. No es obligatorio que el código del glifo que proporcionaste esté incluido en la fuente original. El sentido del código pasado es que se asociará con el identificador de glifo correspondiente en la fuente resultante. Por lo tanto, la regla para procesar cada par pasado mediante el parámetro de diccionario[code, glyph ideitifier] es que solo se tomará el identificador de glifo de la fuente original y luego se vinculará con el código correspondiente en la fuente resultante. Puede ser útil cuando algunos códigos de la primera fuente entran en conflicto con los mismos códigos de la segunda fuente.

```cpp
virtual System::SharedPtr<Ttf::TtfFont> Aspose::Font::TtfHelpers::IFontCharactersMerger::MergeFonts(const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font1Dict, const System::SharedPtr<System::Collections::Generic::IDictionary<uint32_t, System::SharedPtr<Glyphs::GlyphId>>> &font2Dict, const System::String &newFontName)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| font1Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Diccionario con pares [código de símbolo, identificador de glifo] de la primera fuente |
| font2Dict | const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\& | Diccionario con pares [código de símbolo, identificador de glifo] de la segunda fuente |
| newFontName | const System::String\& | Nombre deseado para la fuente resultante |

### ReturnValue

Fuente combinada

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TtfFont](../../../aspose.font.ttf/ttffont/)
* Class [IDictionary](../../../system.collections.generic/idictionary/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [String](../../../system/string/)
* Class [IFontCharactersMerger](../)
* Namespace [Aspose::Font::TtfHelpers](../../)
* Library [Aspose.Font for C++](../../../)
