---
title: "Klassen System::Xml::Xsl::XslCompiledTransform"
linktitle: "XslCompiledTransform"
second_title: "Aspose.Font för C++"
description: "Klassen System::Xml::Xsl::XslCompiledTransform. Transformerar XML‑data med en XSLT‑stilark i C++."
type: docs
weight: 300
url: /sv/cpp/system.xml.xsl/xslcompiledtransform/
---
## XslCompiledTransform class


Transformerar XML-data med ett XSLT-stilblad.

```cpp
class XslCompiledTransform : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_OutputSettings](./get_outputsettings/)() | Returnerar ett [XmlWriterSettings](../../system.xml/xmlwritersettings/)‑objekt som innehåller utdatainformation hämtad från **xsl:output**‑elementet i stilarket. |
| [Load](./load/)(const SharedPtr\<XmlReader\>\&) | Kompilerar stilarket som finns i [XmlReader](../../system.xml/xmlreader/). |
| [Load](./load/)(const SharedPtr\<XmlReader\>\&, const SharedPtr\<XsltSettings\>\&, const SharedPtr\<XmlResolver\>\&) | Kompilerar XSLT‑stilarket som finns i [XmlReader](../../system.xml/xmlreader/). [XmlResolver](../../system.xml/xmlresolver/) löser alla XSLT **import**‑ eller **include**‑element och XSLT‑inställningarna bestämmer behörigheterna för stilarket. |
| [Load](./load/)(const String\&) | Läser in och kompilerar stilarket som finns på den angivna URI:n. |
| [Load](./load/)(const String\&, const SharedPtr\<XsltSettings\>\&, const SharedPtr\<XmlResolver\>\&) | Läser in och kompilerar XSLT‑stilarket som anges av URI:n. [XmlResolver](../../system.xml/xmlresolver/) löser alla XSLT **import**‑ eller **include**‑element och XSLT‑inställningarna bestämmer behörigheterna för stilarket. |
| [Load](./load/)(const SharedPtr\<System::Xml::XPath::IXPathNavigable\>\&) | Kompilerar stilarket som finns i IXPathNavigable‑objektet. |
| [Load](./load/)(const SharedPtr\<System::Xml::XPath::IXPathNavigable\>\&, SharedPtr\<XsltSettings\>, SharedPtr\<XmlResolver\>) | Kompilerar XSLT‑stilarket som finns i IXPathNavigable. [XmlResolver](../../system.xml/xmlresolver/) löser alla XSLT **import**‑ eller **include**‑element och XSLT‑inställningarna bestämmer behörigheterna för stilarket. |
| [Transform](./transform/)(const SharedPtr\<System::Xml::XPath::IXPathNavigable\>\&, const SharedPtr\<XmlWriter\>\&) | Utför transformeringen med inmatningsdokumentet som anges av IXPathNavigable‑objektet och skriver ut resultaten till en [XmlWriter](../../system.xml/xmlwriter/). |
| [Transform](./transform/)(const SharedPtr\<System::Xml::XPath::IXPathNavigable\>\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<XmlWriter\>\&) | Utför transformeringen med inmatningsdokumentet som anges av IXPathNavigable‑objektet och skriver ut resultaten till en [XmlWriter](../../system.xml/xmlwriter/). [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument. |
| [Transform](./transform/)(const SharedPtr\<System::Xml::XPath::IXPathNavigable\>\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<IO::TextWriter\>\&) | Utför transformeringen med inmatningsdokumentet som anges av IXPathNavigable‑objektet och skriver ut resultaten till en TextWriter. [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument. |
| [Transform](./transform/)(const SharedPtr\<System::Xml::XPath::IXPathNavigable\>\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<IO::Stream\>\&) | Utför transformeringen med inmatningsdokumentet som anges av IXPathNavigable‑objektet och skriver ut resultaten till en ström. [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument. |
| [Transform](./transform/)(const SharedPtr\<XmlReader\>\&, const SharedPtr\<XmlWriter\>\&) | Utför transformeringen med inmatningsdokumentet som anges av [XmlReader](../../system.xml/xmlreader/)-objektet och skriver ut resultaten till en [XmlWriter](../../system.xml/xmlwriter/). |
| [Transform](./transform/)(const SharedPtr\<XmlReader\>\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<XmlWriter\>\&) | Utför transformeringen med inmatningsdokumentet som anges av [XmlReader](../../system.xml/xmlreader/)-objektet och skriver ut resultaten till en [XmlWriter](../../system.xml/xmlwriter/). [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument. |
| [Transform](./transform/)(const SharedPtr\<XmlReader\>\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<IO::TextWriter\>\&) | Utför transformeringen med inmatningsdokumentet som anges av [XmlReader](../../system.xml/xmlreader/)-objektet och skriver ut resultaten till en TextWriter. [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument. |
| [Transform](./transform/)(const SharedPtr\<XmlReader\>\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<IO::Stream\>\&) | Utför transformationen med hjälp av inmatningsdokumentet som anges av [XmlReader](../../system.xml/xmlreader/)‑objektet och skriver ut resultaten till en ström. [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument. |
| [Transform](./transform/)(const String\&, const SharedPtr\<XmlWriter\>\&) | Utför transformationen med hjälp av inmatningsdokumentet som anges av URI:n och skriver ut resultaten till en [XmlWriter](../../system.xml/xmlwriter/). |
| [Transform](./transform/)(const String\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<XmlWriter\>\&) | Utför transformationen med hjälp av inmatningsdokumentet som anges av URI:n och skriver ut resultaten till en [XmlWriter](../../system.xml/xmlwriter/). [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument. |
| [Transform](./transform/)(const String\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<IO::TextWriter\>\&) | Utför transformationen med hjälp av inmatningsdokumentet som anges av URI:n och skriver ut resultaten till en TextWriter. |
| [Transform](./transform/)(const String\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<IO::Stream\>\&) | Utför transformationen med hjälp av inmatningsdokumentet som anges av URI:n och skriver ut resultaten till en ström. [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument. |
| [Transform](./transform/)(const String\&, const String\&) | Utför transformationen med hjälp av inmatningsdokumentet som anges av URI:n och skriver ut resultaten till en fil. |
| [Transform](./transform/)(const SharedPtr\<XmlReader\>\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<XmlWriter\>\&, const SharedPtr\<XmlResolver\>\&) | Utför transformationen med hjälp av inmatningsdokumentet som anges av [XmlReader](../../system.xml/xmlreader/)‑objektet och skriver ut resultaten till en [XmlWriter](../../system.xml/xmlwriter/). [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument och [XmlResolver](../../system.xml/xmlresolver/) löser XSLT‑funktionen **document()**. |
| [Transform](./transform/)(const SharedPtr\<System::Xml::XPath::IXPathNavigable\>\&, const SharedPtr\<XsltArgumentList\>\&, const SharedPtr\<XmlWriter\>\&, const SharedPtr\<XmlResolver\>\&) | Utför transformationen genom att använda inmatningsdokumentet som anges av IXPathNavigable‑objektet och skriver ut resultaten till en [XmlWriter](../../system.xml/xmlwriter/). [XsltArgumentList](../xsltargumentlist/) tillhandahåller ytterligare körningsargument och [XmlResolver](../../system.xml/xmlresolver/) löser XSLT‑funktionen **document()**. |
| [XslCompiledTransform](./xslcompiledtransform/)() | Initierar en ny instans av klassen [XslCompiledTransform](./). |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [Ptr](./ptr/) | Ett alias för en delad pekare till en instans av denna klass. |
## Anmärkningar



Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig instanser av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Wrappa alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

## Se även

* Class [Object](../../system/object/)
* Namespace [System::Xml::Xsl](../)
* Library [Aspose.Font for C++](../../)
