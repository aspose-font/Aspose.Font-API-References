---
title: "Класс Aspose::Font::Sources::FontDefinition"
linktitle: "FontDefinition"
second_title: "Aspose.Font для C++"
description: "Класс Aspose::Font::Sources::FontDefinition. Представляет определение набора файлов шрифта. Этот класс содержит поля, не связанные с внутренними данными шрифта. Эти поля описывают размещение шрифта и другие данные, необходимые для загрузки шрифта из какого-либо источника шрифта (файл, память и т.д.) в C++."
type: docs
weight: 300
url: /ru/cpp/aspose.font.sources/fontdefinition/
---
## FontDefinition class


Представляет определение набора файлов [Font](../../aspose.font/font/). Этот класс содержит поля, не связанные с внутренними данными шрифта. Эти поля описывают размещение шрифта и другие данные, необходимые для загрузки шрифта из какого-либо источника шрифта (файл, память и т.д.).

```cpp
class FontDefinition : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Создаёт определение однофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<StreamSource\>\&) | Создаёт определение однофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::String\&, const System::SharedPtr\<StreamSource\>\&) | Создаёт определение однофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Создаёт определение однофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Создаёт определение однофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Создаёт определение однофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Создаёт определение многофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::String\&, const System::String\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Создаёт определение многофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::SharedPtr\<FontFileDefinition\>\&) | Создаёт определение многофайлового [Font](../../aspose.font/font/). |
| [FontDefinition](./fontdefinition/)(const System::SharedPtr\<MultiLanguageString\>\&, const System::SharedPtr\<MultiLanguageString\>\&, Aspose::Font::FontType, const System::ArrayPtr\<System::SharedPtr\<FontFileDefinition\>\>\&) | Создаёт определение многофайлового [Font](../../aspose.font/font/). |
| [get_FileDefinitions](./get_filedefinitions/)() const | Получает коллекцию определений файлов. |
| virtual [get_FontName](./get_fontname/)() | Возвращает имя [Font](../../aspose.font/font/). |
| virtual [get_FontNames](./get_fontnames/)() | Получает имена [Font](../../aspose.font/font/) в виде [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| [get_FontType](./get_fonttype/)() const | Получает тип [Font](../../aspose.font/font/). |
| virtual [get_PostscriptName](./get_postscriptname/)() | Получает postscript‑имя [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() const | Получает postscript‑имена [Font](../../aspose.font/font/) в виде [MultiLanguageString](../../aspose.font/multilanguagestring/). |
| static [Open](./open/)(const System::String\&, Aspose::Font::FontType) | Возвращает [FontDefinition](./) для файла шрифта и типа шрифта. |
| static [Open](./open/)(const System::SharedPtr\<StreamSource\>\&, Aspose::Font::FontType) | Возвращает [FontDefinition](./) для источника потока шрифта и типа шрифта. |
## См. также

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
