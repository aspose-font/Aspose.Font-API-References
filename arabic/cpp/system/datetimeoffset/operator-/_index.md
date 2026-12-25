---
title: "طريقة System::DateTimeOffset::operator-"
linktitle: "operator-"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::DateTimeOffset::operator- . تُرجع كائنًا من فئة TimeSpan يمثل الفاصل الزمني بين قيم التاريخ والوقت التي يمثلها الكائن الحالي والكائن المحدد في C++."
type: docs
weight: 3500
url: /ar/cpp/system/datetimeoffset/operator-/
---
## DateTimeOffset::operator-(const DateTimeOffset\&) const method


تُرجع كائنًا من فئة [TimeSpan](../../timespan/) يمثل الفاصل الزمني بين قيم التاريخ والوقت التي يمثلها الكائن الحالي والكائن المحدد.

```cpp
TimeSpan System::DateTimeOffset::operator-(const DateTimeOffset &other) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| other | const DateTimeOffset\& | كائن من فئة [DateTime](../../datetime/) يحدد أحد طرفي الفاصل الزمني الذي سيُحسب |

### ReturnValue

كائن من فئة [TimeSpan](../../timespan/) يمثل الفاصل الزمني بين قيم التاريخ والوقت التي يمثلها الكائن الحالي و **other**.

## انظر أيضًا

* Class [TimeSpan](../../timespan/)
* Class [DateTimeOffset](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTimeOffset::operator-(TimeSpan) const method


تُرجع كائنًا جديدًا من فئة [DateTimeOffset](../) يمثل قيمة التاريخ والوقت الناتجة عن طرح الفاصل الزمني المحدد من القيمة التي يمثلها الكائن الحالي.

```cpp
DateTimeOffset System::DateTimeOffset::operator-(TimeSpan value) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| القيمة | TimeSpan | فاصل زمني للطرح |

### ReturnValue

كائن جديد من فئة [DateTimeOffset](../) يمثل قيمة التاريخ والوقت الناتجة عن طرح **value** من القيمة التي يمثلها الكائن الحالي.

## انظر أيضًا

* Class [TimeSpan](../../timespan/)
* Class [DateTimeOffset](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
