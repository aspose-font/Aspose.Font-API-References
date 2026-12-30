---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById метод"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById метод. Получает глиф по переданному идентификатору глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF Font может быть экземпляром класса (GlyphStringId) или класса (GlyphUInt32Id). Адресация глифов по имени (string) поддерживается для TTF Fonts через отображение таблицы Post. В случае CFF Font внутри используются структуры CFF для адресации глифов по имени в C++."
type: docs
weight: 1900
url: /ru/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Получает глиф по переданному идентификатору глифа и заполняет переданный список идентификаторов глифов его компонентами. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Идентификатор глифа TTF [Font](../../../aspose.font/font/) может быть экземпляром класса ([GlyphStringId](../)) или класса ([GlyphUInt32Id](../)). Адресация глифов по имени (string) поддерживается для TTF Fonts через отображение таблицы Post. В случае CFF [Font](../../../aspose.font/font/) внутри используются структуры CFF для адресации глифов по имени.

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Идентификатор глифа. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Список идентификаторов глифов для заполнения. |
## Примечания


Должна быть передана пустая коллекция componentsToPopulate, которая будет содержать список идентификаторов компонентов глифа.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Получает глиф по переданному имени глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| glyphName | const System::String\& | Имя глифа. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Список идентификаторов глифов для заполнения. |
## Примечания


Должна быть передана пустая коллекция componentsToPopulate, которая будет содержать список идентификаторов компонентов глифа.

## См. также

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Получает глиф по переданному индексу глифа и заполняет переданный список идентификаторов глифов компонентами этого глифа.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| id | const uint32_t\& | Индекс глифа. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Список идентификаторов глифов для заполнения. |
## Примечания


Должна быть передана пустая коллекция componentsToPopulate, которая будет содержать список идентификаторов компонентов глифа.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
