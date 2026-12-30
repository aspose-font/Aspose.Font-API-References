---
title: "طريقة System::MakeScopeGuard"
linktitle: "إنشاء حارس النطاق"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::MakeScopeGuard. دالة مصنع تنشئ مثيلات من فئة ScopedGuard في C++."
type: docs
weight: 26600
url: /ar/cpp/system/makescopeguard/
---
## System::MakeScopeGuard method


دالة مصنع تنشئ مثيلات من فئة ScopedGuard.

```cpp
template<typename F> ScopeGuard<F> System::MakeScopeGuard(F f)
```


| معامل | الوصف |
| --- | --- |
| ال | نوع كائن الدالة الذي سيتم استدعاؤه بواسطة كائن ScopedGuard المُنشأ |

| معامل | نوع | الوصف |
| --- | --- | --- |
| f | ف | كائن الدالة لتمريره إلى مُنشئ فئة ScopedGuard. |

### ReturnValue

مثيل جديد من فئة ScopedGuard

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
