---
title: "System::Web::Services::Protocols::SoapMessage::FindHeader 方法"
linktitle: "FindHeader"
second_title: "Aspose.Font 适用于 C++"
description: "System::Web::Services::Protocols::SoapMessage::FindHeader 方法。根据指定的头部类型在 C++ 中查找头部映射。"
type: docs
weight: 300
url: /zh/cpp/system.web.services.protocols/soapmessage/findheader/
---
## SoapMessage::FindHeader method


通过指定的头类型查找头映射。

```cpp
System::SharedPtr<SoapHeaderMapping> System::Web::Services::Protocols::SoapMessage::FindHeader(System::ArrayPtr<System::SharedPtr<SoapHeaderMapping>> headersInfo, const TypeInfo &headerType)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| headersInfo | System::ArrayPtr\<System::SharedPtr\<SoapHeaderMapping\>\> | 头部映射的集合。 |
| headerType | const TypeInfo\& | 要查找的头部类型。 |

### ReturnValue

头部映射。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [SoapMessage](../)
* Namespace [System::Web::Services::Protocols](../../)
* Library [Aspose.Font for C++](../../../)
