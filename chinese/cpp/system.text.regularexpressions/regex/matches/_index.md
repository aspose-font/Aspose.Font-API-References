---
title: "System::Text::RegularExpressions::Regex::Matches 方法"
linktitle: "匹配"
second_title: "Aspose.Font 适用于 C++"
description: "System::Text::RegularExpressions::Regex::Matches 方法。通过在 C++ 中重复匹配，获取给定字符串中正则表达式的所有匹配项。"
type: docs
weight: 700
url: /zh/cpp/system.text.regularexpressions/regex/matches/
---
## Regex::Matches(const String\&, int) method


在给定字符串中反复匹配，获取正则表达式的所有匹配项。

```cpp
MatchCollectionPtr System::Text::RegularExpressions::Regex::Matches(const String &input, int startat=0)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 输入 | const String\& | 输入字符串。 |
| startat | int | [Index](../../../system/index/) 开始匹配的位置。 |

### ReturnValue

找到的所有匹配项的集合。

## 另请参阅

* Typedef [MatchCollectionPtr](../../matchcollectionptr/)
* Class [String](../../../system/string/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
## Regex::Matches(const String\&, const String\&, RegexOptions, TimeSpan, int, int) method


获取字符串和模式之间的所有匹配项。

```cpp
static MatchCollectionPtr System::Text::RegularExpressions::Regex::Matches(const String &input, const String &pattern, RegexOptions options=RegexOptions::None, TimeSpan matchTimeout=InfiniteMatchTimeout, int startat=0, int length=0)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 输入 | const String\& | 输入字符串。 |
| 模式 | const String\& | 正则表达式模式。 |
| options | RegexOptions | 匹配选项。 |
| matchTimeout | TimeSpan | 超时。 |
| startat | int | [Match](../../match/) 起始位置。 |
| 长度 | int | 要查看的字符数 (0 表示无限制)。 |

### ReturnValue

通过重复匹配找到的所有匹配项。

## 另请参阅

* Typedef [MatchCollectionPtr](../../matchcollectionptr/)
* Class [String](../../../system/string/)
* Enum [RegexOptions](../../regexoptions/)
* Class [TimeSpan](../../../system/timespan/)
* Class [Regex](../)
* Namespace [System::Text::RegularExpressions](../../)
* Library [Aspose.Font for C++](../../../)
