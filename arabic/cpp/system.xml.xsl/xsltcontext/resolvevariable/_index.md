---
title: "System::Xml::Xsl::XsltContext::ResolveVariable طريقة"
linktitle: "ResolveVariable"
second_title: "Aspose.Font لـ C++"
description: "System::Xml::Xsl::XsltContext::ResolveVariable طريقة. عندما يتم تجاوزها في فئة مشتقة، تقوم بحل إشارة المتغير وتعيد IXsltContextVariable تمثل المتغير في C++."
type: docs
weight: 500
url: /ar/cpp/system.xml.xsl/xsltcontext/resolvevariable/
---
## XsltContext::ResolveVariable method


عندما يتم تجاوزها في فئة مشتقة، تقوم بحل إشارة المتغير وتعيد [IXsltContextVariable](../../ixsltcontextvariable/) تمثل المتغير.

```cpp
virtual SharedPtr<IXsltContextVariable> System::Xml::Xsl::XsltContext::ResolveVariable(String prefix, String name)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| prefix | String | بادئة المتغير كما تظهر في تعبير [XPath](../../../system.xml.xpath/). |
| name | سلسلة | اسم المتغير. |

### ReturnValue

[IXsltContextVariable](../../ixsltcontextvariable/) تمثل المتغير أثناء التشغيل.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IXsltContextVariable](../../ixsltcontextvariable/)
* Class [String](../../../system/string/)
* Class [XsltContext](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
