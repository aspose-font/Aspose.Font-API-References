---
title: "Clase FontCharactersMerger"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Common_FontMerger.FontCharactersMerger. Declara la funcionalidad para combinar fuentes de diferentes tipos. Se necesita un par de fuentes para la operación de combinación. Una fuente de este par se considera primaria. Esto significa que muchas características relacionadas con la fuente combinada final, como la estructura de métricas, codificación y otras, se tomarán de esta fuente primaria. La otra fuente del par, secundaria, proporciona solo glifos para la fuente combinada final."
type: docs
weight: 150
url: /es/net/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class

Declara la funcionalidad para combinar fuentes de diferentes tipos. Se necesita un par de fuentes para la operación de combinación. Una fuente de este par se considera primaria. Esto significa que muchas características relacionadas con la fuente combinada final, como métricas, estructura de codificación y otras, se tomarán de esta fuente primaria. La otra fuente del par (secundaria) proporciona solo glifos para la fuente combinada final.

```csharp
public abstract class FontCharactersMerger
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| abstract [PrimaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/primaryfont/) { get; } | Obtiene la fuente primaria. |
| abstract [SecondaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/secondaryfont/) { get; } | Obtiene la fuente secundaria. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Fusiona fuentes basándose en las listas de glifos proporcionadas. Busca un código de carácter para cada glifo proporcionado y agrega el código de carácter encontrado con el glifo correspondiente en la nueva fuente resultante. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Esta versión del método está diseñada para los casos en que desea establecer códigos de carácter para los glifos en la fuente resultante de forma explícita. No es obligatorio que el código del glifo que proporcionó esté incluido en la fuente original. El sentido del código pasado es que se asociará con el identificador de glifo correspondiente en la fuente resultante. Por lo tanto, la regla para procesar cada par pasado mediante el parámetro de diccionario [code, glyph ideitifier] es que solo se tomará el identificador de glifo de la fuente original y luego se vinculará con el código correspondiente en la fuente resultante. Puede ser útil cuando algunos códigos de la primera fuente entran en conflicto con los mismos códigos de la segunda fuente. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Fusiona fuentes basándose en las listas de códigos de caracteres proporcionadas. Para crear la fuente resultante deseada, simplemente pase los códigos de símbolos de las fuentes originales que desea incluir en la fuente resultante. Los glifos relacionados con los códigos proporcionados se encontrarán automáticamente. Por ejemplo, si desea incluir en la fuente resultante glifos relacionados con las letras A y B de la primera fuente y glifos relacionados con las letras C y D de la segunda fuente, simplemente llame a este método de la siguiente manera: |

### Ver también

* namespace [Aspose.Font.Common_FontMerger](../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../)


