---
title: "طريقة Aspose::Font::Font::Open"
linktitle: "Open"
second_title: "Aspose.Font لـ C++"
description: "طريقة Aspose::Font::Font::Open. يفتح خطًا باستخدام نوع الخط ومصفوفة بايت بيانات الخط في C++."
type: docs
weight: 2400
url: /ar/cpp/aspose.font/font/open/
---
## Font::Open(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) method


يفتح خطًا، باستخدام نوع الخط ومصفوفة بايتات بيانات الخط.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::ArrayPtr<uint8_t> &fontData)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع [Font](../). |
| fontData | const System::ArrayPtr\<uint8_t\>\& | مصفوفة بايت لتحميل الخط من. |

### ReturnValue

[Font](../) loaded.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) method


يفتح خطًا باستخدام نوع الخط ومصدر الدفق.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::SharedPtr<Sources::StreamSource> &fontStreamSource)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع [Font](../). |
| fontStreamSource | const System::SharedPtr\<Sources::StreamSource\>\& | مصدر تدفق للخط. |

### ReturnValue

[Font](../) loaded.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [StreamSource](../../../aspose.font.sources/streamsource/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(Aspose::Font::FontType, const System::String\&) method


يفتح خطًا باستخدام نوع الخط واسم ملف الخط.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(Aspose::Font::FontType fontType, const System::String &fileName)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontType | Aspose::Font::FontType | نوع [Font](../). |
| fileName | const System::String\& | اسم ملف [Font](../). |

### ReturnValue

[Font](../) loaded.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Enum [FontType](../../fonttype/)
* Class [String](../../../system/string/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## Font::Open(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) method


يفتح خطًا باستخدام كائن FontDefinition.

```cpp
static System::SharedPtr<Font> Aspose::Font::Font::Open(const System::SharedPtr<Aspose::Font::Sources::FontDefinition> &fontDefinition)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fontDefinition | const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\& | كائن تعريف [Font](../). |

### ReturnValue

[Font](../) loaded.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontDefinition](../../../aspose.font.sources/fontdefinition/)
* Class [Font](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
