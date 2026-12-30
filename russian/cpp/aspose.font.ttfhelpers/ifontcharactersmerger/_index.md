---
title: "Класс Aspose::Font::TtfHelpers::IFontCharactersMerger"
linktitle: "IFontCharactersMerger"
second_title: "Aspose.Font для C++"
description: "Класс Aspose::Font::TtfHelpers::IFontCharactersMerger. Объявляет вспомогательную функциональность для объединения шрифтов TrueType. Шрифт, переданный параметром font1, считается основным. Это означает, что многие характеристики, связанные с окончательным объединённым шрифтом, такие как метрики, структура кодировки и другие, будут взяты из этого основного шрифта в C++."
type: docs
weight: 200
url: /ru/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger class


Объявляет вспомогательную функциональность для объединения шрифтов TrueType. [Font](../../aspose.font/font/) который передаётся параметром font1 считается основным. Это означает, что многие характеристики, связанные с окончательным объединённым шрифтом, такие как метрики, структура кодировки и другие, будут взяты из этого основного шрифта.

```cpp
class IFontCharactersMerger : public virtual System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Объединяет шрифты на основе переданных списков глифов. Ищет код символа для каждого переданного глифа и добавляет найденный код символа с соответствующим глифом в результирующий новый шрифт. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Объединяет шрифты на основе переданных списков кодов символов. Чтобы создать нужный результирующий шрифт, просто передайте коды символов из оригинальных шрифтов, которые вы хотите включить в результирующий шрифт. Связанные с переданными кодами [Glyphs](../../aspose.font.glyphs/) будут найдены автоматически. Например, если вы хотите включить в результирующий шрифт глифы, связанные с буквами A и B из первого шрифта, и глифы, связанные с буквами C и D из второго шрифта, просто вызовите этот метод так: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, \"NewFont\")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Эта версия метода предназначена для случаев, когда вы хотите явно задать коды символов для глифов в результирующем шрифте. Не обязательно, чтобы код глифа, который вы указали, присутствовал в оригинальном шрифте. Смысл переданного кода в том, что он будет связан с соответствующим идентификатором глифа в результирующем шрифте. Таким образом, правило обработки каждой пары, переданной в параметре‑словаре [code, glyph ideitifier], состоит в том, что идентификатор глифа берётся только из оригинального шрифта, а затем связывается с соответствующим кодом в результирующем шрифте. Это может быть полезно, когда некоторые коды из первого шрифта конфликтуют с теми же кодами из второго шрифта. |
## См. также

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TtfHelpers](../)
* Library [Aspose.Font for C++](../../)
