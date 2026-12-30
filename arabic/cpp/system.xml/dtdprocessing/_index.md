---
title: "System::Xml::DtdProcessing enum"
linktitle: "DtdProcessing"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::DtdProcessing enum. يحدد الخيارات لمعالجة DTDs. يتم استخدام تعداد DtdProcessing بواسطة الفئة XmlReaderSettings في C++."
type: docs
weight: 4700
url: /ar/cpp/system.xml/dtdprocessing/
---
## DtdProcessing enum


يحدد الخيارات لمعالجة DTDs. يتم استخدام تعداد [DtdProcessing](./) بواسطة الفئة [XmlReaderSettings](../xmlreadersettings/).

```cpp
enum class DtdProcessing
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| Prohibit | 0 | يحدد أنه عندما يتم مواجهة DTD، يتم رمي [XmlException](../xmlexception/) برسالة تفيد بأن DTDs محظورة. هذا هو السلوك الافتراضي. |
| تجاهل | 1 | يتسبب في تجاهل عنصر DOCTYPE. لا يحدث أي معالجة لـ DTD، ويتم فقدان DTD/DOCTYPE في الإخراج. |
| تحليل | 2 | يُستخدم لتحليل DTDs. |

## انظر أيضًا

* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
