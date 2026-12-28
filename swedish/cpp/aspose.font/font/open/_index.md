---
title: "Aspose::Font::Font::Open method"
linktitle: "Open"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Font::Open method. Öppnar ett teckensnitt, med hjälp av teckensnittstyp och teckensnittsdatas bytearray i C++."
type: docs
weight: 2400
url: /sv/cpp/aspose.font/font/open/
---
## Font::Open(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) method


Öppnar ett teckensnitt med teckensnittstyp och teckensnittsdata som bytearray.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) typ. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Bytearray för att läsa in teckensnitt från. |

### ReturnValue

[Font](../) loaded.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Öppnar ett teckensnitt med teckensnittstyp och strömkälla.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) typ. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Strömkälla för teckensnitt. |

### ReturnValue

[Font](../) loaded.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::String\&) method


Öppnar ett teckensnitt med teckensnittstyp och teckensnittfilnamn.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::String &fileName)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) typ. |
| fileName | const System::String\& | [Font](../) filnamn. |

### ReturnValue

[Font](../) loaded.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) method


Öppnar ett teckensnitt med ett FontDefinition-objekt.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(const System::SharedPtr<Aspose::Font::Sources::FontDefinition> &fontDefinition)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\& | [Font](../) definitionsobjekt. |

### ReturnValue

[Font](../) loaded.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
