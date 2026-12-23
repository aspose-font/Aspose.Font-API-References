---
title: "System::Xml::Xsl::XsltContext::CompareDocument method"
linktitle: "CompareDocument"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::Xsl::XsltContext::CompareDocument 方法。 当在派生类中重写时，比较两个文档的基础统一资源标识符（URI），比较依据是文档被 XSLT 处理器（即 XslTransform 类）加载的顺序（C++）。"
type: docs
weight: 100
url: /zh/cpp/system.xml.xsl/xsltcontext/comparedocument/
---
## XsltContext::CompareDocument method


当在派生类中重写时，比较两个文档的基础统一资源标识符（URI），比较依据是文档被 [XslTransform](../../xsltransform/) 类加载的顺序。

```cpp
virtual int32_t System::Xml::Xsl::XsltContext::CompareDocument(String baseUri, String nextbaseUri)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| baseUri | 字符串 | 要比较的第一个文档的基础 URI。 |
| nextbaseUri | 字符串 | 要比较的第二个文档的基础 URI。 |

### ReturnValue

一个整数值，用于描述两个基 URI 的相对顺序：-1 如果 **baseUri** 在 **nextbaseUri** 之前；0 如果两个基 URI 相同；以及 1 如果 **baseUri** 在 **nextbaseUri** 之后。

## 另请参阅

* Class [String](../../../system/string/)
* Class [XsltContext](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
