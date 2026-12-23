---
title: "Aspose::Font::Sources::FontFileDefinition::FontFileDefinition 构造函数"
linktitle: "FontFileDefinition"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Sources::FontFileDefinition::FontFileDefinition 构造函数. 在 C++ 中仅使用文件内容创建文件定义。"
type: docs
weight: 100
url: /zh/cpp/aspose.font.sources/fontfiledefinition/fontfiledefinition/
---
## FontFileDefinition::FontFileDefinition(const System::SharedPtr\<Aspose::Font::Sources::StreamSource\>\&) constructor


仅使用文件内容创建文件定义。

```cpp
Aspose::Font::Sources::FontFileDefinition::FontFileDefinition(const System::SharedPtr<Aspose::Font::Sources::StreamSource> &streamSource)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| streamSource | const System::SharedPtr\<Aspose::Font::Sources::StreamSource\>\& | [Font](../../../aspose.font/font/) 流源。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontFileDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontFileDefinition::FontFileDefinition(const System::SharedPtr\<System::IO::FileInfo\>\&) constructor


使用字体文件（由 FileInfo 表示）和文件内容创建文件定义。

```cpp
Aspose::Font::Sources::FontFileDefinition::FontFileDefinition(const System::SharedPtr<System::IO::FileInfo> &fontFile)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fontFile | const System::SharedPtr\<System::IO::FileInfo\>\& | [Font](../../../aspose.font/font/) FileInfo 对象。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FileInfo](../../../system.io/fileinfo/)
* Class [FontFileDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontFileDefinition::FontFileDefinition(const System::String\&, const System::SharedPtr\<Aspose::Font::Sources::StreamSource\>\&) constructor


仅使用文件内容创建文件定义。

```cpp
Aspose::Font::Sources::FontFileDefinition::FontFileDefinition(const System::String &fileExtension, const System::SharedPtr<Aspose::Font::Sources::StreamSource> &streamSource)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileExtension | const System::String\& | [Font](../../../aspose.font/font/) 文件扩展名。 |
| streamSource | const System::SharedPtr\<Aspose::Font::Sources::StreamSource\>\& | [Font](../../../aspose.font/font/) 流源。 |

## 另请参阅

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontFileDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
## FontFileDefinition::FontFileDefinition(const System::String\&, const System::SharedPtr\<Aspose::Font::Sources::StreamSource\>\&, int64_t) constructor


仅使用文件内容创建文件定义。

```cpp
Aspose::Font::Sources::FontFileDefinition::FontFileDefinition(const System::String &fileExtension, const System::SharedPtr<Aspose::Font::Sources::StreamSource> &streamSource, int64_t offset)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| fileExtension | const System::String\& | [Font](../../../aspose.font/font/) 文件扩展名。 |
| streamSource | const System::SharedPtr\<Aspose::Font::Sources::StreamSource\>\& | [Font](../../../aspose.font/font/) 流源。 |
| offset | int64_t | 流源中字体数据的偏移量。 |

## 另请参阅

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamSource](../../streamsource/)
* Class [FontFileDefinition](../)
* Namespace [Aspose::Font::Sources](../../)
* Library [Aspose.Font for C++](../../../)
