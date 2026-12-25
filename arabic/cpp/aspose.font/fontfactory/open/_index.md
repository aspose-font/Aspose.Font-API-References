---
title: "Aspose::Font::FontFactory::Open طريقة"
linktitle: "Open"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::FontFactory::Open طريقة. يفتح خطًا، باستخدام كائن FontDefinition في C++."
type: docs
weight: 200
url: /ar/cpp/aspose.font/fontfactory/open/
---
## FontFactory::Open(const System::SharedPtr\<Sources::FontDefinition\>\&) method


يفتح خطًا باستخدام كائن FontDefinition.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(const System::SharedPtr<Sources::FontDefinition> &fontDefinition)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Sources::FontDefinition\>\& | [Font](../../font/) كائن تعريف. |

### ReturnValue

[Font](../../font/) loaded.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::ArrayPtr\<uint8_t\>\&) method


يفتح خطًا، باستخدام نوع الخط ومصفوفة بايتات بيانات الخط.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) نوع. |
| fontData | const System::ArrayPtr\<uint8_t\>\& | مصفوفة بايت لتحميل الخط من. |

### ReturnValue

[Font](../../font/) loaded.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


يفتح خطًا باستخدام نوع الخط ومصدر الدفق.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) نوع. |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | مصدر تدفق للخط. |

### ReturnValue

[Font](../../font/) loaded.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## FontFactory::Open(FontType, const System::String\&) method


يفتح خطًا باستخدام نوع الخط واسم ملف الخط.

```cpp
System::SharedPtr<Font> Aspose::Font::FontFactory::Open(FontType fontType, const System::String &fileName)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | FontType | [Font](../../font/) نوع. |
| fileName | const System::String\& | [Font](../../font/) اسم الملف. |

### ReturnValue

[Font](../../font/) loaded.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [FontFactory](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
