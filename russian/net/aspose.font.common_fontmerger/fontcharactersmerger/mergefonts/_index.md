---
title: "FontCharactersMerger.MergeFonts"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод FontCharactersMerger. Объединяет шрифты на основе переданных списков глифов. Ищет код символа для каждого переданного глифа и добавляет найденный код символа с соответствующим глифом в результирующий новый шрифт."
type: docs
weight: 30
url: /ru/net/aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Объединяет шрифты на основе переданных списков глифов. Выполняет поиск кода символа для каждого переданного глифа и добавляет найденный код символа с соответствующим глифом в результирующий новый шрифт.

```csharp
public abstract Font MergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, 
    string newFontName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| primaryFontGlyphs | GlyphId[] | Список глифов, которые нужно взять из основного шрифта. |
| secondaryFontGlyphs | GlyphId[] | Список глифов, которые нужно взять из вторичного шрифта |
| newFontName | String | Желаемое имя результирующего шрифта |

### Возвращаемое значение

Объединённый шрифт

### См. также

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Объединяет шрифты на основе переданных списков кодов символов. Чтобы создать нужный результирующий шрифт, просто передайте коды символов из оригинальных шрифтов, которые вы хотите включить в результирующий шрифт. Глифы, связанные с переданными кодами, будут найдены автоматически. Например, если вы хотите включить в результирующий шрифт глифы, связанные с буквами A и B из первого шрифта, и глифы, связанные с буквами C и D из второго шрифта, просто вызовите этот метод следующим образом:

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public abstract Font MergeFonts(uint[] primaryFontCharCodes, uint[] secondaryFontCharCodes, 
    string newFontName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| primaryFontCharCodes | UInt32[] | Коды, которые нужно взять из основного шрифта |
| secondaryFontCharCodes | UInt32[] | Коды, которые нужно взять из вторичного шрифта |
| newFontName | String | Желаемое имя результирующего шрифта |

### Возвращаемое значение

Объединённый шрифт

### См. также

* class [Font](../../../aspose.font/font/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Эта версия метода предназначена для случаев, когда вы хотите явно задать коды символов для глифов в результирующем шрифте. Не обязательно, чтобы код для предоставленного глифа присутствовал в оригинальном шрифте. Смысл переданного кода в том, что он будет связан с соответствующим идентификатором глифа в результирующем шрифте. Таким образом, правило обработки каждой пары, переданной в параметре словаря [code, glyph ideitifier], состоит в том, что идентификатор глифа берётся из оригинального шрифта, а затем связывается с соответствующим кодом в результирующем шрифте. Это может быть полезно, когда некоторые коды из первого шрифта конфликтуют с теми же кодами из второго шрифта.

```csharp
public abstract Font MergeFonts(IDictionary<uint, GlyphId> primaryFontDict, 
    IDictionary<uint, GlyphId> secondaryFontDict, string newFontName)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| primaryFontDict | IDictionary`2 | Словарь с парами [код символа, идентификатор глифа] из основного шрифта |
| secondaryFontDict | IDictionary`2 | Словарь с парами [код символа, идентификатор глифа] из вторичного шрифта |
| newFontName | String | Желаемое имя результирующего шрифта |

### Возвращаемое значение

Объединённый шрифт

### См. также

* class [Font](../../../aspose.font/font/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [FontCharactersMerger](../)
* namespace [Aspose.Font.Common_FontMerger](../../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../../)


