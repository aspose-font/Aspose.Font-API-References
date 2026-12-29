---
title: "فئة System::Threading::CountdownEvent"
linktitle: "CountdownEvent"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Threading::CountdownEvent. تحجب المنتظرين حتى يصل عدّها إلى الصفر. يجب إنشاء كائنات هذه الفئة باستخدام System::MakeObject() في C++ فقط."
type: docs
weight: 600
url: /ar/cpp/system.threading/countdownevent/
---
## CountdownEvent class


تحجب المنتظرين حتى يصل عدّها إلى الصفر. يجب إنشاء كائنات هذه الفئة باستخدام [System::MakeObject()](../../system/makeobject/).

```cpp
class CountdownEvent : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AddCount](./addcount/)() | يزيد العد؛ غير مسموح به عندما يكون العد صفرًا. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | العدد الحالي. |
| [get_InitialCount](./get_initialcount/)() const | العدد الأولي المقدم عند الإنشاء. |
| [get_IsSet](./get_isset/)() const | صحيح إذا كان العد صفرًا. |
| [Reset](./reset/)() | يعيد تعيين العد إلى initialCount. غير مسموح به بينما يوجد منتظرون. |
| [Signal](./signal/)() | يقلل العد؛ يضبط الحدث الداخلي عندما يصل إلى 0. يرمي System::InvalidOperationException إذا كان بالفعل صفرًا. |
| [SignalAndCheck](./signalandcheck/)() | يشير، وإذا أصبح العد صفرًا، يُعيد صحيح. |
| [Wait](./wait/)(int) | يحجب حتى يصل العد إلى الصفر أو تنتهي المهلة. |
| [Wait](./wait/)() | يحجب إلى ما لا نهاية حتى يصل العد إلى الصفر. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
