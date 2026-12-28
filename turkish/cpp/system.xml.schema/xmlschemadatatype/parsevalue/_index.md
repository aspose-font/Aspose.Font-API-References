---
title: "System::Xml::Schema::XmlSchemaDatatype::ParseValue method"
linktitle: "ParseValue"
second_title: "Aspose.Font C++ için"
description: "System::Xml::Schema::XmlSchemaDatatype::ParseValue method. Türetilmiş bir sınıfta geçersiz kılındığında, belirtilen dizeyi C++'da yerleşik veya kullanıcı tanımlı basit bir tipe karşı doğrular."
type: docs
weight: 700
url: /tr/cpp/system.xml.schema/xmlschemadatatype/parsevalue/
---
## XmlSchemaDatatype::ParseValue method


Türetilmiş bir sınıfta geçersiz kılındığında, belirtilen **string**i yerleşik veya kullanıcı tanımlı basit bir tipe karşı doğrular.

```cpp
virtual SharedPtr<Object> System::Xml::Schema::XmlSchemaDatatype::ParseValue(String s, SharedPtr<XmlNameTable> nameTable, SharedPtr<IXmlNamespaceResolver> nsmgr)=0
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| s | Dize | Basit tipe karşı doğrulamak için **string**. |
| nameTable | SharedPtr\<XmlNameTable\> | [XmlNameTable](../../../system.xml/xmlnametable/) bu [XmlSchemaDatatype](../) nesnesi **xs:NCName** tipini temsil ediyorsa **string**i ayrıştırırken atomizasyon için kullanılacak. |
| nsmgr | SharedPtr\<IXmlNamespaceResolver\> | [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/) nesnesi, bu [XmlSchemaDatatype](../) nesnesi **xs:QName** tipini temsil ediyorsa **string**i ayrıştırırken kullanılacak. |

### ReturnValue

Bir [Object](../../../system.object/) çağrısı, [XmlSchemaDatatype::get_ValueType](../get_valuetype/) tarafından döndürülen tipe güvenli bir şekilde dönüştürülebilir.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [XmlNameTable](../../../system.xml/xmlnametable/)
* Class [IXmlNamespaceResolver](../../../system.xml/ixmlnamespaceresolver/)
* Class [XmlSchemaDatatype](../)
* Namespace [System::Xml::Schema](../../)
* Library [Aspose.Font for C++](../../../)
