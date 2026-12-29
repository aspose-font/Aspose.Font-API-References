---
title: "System::Xml::XmlReader::ReadContentAsBinHex طريقة"
linktitle: "ReadContentAsBinHex"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XmlReader::ReadContentAsBinHex طريقة. يقرأ المحتوى ويعيد بايتات ثنائية مفكوكة الترميز BinHex في C++."
type: docs
weight: 4100
url: /ar/cpp/system.xml/xmlreader/readcontentasbinhex/
---
## XmlReader::ReadContentAsBinHex method


يقرأ المحتوى ويرجع البايتات الثنائية المفكوكة **BinHex**.

```cpp
virtual int32_t System::Xml::XmlReader::ReadContentAsBinHex(ArrayPtr<uint8_t> buffer, int32_t index, int32_t count)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| الذاكرة المؤقتة | ArrayPtr\<uint8_t\> | المخزن المؤقت الذي يُنسخ إليه النص الناتج. لا يمكن أن تكون هذه القيمة **nullptr**. |
| المؤشر | int32_t | الإزاحة داخل المخزن المؤقت حيث يبدأ نسخ النتيجة. |
| عدد | int32_t | الحد الأقصى لعدد البايتات التي تُنسخ إلى المخزن المؤقت. يتم إرجاع العدد الفعلي للبايتات المنسوخة من هذه الطريقة. |

### ReturnValue

عدد البايتات المكتوبة إلى المخزن المؤقت.

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
