---
title: "Méthode System::Xml::Schema::XmlSchemaDatatype::ParseValue"
linktitle: "ParseValue"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Xml::Schema::XmlSchemaDatatype::ParseValue. Lorsqu'elle est remplacée dans une classe dérivée, valide la chaîne spécifiée par rapport à un type simple intégré ou défini par l'utilisateur en C++."
type: docs
weight: 700
url: /fr/cpp/system.xml.schema/xmlschemadatatype/parsevalue/
---
## XmlSchemaDatatype::ParseValue method


Lorsqu'elle est remplacée dans une classe dérivée, valide le **string** spécifié par rapport à un type simple intégré ou défini par l'utilisateur.

```cpp
virtual SharedPtr<Object> System::Xml::Schema::XmlSchemaDatatype::ParseValue(String s, SharedPtr<XmlNameTable> nameTable, SharedPtr<IXmlNamespaceResolver> nsmgr)=0
```


| Paramètre | Type | Description |
| --- | --- | --- |
| s | Chaîne | La **string** à valider contre le type simple. |
| nameTable | SharedPtr\<XmlNameTable\> | Le [XmlNameTable](../../../system.xml/xmlnametable/) à utiliser pour l'atomisation lors de l'analyse du **string** si cet objet [XmlSchemaDatatype](../) représente le type **xs:NCName**. |
| nsmgr | SharedPtr\<IXmlNamespaceResolver\> | L'[IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) à utiliser lors de l'analyse du **string** si cet objet [XmlSchemaDatatype](../) représente le type **xs:QName**. |

### ReturnValue

Un [Object](../../../system/object/) qui peut être converti en toute sécurité au type renvoyé par l'appel [XmlSchemaDatatype::get_ValueType](../get_valuetype/).

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [XmlNameTable](../../../system.xml/xmlnametable/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XmlSchemaDatatype](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
