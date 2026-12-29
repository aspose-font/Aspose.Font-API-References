---
title: "Aspose::Font::FontFactory::Open metod"
linktitle: "Open"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::FontFactory::Open metod. Öppnar ett teckensnitt med hjälp av FontDefinition-objekt i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


Öppnar ett teckensnitt med ett FontDefinition-objekt.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | [Font](../../font/) definitionsobjekt. |

### ReturnValue

[Font](../../font/) loaded.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


Öppnar ett teckensnitt med teckensnittstyp och teckensnittsdata som bytearray.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) typ. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Bytearray för att läsa in teckensnitt från. |

### ReturnValue

[Font](../../font/) loaded.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Öppnar ett teckensnitt med teckensnittstyp och strömkälla.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) typ. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Strömkälla för teckensnitt. |

### ReturnValue

[Font](../../font/) loaded.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


Öppnar ett teckensnitt med teckensnittstyp och teckensnittfilnamn.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) typ. |
| fileName | const System::String\& | [Font](../../font/) filnamn. |

### ReturnValue

[Font](../../font/) loaded.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
