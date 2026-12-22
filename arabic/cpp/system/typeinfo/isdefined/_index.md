---
title: "طريقة System::TypeInfo::IsDefined"
linktitle: "IsDefined"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::TypeInfo::IsDefined. غير مُنفَّذ. تشير إلى ما إذا كان أحد أو أكثر من السمات من النوع المحدد أو من أنواعه المشتقة مُطبَّقًا على هذا العضو في C++."
type: docs
weight: 4700
url: /ar/cpp/system/typeinfo/isdefined/
---
## TypeInfo::IsDefined method


غير مُنفّذ. يوضح ما إذا كان يتم تطبيق سمة أو أكثر من النوع المحدد أو من أنواعه المشتقة على هذا العضو.

```cpp
bool System::TypeInfo::IsDefined(const TypeInfo &attributeType, bool inherit) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| attributeType | const TypeInfo\& | نوع السمة المخصصة للبحث عنها. يشمل البحث الأنواع المشتقة. |
| inherit | bool | true للبحث في سلسلة وراثة هذا العضو للعثور على السمات؛ وإلا false. يتم تجاهل هذا المعامل للخصائص والأحداث. |

### ReturnValue

صحيح إذا تم تطبيق نسخة واحدة أو أكثر من attributeType أو أي من الأنواع المشتقة عليها على هذا العضو؛ وإلا، خطأ

## انظر أيضًا

* Class [TypeInfo](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
