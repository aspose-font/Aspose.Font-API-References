---
title: "System::Text::StringBuilder::CopyTo 方法"
linktitle: "CopyTo"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::StringBuilder::CopyTo 方法。将构建器的数据复制到 C++ 中现有的数组位置。"
type: docs
weight: 700
url: /zh/cpp/system.text/stringbuilder/copyto/
---
## StringBuilder::CopyTo method


将 builder 的数据复制到现有数组位置。

```cpp
void System::Text::StringBuilder::CopyTo(int sourceIndex, System::ArrayPtr<char_t> const &destination, int destinationIndex, int count)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| sourceIndex | int | [Index](../../../system/index/) 在构建器中开始复制的位置。 |
| destination | System::ArrayPtr\<char_t\> const\& | 目标数组。 |
| destinationIndex | int | [Index](../../../system/index/) 在目标数组中开始插入的位置。 |
| count | int | 要复制的字符数。 |

## 另请参阅

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
