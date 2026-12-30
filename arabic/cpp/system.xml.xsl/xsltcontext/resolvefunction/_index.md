---
title: "طريقة System::Xml::Xsl::XsltContext::ResolveFunction"
linktitle: "ResolveFunction"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Xml::Xsl::XsltContext::ResolveFunction. عند تجاوزها في فئة مشتقة، تقوم بحل إشارة الدالة وتُرجع IXsltContextFunction التي تمثل الدالة. تُستخدم IXsltContextFunction في وقت التنفيذ للحصول على قيمة إرجاع الدالة في C++."
type: docs
weight: 400
url: /ar/cpp/system.xml.xsl/xsltcontext/resolvefunction/
---
## XsltContext::ResolveFunction method


عند تجاوزها في فئة مشتقة، تحل إشارة الدالة وتعيد كائنًا من نوع [IXsltContextFunction](../../ixsltcontextfunction/) يمثل الدالة. يتم استخدام [IXsltContextFunction](../../ixsltcontextfunction/) في وقت التنفيذ للحصول على القيمة المرجعة للدالة.

```cpp
virtual SharedPtr<IXsltContextFunction> System::Xml::Xsl::XsltContext::ResolveFunction(String prefix, String name, ArrayPtr<System::Xml::XPath::XPathResultType> ArgTypes)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| prefix | String | بادئة الدالة كما تظهر في تعبير [XPath](../../../system.xml.xpath/). |
| name | سلسلة | اسم الدالة. |
| ArgTypes | ArrayPtr\<System::Xml::XPath::XPathResultType\> | مصفوفة من أنواع المعاملات للدالة التي يتم حلها. يتيح لك ذلك اختيار بين طرق لها نفس الاسم (على سبيل المثال، طرق محملة بأكثر من توقيع). |

### ReturnValue

كائن من نوع [IXsltContextFunction](../../ixsltcontextfunction/) يمثل الدالة.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IXsltContextFunction](../../ixsltcontextfunction/)
* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Enum [XPathResultType](../../../system.xml.xpath/xpathresulttype/)
* Class [XsltContext](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
