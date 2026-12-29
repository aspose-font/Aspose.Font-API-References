---
title: "طريقة System::Xml::XmlComment::CloneNode"
linktitle: "CloneNode"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlComment::CloneNode. تنشئ نسخة مكررة من هذه العقدة في C++."
type: docs
weight: 100
url: /ar/cpp/system.xml/xmlcomment/clonenode/
---
## XmlComment::CloneNode method


ينشئ نسخة مكررة من هذه العقدة.

```cpp
SharedPtr<XmlNode> System::Xml::XmlComment::CloneNode(bool deep) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| عميق | bool | **true** لاستنساخ الشجرة الفرعية تحت العقدة المحددة بشكل متكرر؛ **false** لاستنساخ العقدة نفسها فقط. نظرًا لأن عقد التعليق لا تحتوي على أبناء، فإن العقدة المستنسخة تتضمن دائمًا محتوى النص، بغض النظر عن إعداد المعامل. |

### ReturnValue

العقدة المستنسخة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNode](../../xmlnode/)
* Class [XmlComment](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
