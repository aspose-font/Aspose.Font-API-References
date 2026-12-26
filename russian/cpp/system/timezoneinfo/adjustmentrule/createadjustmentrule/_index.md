---
title: "Метод System::TimeZoneInfo::AdjustmentRule::CreateAdjustmentRule"
linktitle: "CreateAdjustmentRule"
second_title: "Aspose.Font для C++"
description: "Метод System::TimeZoneInfo::AdjustmentRule::CreateAdjustmentRule. Создает экземпляр класса AdjustmentRule, который представляет правило корректировки времени, описанное заданными параметрами, в C++."
type: docs
weight: 1000
url: /ru/cpp/system/timezoneinfo/adjustmentrule/createadjustmentrule/
---
## AdjustmentRule::CreateAdjustmentRule(DateTime, DateTime, TimeSpan, const TransitionTime\&, const TransitionTime\&) method


Создает экземпляр класса [AdjustmentRule](../), который представляет правило корректировки времени, описанное заданными параметрами.

```cpp
static AdjustmentRulePtr System::TimeZoneInfo::AdjustmentRule::CreateAdjustmentRule(DateTime date_start, DateTime date_end, TimeSpan daylight_delta, const TransitionTime &daylight_transition_start, const TransitionTime &daylight_transition_end)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| date_start | DateTime | Дата и время, когда правило корректировки вступает в силу. |
| date_end | DateTime | Дата и время, когда правило корректировки перестаёт действовать. |
| daylight_delta | TimeSpan | Время, необходимое для формирования перехода на летнее время в часовом поясе. |
| daylight_transition_start | const TransitionTime\& | Информация о переходе от летнего времени к стандартному времени. |
| daylight_transition_end | const TransitionTime\& | Информация о переходе от стандартного времени к летнему времени. |

### ReturnValue

Экземпляр класса [AdjustmentRule](../), представляющего описанное правило корректировки часового пояса.

## См. также

* Typedef [AdjustmentRulePtr](../../adjustmentruleptr/)
* Class [DateTime](../../../datetime/)
* Class [TimeSpan](../../../timespan/)
* Class [TransitionTime](../../transitiontime/)
* Class [AdjustmentRule](../)
* Class [TimeZoneInfo](../../)
* Namespace [System](../../../)
* Library [Aspose.Font for C++](../../../../)
## AdjustmentRule::CreateAdjustmentRule(DateTime, DateTime, TimeSpan, const TransitionTime\&, const TransitionTime\&, TimeSpan, bool) method


Создает экземпляр класса [AdjustmentRule](../), который представляет правило корректировки времени, описанное заданными параметрами.

```cpp
static AdjustmentRulePtr System::TimeZoneInfo::AdjustmentRule::CreateAdjustmentRule(DateTime date_start, DateTime date_end, TimeSpan daylight_delta, const TransitionTime &daylight_transition_start, const TransitionTime &daylight_transition_end, TimeSpan base_utc_offset_delta, bool no_daylight_transitions)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| date_start | DateTime | Дата и время, когда правило корректировки вступает в силу. |
| date_end | DateTime | Дата и время, когда правило корректировки перестаёт действовать. |
| daylight_delta | TimeSpan | Время, необходимое для формирования перехода на летнее время в часовом поясе. |
| daylight_transition_start | const TransitionTime\& | Информация о переходе от летнего времени к стандартному времени. |
| daylight_transition_end | const TransitionTime\& | Информация о переходе от стандартного времени к летнему времени. |
| base_utc_offset_delta | TimeSpan | Разница от стандартного смещения UTC. |
| no_daylight_transitions | bool | Указывает, предполагает ли правило корректировки переход на летнее время. |

### ReturnValue

Экземпляр класса [AdjustmentRule](../), представляющего описанное правило корректировки часового пояса.

## См. также

* Typedef [AdjustmentRulePtr](../../adjustmentruleptr/)
* Class [DateTime](../../../datetime/)
* Class [TimeSpan](../../../timespan/)
* Class [TransitionTime](../../transitiontime/)
* Class [AdjustmentRule](../)
* Class [TimeZoneInfo](../../)
* Namespace [System](../../../)
* Library [Aspose.Font for C++](../../../../)
