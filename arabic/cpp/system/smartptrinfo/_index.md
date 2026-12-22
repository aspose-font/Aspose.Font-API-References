---
title: "فئة System::SmartPtrInfo"
linktitle: "SmartPtrInfo"
second_title: "Aspose.Font لـ C++"
description: "فئة System::SmartPtrInfo. فئة خدمة لاختبار وتعديل محتويات SmartPtr''s دون معرفة النوع النهائي. تُستخدم لجمع القمامة واكتشاف حلقات الإشارة، إلخ. فكر فيها كـ ''pointer to pointer''. لا يمكننا استخدام basetype الخاص بـ SmartPtr'' لأنه لا يملك أي؛ بدلاً من ذلك، نستخدم فئة ''info'' هذه في C++."
type: docs
weight: 6500
url: /ar/cpp/system/smartptrinfo/
---
## SmartPtrInfo class


فئة خدمة لاختبار وتعديل محتويات [SmartPtr](../smartptr/)'s دون معرفة النوع النهائي. تُستخدم لجمع القمامة واكتشاف حلقات الإشارة، إلخ. فكر فيها كـ 'pointer to pointer'. لا يمكننا استخدام basetype الخاص بـ [SmartPtr](../smartptr/)'s لأنه لا يملك أي؛ بدلاً من ذلك، نستخدم فئة 'info' هذه.

```cpp
class SmartPtrInfo
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [getInternalPtr](./getinternalptr/)() const | يحصل على الكائن الخام الذي يشير إليه المؤشر المرجعي. |
| [getObject](./getobject/)() const | يحصل على الكائن الذي يشير إليه المؤشر المرجعي. |
| [getOwned](./getowned/)() const | يحصل على المؤشر المملوك للكائن. |
| [operator bool](./operatorbool/)() const | يتحقق مما إذا كان كائن info يشير إلى مؤشر غير فارغ. |
| [operator!](./operator!/)() const | يتحقق مما إذا كان كائن info لا يشير إلى مؤشر غير فارغ. |
| [operator->](./operator-_/)() const | يسمح باستدعاء طرق [Object](../object/) التي يشير إليها المؤشر المرجعي. |
| [operator<](./operator_/)(const SmartPtrInfo\&) const | يقارن القيم الخاصة بالمؤشرات التي يشير إليها كائنان info باستخدام مقارنة أقل. |
| [SmartPtrInfo](./smartptrinfo/)() | ينشئ كائن [SmartPtrInfo](./) فارغ. |
| explicit [SmartPtrInfo](./smartptrinfo/)(const SmartPtr\<T\>\&) | ينشئ كائن [SmartPtrInfo](./) مع معلومات حول مؤشر ذكي محدد. |
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
