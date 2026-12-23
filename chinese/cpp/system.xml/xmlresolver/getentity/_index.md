---
title: "System::Xml::XmlResolver::GetEntity 方法"
linktitle: "GetEntity"
second_title: "Aspose.Font 适用于 C++"
description: "System::Xml::XmlResolver::GetEntity 方法。当在派生类中被重写时，将 URI 映射到包含实际资源的对象（C++）。"
type: docs
weight: 100
url: /zh/cpp/system.xml/xmlresolver/getentity/
---
## XmlResolver::GetEntity method


在派生类中重写时，将 URI 映射到包含实际资源的对象。

```cpp
virtual SharedPtr<Object> System::Xml::XmlResolver::GetEntity(SharedPtr<Uri> absoluteUri, String role, const TypeInfo &ofObjectToReturn)=0
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| absoluteUri | SharedPtr\<Uri\> | 从 [XmlResolver::ResolveUri(SharedPtr<Uri>, String)](../resolveuri/) 调用返回的 URI。 |
| role | 字符串 | 当前未使用。 |
| ofObjectToReturn | const TypeInfo\& | 要返回的对象类型。当前版本仅返回 Stream 对象。 |

### ReturnValue

流对象，或者如果指定的类型不是流，则返回 **nullptr**。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Uri](../../../system/uri/)
* Class [String](../../../system/string/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [XmlResolver](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
