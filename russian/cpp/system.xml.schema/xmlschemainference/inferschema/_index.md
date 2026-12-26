---
title: "System::Xml::Schema::XmlSchemaInference::InferSchema метод"
linktitle: "InferSchema"
second_title: "Aspose.Font для C++"
description: "System::Xml::Schema::XmlSchemaInference::InferSchema метод. Выводит схему XML Schema Definition Language (XSD) из XML‑документа, содержащегося в указанном объекте XmlReader в C++."
type: docs
weight: 400
url: /ru/cpp/system.xml.schema/xmlschemainference/inferschema/
---
## XmlSchemaInference::InferSchema(const SharedPtr\<XmlReader\>\&) method


Выводит схему XML [Schema](../../) Definition Language (XSD) из XML‑документа, содержащегося в указанном объекте [XmlReader](../../../system.xml/xmlreader/).

```cpp
SharedPtr<XmlSchemaSet> System::Xml::Schema::XmlSchemaInference::InferSchema(const SharedPtr<XmlReader> &instanceDocument)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| instanceDocument | const SharedPtr\<XmlReader\>\& | [XmlReader](../../../system.xml/xmlreader/) объект, содержащий XML‑документ, из которого будет выводиться схема. |

### ReturnValue

[XmlSchemaSet](../../xmlschemaset/) объект, содержащий выведенные схемы.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchemaSet](../../xmlschemaset/)
* Class [XmlReader](../../../system.xml/xmlreader/)
* Class [XmlSchemaInference](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaInference::InferSchema(const SharedPtr\<XmlReader\>\&, SharedPtr\<XmlSchemaSet\>) method


Выводит схему XML [Schema](../../) Definition Language (XSD) из XML‑документа, содержащегося в указанном объекте [XmlReader](../../../system.xml/xmlreader/), и уточняет выведенную схему, используя существующую схему в указанном объекте [XmlSchemaSet](../../xmlschemaset/) с тем же целевым пространством имён.

```cpp
SharedPtr<XmlSchemaSet> System::Xml::Schema::XmlSchemaInference::InferSchema(const SharedPtr<XmlReader> &instanceDocument, SharedPtr<XmlSchemaSet> schemas)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| instanceDocument | const SharedPtr\<XmlReader\>\& | [XmlReader](../../../system.xml/xmlreader/) объект, содержащий XML‑документ, из которого будет выводиться схема. |
| schemas | SharedPtr\<XmlSchemaSet\> | Объект [XmlSchemaSet](../../xmlschemaset/) содержащий существующую схему, используемую для уточнения выводимой схемы. |

### ReturnValue

[XmlSchemaSet](../../xmlschemaset/) объект, содержащий выведенные схемы.

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchemaSet](../../xmlschemaset/)
* Class [XmlReader](../../../system.xml/xmlreader/)
* Class [XmlSchemaInference](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
