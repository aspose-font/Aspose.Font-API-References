---
title: "метод Aspose::Font::Font::Open"
linktitle: "Open"
second_title: "Aspose.Font для C++"
description: "Метод Aspose::Font::Font::Open. Открывает шрифт, используя тип шрифта и массив байтов данных шрифта в C++."
type: docs
weight: 2400
url: /ru/cpp/aspose.font/font/open/
---
## Font::Open(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) method


Открывает шрифт, используя тип шрифта и массив байтов данных шрифта.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) тип. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Массив байтов для загрузки шрифта. |

### ReturnValue

[Font](../) loaded.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Открывает шрифт, используя тип шрифта и источник потока.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) тип. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Источник потока для шрифта. |

### ReturnValue

[Font](../) loaded.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::String\&) method


Открывает шрифт, используя тип шрифта и имя файла шрифта.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::String &fileName)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) тип. |
| fileName | const System::String\& | [Font](../) имя файла. |

### ReturnValue

[Font](../) loaded.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) method


Открывает шрифт, используя объект FontDefinition.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(const System::SharedPtr<Aspose::Font::Sources::FontDefinition> &fontDefinition)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\& | [Font](../) объект определения. |

### ReturnValue

[Font](../) loaded.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
