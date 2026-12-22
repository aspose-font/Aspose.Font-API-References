---
title: "System::IO::FileOptions تعداد"
linktitle: "FileOptions"
second_title: "Aspose.Font لـ C++"
description: "System::IO::FileOptions تعداد. يمثل خيارات متقدمة لإنشاء كائن FileStream في C++."
type: docs
weight: 3200
url: /ar/cpp/system.io/fileoptions/
---
## FileOptions enum


يمثل خيارات متقدمة لإنشاء كائن [FileStream](../filestream/).

```cpp
enum class FileOptions
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| بدون | 0 | لا توجد خيارات إضافية. |
| مشفّر | 16384 | الملف مشفر. غير مُنفّذ. |
| DeleteOnClose | 67108864 | يجب حذف الملف تلقائيًا عندما لا يكون قيد الاستخدام بعد الآن. |
| SequentialScan | 134217728 | يجب الوصول إلى الملف بشكل تسلسلي. |
| RandomAccess | 268435456 | يتم الوصول إلى الملف عشوائيًا. |
| Asynchronous | 1073741824 | يمكن استخدام الملف لعمليات الإدخال/الإخراج غير المتزامنة. |
| WriteThrough | n/a | يجب أن تذهب جميع عمليات الكتابة مباشرة إلى القرص متجاوزة أي ذاكرة تخزين مؤقت وسيطة. |

## انظر أيضًا

* Namespace [System::IO](../)
* Library [Aspose.Font for C++](../../)
