---
title: "تعداد System::Xml::WriteState"
linktitle: "WriteState"
second_title: "Aspose.Font لـ C++"
description: "تعداد System::Xml::WriteState. يحدد حالة XmlWriter في C++."
type: docs
weight: 5700
url: /ar/cpp/system.xml/writestate/
---
## WriteState enum


يحدد حالة [XmlWriter](../xmlwriter/).

```cpp
enum class WriteState
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| Start | 0 | يشير إلى أن طريقة XmlWriter::Write لم تُستدع بعد. |
| Prolog | 1 | يشير إلى أن prolog يتم كتابته. |
| Element | 2 | يشير إلى أن وسم بدء العنصر يُكتب. |
| Attribute | 3 | يشير إلى أن قيمة سمة تُكتب. |
| Content | 4 | يشير إلى أن طريقة [XmlWriter::Close](../xmlwriter/close/) قد تم استدعاؤها. |
| Closed | 5 | تم إلقاء استثناء، مما ترك [XmlWriter](../xmlwriter/) في حالة غير صالحة. يمكنك استدعاء طريقة [XmlWriter::Close](../xmlwriter/close/) لوضع [XmlWriter](../xmlwriter/) في حالة [WriteState::Closed](./). أي استدعاءات أخرى لطريقة [XmlWriter](../xmlwriter/) تؤدي إلى InvalidOperationException. |
| Error | 6 | فئة System::Xml::XmlNodeReader |

## انظر أيضًا

* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
