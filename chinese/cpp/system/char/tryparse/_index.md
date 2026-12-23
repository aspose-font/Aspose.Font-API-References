---
title: "System::Char::TryParse 方法"
linktitle: "TryParse"
second_title: "Aspose.Font 适用于 C++"
description: "System::Char::TryParse 方法。尝试将仅包含单个字符的字符串转换为 UTF-16 字符。仅当输入字符串非空且长度恰好为一个字符时，函数才会成功。"
type: docs
weight: 2600
url: /zh/cpp/system/char/tryparse/
---
## Char::TryParse method


尝试将仅包含单个字符的字符串转换为 UTF-16 字符。仅当输入字符串非空且长度恰好为一个字符时，函数才会成功。

```cpp
static bool System::Char::TryParse(const System::String &s, char_t &result)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| s | const System::String\& | [String](../../string/) 要转换的 |
| result | char_t\& | 如果转换成功，包含转换结果的输出变量 |

### ReturnValue

如果转换成功则为 True，否则为 False

## 另请参阅

* Class [String](../../string/)
* Class [Char](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
