---
title: "System::Xml::XPath::XPathNavigator::LookupPrefix метод"
linktitle: "LookupPrefix"
second_title: "Aspose.Font для C++"
description: "System::Xml::XPath::XPathNavigator::LookupPrefix метод. Возвращает префикс, объявленный для указанного URI пространства имен в C++."
type: docs
weight: 4800
url: /ru/cpp/system.xml.xpath/xpathnavigator/lookupprefix/
---
## XPathNavigator::LookupPrefix method


Возвращает префикс, объявленный для указанного URI пространства имен.

```cpp
String System::Xml::XPath::XPathNavigator::LookupPrefix(const String &namespaceURI) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| namespaceURI | const String\& | URI пространства имен для разрешения префикса. |

### ReturnValue

Объект [String](../../../system/string/), содержащий префикс пространства имен, назначенный указанному URI пространства имен; в противном случае — [String::Empty](../../../system/string/empty/), если префикс не назначен указанному URI пространства имен. Возвращаемый [String](../../../system/string/) атомизирован.

## См. также

* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
