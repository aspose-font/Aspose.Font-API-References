---
title: "System::Xml::XmlNodeChangedEventArgs::get_OldValue method"
linktitle: "get_OldValue"
second_title: "Aspose.Font C++ için"
description: "System::Xml::XmlNodeChangedEventArgs::get_OldValue method. C++'da düğümün orijinal değerini döndürür."
type: docs
weight: 700
url: /tr/cpp/system.xml/xmlnodechangedeventargs/get_oldvalue/
---
## XmlNodeChangedEventArgs::get_OldValue method


Düğümün özgün değerini döndürür.

```cpp
String System::Xml::XmlNodeChangedEventArgs::get_OldValue()
```


### ReturnValue

Düğümün orijinal değeri. Bu yöntem, düğüm ne bir öznitelik ne de bir metin düğümü ise ya da düğüm ekleniyorsa **nullptr** döndürür. Eğer bir [XmlDocument::NodeChanging](../../xmldocument/nodechanging/) olayında çağrılırsa, **get_OldValue** değişiklik başarılıysa değiştirilecek olan düğümün mevcut değerini döndürür. Eğer bir [XmlDocument::NodeChanged](../../xmldocument/nodechanged/) olayında çağrılırsa, **get_OldValue** değişiklik öncesindeki düğüm değerini döndürür.

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Class [XmlNodeChangedEventArgs](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
