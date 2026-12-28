---
title: "System::Xml::Schema::XmlSchemaDatatype::ChangeType method"
linktitle: "ChangeType"
second_title: "Aspose.Font C++ için"
description: "System::Xml::Schema::XmlSchemaDatatype::ChangeType method. XmlSchemaDatatype tarafından temsil edilen XML şema tipinin geçerli temsillerinden biri olan belirtilen değeri, C++'da belirtilen çalışma zamanı tipine dönüştürür."
type: docs
weight: 100
url: /tr/cpp/system.xml.schema/xmlschemadatatype/changetype/
---
## XmlSchemaDatatype::ChangeType(SharedPtr\<Object\>, const TypeInfo\&) method


Belirtilen değeri, türü [XmlSchemaDatatype](../) tarafından temsil edilen XML şema tipinin geçerli temsillerinden biri olan, belirtilen çalışma zamanı tipine dönüştürür.

```cpp
virtual SharedPtr<Object> System::Xml::Schema::XmlSchemaDatatype::ChangeType(SharedPtr<Object> value, const TypeInfo &targetType)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | SharedPtr\<Object\> | Belirtilen tipe dönüştürülecek giriş değeri. |
| targetType | const TypeInfo\& | Giriş değerinin dönüştürüleceği hedef tip. |

### ReturnValue

Dönüştürülmüş giriş değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlSchemaDatatype](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaDatatype::ChangeType(SharedPtr\<Object\>, const TypeInfo\&, SharedPtr\<IXmlNamespaceResolver\>) method


Belirtilen değeri, türü [XmlSchemaDatatype](../) tarafından temsil edilen XML şema tipinin geçerli temsillerinden biri olan, [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) kullanılarak belirtilen çalışma zamanı tipine dönüştürür; bu, [XmlSchemaDatatype](../) **xs:QName** tipini veya ondan türetilen bir tipi temsil ediyorsa geçerlidir.

```cpp
virtual SharedPtr<Object> System::Xml::Schema::XmlSchemaDatatype::ChangeType(SharedPtr<Object> value, const TypeInfo &targetType, SharedPtr<IXmlNamespaceResolver> namespaceResolver)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | SharedPtr\<Object\> | Belirtilen tipe dönüştürülecek giriş değeri. |
| targetType | const TypeInfo\& | Giriş değerinin dönüştürüleceği hedef tip. |
| namespaceResolver | SharedPtr\<IXmlNamespaceResolver\> | [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) ad alanı öneklerini çözmek için kullanılır. Bu, yalnızca [XmlSchemaDatatype](../) **xs:QName** tipini veya ondan türetilen bir tipi temsil ediyorsa yararlıdır. |

### ReturnValue

Dönüştürülmüş giriş değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XmlSchemaDatatype](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
