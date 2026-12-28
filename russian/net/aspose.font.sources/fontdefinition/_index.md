---
title: "Класс FontDefinition"
second_title: "Справочник API Aspose.Font для .NET"
description: "Aspose.Font.Sources.FontDefinition class. Представляет определение набора файлов шрифта. Этот класс содержит поля, не связанные с внутренними данными шрифта. Эти поля описывают размещение шрифта и другие данные, необходимые для загрузки шрифта из какого‑то источника файловой памяти и т.д."
type: docs
weight: 770
url: /ru/net/aspose.font.sources/fontdefinition/
---
## FontDefinition class

Представляет определение набора файлов шрифтов. Этот класс содержит поля, которые не связаны с внутренними данными шрифта. Эти поля описывают размещение шрифта и другие данные, необходимые для загрузки шрифта из какого-либо источника шрифта (файл, память и т.д.).

```csharp
public class FontDefinition
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FontDefinition](fontdefinition/#constructor)(FontType, FontFileDefinition) | Создаёт определение шрифта в виде одного файла. |
| [FontDefinition](fontdefinition/#constructor_1)(FontType, FontFileDefinition[]) | Создаёт определение шрифта, состоящее из нескольких файлов. |
| [FontDefinition](fontdefinition/#constructor_2)(FontType, StreamSource) | Создаёт определение шрифта в виде одного файла. |
| [FontDefinition](fontdefinition/#constructor_3)(FontType, string, StreamSource) | Создаёт определение шрифта в виде одного файла. |
| [FontDefinition](fontdefinition/#constructor_6)(string, FontType, FontFileDefinition) | Создаёт определение шрифта в виде одного файла. |
| [FontDefinition](fontdefinition/#constructor_4)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition) | Создаёт определение шрифта, состоящее из нескольких файлов. |
| [FontDefinition](fontdefinition/#constructor_5)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition[]) | Создаёт определение шрифта, состоящее из нескольких файлов. |
| [FontDefinition](fontdefinition/#constructor_7)(string, FontType, string, StreamSource) | Создаёт определение шрифта в виде одного файла. |
| [FontDefinition](fontdefinition/#constructor_8)(string, string, FontType, FontFileDefinition) | Создаёт определение шрифта в виде одного файла. |
| [FontDefinition](fontdefinition/#constructor_9)(string, string, FontType, FontFileDefinition[]) | Создаёт определение шрифта, состоящее из нескольких файлов. |

## Свойства

| Имя | Описание |
| --- | --- |
| [FileDefinitions](../../aspose.font.sources/fontdefinition/filedefinitions/) { get; } | Получает коллекцию определений файлов. |
| virtual [FontName](../../aspose.font.sources/fontdefinition/fontname/) { get; } | Возвращает имя шрифта. |
| virtual [FontNames](../../aspose.font.sources/fontdefinition/fontnames/) { get; } | Получает имена шрифта как [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |
| [FontType](../../aspose.font.sources/fontdefinition/fonttype/) { get; } | Получает тип шрифта. |
| virtual [PostscriptName](../../aspose.font.sources/fontdefinition/postscriptname/) { get; } | Получает имя PostScript‑шрифта. |
| [PostscriptNames](../../aspose.font.sources/fontdefinition/postscriptnames/) { get; } | Получает имена PostScript‑шрифта как [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |

## Методы

| Имя | Описание |
| --- | --- |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open)(StreamSource, FontType) | Возвращает FontDefinition для источника потока шрифта и типа шрифта. |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open_1)(string, FontType) | Возвращает FontDefinition для файла шрифта и типа шрифта. |

### См. также

* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


