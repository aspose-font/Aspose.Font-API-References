---
title: "Aspose::Font::CffDataProviders::CffUpdateStringIndexStrategy 枚举"
linktitle: "CffUpdateStringIndexStrategy"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::CffDataProviders::CffUpdateStringIndexStrategy 枚举。指定如何向 CFF String INDEX 存储添加字符串。当我们尝试向 CFF String INDEX 添加某个字符串时，可能出现该字符串已经存在于 String INDEX 中的情况。使用选项 SearchForDuplicates 可以强制在 String INDEX 中搜索，以检测该字符串是否已经存在。此方法可节省 String INDEX 结构的空间，但会增加在 C++ 中添加字符串的时间。"
type: docs
weight: 1000
url: /zh/cpp/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enum


指定如何向 CFF String INDEX 存储添加字符串。当我们尝试将某个字符串添加到 CFF String INDEX 时，可能出现该字符串已在 String INDEX 中存在的情况。使用选项 [SearchForDuplicates](../) 可以强制在 String INDEX 中搜索，以检测该字符串是否已经存在。此方法可以节省 String INDEX 结构的空间，但会增加添加字符串的时间。

```cpp
enum class CffUpdateStringIndexStrategy
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| SearchForDuplicates | 0 | 指定应在 String INDEX 结构中执行搜索，以避免添加重复的字符串。 |
| AddStringAsIs | 1 | 指定在添加字符串时不进行重复检查。此方法更快，但可能导致 String INDEX 的内存使用效率低下。 |

## 另请参阅

* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
