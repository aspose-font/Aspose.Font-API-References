---
title: "System::Xml::XPath::XPathNavigator::InsertAfter 方法"
linktitle: "InsertAfter"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::XPath::XPathNavigator::InsertAfter 方法。 返回一个 XmlWriter 对象，用于在当前选定节点之后创建新的兄弟节点（C++）。"
type: docs
weight: 4100
url: /zh/cpp/system.xml.xpath/xpathnavigator/insertafter/
---
## XPathNavigator::InsertAfter() method


返回一个用于在当前选定节点之后创建新兄弟节点的 [XmlWriter](../../../system.xml/xmlwriter/) 对象。

```cpp
virtual SharedPtr<XmlWriter> System::Xml::XPath::XPathNavigator::InsertAfter()
```


### ReturnValue

一个用于在当前选定节点之后创建新兄弟节点的 [XmlWriter](../../../system.xml/xmlwriter/) 对象。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlWriter](../../../system.xml/xmlwriter/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::InsertAfter(SharedPtr\<XmlReader\>) method


使用指定的 [XmlReader](../../../system.xml/xmlreader/) 对象的 XML 内容，在当前选定节点之后创建一个新的兄弟节点。

```cpp
virtual void System::Xml::XPath::XPathNavigator::InsertAfter(SharedPtr<XmlReader> newSibling)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newSibling | SharedPtr\<XmlReader\> | 一个 [XmlReader](../../../system.xml/xmlreader/) 对象，定位于新同级节点的 XML 数据。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlReader](../../../system.xml/xmlreader/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::InsertAfter(SharedPtr\<XPathNavigator\>) method


使用指定的 [XPathNavigator](../) 对象中的节点，在当前选定节点之后创建一个新的兄弟节点。

```cpp
virtual void System::Xml::XPath::XPathNavigator::InsertAfter(SharedPtr<XPathNavigator> newSibling)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newSibling | SharedPtr\<XPathNavigator\> | 一个 [XPathNavigator](../) 对象，定位于要添加为新同级节点的节点。 |

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathNavigator](../)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathNavigator::InsertAfter(String) method


使用指定的 XML 字符串在当前选定节点之后创建新兄弟节点。

```cpp
virtual void System::Xml::XPath::XPathNavigator::InsertAfter(String newSibling)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| newSibling | 字符串 | 新同级节点的 XML 数据字符串。 |

## 另请参阅

* Class [String](../../../system/string/)
* Class [XPathNavigator](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
