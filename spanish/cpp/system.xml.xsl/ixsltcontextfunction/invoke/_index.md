---
title: "Método System::Xml::Xsl::IXsltContextFunction::Invoke"
linktitle: "Invoke"
second_title: "Aspose.Font para C++"
description: "Método System::Xml::Xsl::IXsltContextFunction::Invoke. Proporciona el método para invocar la función con los argumentos dados en el contexto dado en C++."
type: docs
weight: 500
url: /es/cpp/system.xml.xsl/ixsltcontextfunction/invoke/
---
## IXsltContextFunction::Invoke method


Proporciona el método para invocar la función con los argumentos dados en el contexto especificado.

```cpp
virtual SharedPtr<Object> System::Xml::Xsl::IXsltContextFunction::Invoke(SharedPtr<XsltContext> xsltContext, ArrayPtr<SharedPtr<Object>> args, SharedPtr<System::Xml::XPath::XPathNavigator> docContext)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| xsltContext | SharedPtr\<XsltContext\> | El contexto XSLT para la llamada a la función. |
| args | ArrayPtr\<SharedPtr\<Object\>\> | Los argumentos de la llamada a la función. Cada argumento es un elemento en la matriz. |
| docContext | SharedPtr\<System::Xml::XPath::XPathNavigator\> | El nodo de contexto para la llamada a la función. |

### ReturnValue

Un [Object](../../../system/object/) que representa el valor de retorno de la función.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XsltContext](../../xsltcontext/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XPathNavigator](../../../system.xml.xpath/xpathnavigator/)
* Class [IXsltContextFunction](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
