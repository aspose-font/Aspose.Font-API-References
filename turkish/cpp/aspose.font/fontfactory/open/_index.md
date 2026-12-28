---
title: "Aspose::Font::FontFactory::Open metodu"
linktitle: "Aç"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::FontFactory::Open metodu. C++'ta FontDefinition nesnesi kullanarak bir yazı tipini açar."
type: docs
weight: 200
url: /tr/cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


Bir fontu, FontDefinition nesnesi kullanarak açar.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | [Font](../../font/) tanım nesnesi. |

### ReturnValue

[Font](../../font/) loaded.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


Bir fontu, font tipi ve font veri bayt dizisi kullanarak açar.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) türü. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Yazı tipini yüklemek için bayt dizisi. |

### ReturnValue

[Font](../../font/) loaded.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Bir fontu, font tipi ve akış kaynağı kullanarak açar.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) türü. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Yazı tipi için akış kaynağı. |

### ReturnValue

[Font](../../font/) loaded.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


Bir fontu, font tipi ve font dosya adı kullanarak açar.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) türü. |
| fileName | const System::String\& | [Font](../../font/) dosya adı. |

### ReturnValue

[Font](../../font/) loaded.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
