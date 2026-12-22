---
title: Aspose::Font::Font::Open method
linktitle: Open
second_title: Aspose.Font for C++
description: 'Aspose::Font::Font::Open method. Opens a font, using font type and font data byte array in C++.'
type: docs
weight: 2400
url: /cpp/aspose.font/font/open/
---
## Font::Open(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) method


Opens a font, using font type and font data byte array.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) type. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | Byte array to load font from. |

### ReturnValue

[Font](../) loaded.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


Opens a font, using font type and stream source.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) type. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | Stream source for font. |

### ReturnValue

[Font](../) loaded.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::String\&) method


Opens a font, using font type and font file name.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::String &fileName)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) type. |
| fileName | const System::String\& | [Font](../) file name. |

### ReturnValue

[Font](../) loaded.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) method


Opens a font, using FontDefinition object.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(const System::SharedPtr<Aspose::Font::Sources::FontDefinition> &fontDefinition)
```


| Parameter | Type | Description |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\& | [Font](../) definition object. |

### ReturnValue

[Font](../) loaded.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
