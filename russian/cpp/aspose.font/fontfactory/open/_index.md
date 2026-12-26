---
title: "Aspose::Font::FontFactory::Open метод"
linktitle: "Open"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::FontFactory::Open метод. Открывает шрифт, используя объект FontDefinition в C++."
type: docs
weight: 200
url: /ru/cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


Открывает шрифт, используя объект FontDefinition.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | [Font](../../font/) объект определения. |

### ReturnValue

[Font](../../font/) loaded.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


Открывает шрифт, используя тип шрифта и массив байтов данных шрифта.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) тип. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Массив байтов для загрузки шрифта. |

### ReturnValue

[Font](../../font/) loaded.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Открывает шрифт, используя тип шрифта и источник потока.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) тип. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Источник потока для шрифта. |

### ReturnValue

[Font](../../font/) loaded.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


Открывает шрифт, используя тип шрифта и имя файла шрифта.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) тип. |
| fileName | const System::String\& | [Font](../../font/) имя файла. |

### ReturnValue

[Font](../../font/) loaded.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
