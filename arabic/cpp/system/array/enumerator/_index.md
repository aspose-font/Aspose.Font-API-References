---
title: "System::Array::Enumerator class"
linktitle: "Enumerator"
second_title: "Aspose.Font لـ C++"
description: "System::Array::Enumerator class. يُنفّذ واجهة IEnumerator التي تمكّن من تعداد عناصر كائن Array. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. دائمًا غلف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 7000
url: /ar/cpp/system/array/enumerator/
---
## Enumerator class


يُنفّذ واجهة IEnumerator التي تمكّن من تعداد عناصر كائن [Array](../). يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. دائمًا غلف هذه الفئة في مؤشر [System::SmartPtr](../../smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class Enumerator : public virtual System::Object,
                   public System::Collections::Generic::IEnumerator<T>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Enumerator](./enumerator/)(const SharedPtr\<Array\<T\>\>\&) | ينشئ كائنًا جديدًا من نوع [Enumerator](./) يمثل المصفوفة المحددة. |
| [get_Current](./get_current/)() const override | يعيد نسخة من العنصر الحالي. |
| [MoveNext](./movenext/)() override | يتحقق مما إذا كان فهرس العنصر الحالي لا يشير إلى العنصر الأخير في المصفوفة ويتقدم إذا لم يكن كذلك. |
| [Reset](./reset/)() override | يعيد ضبط فهرس العنصر الحالي. |
| virtual [~Enumerator](./~enumerator/)() | المدمر. |
## انظر أيضًا

* Class [Object](../../object/)
* Class [IEnumerator](../../../system.collections.generic/ienumerator/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
