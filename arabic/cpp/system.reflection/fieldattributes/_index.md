---
title: "System::Reflection::FieldAttributes enum"
linktitle: "FieldAttributes"
second_title: "Aspose.Font لـ C++"
description: "System::Reflection::FieldAttributes enum. سمات الحقول المنعكسة في C++."
type: docs
weight: 1300
url: /ar/cpp/system.reflection/fieldattributes/
---
## FieldAttributes enum


سمات الحقل المنعكسة.

```cpp
enum class FieldAttributes
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| FieldAccessMask | 7 | قناع وصول العضو. استخدم هذا القناع لاسترجاع معلومات الوصول. |
| PrivateScope | 0 | أعضاء غير قابلين للإحالة. |
| خاص | 1 | الأعضاء الخاصة. |
| FamANDAssem | 2 | الأعضاء الخاصة وأعضاء نطاق التجميع. |
| Assembly | 3 | أعضاء نطاق التجميع. |
| Family | 4 | الأعضاء التي يمكن الوصول إليها بواسطة النوع والأنواع الفرعية. |
| FamORAssem | 5 | الأعضاء التي يمكن الوصول إليها بواسطة النوع، الأنواع الفرعية والتجميع. |
| Public | 6 | الأعضاء التي يمكن الوصول إليها من قبل أي شخص. |
| Static | 16 | الأعضاء الثابتة على عكس الأعضاء المثيلة. |
| InitOnly | 32 | الأعضاء الثابتة التي يمكن تهيئتها فقط ولا يمكن تغييرها. |
| حرفي | 64 | أعضاء ثابتة في وقت التجميع. |
| NotSerialized | 128 | الأعضاء غير المتسلسلة. |
| SpecialName | 512 | حقل خاص بأحد الأسماء أدناه. |
| PinvokeImpl | 8192 | تنفيذ مُحوَّل للتفاعل بين الأنظمة. |
| ReservedMask | 38144 | أعلام محجوزة للاستخدام في وقت التشغيل فقط. |
| RTSpecialName | 1024 | يجب على Runtime التحقق من ترميز الاسم. |
| HasFieldMarshal | 4096 | معلومات Marshalling موجودة. |
| HasDefault | 32768 | القيمة الافتراضية موجودة. |
| HasFieldRVA | 256 | RVA موجود. |

## انظر أيضًا

* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
