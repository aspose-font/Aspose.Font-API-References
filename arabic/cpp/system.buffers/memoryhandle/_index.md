---
title: "System::Buffers::MemoryHandle class"
linktitle: "MemoryHandle"
second_title: "Aspose.Font لـ C++"
description: "System::Buffers::MemoryHandle class. يمثل مقبضًا لكتلة من الذاكرة في C++."
type: docs
weight: 500
url: /ar/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


يمثل مقبضًا لكتلة من الذاكرة.

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | يطلق الموارد التي يحتفظ بها مقبض الذاكرة. |
| [get_Pointer](./get_pointer/)() const | يحصل على مؤشر الذاكرة الخام المرتبط بهذا المقبض. |
| [MemoryHandle](./memoryhandle/)(void *) | يُهيئ نسخة جديدة من النوع [MemoryHandle](./). |
## ملاحظات


هذا النوع القيمي يلفّ مؤشر ذاكرة خام ويوفر تجريدًا لمقبض يمكن التخلص منه. يُستخدم لتمثيل ملكية منطقة ذاكرة في واجهات برمجة التطبيقات المتعلقة بالذاكرة المؤقتة. إدارة الذاكرة الفعلية (التخصيص وإلغاء التخصيص) لا تُجرى بواسطة هذا النوع. جميع الكائنات غير قابلة للنقل في C++، لذا فهو ببساطة يحتفظ بمؤشر إلى كتلة الذاكرة.
## انظر أيضًا

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
