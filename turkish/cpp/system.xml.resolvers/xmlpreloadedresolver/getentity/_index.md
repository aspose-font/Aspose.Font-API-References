---
title: "System::Xml::Resolvers::XmlPreloadedResolver::GetEntity yöntemi"
linktitle: "GetEntity"
second_title: "Aspose.Font C++ için"
description: "System::Xml::Resolvers::XmlPreloadedResolver::GetEntity yöntemi. C++'ta gerçek kaynağı içeren bir nesneye bir URI eşler."
type: docs
weight: 400
url: /tr/cpp/system.xml.resolvers/xmlpreloadedresolver/getentity/
---
## XmlPreloadedResolver::GetEntity method


Bir URI'yi gerçek kaynağı içeren bir nesneye eşler.

```cpp
SharedPtr<Object> System::Xml::Resolvers::XmlPreloadedResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | [XmlResolver::ResolveUri(SharedPtr<Uri>,String)](../../../system.xml/xmlresolver/resolveuri/) çağrısından döndürülen URI. |
| rol | Dize | Şu anda kullanılmıyor. |
| ofObjectToReturn | const TypeInfo\& | Döndürülecek nesnenin türü. [XmlPreloadedResolver](../) URI'ler için eklenen [String](../../../system/string/) tipinde olanlar için Stream nesnelerini ve TextReader nesnelerini destekler. İstenen tür çözücü tarafından desteklenmiyorsa bir istisna fırlatılır. Bu çözücünün belirli bir **Type**'ı destekleyip desteklemediğini belirlemek için XmlPreloadedResolver::SupportsType(SharedPtr<Uri>,TypeInfo) yöntemini kullanın. |

### ReturnValue

Gerçek kaynağa karşılık gelen bir Stream veya TextReader nesnesi.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlPreloadedResolver](../)
* Namespace [System::Xml::Resolvers](../../)
* Library [Aspose.Font for C++](../../../)
