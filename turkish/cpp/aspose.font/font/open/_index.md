---
title: "Aspose::Font::Font::Open metodu"
linktitle: "Aç"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Font::Open metodu. C++'ta font tipini ve font veri bayt dizisini kullanarak bir font açar."
type: docs
weight: 2400
url: /tr/cpp/aspose.font/font/open/
---
## Font::Open(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) method


Bir fontu, font tipi ve font veri bayt dizisi kullanarak açar.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) türü. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Yazı tipini yüklemek için bayt dizisi. |

### ReturnValue

[Font](../) loaded.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Bir fontu, font tipi ve akış kaynağı kullanarak açar.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) türü. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Yazı tipi için akış kaynağı. |

### ReturnValue

[Font](../) loaded.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::String\&) method


Bir fontu, font tipi ve font dosya adı kullanarak açar.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::String &fileName)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) türü. |
| fileName | const System::String\& | [Font](../) dosya adı. |

### ReturnValue

[Font](../) loaded.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) method


Bir fontu, FontDefinition nesnesi kullanarak açar.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(const System::SharedPtr<Aspose::Font::Sources::FontDefinition> &fontDefinition)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\& | [Font](../) tanım nesnesi. |

### ReturnValue

[Font](../) loaded.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
