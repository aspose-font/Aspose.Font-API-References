---
title: "System::Xml::Schema::XmlSchemaSet::Add метод"
linktitle: "Сложить"
second_title: "Aspose.Font для C++"
description: "System::Xml::Schema::XmlSchemaSet::Add метод. Добавляет указанную XmlSchema в XmlSchemaSet на C++."
type: docs
weight: 200
url: /ru/cpp/system.xml.schema/xmlschemaset/add/
---
## XmlSchemaSet::Add(const SharedPtr\<XmlSchema\>\&) method


Добавляет указанную [XmlSchema](../../xmlschema/) в [XmlSchemaSet](../).

```cpp
SharedPtr<XmlSchema> System::Xml::Schema::XmlSchemaSet::Add(const SharedPtr<XmlSchema> &schema)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| schema | const SharedPtr\<XmlSchema\>\& | Объект [XmlSchema](../../xmlschema/), который нужно добавить в [XmlSchemaSet](../). |

### ReturnValue

Объект [XmlSchema](../../xmlschema/), если схема действительна. Если схема недействительна и указан [ValidationEventHandler](../../validationeventhandler/), то возвращается **nullptr** и генерируется соответствующее событие проверки. В противном случае выбрасывается [XmlSchemaException](../../xmlschemaexception/).

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchema](../../xmlschema/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaSet::Add(const SharedPtr\<XmlSchemaSet\>\&) method


Добавляет все схемы XML [Schema](../../) definition language (XSD) из указанного [XmlSchemaSet](../) в [XmlSchemaSet](../).

```cpp
void System::Xml::Schema::XmlSchemaSet::Add(const SharedPtr<XmlSchemaSet> &schemas)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| schemas | const SharedPtr\<XmlSchemaSet\>\& | Объект [XmlSchemaSet](../). |

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaSet::Add(String, const SharedPtr\<XmlReader\>\&) method


Добавляет схему XML [Schema](../../) definition language (XSD), содержащуюся в [XmlReader](../../../system.xml/xmlreader/), в [XmlSchemaSet](../).

```cpp
SharedPtr<XmlSchema> System::Xml::Schema::XmlSchemaSet::Add(String targetNamespace, const SharedPtr<XmlReader> &schemaDocument)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| targetNamespace | Строка | Значение схемы **targetNamespace**, или **nullptr**, чтобы использовать **targetNamespace**, указанный в схеме. |
| schemaDocument | const SharedPtr\<XmlReader\>\& | Объект [XmlReader](../../../system.xml/xmlreader/). |

### ReturnValue

Объект [XmlSchema](../../xmlschema/), если схема действительна. Если схема недействительна и указан [ValidationEventHandler](../../validationeventhandler/), то возвращается **nullptr** и генерируется соответствующее событие проверки. В противном случае выбрасывается [XmlSchemaException](../../xmlschemaexception/).

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchema](../../xmlschema/)
* Class [String](../../../system/string/)
* Class [XmlReader](../../../system.xml/xmlreader/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaSet::Add(String, const String\&) method


Добавляет схему языка определения XML [Schema](../../) (XSD) по указанному URL в [XmlSchemaSet](../).

```cpp
SharedPtr<XmlSchema> System::Xml::Schema::XmlSchemaSet::Add(String targetNamespace, const String &schemaUri)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| targetNamespace | Строка | Значение схемы **targetNamespace**, или **nullptr**, чтобы использовать **targetNamespace**, указанный в схеме. |
| schemaUri | const String\& | URL, указывающий схему для загрузки. |

### ReturnValue

Объект [XmlSchema](../../xmlschema/), если схема действительна. Если схема недействительна и указан [ValidationEventHandler](../../validationeventhandler/), то возвращается **nullptr** и генерируется соответствующее событие проверки. В противном случае выбрасывается [XmlSchemaException](../../xmlschemaexception/).

## См. также

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchema](../../xmlschema/)
* Class [String](../../../system/string/)
* Class [XmlSchemaSet](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
