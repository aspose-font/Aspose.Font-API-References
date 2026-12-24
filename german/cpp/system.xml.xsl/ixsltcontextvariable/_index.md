---
title: "System::Xml::Xsl::IXsltContextVariable Klasse"
linktitle: "IXsltContextVariable"
second_title: "Aspose.Font für C++"
description: "System::Xml::Xsl::IXsltContextVariable Klasse. Stellt eine Schnittstelle zu einer angegebenen Variable bereit, die im Stylesheet während der Laufzeitausführung in C++ definiert ist."
type: docs
weight: 200
url: /de/cpp/system.xml.xsl/ixsltcontextvariable/
---
## IXsltContextVariable class


Bietet eine Schnittstelle zu einer bestimmten Variable, die im Stylesheet zur Laufzeit definiert ist.

```cpp
class IXsltContextVariable : public virtual System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [Evaluate](./evaluate/)(SharedPtr\<XsltContext\>) | Evaluieren Sie die Variable zur Laufzeit und geben ein Objekt zurück, das den Wert der Variable darstellt. |
| virtual [get_IsLocal](./get_islocal/)() | Gibt einen Wert zurück, der angibt, ob die Variable lokal ist. |
| virtual [get_IsParam](./get_isparam/)() | Gibt einen Wert zurück, der angibt, ob die Variable ein Extensible Stylesheet Language Transformations (XSLT)-Parameter ist. Dies kann ein Parameter eines Stylesheets oder einer Vorlage sein. |
| virtual [get_VariableType](./get_variabletype/)() | Gibt den XPathResultType zurück, der den Typ der XML Path Language ([XPath](../../system.xml.xpath/))-Variable repräsentiert. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Xml::Xsl](../)
* Library [Aspose.Font for C++](../../)
