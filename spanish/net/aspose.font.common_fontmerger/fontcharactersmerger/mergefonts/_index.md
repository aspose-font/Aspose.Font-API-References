---
title: "FontCharactersMerger.MergeFonts"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método FontCharactersMerger. Fusiona fuentes basándose en las listas de glifos proporcionadas. Busca un código de carácter para cada glifo pasado y agrega el código de carácter encontrado con el glifo correspondiente en la nueva fuente resultante."
type: docs
weight: 30
url: /es/net/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Fusiona fuentes basándose en las listas de glifos proporcionadas. Busca un código de carácter para cada glifo proporcionado y agrega el código de carácter encontrado con el glifo correspondiente en la nueva fuente resultante.

```csharp
public abstract Font MergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, 
    string newFontName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| primaryFontGlyphs | GlyphId[] | Lista de glifos a tomar de la fuente primaria |
| secondaryFontGlyphs | GlyphId[] | Lista de glifos para tomar de la fuente secundaria |
| newFontName | String | Nombre deseado para la fuente resultante |

### Valor devuelto

Fuente combinada

### Ver también

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Fusiona fuentes basándose en las listas de códigos de caracteres proporcionadas. Para crear la fuente resultante deseada, simplemente pase los códigos de símbolos de las fuentes originales que desea incluir en la fuente resultante. Los glifos relacionados con los códigos proporcionados se encontrarán automáticamente. Por ejemplo, si desea incluir en la fuente resultante glifos relacionados con las letras A y B de la primera fuente y glifos relacionados con las letras C y D de la segunda fuente, simplemente llame a este método de la siguiente manera:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public abstract Font MergeFonts(uint[] primaryFontCharCodes, uint[] secondaryFontCharCodes, 
    string newFontName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| primaryFontCharCodes | UInt32[] | Códigos para tomar de la fuente primaria |
| secondaryFontCharCodes | UInt32[] | Códigos para tomar de la fuente secundaria |
| newFontName | String | Nombre deseado para la fuente resultante |

### Valor devuelto

Fuente combinada

### Ver también

* class [Font](../../../aspose.font/font/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Esta versión del método está diseñada para los casos en que desea establecer códigos de carácter para los glifos en la fuente resultante de forma explícita. No es obligatorio que el código del glifo que proporcionó esté incluido en la fuente original. El sentido del código pasado es que se asociará con el identificador de glifo correspondiente en la fuente resultante. Por lo tanto, la regla para procesar cada par pasado mediante el parámetro de diccionario [code, glyph ideitifier] es que solo se tomará el identificador de glifo de la fuente original y luego se vinculará con el código correspondiente en la fuente resultante. Puede ser útil cuando algunos códigos de la primera fuente entran en conflicto con los mismos códigos de la segunda fuente.

```csharp
public abstract Font MergeFonts(IDictionary<uint, GlyphId> primaryFontDict, 
    IDictionary<uint, GlyphId> secondaryFontDict, string newFontName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| primaryFontDict | IDictionary`2 | Diccionario con pares [código de símbolo, identificador de glifo] de la fuente primaria |
| secondaryFontDict | IDictionary`2 | Diccionario con pares [código de símbolo, identificador de glifo] de la fuente secundaria |
| newFontName | String | Nombre deseado para la fuente resultante |

### Valor devuelto

Fuente combinada

### Ver también

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)


