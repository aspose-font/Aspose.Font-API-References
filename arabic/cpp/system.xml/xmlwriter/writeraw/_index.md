---
title: "طريقة System::Xml::XmlWriter::WriteRaw"
linktitle: "WriteRaw"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlWriter::WriteRaw. عند تجاوزها في فئة مشتقة، تكتب العلامات الخام يدويًا من مخزن أحرف في C++."
type: docs
weight: 2900
url: /ar/cpp/system.xml/xmlwriter/writeraw/
---
## XmlWriter::WriteRaw(ArrayPtr\<char16_t\>, int32_t, int32_t) method


عند تجاوزها في فئة مشتقة، تكتب العلامات الخام يدويًا من مخزن مؤشرات الأحرف.

```cpp
virtual void System::Xml::XmlWriter::WriteRaw(ArrayPtr<char16_t> buffer, int32_t index, int32_t count)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة المؤقتة | ArrayPtr\<char16_t\> | مصفوفة أحرف تحتوي على النص المراد كتابته. |
| المؤشر | int32_t | الموضع داخل المخزن الذي يشير إلى بداية النص المراد كتابته. |
| عدد | int32_t | عدد الأحرف المراد كتابتها. |

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XmlWriter](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlWriter::WriteRaw(const String\&) method


عند تجاوزها في فئة مشتقة، تكتب العلامات الخام يدويًا من سلسلة.

```cpp
virtual void System::Xml::XmlWriter::WriteRaw(const String &data)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| data | const String\& | [String](../../../system/string/) يحتوي على النص المراد كتابته. |

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlWriter](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
