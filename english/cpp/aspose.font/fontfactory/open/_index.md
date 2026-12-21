---
title: Aspose::Font::FontFactory::Open method
linktitle: Open
second_title: Aspose.Font for C++
description: 'Aspose::Font::FontFactory::Open method. Opens a font, using FontDefinition object in C++.'
type: docs
weight: 200
url: /cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


Opens a font, using FontDefinition object.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | [Font](../../font/) definition object. |

### ReturnValue

[Font](../../font/) loaded.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


Opens a font, using font type and font data byte array.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) type. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Byte array to load font from. |

### ReturnValue

[Font](../../font/) loaded.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Opens a font, using font type and stream source.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) type. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Stream source for font. |

### ReturnValue

[Font](../../font/) loaded.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


Opens a font, using font type and font file name.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) type. |
| fileName | const System::String\& | [Font](../../font/) file name. |

### ReturnValue

[Font](../../font/) loaded.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
