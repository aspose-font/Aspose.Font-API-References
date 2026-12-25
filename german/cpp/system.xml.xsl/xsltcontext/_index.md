---
title: "System::Xml::Xsl::XsltContext Klasse"
linktitle: "XsltContext"
second_title: "Aspose.Font für C++"
description: "System::Xml::Xsl::XsltContext Klasse. Kapselt den aktuellen Ausführungskontext des Extensible Stylesheet Language for Transformations (XSLT)-Processors, sodass die XML Path Language (XPath) Funktionen, Parameter und Namespaces innerhalb von XPath‑Ausdrücken in C++ auflösen kann."
type: docs
weight: 500
url: /de/cpp/system.xml.xsl/xsltcontext/
---
## XsltContext class


Kapselt den aktuellen Ausführungskontext des Extensible Stylesheet Language for Transformations (XSLT)-Processors, sodass die XML Path Language ([XPath](../../system.xml.xpath/)) Funktionen, Parameter und Namespaces innerhalb von [XPath](../../system.xml.xpath/)-Ausdrücken auflösen kann.

```cpp
class XsltContext : public System::Xml::XmlNamespaceManager
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [CompareDocument](./comparedocument/)(String, String) | Wenn in einer abgeleiteten Klasse überschrieben, vergleicht sie die Basis‑Uniform Resource Identifiers (URIs) zweier Dokumente basierend auf der Reihenfolge, in der die Dokumente vom XSLT‑Processor geladen wurden (also der [XslTransform](../xsltransform/)-Klasse). |
| virtual [get_Whitespace](./get_whitespace/)() | Wenn in einer abgeleiteten Klasse überschrieben, gibt sie einen Wert zurück, der angibt, ob Leerzeichen‑Knoten in die Ausgabe eingeschlossen werden sollen. |
| virtual [PreserveWhitespace](./preservewhitespace/)(SharedPtr\<System::Xml::XPath::XPathNavigator\>) | Wenn in einer abgeleiteten Klasse überschrieben, bewertet, ob Whitespace‑Knoten für den gegebenen Kontext beibehalten oder entfernt werden sollen. |
| virtual [ResolveFunction](./resolvefunction/)(String, String, ArrayPtr\<System::Xml::XPath::XPathResultType\>) | Wenn in einer abgeleiteten Klasse überschrieben, löst eine Funktionsreferenz auf und gibt ein [IXsltContextFunction](../ixsltcontextfunction/) zurück, das die Funktion darstellt. Das [IXsltContextFunction](../ixsltcontextfunction/) wird zur Ausführungszeit verwendet, um den Rückgabewert der Funktion zu erhalten. |
| virtual [ResolveVariable](./resolvevariable/)(String, String) | Wenn in einer abgeleiteten Klasse überschrieben, löst eine Variablenreferenz auf und gibt ein [IXsltContextVariable](../ixsltcontextvariable/) zurück, das die Variable darstellt. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [Ptr](./ptr/) | Ein Alias für einen Shared‑Pointer auf eine Instanz dieser Klasse. |
## Siehe auch

* Class [XmlNamespaceManager](../../system.xml/xmlnamespacemanager/)
* Namespace [System::Xml::Xsl](../)
* Library [Aspose.Font for C++](../../)
