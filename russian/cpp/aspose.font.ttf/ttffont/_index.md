---
title: "Aspose::Font::Ttf::TtfFont класс"
linktitle: "TtfFont"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Ttf::TtfFont класс. Представляет шрифт TrueType (TTF) в C++."
type: docs
weight: 600
url: /ru/cpp/aspose.font.ttf/ttffont/
---
## TtfFont class


Представляет TrueType [Font](../../aspose.font/font/) (TTF).

```cpp
class TtfFont : public Aspose::Font::Font
```

## Методы

| Метод | Описание |
| --- | --- |
| [Convert](./convert/)(Aspose::Font::FontType) override | Преобразует [Font](../../aspose.font/font/) в другой формат. |
| [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) override | Преобразует шрифт в другой формат, используя указанные параметры конвертации. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&) | Преобразует [Font](../../aspose.font/font/) в другой формат с ограниченным набором символов. |
| [Convert](./convert/)(Aspose::Font::FontType, const System::SharedPtr\<System::Collections::Generic::ICollection\<uint32_t\>\>\&, const System::SharedPtr\<Conversion::ConversionOptions\>\&) | Преобразует шрифт в другой формат с ограниченным набором символов, используя указанные параметры конвертации. |
| virtual [get_CffFont](./get_cfffont/)() | Получает CFF [Font](../../aspose.font/font/), если присутствует. |
| [get_Encoding](./get_encoding/)() override | Получает кодировку [Font](../../aspose.font/font/). |
| [get_FontDefinition](./get_fontdefinition/)() override | Получает определение [Font](../../aspose.font/font/). |
| [get_FontFamily](./get_fontfamily/)() override | Получает или задает семейство [Font](../../aspose.font/font/). |
| [get_FontName](./get_fontname/)() override | Получает или задает имя начертания [Font](../../aspose.font/font/). |
| [get_FontNames](./get_fontnames/)() override | Получает имена [Font](../../aspose.font/font/). |
| [get_FontStyle](./get_fontstyle/)() override | Получает стиль [Font](../../aspose.font/font/). Это значение вычисляется и представляется в обобщённом типе. |
| [get_FontType](./get_fonttype/)() override | Получает тип [Font](../../aspose.font/font/). Возвращает значение [FontType.TTF](../../aspose.font/fonttype/). |
| [get_GlyphIdType](./get_glyphidtype/)() override | Получает спецификацию типа идентификатора глифа. |
| [get_IsSymbolic](./get_issymbolic/)() | Возвращает true, если [Font](../../aspose.font/font/) является символическим. |
| [get_Metrics](./get_metrics/)() override | Получает метрики [Font](../../aspose.font/font/). |
| [get_NumGlyphs](./get_numglyphs/)() override | Получает количество глифов в [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() override | Получает имена Postscript [Font](../../aspose.font/font/). |
| [get_Style](./get_style/)() override | Получает или задает стиль [Font](../../aspose.font/font/). Это необработанное строковое значение, предоставленное файлом [Font](../../aspose.font/font/). |
| virtual [get_TtfTables](./get_ttftables/)() | Получает таблицы TTF. |
| [GetAllGlyphIds](./getallglyphids/)() override | Возвращает массив всех идентификаторов глифов, доступных в [Font](../../aspose.font/font/). Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF [Font](../../aspose.font/font/) может быть экземпляром класса ([GlyphStringId](../)) или класса ([GlyphUInt32Id](../)). Адресация глифов по имени (строка) поддерживается для шрифтов TTF через отображение таблицы Post. В случае наличия CFF [Font](../../aspose.font/font/) внутри, для адресации глифов по имени используются структуры CFF. |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Возвращает глиф по идентификатору глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF [Font](../../aspose.font/font/) может быть экземпляром класса ([GlyphStringId](../)) или класса ([GlyphUInt32Id](../)). Адресация глифов по имени (строка) поддерживается для шрифтов TTF через отображение таблицы Post. В случае наличия CFF [Font](../../aspose.font/font/) внутри, для адресации глифов по имени используются структуры CFF. |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) | Возвращает глиф по имени глифа. Адресация глифов по имени (строка) поддерживается для шрифтов TTF через отображение таблицы Post. В случае наличия CFF [Font](../../aspose.font/font/) внутри, для адресации глифов по имени используются структуры CFF. |
| [GetGlyphById](./getglyphbyid/)(const uint32_t\&) | Возвращает глиф по идентификатору глифа. |
| virtual [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Получает глиф по переданному идентификатору глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF [Font](../../aspose.font/font/) может быть экземпляром класса ([GlyphStringId](../)) или класса ([GlyphUInt32Id](../)). Адресация глифов по имени (строка) поддерживается для шрифтов TTF через отображение таблицы Post. В случае наличия CFF [Font](../../aspose.font/font/) внутри, для адресации глифов по имени используются структуры CFF. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Получает глиф по переданному имени глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа. |
| [GetGlyphComponentsById](./getglyphcomponentsbyid/)(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) | Получает глиф по переданному индексу глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа. |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | Получить представление глифов для текста. |
| [set_FontFamily](./set_fontfamily/)(System::String) override | Получает или задает семейство [Font](../../aspose.font/font/). |
| [set_FontName](./set_fontname/)(System::String) override | Получает или задает имя начертания [Font](../../aspose.font/font/). |
| [set_Style](./set_style/)(System::String) override | Получает или задает стиль [Font](../../aspose.font/font/). Это необработанное строковое значение, предоставленное файлом [Font](../../aspose.font/font/). |
## См. также

* Class [Font](../../aspose.font/font/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
