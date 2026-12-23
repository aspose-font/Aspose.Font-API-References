---
title: "System::Threading::CancellationTokenSource::CreateLinkedTokenSource 方法"
linktitle: "CreateLinkedTokenSource"
second_title: "Aspose.Font 适用于 C++"
description: "System::Threading::CancellationTokenSource::CreateLinkedTokenSource 方法。创建一个关联的令牌源，当任意提供的令牌被取消时在 C++ 中取消。"
type: docs
weight: 600
url: /zh/cpp/system.threading/cancellationtokensource/createlinkedtokensource/
---
## CancellationTokenSource::CreateLinkedTokenSource method


创建一个链接的令牌源，当任何提供的令牌被取消时，它也会取消。

```cpp
static SharedPtr<CancellationTokenSource> System::Threading::CancellationTokenSource::CreateLinkedTokenSource(const CancellationToken &token1, const CancellationToken &token2)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| token1 | const CancellationToken\& | 第一个要监视的取消令牌。 |
| token2 | const CancellationToken\& | 第二个要监视的取消令牌。 |

### ReturnValue

新的令牌源，当任一输入令牌取消时将被取消。
## 备注



如果任一输入令牌已被取消，返回的源将立即取消。

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [CancellationTokenSource](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
