---
title: "الفئة System::Threading::SynchronizationContext"
linktitle: "SynchronizationContext"
second_title: "Aspose.Font لـ C++"
description: "الفئة System::Threading::SynchronizationContext. توفر الوظيفة الأساسية لنشر سياق المزامنة عبر عمليات المزامنة المختلفة في C++."
type: docs
weight: 1400
url: /ar/cpp/system.threading/synchronizationcontext/
---
## SynchronizationContext class


يوفر الوظيفة الأساسية لنشر سياق المزامنة عبر عمليات المزامنة المختلفة.

```cpp
class SynchronizationContext : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [get_Current](./get_current/)() | يحصل على سياق المزامنة للخيط الحالي. |
| virtual [Post](./post/)(SendOrPostCallback, SharedPtr\<Object\>) | ينفذ رد النداء بشكل غير متزامن. |
| virtual [Send](./send/)(SendOrPostCallback, SharedPtr\<Object\>) | تشغيل الاستدعاء المرتد بشكل متزامن. |
| static [SetSynchronizationContext](./setsynchronizationcontext/)(const SharedPtr\<SynchronizationContext\>\&) | يضبط سياق المزامنة للخيط الحالي. |
| [SynchronizationContext](./synchronizationcontext/)() | معلومات RTTI. |
## ملاحظات


تمكن هذه الفئة من انتشار سياق المزامنة بين الخيوط وتُستخدم لتوجيه الاستدعاءات المرتدة أو الاستدعاءات إلى الخيط أو سياق المزامنة المناسب.
تنفيذ تجريبي.

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
