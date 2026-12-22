---
title: "System::Xml::XPath::XPathExpression::Compile طريقة"
linktitle: "Compile"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::XPath::XPathExpression::Compile طريقة. يقوم بتجميع تعبير XPath المحدد ويعيد كائن XPathExpression يمثل تعبير XPath في C++."
type: docs
weight: 600
url: /ar/cpp/system.xml.xpath/xpathexpression/compile/
---
## XPathExpression::Compile(const String\&) method


يقوم بتجميع تعبير [XPath](../../) المحدد ويعيد كائن [XPathExpression](../) يمثل تعبير [XPath](../../).

```cpp
static SharedPtr<XPathExpression> System::Xml::XPath::XPathExpression::Compile(const String &xpath)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| xpath | const String\& | تعبير [XPath](../../). |

### ReturnValue

كائن [XPathExpression](../).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathExpression](../)
* Class [String](../../../system/string/)
* Class [XPathExpression](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
## XPathExpression::Compile(const String\&, const SharedPtr\<IXmlNamespaceResolver\>\&) method


يقوم بتجميع تعبير [XPath](../../) المحدد، مع كائن [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) المحدد لحل المسافات الاسمية، ويعيد كائن [XPathExpression](../) يمثل تعبير [XPath](../../).

```cpp
static SharedPtr<XPathExpression> System::Xml::XPath::XPathExpression::Compile(const String &xpath, const SharedPtr<IXmlNamespaceResolver> &nsResolver)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| xpath | const String\& | تعبير [XPath](../../). |
| nsResolver | const SharedPtr\<IXmlNamespaceResolver\>\& | كائن ينفّذ واجهة [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) لحل المسافات الاسمية. |

### ReturnValue

كائن [XPathExpression](../).

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XPathExpression](../)
* Class [String](../../../system/string/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XPathExpression](../)
* Namespace [System::Xml::XPath](../../)
* Library [Aspose.Font for C++](../../../)
