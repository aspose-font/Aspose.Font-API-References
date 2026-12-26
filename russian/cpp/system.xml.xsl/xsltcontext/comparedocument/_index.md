---
title: "Метод System::Xml::Xsl::XsltContext::CompareDocument"
linktitle: "CompareDocument"
second_title: "Aspose.Font для C++"
description: "Метод System::Xml::Xsl::XsltContext::CompareDocument. При переопределении в производном классе сравнивает базовые Uniform Resource Identifiers (URI) двух документов в зависимости от порядка их загрузки процессором XSLT (то есть классом XslTransform) в C++."
type: docs
weight: 100
url: /ru/cpp/system.xml.xsl/xsltcontext/comparedocument/
---
## XsltContext::CompareDocument method


При переопределении в производном классе сравнивает базовые Uniform Resource Identifiers (URI) двух документов в зависимости от порядка их загрузки процессором XSLT (то есть классом [XslTransform](../../xsltransform/)).

```cpp
virtual int32_t System::Xml::Xsl::XsltContext::CompareDocument(String baseUri, String nextbaseUri)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| baseUri | Строка | Базовый URI первого документа для сравнения. |
| nextbaseUri | Строка | Базовый URI второго документа для сравнения. |

### ReturnValue

Целочисленное значение, описывающее относительный порядок двух базовых URI: -1, если **baseUri** находится перед **nextbaseUri**; 0, если два базовых URI идентичны; и 1, если **baseUri** находится после **nextbaseUri**.

## См. также

* Class [String](../../../system/string/)
* Class [XsltContext](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
