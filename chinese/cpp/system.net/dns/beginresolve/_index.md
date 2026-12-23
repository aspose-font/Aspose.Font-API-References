---
title: "System::Net::Dns::BeginResolve 方法"
linktitle: "BeginResolve"
second_title: "Aspose.Font 适用于 C++"
description: "System::Net::Dns::BeginResolve 方法。启动一个异步操作，以使用指定的主机名创建新的 IPHostEntry 类实例（在 C++ 中）。"
type: docs
weight: 400
url: /zh/cpp/system.net/dns/beginresolve/
---
## Dns::BeginResolve method


发起异步操作，以使用指定的主机名创建新的 IPHostEntry-class 实例。

```cpp
static System::SharedPtr<IAsyncResult> System::Net::Dns::BeginResolve(String hostName, AsyncCallback requestCallback, System::SharedPtr<Object> stateObject)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| hostName | String | 用于创建 [IPHostEntry](../../iphostentry/) 类新实例的主机名。 |
| requestCallback | AsyncCallback | 操作完成时调用的回调函数。 |
| stateObject | System::SharedPtr\<Object\> | 用户提供的数据，用于唯一标识每个异步操作。 |

### ReturnValue

一个表示已启动的异步操作的 [IAsyncResult](../../../system/iasyncresult/) 对象。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Class [String](../../../system/string/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [Dns](../)
* Namespace [System::Net](../../)
* Library [Aspose.Font for C++](../../../)
