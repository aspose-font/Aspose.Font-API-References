---
title: "منشئ System::DateTime::DateTime"
linktitle: "DateTime"
second_title: "Aspose.Font لـ C++"
description: "منشئ System::DateTime::DateTime. يُنشئ نسخة تمثل أصغر قيمة ممكنة للتاريخ والوقت مساوية لـ MinValue في C++."
type: docs
weight: 100
url: /ar/cpp/system/datetime/datetime/
---
## DateTime::DateTime() constructor


ينشئ نسخة تمثّل أصغر قيمة تاريخ ووقت ممكنة تساوي MinValue.

```cpp
System::DateTime::DateTime()
```

## انظر أيضًا

* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(const DateTime\&) constructor


ينشئ نسخة من كائن.

```cpp
System::DateTime::DateTime(const DateTime &dt)=default
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| dt | const DateTime\& | نسخة من فئة [DateTime](../) لنسخ قيمة التاريخ والوقت الممثلة منها |

## انظر أيضًا

* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int) constructor


ينشئ نسخة تمثّل قيمة تاريخ ووقت محددة كسنة وشهر ويوم معينين.

```cpp
System::DateTime::DateTime(int year, int month, int day)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| السنة | int | السنة التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الشهر | int | الشهر من **year** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| اليوم | int | اليوم من **month** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |

## انظر أيضًا

* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, const SharedPtr\<Globalization::Calendar\>\&) constructor


ينشئ نسخة تمثّل قيمة تاريخ ووقت محددة كسنة وشهر ويوم معينين في التقويم المحدد.

```cpp
System::DateTime::DateTime(int year, int month, int day, const SharedPtr<Globalization::Calendar> &calendar)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| السنة | int | السنة التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الشهر | int | الشهر من **year** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| اليوم | int | اليوم من **month** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| التقويم | const SharedPtr\<Globalization::Calendar\>\& | التقويم المستخدم لتفسير **year**، **month** و **day** المحددة. |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Calendar](../../../system.globalization/calendar/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int) constructor


ينشئ نسخة تمثّل قيمة تاريخ ووقت محددة كسنة وشهر ويوم وساعة ودقيقة وثانية.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| السنة | int | السنة التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الشهر | int | الشهر من **year** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| اليوم | int | اليوم من **month** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| الساعة | int | الساعة من **day** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الدقيقة | int | الدقيقة من **hour** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الثانية | int | الثانية من **minute** لتتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |

## انظر أيضًا

* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int, const SharedPtr\<Globalization::Calendar\>\&) constructor


ينشئ نسخة تمثّل قيمة تاريخ ووقت محددة كسنة وشهر ويوم وساعة ودقيقة وثانية في التقويم المحدد.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second, const SharedPtr<Globalization::Calendar> &calendar)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| السنة | int | السنة التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الشهر | int | الشهر من **year** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| اليوم | int | اليوم من **month** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| الساعة | int | الساعة من **day** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الدقيقة | int | الدقيقة من **hour** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الثانية | int | الثانية من **minute** لتتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| التقويم | const SharedPtr\<Globalization::Calendar\>\& | التقويم المستخدم لتفسير **year**، **month** و **day** المحددة. |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Calendar](../../../system.globalization/calendar/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int, DateTimeKind) constructor


ينشئ نسخة تمثّل قيمة تاريخ ووقت محددة كسنة وشهر ويوم وساعة ودقيقة وثانية.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second, DateTimeKind kind)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| السنة | int | السنة التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الشهر | int | الشهر من **year** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| اليوم | int | اليوم من **month** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| الساعة | int | الساعة من **day** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الدقيقة | int | الدقيقة من **hour** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الثانية | int | الثانية من **minute** لتتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| النوع | DateTimeKind | القيمة التي تشير إلى ما إذا كانت معلمات التاريخ والوقت المقدمة تحدد وقتًا محليًا أو وقت UTC أو لا شيء. |

## انظر أيضًا

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int, int, const SharedPtr\<Globalization::Calendar\>\&, DateTimeKind) constructor


ينشئ مثيلاً يمثل قيمة تاريخ ووقت محددة كسنة وشهر ويوم وساعة ودقيقة وثانية وملي ثانية في التقويم المحدد.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond, const SharedPtr<Globalization::Calendar> &calendar, DateTimeKind kind=DateTimeKind::Unspecified)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| السنة | int | السنة التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الشهر | int | الشهر من **year** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| اليوم | int | اليوم من **month** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| الساعة | int | الساعة من **day** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الدقيقة | int | الدقيقة من **hour** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الثانية | int | الثانية من **minute** لتتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الميلي ثانية | int | الميلي ثانية من **second** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| النوع | const SharedPtr\<Globalization::Calendar\>\& | القيمة التي تشير إلى ما إذا كانت معلمات التاريخ والوقت المقدمة تحدد وقتًا محليًا أو وقت UTC أو لا شيء. |
| التقويم | DateTimeKind | التقويم المستخدم لتفسير **year**، **month** و **day** المحددة. |

## انظر أيضًا

* Typedef [SharedPtr](../../sharedptr/)
* Class [Calendar](../../../system.globalization/calendar/)
* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int, int, int, int, int, int, int, DateTimeKind) constructor


ينشئ مثيلاً يمثل قيمة تاريخ ووقت محددة كسنة وشهر ويوم وساعة ودقيقة وثانية وملي ثانية.

```cpp
System::DateTime::DateTime(int year, int month, int day, int hour, int minute, int second, int millisecond, DateTimeKind kind=DateTimeKind::Unspecified)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| السنة | int | السنة التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الشهر | int | الشهر من **year** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| اليوم | int | اليوم من **month** الذي سيتم تمثيله بواسطة الكائن الذي يتم إنشاؤه. |
| الساعة | int | الساعة من **day** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الدقيقة | int | الدقيقة من **hour** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الثانية | int | الثانية من **minute** لتتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| الميلي ثانية | int | الميلي ثانية من **second** التي سيتم تمثيلها بواسطة الكائن الذي يتم إنشاؤه. |
| النوع | DateTimeKind | القيمة التي تشير إلى ما إذا كانت معلمات التاريخ والوقت المقدمة تحدد وقتًا محليًا أو وقت UTC أو لا شيء. |

## انظر أيضًا

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int64_t, DateTimeKind, bool) constructor


أنشئ مثيلاً يمثل قيمة تاريخ ووقت محددة كعدد من النبضات. للاستخدام الداخلي.

```cpp
System::DateTime::DateTime(int64_t ticks, DateTimeKind kind, bool is_ambiguous_local_dst)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| ticks | int64_t | عدد فواصل 100 نانوثانية التي مرت منذ 1 يناير 0001 00:00:00.000 في التقويم الجورجي. |
| النوع | DateTimeKind | القيمة التي تشير إلى ما إذا كان معامل **ticks** يحدد وقتًا محليًا أو وقت UTC أو لا شيء. |
| is_ambiguous_local_dst | bool | صحيح إذا كان التاريخ والوقت المحددان غامضين ويمكن ربطهما بالعديد من أوقات UTC. |

## انظر أيضًا

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## DateTime::DateTime(int64_t, DateTimeKind) constructor


أنشئ مثيلاً يمثل قيمة تاريخ ووقت محددة كعدد من النبضات.

```cpp
System::DateTime::DateTime(int64_t ticks, DateTimeKind kind=DateTimeKind::Unspecified)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| ticks | int64_t | عدد فواصل 100 نانوثانية التي مرت منذ 1 يناير 0001 00:00:00.000 في التقويم الجورجي. |
| النوع | DateTimeKind | القيمة التي تشير إلى ما إذا كان معامل **ticks** يحدد وقتًا محليًا أو وقت UTC أو لا شيء. |

## انظر أيضًا

* Enum [DateTimeKind](../../datetimekind/)
* Class [DateTime](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
