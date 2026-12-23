---
title: "System::IO::FileStream::WriteAsync method"
linktitle: "WriteAsync"
second_title: "Aspose.Font 适用于 C++"
description: "System::IO::FileStream::WriteAsync 方法。以异步方式将字节序列写入当前流，并根据写入的字节数前移该流中的当前位置，同时在 C++ 中监视取消请求。"
type: docs
weight: 2000
url: /zh/cpp/system.io/filestream/writeasync/
---
## FileStream::WriteAsync method


异步将一系列字节写入当前流，并根据写入的字节数前进该流中的当前位置，同时监视取消请求。

```cpp
TaskPtr System::IO::FileStream::WriteAsync(const ArrayPtr<uint8_t> &buffer, int32_t offset, int32_t count, const Threading::CancellationToken &cancellationToken) override
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| buffer | const ArrayPtr\<uint8_t\>\& | 包含要写入的字节的数组。 |
| offset | int32_t | 在 **buffer** 中子范围写入开始位置的 0 基索引。 |
| count | int32_t | 要写入的子范围中的元素数量。 |
| cancellationToken | const Threading::CancellationToken\\& | 用于监视取消请求的令牌。 |

### ReturnValue

表示异步写入操作的任务。

## 另请参阅

* Typedef [TaskPtr](../../../system/taskptr/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [CancellationToken](../../../system.threading/cancellationtoken/)
* Class [FileStream](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
