---
title: "System::Xml::Xsl::XsltContext::ResolveVariable 方法"
linktitle: "ResolveVariable"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::Xsl::XsltContext::ResolveVariable 方法。当在派生类中重写时，解析变量引用并返回一个在 C++ 中表示该变量的 IXsltContextVariable。"
type: docs
weight: 500
url: /zh/cpp/system.xml.xsl/xsltcontext/resolvevariable/
---
## XsltContext::ResolveVariable method


当在派生类中重写时，解析变量引用并返回一个 [IXsltContextVariable](../../ixsltcontextvariable/)，用于表示该变量。

```cpp
virtual SharedPtr<IXsltContextVariable> System::Xml::Xsl::XsltContext::ResolveVariable(String prefix, String name)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| prefix | String | 变量在 [XPath](../../../system.xml.xpath/) 表达式中出现的前缀。 |
| name | 字符串 | 变量的名称。 |

### ReturnValue

一个在运行时表示该变量的 [IXsltContextVariable](../../ixsltcontextvariable/)。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IXsltContextVariable](../../ixsltcontextvariable/)
* Class [String](../../../system/string/)
* Class [XsltContext](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
