---
title: "النطاق System::Collections"
linktitle: "System::Collections"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام النطاق System::Collections في C++."
type: docs
weight: 3000
url: /ar/cpp/system.collections/
---



## الفئات

| الفئة | الوصف |
| --- | --- |
| [BitArray](./bitarray/) | [Array](../system/array/) من البتات التي يمكن الوصول إليها عبر الفهرس. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [BitArrayPtr](./bitarrayptr/) | مؤشر إلى [BitArray](./bitarray/). هذا النوع هو مؤشر لإدارة حذف الكائنات الأخرى. يجب تخصيصه على المكدس وتمريره إلى الدوال إما بالقيمة أو بالمرجع الثابت. |
| [CollectionBase](./collectionbase/) | يوفر فئة أساسية مجردة لمجموعة ذات نوعية قوية. |
| [ICollection](./icollection/) | يعرف واجهة مجموعة غير عامة. |
| [IComparer](./icomparer/) | واجهة تقارن كائنين من حيث الأكبر-المساوي-الأصغر. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام عامل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة داخل مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [IEnumerable](./ienumerable/) | [IEnumerable](./ienumerable/) هي الواجهة الأساسية لجميع المجموعات غير العامة التي يمكن تعدادها. |
| [IEnumerator](./ienumerator/) | واجهة للعداد التي يمكن استخدامها للتنقل عبر بعض العناصر. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../system/makeobject/). لا تقم أبداً بإنشاء مثال من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال التأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل. |
| [IEnumeratorImplRefType](./ienumeratorimplreftype/) | غلاف يُنشئ تنفيذًا غير عام لـ [IEnumerator](./ienumerator/) فوق المكرّر العام [IEnumeratorImplRefType](./ienumeratorimplreftype/) - غلاف لأنواع المرجع. |
| [IEnumeratorImplValueType](./ienumeratorimplvaluetype/) | غلاف يُنشئ تنفيذًا غير عام لـ [IEnumerator](./ienumerator/) فوق المكرّر العام [IEnumeratorImplRefType](./ienumeratorimplreftype/) - غلاف لأنواع القيمة. |
| [IEqualityComparer](./iequalitycomparer/) |  |
| [IList](./ilist/) | [IList](./ilist/) تمثل مجموعة غير عامة من الكائنات يمكن الوصول إليها فرديًا عبر الفهرس. |
| [IListImplRefType](./ilistimplreftype/) | نموذج تجريبي يُنفّذ واجهة [System::Collections::IList](./ilist/) على كائن [System::Collections::Generic::List](../system.collections.generic/list/) تنفيذ لأنواع المرجع. |
| [IListImplValueType](./ilistimplvaluetype/) | نموذج تجريبي يُنفّذ واجهة [System::Collections::IList](./ilist/) على كائن [System::Collections::Generic::List](../system.collections.generic/list/) تنفيذ لأنواع القيمة. |
| [IListWrapper](./ilistwrapper/) | واجهة لدعم التحويل من مجموعة عامة إلى مجموعة غير عامة. |
| [Invalidatable](./invalidatable/) | فئة تجعل من الممكن تتبع حالة الكائنات التابعة لها عبر كائنات [InvalidatableTracker](./invalidatabletracker/). |
| [InvalidatableTracker](./invalidatabletracker/) | فئة تُنفّذ متتبعات كائنات [Invalidatable](./invalidatable/). |
