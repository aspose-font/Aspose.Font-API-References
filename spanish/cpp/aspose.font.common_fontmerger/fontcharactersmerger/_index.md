---
title: "Aspose::Font::Common_FontMerger::FontCharactersMerger clase"
linktitle: "FontCharactersMerger"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Common_FontMerger::FontCharactersMerger clase. Declara la funcionalidad para combinar fuentes de diferentes tipos. Se necesita un par de fuentes para la operación de combinación. Una fuente de este par se considera primaria. Significa que muchas características, relacionadas con la fuente combinada final, como métricas, estructura de codificación y otras, se tomarán de esta fuente primaria. Otra fuente de este par (secundaria) proporciona solo glifos para la fuente combinada final en C++."
type: docs
weight: 100
url: /es/cpp/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class


Declara la funcionalidad para combinar fuentes de diferentes tipos. Se necesita un par de fuentes para la operación de combinación. Una fuente de este par se considera primaria. Esto significa que muchas características, relacionadas con la fuente combinada final, como métricas, estructura de codificación y otras, se tomarán de esta fuente primaria. Otra fuente del par (secundaria) proporciona solo glifos para la fuente combinada final.

```cpp
class FontCharactersMerger : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [get_PrimaryFont](./get_primaryfont/)() | Obtiene la fuente primaria. |
| virtual [get_SecondaryFont](./get_secondaryfont/)() | Obtiene la fuente secundaria. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Combina fuentes basándose en las listas de glifos proporcionadas. Busca un código de carácter para cada glifo proporcionado y agrega el código de carácter encontrado con el glifo correspondiente en la nueva fuente resultante. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Combina fuentes basándose en las listas de códigos de caracteres proporcionadas. Para crear la fuente resultante deseada, simplemente pasa los códigos de símbolos de las fuentes originales que deseas incluir en la fuente resultante. Los [Glyphs](../../aspose.font.glyphs/) relacionados con los códigos proporcionados se encontrarán automáticamente. Por ejemplo, si deseas incluir en la fuente resultante los glifos relacionados con las letras A y B de la primera fuente y los glifos relacionados con las letras C y D de la segunda fuente, simplemente llama a este método así: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, \"NewFont\")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Esta versión del método está diseñada para los casos en que deseas establecer códigos de caracteres para los glifos en la fuente resultante de forma explícita. No es obligatorio que el código del glifo que proporcionaste esté incluido en la fuente original. El sentido del código pasado es que se asociará con el identificador de glifo correspondiente en la fuente resultante. Por lo tanto, la regla para procesar cada par pasado mediante el parámetro de diccionario[code, glyph ideitifier] es que solo se tomará el identificador de glifo de la fuente original y luego se vinculará con el código correspondiente en la fuente resultante. Puede ser útil cuando algunos códigos de la primera fuente entran en conflicto con los mismos códigos de la segunda fuente. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Common_FontMerger](../)
* Library [Aspose.Font for C++](../../)
