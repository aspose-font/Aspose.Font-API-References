---
title: "System::Xml::XmlNodeChangedEventArgs::get_NewValue method"
linktitle: "get_NewValue"
second_title: "Aspose.Font C++ için"
description: "System::Xml::XmlNodeChangedEventArgs::get_NewValue method. C++'da düğümün yeni değerini döndürür."
type: docs
weight: 400
url: /tr/cpp/system.xml/xmlnodechangedeventargs/get_newvalue/
---
## XmlNodeChangedEventArgs::get_NewValue method


Düğümün yeni değerini döndürür.

```cpp
String System::Xml::XmlNodeChangedEventArgs::get_NewValue()
```


### ReturnValue

Node'un yeni değeri. Bu yöntem, düğüm ne bir öznitelik ne de bir metin düğümü ise ya da düğüm kaldırılıyorsa **nullptr** döndürür. Eğer bir [XmlDocument::NodeChanging](../../xmldocument/nodechanging/) olayında çağrılırsa, **get_NewValue** değişiklik başarılıysa düğümün değerini döndürür. Eğer bir [XmlDocument::NodeChanged](../../xmldocument/nodechanged/) olayında çağrılırsa, **get_NewValue** düğümün mevcut değerini döndürür.

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Class [XmlNodeChangedEventArgs](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
