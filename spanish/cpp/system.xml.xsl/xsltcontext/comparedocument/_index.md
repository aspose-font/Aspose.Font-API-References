---
title: "Método System::Xml::Xsl::XsltContext::CompareDocument"
linktitle: "CompareDocument"
second_title: "Aspose.Font para C++"
description: "Método System::Xml::Xsl::XsltContext::CompareDocument. Cuando se sobrescribe en una clase derivada, compara los Identificadores Uniformes de Recursos (URI) base de dos documentos según el orden en que los documentos fueron cargados por el procesador XSLT (es decir, la clase XslTransform) en C++."
type: docs
weight: 100
url: /es/cpp/system.xml.xsl/xsltcontext/comparedocument/
---
## XsltContext::CompareDocument method


Cuando se sobrescribe en una clase derivada, compara los Identificadores Uniformes de Recursos (URI) base de dos documentos según el orden en que los documentos fueron cargados por el procesador XSLT (es decir, la clase [XslTransform](../../xsltransform/)).

```cpp
virtual int32_t System::Xml::Xsl::XsltContext::CompareDocument(String baseUri, String nextbaseUri)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| baseUri | Cadena | El URI base del primer documento a comparar. |
| nextbaseUri | Cadena | El URI base del segundo documento a comparar. |

### ReturnValue

Un valor entero que describe el orden relativo de los dos URIs base: -1 si **baseUri** ocurre antes que **nextbaseUri**; 0 si los dos URIs base son idénticos; y 1 si **baseUri** ocurre después de **nextbaseUri**.

## Ver también

* Class [String](../../../system/string/)
* Class [XsltContext](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
