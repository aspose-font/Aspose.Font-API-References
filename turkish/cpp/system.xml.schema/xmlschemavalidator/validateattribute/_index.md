---
title: "System::Xml::Schema::XmlSchemaValidator::ValidateAttribute method"
linktitle: "ValidateAttribute"
second_title: "Aspose.Font C++ için"
description: "System::Xml::Schema::XmlSchemaValidator::ValidateAttribute method. C++'da geçerli öğe bağlamında öznitelik adını, ad alanı URI'sini ve değerini doğrular."
type: docs
weight: 1600
url: /tr/cpp/system.xml.schema/xmlschemavalidator/validateattribute/
---
## XmlSchemaValidator::ValidateAttribute(const String\&, const String\&, const String\&, const SharedPtr\<XmlSchemaInfo\>\&) method


Geçerli öğe bağlamında öznitelik adını, ad alanı URI'sını ve değerini doğrular.

```cpp
SharedPtr<Object> System::Xml::Schema::XmlSchemaValidator::ValidateAttribute(const String &localName, const String &namespaceUri, const String &attributeValue, const SharedPtr<XmlSchemaInfo> &schemaInfo)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| localName | const String\& | Doğrulanacak öznitelik için yerel ad. |
| namespaceUri | const String\& | Doğrulanacak öznitelik için ad alanı URI'si. |
| attributeValue | const String\& | Doğrulanacak öznitelik değeri. |
| schemaInfo | const SharedPtr\<XmlSchemaInfo\>\& | Bir [XmlSchemaInfo](../../xmlschemainfo/) nesnesi, özniteliğin başarılı doğrulaması sırasında özellikleri ayarlanır. Bu parametre **nullptr** olabilir. |

### ReturnValue

Doğrulanmış öznitelik değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [XmlSchemaInfo](../../xmlschemainfo/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
## XmlSchemaValidator::ValidateAttribute(const String\&, const String\&, XmlValueGetter, const SharedPtr\<XmlSchemaInfo\>\&) method


Geçerli öğe bağlamında öznitelik adını, ad alanı URI'sını ve değerini doğrular.

```cpp
SharedPtr<Object> System::Xml::Schema::XmlSchemaValidator::ValidateAttribute(const String &localName, const String &namespaceUri, XmlValueGetter attributeValue, const SharedPtr<XmlSchemaInfo> &schemaInfo)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| localName | const String\& | Doğrulanacak öznitelik için yerel ad. |
| namespaceUri | const String\& | Doğrulanacak öznitelik için ad alanı URI'si. |
| attributeValue | XmlValueGetter | Bir [XmlValueGetter](../../xmlvaluegetter/) geri çağırma, özelliğin değerini XML [Schema](../../) Tanım Dili (XSD) tipine uyumlu bir türde geçirmek için kullanılır. |
| schemaInfo | const SharedPtr\<XmlSchemaInfo\>\& | Bir [XmlSchemaInfo](../../xmlschemainfo/) nesnesi, özelliğin başarılı doğrulaması sırasında özellikleri ayarlanır. Bu parametre **nullptr** olabilir. |

### ReturnValue

Doğrulanmış öznitelik değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Typedef [XmlValueGetter](../../xmlvaluegetter/)
* Class [XmlSchemaInfo](../../xmlschemainfo/)
* Class [XmlSchemaValidator](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
