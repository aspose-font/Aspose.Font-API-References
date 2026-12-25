---
title: "فئة System::Collections::ObjectModel::KeyedCollection"
linktitle: "KeyedCollection"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::ObjectModel::KeyedCollection. مجموعة مجردة من العناصر ذات المفاتيح المدمجة. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء تشغيلية و/أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل في C++."
type: docs
weight: 200
url: /ar/cpp/system.collections.objectmodel/keyedcollection/
---
## KeyedCollection class


مجموعة مجردة من العناصر ذات المفاتيح المدمجة. يجب إنشاء كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، لأن ذلك سيسبب أخطاء تشغيلية و/أو أخطاء تأكيد. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريرها إلى الدوال كمعامل.

```cpp
template<typename TKey,typename TItem>class KeyedCollection : public System::Collections::ObjectModel::Collection<TItem>
```


| معامل | الوصف |
| --- | --- |
| TKey | نوع المفتاح. |
| TItem | نوع القيمة. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(const TItem\&) override | أضف العنصر إلى نهاية الحاوية. |
| [Contains](./contains/)(TKey) | يتحقق مما إذا كان المفتاح موجوداً في الحاوية. |
| [get_Comparer](./get_comparer/)() | يحصل على المقارن. |
| [idx_get](./idx_get/)(TKey) | يحصل على العنصر عند الفهرس المحدد. |
| [Remove](./remove/)(TKey) | يزيل المفتاح من الحاوية. |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | يجعل معامل القالب المحدد يُعامل كمؤشر ضعيف بدلاً من مؤشر مشترك (إن كان ذلك مناسباً). |
## الحقول

| حقل | الوصف |
| --- | --- |
| [comparer](./comparer/) | المقارن للاستخدام. |
| static [defaultThreshold](./defaultthreshold/) | حد عتبة إنشاء قاموس البحث، الافتراضي. |
| [dict](./dict/) | القاموس المغلف. |
| [keyCount](./keycount/) | عدد المفاتيح التي تم إدخالها في المجموعة. |
| [threshold](./threshold/) | حد عتبة إنشاء قاموس البحث، المحلي. |

## انظر أيضًا

* Class [Collection](../collection/)
* Namespace [System::Collections::ObjectModel](../)
* Library [Aspose.Font for C++](../../)
