---
title: "طريقة System::Xml::XmlNodeChangedEventArgs::get_OldValue"
linktitle: "get_OldValue"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::XmlNodeChangedEventArgs::get_OldValue. تُرجِع القيمة الأصلية للعقدة في C++."
type: docs
weight: 700
url: /ar/cpp/system.xml/xmlnodechangedeventargs/get_oldvalue/
---
## XmlNodeChangedEventArgs::get_OldValue method


يرجع القيمة الأصلية للعقدة.

```cpp
String System::Xml::XmlNodeChangedEventArgs::get_OldValue()
```


### ReturnValue

The original value of the node. This method returns **nullptr** if the node is neither an attribute nor a text node, or if the node is being inserted. If called in a [XmlDocument::NodeChanging](../../xmldocument/nodechanging/) event, **get_OldValue** returns the current value of the node that will be replaced if the change is successful. If called in a [XmlDocument::NodeChanged](../../xmldocument/nodechanged/) event, **get_OldValue** returns the value of node prior to the change.

## انظر أيضًا

* Class [String](../../../system/string/)
* Class [XmlNodeChangedEventArgs](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
