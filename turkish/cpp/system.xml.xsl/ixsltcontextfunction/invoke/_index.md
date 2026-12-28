---
title: "System::Xml::Xsl::IXsltContextFunction::Invoke yöntemi"
linktitle: "Çağır"
second_title: "Aspose.Font C++ için"
description: "System::Xml::Xsl::IXsltContextFunction::Invoke yöntemi. C++'ta verilen bağlamda verilen argümanlarla işlevi çağırmak için yöntemi sağlar."
type: docs
weight: 500
url: /tr/cpp/system.xml.xsl/ixsltcontextfunction/invoke/
---
## IXsltContextFunction::Invoke method


Verilen bağlamda verilen argümanlarla işlevi çağırmak için yöntemi sağlar.

```cpp
virtual SharedPtr<Object> System::Xml::Xsl::IXsltContextFunction::Invoke(SharedPtr<XsltContext> xsltContext, ArrayPtr<SharedPtr<Object>> args, SharedPtr<System::Xml::XPath::XPathNavigator> docContext)=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| xsltContext | SharedPtr\<XsltContext\> | İşlev çağrısı için XSLT bağlamı. |
| args | ArrayPtr\<SharedPtr\<Object\>\> | İşlev çağrısının argümanları. Her argüman dizi içinde bir elemandır. |
| docContext | SharedPtr\<System::Xml::XPath::XPathNavigator\> | Fonksiyon çağrısı için bağlam düğümü. |

### ReturnValue

Fonksiyonun dönüş değerini temsil eden bir [Object](../../../system/object/).

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XsltContext](../../xsltcontext/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XPathNavigator](../../../system.xml.xpath/xpathnavigator/)
* Class [IXsltContextFunction](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
