---
title: "System::Collections::IEnumeratorImplValueType class"
linktitle: "IEnumeratorImplValueType"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::IEnumeratorImplValueType. المغلف الذي ينشئ تنفيذ IEnumerator غير عام فوق المكرر العام IEnumeratorImplRefType - مغلف لأنواع القيم في C++."
type: docs
weight: 900
url: /ar/cpp/system.collections/ienumeratorimplvaluetype/
---
## IEnumeratorImplValueType class


المغلف الذي ينشئ تنفيذ [IEnumerator](../ienumerator/) غير عام فوق المكرر العام [IEnumeratorImplRefType](../ienumeratorimplreftype/) - مغلف لأنواع القيم.

```cpp
template<typename T>class IEnumeratorImplValueType : public System::Collections::IEnumerator
```


| معامل | الوصف |
| --- | --- |
| T | نوع العنصر. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Current](./get_current/)() const override | يحصل على العنصر الحالي. |
| [IEnumeratorImplValueType](./ienumeratorimplvaluetype/)(System::SharedPtr\<System::Collections::Generic::IEnumerator\<T\>\>) | منشئ المغلف |
| [MoveNext](./movenext/)() override | ينقل المكرر إلى العنصر التالي. إذا لم يتم الإشارة إلى أي عنصر من قبل، يضبط الإشارة إلى أول عنصر متاح. إذا وصل إلى نهاية الحاوية، لا يفعل شيئًا. |

## انظر أيضًا

* Class [IEnumerator](../ienumerator/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
