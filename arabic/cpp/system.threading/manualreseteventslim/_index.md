---
title: "System::Threading::ManualResetEventSlim class"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font لـ C++"
description: "System::Threading::ManualResetEventSlim class. حدث يدوي خفيف الوزن يدور لفترة قصيرة قبل الرجوع إلى الانتظار في النواة. يجب إنشاء كائنات هذه الفئة فقط باستخدام System::MakeObject(). لا تقم بإنشاء نسخ على المكدس أو عبر المشغل new في C++."
type: docs
weight: 1000
url: /ar/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


حدث يدوي خفيف الوزن يدور لفترة قصيرة قبل الرجوع إلى الانتظار في النواة. يجب إنشاء كائنات هذه الفئة فقط باستخدام [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخ على المكدس أو عبر المشغل new.

```cpp
class ManualResetEventSlim : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_IsSet](./get_isset/)() const | صحيح إذا كان مُشارًا حاليًا. |
| [get_SpinCount](./get_spincount/)() const | عدد الدورات المستخدمة قبل الرجوع إلى الانتظار في النواة. |
| [ManualResetEventSlim](./manualreseteventslim/)() | المنشئ الافتراضي: غير مُشار في البداية، وعدد دورات افتراضي. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | يعيد الحالة إلى غير مُشار. |
| [Set](./set/)() | يضبط الحالة إلى مُشار ويُطلق جميع المنتظرين. |
| [Wait](./wait/)(int) | يحجب حتى يصبح مُشارًا أو ينتهي مهلة الانتظار. |
| [Wait](./wait/)() | يحجب إلى ما لا نهاية حتى يصبح مُشارًا. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
