---
title: "System::Xml::Schema::XmlSchemaValidator::ValidateEndElement method"
linktitle: "ValidateEndElement"
second_title: "Aspose.Font C++ için"
description: "System::Xml::Schema::XmlSchemaValidator::ValidateEndElement method. Basit içerikli öğeler için öğenin metin içeriğinin veri türüne göre geçerli olup olmadığını ve karmaşık içerikli öğeler için mevcut öğenin içeriğinin tamamlanıp tamamlanmadığını C++'da doğrular."
type: docs
weight: 1800
url: /tr/cpp/system.xml.schema/xmlschemavalidator/validateendelement/
---
## XmlSchemaValidator::ValidateEndElement(const SharedPtr\<XmlSchemaInfo\>\&) method


Basit içerikli öğeler için öğenin metin içeriğinin veri türüne göre geçerli olup olmadığını ve karmaşık içerikli öğeler için geçerli öğenin içeriğinin tamamlanmış olup olmadığını doğrular.

```cpp
SharedPtr<Object> System::Xml::Schema::XmlSchemaValidator::ValidateEndElement(const SharedPtr<XmlSchemaInfo> &schemaInfo)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| schemaInfo | const SharedPtr\<XmlSchemaInfo\>\& | Bir [XmlSchemaInfo](../../xmlschemainfo/) nesnesi, öğenin başarılı doğrulaması sırasında özellikleri ayarlanır. Bu parametre **nullptr** olabilir. |

### ReturnValue

Öğe basit içeriğe sahipse, öğenin ayrıştırılmış, tiplenmiş metin değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchemaInfo](../../xmlschemainfo/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaValidator::ValidateEndElement(const SharedPtr\<XmlSchemaInfo\>\&, const SharedPtr\<Object\>\&) method


Belirtilen öğenin metin içeriğinin veri türüne göre geçerli olup olmadığını doğrular.

```cpp
SharedPtr<Object> System::Xml::Schema::XmlSchemaValidator::ValidateEndElement(const SharedPtr<XmlSchemaInfo> &schemaInfo, const SharedPtr<Object> &typedValue)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| schemaInfo | const SharedPtr\<XmlSchemaInfo\>\& | Bir [XmlSchemaInfo](../../xmlschemainfo/) nesnesi, öğenin metin içeriğinin başarılı doğrulaması sırasında özellikleri ayarlanır. Bu parametre **nullptr** olabilir. |
| typedValue | const SharedPtr\<Object\>\& | Öğenin tiplenmiş metin içeriği. |

### ReturnValue

Öğenin ayrıştırılmış, tiplenmiş basit içeriği.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlSchemaInfo](../../xmlschemainfo/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
