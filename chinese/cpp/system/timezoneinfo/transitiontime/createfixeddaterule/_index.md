---
title: "System::TimeZoneInfo::TransitionTime::CreateFixedDateRule 方法"
linktitle: "CreateFixedDateRule"
second_title: "Aspose.Font 适用于 C++"
description: "System::TimeZoneInfo::TransitionTime::CreateFixedDateRule 方法。构造一个 TransitionTime 类的实例，该实例表示固定日期规则（在特定月份的特定日期发生的时间变化），在 C++ 中。"
type: docs
weight: 1000
url: /zh/cpp/system/timezoneinfo/transitiontime/createfixeddaterule/
---
## TransitionTime::CreateFixedDateRule method


构造一个 [TransitionTime](../) 类的实例，该实例表示固定日期规则（在特定月份的特定日期发生的时间变化）。

```cpp
static TransitionTime System::TimeZoneInfo::TransitionTime::CreateFixedDateRule(DateTime time_of_day, int month, int day)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| time_of_day | DateTime | 时间更改发生的具体时间。 |
| 月份 | int | 时间更改发生的月份。 |
| 天 | int | 时间变化发生的月份中的日期。 |

### ReturnValue

一个表示所描述时间更改的 [TransitionTime](../) 类的实例。

## 另请参阅

* Class [DateTime](../../../datetime/)
* Class [TransitionTime](../)
* Class [TimeZoneInfo](../../)
* Namespace [System](../../../)
* Library [Aspose.Font for C++](../../../../)
