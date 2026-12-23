---
title: "Aspose::Font::Font::Open 方法"
linktitle: "Open"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Font::Open 方法。打开字体，使用 C++ 中的字体类型和字体数据字节数组。"
type: docs
weight: 2400
url: /zh/cpp/aspose.font/font/open/
---
## Font::Open(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) method


打开字体，使用字体类型和字体数据字节数组。

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) 类型。 |
| fontData | const System::ArrayPtr\<uint8_t\>\& | 用于加载字体的字节数组。 |

### ReturnValue

[Font](../) loaded.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


打开字体，使用字体类型和流源。

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) 类型。 |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | 字体的流源。 |

### ReturnValue

[Font](../) loaded.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::String\&) method


打开字体，使用字体类型和字体文件名。

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::String &fileName)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | [Font](../) 类型。 |
| fileName | const System::String\& | [Font](../) 文件名。 |

### ReturnValue

[Font](../) loaded.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) method


使用 FontDefinition 对象打开字体。

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(const System::SharedPtr<Aspose::Font::Sources::FontDefinition> &fontDefinition)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\& | [Font](../) 定义对象。 |

### ReturnValue

[Font](../) loaded.

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
