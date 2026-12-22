---
title: "فئة System::Collections::IEnumeratorImplRefType"
linktitle: "IEnumeratorImplRefType"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Collections::IEnumeratorImplRefType. غلاف (Wrapper) يُنشئ تنفيذ IEnumerator غير العام فوق المكرّر العام IEnumeratorImplRefType - غلاف لأنواع المراجع في C++."
type: docs
weight: 800
url: /ar/cpp/system.collections/ienumeratorimplreftype/
---
## IEnumeratorImplRefType class


غلاف يُنشئ تنفيذ [IEnumerator](../ienumerator/) غير عام فوق المكرّر العام [IEnumeratorImplRefType](./) - غلاف لأنواع المراجع.

```cpp
template<typename T>class IEnumeratorImplRefType : public System::Collections::IEnumerator
```


| معامل | الوصف |
| --- | --- |
| T | نوع العنصر. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Current](./get_current/)() const override | يحصل على العنصر الحالي. |
| [IEnumeratorImplRefType](./ienumeratorimplreftype/)(System::SharedPtr\<System::Collections::Generic::IEnumerator\<System::SharedPtr\<T\>\>\>) | منشئ المغلف |
| [MoveNext](./movenext/)() override | ينقل المكرر إلى العنصر التالي. إذا لم يتم الإشارة إلى أي عنصر من قبل، يضبط الإشارة إلى أول عنصر متاح. إذا وصل إلى نهاية الحاوية، لا يفعل شيئًا. |

## انظر أيضًا

* Class [IEnumerator](../ienumerator/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
