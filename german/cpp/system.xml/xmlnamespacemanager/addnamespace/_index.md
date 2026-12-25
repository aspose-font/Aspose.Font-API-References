---
title: "System::Xml::XmlNamespaceManager::AddNamespace-Methode"
linktitle: "AddNamespace"
second_title: "Aspose.Font für C++"
description: "System::Xml::XmlNamespaceManager::AddNamespace-Methode. Fügt den angegebenen Namespace zur Sammlung in C++ hinzu."
type: docs
weight: 200
url: /de/cpp/system.xml/xmlnamespacemanager/addnamespace/
---
## XmlNamespaceManager::AddNamespace method


Fügt den angegebenen Namensraum zur Sammlung hinzu.

```cpp
virtual void System::Xml::XmlNamespaceManager::AddNamespace(String prefix, String uri)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| prefix | String | Das Präfix, das dem hinzuzufügenden Namespace zugeordnet werden soll. Verwenden Sie [String::Empty](../../../system/string/empty/), um einen Standard‑Namespace hinzuzufügen. Wenn der [XmlNamespaceManager](../) zum Auflösen von Namespaces in einem XML Path Language‑Ausdruck ([XPath](../../../system.xml.xpath/)) verwendet wird, muss ein Präfix angegeben werden. Wenn ein [XPath](../../../system.xml.xpath/)-Ausdruck kein Präfix enthält, wird angenommen, dass die Namespace‑Uniform‑Resource‑Identifier (URI) der leere Namespace ist. Weitere Informationen zu [XPath](../../../system.xml.xpath/)-Ausdrücken und dem [XmlNamespaceManager](../) finden Sie in den Methoden XmlNode::SelectNodes(String) und XPathExpression::SetContext(SharedPtr<XmlNamespaceManager>) Methoden. |
| uri | String | Der hinzuzufügende Namespace. |

## Siehe auch

* Class [String](../../../system/string/)
* Class [XmlNamespaceManager](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
