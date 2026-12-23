---
title: "Aspose::Font::FontFactory::Open 方法"
linktitle: "Open"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::FontFactory::Open 方法。使用 FontDefinition 对象在 C++ 中打开字体。"
type: docs
weight: 200
url: /zh/cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


使用 FontDefinition 对象打开字体。

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | [Font](../../font/) 定义对象。 |

### ReturnValue

[Font](../../font/) loaded.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


打开字体，使用字体类型和字体数据字节数组。

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) 类型。 |
| fontData | const System::ArrayPtr\<uint8_t\>\& | 用于加载字体的字节数组。 |

### ReturnValue

[Font](../../font/) loaded.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


打开字体，使用字体类型和流源。

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) 类型。 |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | 字体的流源。 |

### ReturnValue

[Font](../../font/) loaded.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


打开字体，使用字体类型和字体文件名。

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) 类型。 |
| fileName | const System::String\& | [Font](../../font/) 文件名。 |

### ReturnValue

[Font](../../font/) loaded.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
