---
title: "System::Xml::XmlNode::SelectSingleNode 方法"
linktitle: "SelectSingleNode"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::XmlNode::SelectSingleNode 方法。选择第一个匹配 XPath 表达式的 XmlNode（在 C++ 中）。"
type: docs
weight: 3900
url: /zh/cpp/system.xml/xmlnode/selectsinglenode/
---
## XmlNode::SelectSingleNode(const String\&) method


选择第一个匹配 [XPath](../../../system.xml.xpath/) 表达式的 [XmlNode](../)。

```cpp
SharedPtr<XmlNode> System::Xml::XmlNode::SelectSingleNode(const String &xpath)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| xpath | const String\& | [XPath](../../../system.xml.xpath/) 表达式。 |

### ReturnValue

第一个匹配 [XPath](../../../system.xml.xpath/) 查询的 [XmlNode](../)，如果未找到匹配的节点则为 **nullptr**。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNode](../)
* Class [String](../../../system/string/)
* Class [XmlNode](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlNode::SelectSingleNode(const String\&, const SharedPtr\<XmlNamespaceManager\>\&) method


选择第一个匹配 [XPath](../../../system.xml.xpath/) 表达式的 [XmlNode](../)。在 [XPath](../../../system.xml.xpath/) 表达式中发现的任何前缀都使用提供的 [XmlNamespaceManager](../../xmlnamespacemanager/) 进行解析。

```cpp
SharedPtr<XmlNode> System::Xml::XmlNode::SelectSingleNode(const String &xpath, const SharedPtr<XmlNamespaceManager> &nsmgr)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| xpath | const String\& | [XPath](../../../system.xml.xpath/) 表达式。 |
| nsmgr | const SharedPtr\<XmlNamespaceManager\>\& | 用于在 [XPath](../../../system.xml.xpath/) 表达式中解析前缀命名空间的 [XmlNamespaceManager](../../xmlnamespacemanager/)。 |

### ReturnValue

第一个匹配 [XPath](../../../system.xml.xpath/) 查询的 [XmlNode](../)，如果未找到匹配的节点则为 **nullptr**。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNode](../)
* Class [String](../../../system/string/)
* Class [XmlNamespaceManager](../../xmlnamespacemanager/)
* Class [XmlNode](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
