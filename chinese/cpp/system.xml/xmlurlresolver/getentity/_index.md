---
title: "System::Xml::XmlUrlResolver::GetEntity 方法"
linktitle: "GetEntity"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::XmlUrlResolver::GetEntity 方法。将 URI 映射到包含实际资源的对象，在 C++ 中。"
type: docs
weight: 200
url: /zh/cpp/system.xml/xmlurlresolver/getentity/
---
## XmlUrlResolver::GetEntity method


将 URI 映射到包含实际资源的对象。

```cpp
SharedPtr<Object> System::Xml::XmlUrlResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | 从 [XmlResolver::ResolveUri(SharedPtr<Uri>, String)](../../xmlresolver/resolveuri/) 调用返回的 URI。 |
| role | 字符串 | 当前未使用。 |
| ofObjectToReturn | const TypeInfo\& | 返回对象的类型。当前实现仅返回 Stream 对象。 |

### ReturnValue

流对象，或者如果指定的类型不是流，则返回 **nullptr**。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlUrlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
