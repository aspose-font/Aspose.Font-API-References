---
title: "System::Xml::Xsl::IXsltContextFunction::Invoke طريقة"
linktitle: "Invoke"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Xsl::IXsltContextFunction::Invoke طريقة. توفر الطريقة لاستدعاء الدالة بالوسائط المعطاة في السياق المعطى في C++."
type: docs
weight: 500
url: /ar/cpp/system.xml.xsl/ixsltcontextfunction/invoke/
---
## IXsltContextFunction::Invoke method


يوفر الطريقة لاستدعاء الوظيفة بالوسائط المعطاة في السياق المعطى.

```cpp
virtual SharedPtr<Object> System::Xml::Xsl::IXsltContextFunction::Invoke(SharedPtr<XsltContext> xsltContext, ArrayPtr<SharedPtr<Object>> args, SharedPtr<System::Xml::XPath::XPathNavigator> docContext)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| xsltContext | SharedPtr\<XsltContext\> | سياق XSLT لاستدعاء الدالة. |
| args | ArrayPtr\<SharedPtr\<Object\>\> | معلمات استدعاء الدالة. كل معلمة هي عنصر في المصفوفة. |
| docContext | SharedPtr\<System::Xml::XPath::XPathNavigator\> | عقدة السياق لاستدعاء الدالة. |

### ReturnValue

كائن [Object](../../../system/object/) يمثل قيمة الإرجاع للدالة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XsltContext](../../xsltcontext/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XPathNavigator](../../../system.xml.xpath/xpathnavigator/)
* Class [IXsltContextFunction](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
