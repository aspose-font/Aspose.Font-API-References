---
title: "IFontCharactersMerger.MergeFonts"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IFontCharactersMerger. Объединяет шрифты на основе переданных списков глифов. Ищет код символа для каждого переданного глифа и добавляет найденный код символа с соответствующим глифом в результирующий новый шрифт."
type: docs
weight: 10
url: /ru/net/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Объединяет шрифты на основе переданных списков глифов. Ищет код символа для каждого переданного глифа и добавляет найденный код символа с соответствующим глифом в результирующий новый шрифт

```csharp
public TtfFont MergeFonts(GlyphId[] font1Glyphs, GlyphId[] font2Glyphs, string newFontName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| font1Glyphs | GlyphId[] | Список глифов из первого шрифта |
| font2Glyphs | GlyphId[] | Список глифов из второго шрифта |
| newFontName | String | Желаемое имя результирующего шрифта |

### Возвращаемое значение

Объединённый шрифт

### См. также

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Объединяет шрифты на основе переданных списков кодов символов. Чтобы создать нужный результирующий шрифт, просто передайте коды символов из оригинальных шрифтов, которые вы хотите включить в результирующий шрифт. Глифы, связанные с переданными кодами, будут найдены автоматически. Например, если вы хотите включить в результирующий шрифт глифы, связанные с буквами A и B из первого шрифта, и глифы, связанные с буквами C и D из второго шрифта, просто вызовите этот метод следующим образом:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public TtfFont MergeFonts(uint[] font1CharCodes, uint[] font2CharCodes, string newFontName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| font1CharCodes | UInt32[] | Коды для извлечения из первого шрифта |
| font2CharCodes | UInt32[] | Коды для извлечения из второго шрифта |
| newFontName | String | Желаемое имя результирующего шрифта |

### Возвращаемое значение

Объединённый шрифт

### См. также

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Эта версия метода предназначена для случаев, когда вы хотите явно задать коды символов для глифов в результирующем шрифте. Не обязательно, чтобы код для предоставленного глифа присутствовал в оригинальном шрифте. Смысл переданного кода в том, что он будет связан с соответствующим идентификатором глифа в результирующем шрифте. Таким образом, правило обработки каждой пары, переданной в параметре словаря [code, glyph ideitifier], состоит в том, что идентификатор глифа берётся из оригинального шрифта, а затем связывается с соответствующим кодом в результирующем шрифте. Это может быть полезно, когда некоторые коды из первого шрифта конфликтуют с теми же кодами из второго шрифта.

```csharp
public TtfFont MergeFonts(IDictionary<uint, GlyphId> font1Dict, 
    IDictionary<uint, GlyphId> font2Dict, string newFontName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| font1Dict | IDictionary`2 | Словарь с парами [код символа, идентификатор глифа] из первого шрифта |
| font2Dict | IDictionary`2 | Словарь с парами [код символа, идентификатор глифа] из второго шрифта |
| newFontName | String | Желаемое имя результирующего шрифта |

### Возвращаемое значение

Объединённый шрифт

### См. также

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)


