---
title: "فئة System::Diagnostics::TraceListenerCollection"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Diagnostics::TraceListenerCollection. توفر قائمة من كائنات TraceListener. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 900
url: /ar/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


توفر قائمة من كائنات [TraceListener](../tracelistener/). يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيؤدي إلى أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | يضيف المستمع إلى نهاية القائمة. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | يضيف مصفوفة من المستمعين إلى نهاية القائمة. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | يضيف محتويات مجموعة مستمعين أخرى إلى نهاية القائمة. |
| [AddRange](./addrange/)(IEnumerablePtr) | بيانات RTTI. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | يضبط المستمع في الموضع المحدد. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | يدرج المستمع في الموضع المحدد. |
| [TraceListenerCollection](./tracelistenercollection/)() | ينشئ مجموعة فارغة. |
## انظر أيضًا

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
