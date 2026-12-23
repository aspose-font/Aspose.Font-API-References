---
title: "System::Net::Http::Headers::NameValueHeaderValue::Find 方法"
linktitle: "Find"
second_title: "Aspose.Font 适用于 C++"
description: "System::Net::Http::Headers::NameValueHeaderValue::Find 方法. 在集合中通过指定的名称查找 NameValueHeaderValue 类实例（C++）。"
type: docs
weight: 800
url: /zh/cpp/system.net.http.headers/namevalueheadervalue/find/
---
## NameValueHeaderValue::Find method


在集合中按指定名称查找 NameValueHeaderValue 类实例。

```cpp
static System::SharedPtr<NameValueHeaderValue> System::Net::Http::Headers::NameValueHeaderValue::Find(System::SharedPtr<ObjectCollection<System::SharedPtr<NameValueHeaderValue>>> values, String name)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 值 | System::SharedPtr\<ObjectCollection\<System::SharedPtr\<NameValueHeaderValue\>\>\> | NameValueHeaderValue 类实例的集合。 |
| name | 字符串 | 要查找的名称。 |

### ReturnValue

找到时返回 NameValueHeaderValue 类实例，否则返回 nullptr。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ObjectCollection](../../objectcollection/)
* Class [String](../../../system/string/)
* Class [NameValueHeaderValue](../)
* Namespace [System::Net::Http::Headers](../../)
* Library [Aspose.Font for C++](../../../)
