---
title: "طريقة System::Xml::XmlNotation::CloneNode"
linktitle: "CloneNode"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlNotation::CloneNode. تُنشئ نسخة مكررة من هذه العقدة. لا يمكن استنساخ عقد Notation. استدعاء هذه الطريقة على كائن XmlNotation يُثير استثناءً في C++."
type: docs
weight: 100
url: /ar/cpp/system.xml/xmlnotation/clonenode/
---
## XmlNotation::CloneNode method


تُنشئ نسخة مكررة من هذه العقدة. لا يمكن استنساخ عقد Notation. استدعاء هذه الطريقة على كائن [XmlNotation](../) يُثير استثناءً.

```cpp
SharedPtr<XmlNode> System::Xml::XmlNotation::CloneNode(bool deep) override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| عميق | bool | **true** لاستنساخ الشجرة الفرعية تحت العقدة المحددة بشكل متكرر؛ **false** لاستنساخ العقدة نفسها فقط. |

### ReturnValue

نسخة [XmlNode](../../xmlnode/) من العقدة التي تم استدعاء الطريقة منها.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNode](../../xmlnode/)
* Class [XmlNotation](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
