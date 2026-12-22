---
title: "System::Collections::Generic::ISet::IsProperSupersetOf method"
linktitle: "IsProperSupersetOf"
second_title: "Aspose.Font لـ C++"
description: "System::Collections::Generic::ISet::IsProperSupersetOf method. يتحقق مما إذا كانت المجموعة الحالية مجموعة عليا صريحة للحاوية الأخرى في C++."
type: docs
weight: 500
url: /ar/cpp/system.collections.generic/iset/ispropersupersetof/
---
## ISet::IsProperSupersetOf method


يتحقق مما إذا كانت المجموعة الحالية مجموعة شاملة صريحة للحاوية الأخرى.

```cpp
virtual bool System::Collections::Generic::ISet<T>::IsProperSupersetOf(IEnumerablePtr other)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| أخرى | IEnumerablePtr | المجموعة الفرعية للتحقق منها. |

### ReturnValue

صحيح إذا كانت جميع العناصر في **other** موجودة في المجموعة وكانت المجموعة تحتوي على عناصر أكثر من **other**، خطأ خلاف ذلك.

## انظر أيضًا

* Typedef [IEnumerablePtr](../ienumerableptr/)
* Class [ISet](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
