---
title: "System::Xml::XmlUrlResolver::GetEntity yöntemi"
linktitle: "GetEntity"
second_title: "Aspose.Font C++ için"
description: "System::Xml::XmlUrlResolver::GetEntity yöntemi. Bir URI'yi gerçek kaynağı içeren bir nesneye eşler C++'ta."
type: docs
weight: 200
url: /tr/cpp/system.xml/xmlurlresolver/getentity/
---
## XmlUrlResolver::GetEntity method


Bir URI'yi gerçek kaynağı içeren bir nesneye eşler.

```cpp
SharedPtr<Object> System::Xml::XmlUrlResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | Çağrıdan döndürülen URI: [XmlResolver::ResolveUri(SharedPtr<Uri>, String)](../../xmlresolver/resolveuri/). |
| rol | Dize | Şu anda kullanılmıyor. |
| ofObjectToReturn | const TypeInfo\& | Dönen nesnenin türü. Mevcut uygulama yalnızca Stream nesnelerini döndürür. |

### ReturnValue

Bir akış nesnesi veya **nullptr**, akış dışı bir tür belirtilmişse.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlUrlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
