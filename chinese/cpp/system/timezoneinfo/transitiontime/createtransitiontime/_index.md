---
title: "System::TimeZoneInfo::TransitionTime::CreateTransitionTime 方法"
linktitle: "CreateTransitionTime"
second_title: "Aspose.Font 适用于 C++"
description: "System::TimeZoneInfo::TransitionTime::CreateTransitionTime 方法。构造一个 TransitionTime 类的实例，该实例表示使用指定参数描述的时间变化（在 C++ 中）。"
type: docs
weight: 1200
url: /zh/cpp/system/timezoneinfo/transitiontime/createtransitiontime/
---
## TransitionTime::CreateTransitionTime method


构造一个 [TransitionTime](../) 类的实例，该实例表示使用指定参数描述的时间变化。

```cpp
static TransitionTime System::TimeZoneInfo::TransitionTime::CreateTransitionTime(DateTime time_of_day, int month, int week, int day, DayOfWeek day_of_week, bool is_fixed_date_rule)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| time_of_day | DateTime | 时间更改发生的具体时间。 |
| 月份 | int | 时间更改发生的月份。 |
| 周 | int | 时间更改发生的月份中的第几周。 |
| 天 | int | 时间变化发生的日期。 |
| day_of_week | DayOfWeek | 时间更改发生的星期几。 |
| is_fixed_date_rule | bool | 指示时间变化是发生在固定日期时间还是浮动日期时间的值。 |

### ReturnValue

一个表示所描述时间更改的 [TransitionTime](../) 类的实例。

## 另请参阅

* Class [DateTime](../../../datetime/)
* Enum [DayOfWeek](../../../dayofweek/)
* Class [TransitionTime](../)
* Class [TimeZoneInfo](../../)
* Namespace [System](../../../)
* Library [Aspose.Font for C++](../../../../)
