---
title: "طريقة System::Collections::Generic::List::LastIndexOf"
linktitle: "LastIndexOf"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Collections::Generic::List::LastIndexOf. يبحث عن الكائن المحدد ويعيد الفهرس الصفري للظهور الأخير داخل القائمة بالكامل في C++."
type: docs
weight: 3400
url: /ar/cpp/system.collections.generic/list/lastindexof/
---
## List::LastIndexOf(const T\&) const method


يبحث عن الكائن المحدد ويعيد الفهرس الصفري للحدوث الأخير داخل القائمة بالكامل.

```cpp
int32_t System::Collections::Generic::List<T>::LastIndexOf(const T &item) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| item | const T\& | الكائن المراد تحديد موقعه في القائمة |

### ReturnValue

الفهرس الصفري للظهور الأخير للعنصر داخل الـ [List](../) بالكامل، إذا وُجد؛ وإلا -1.

## انظر أيضًا

* Class [List](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## List::LastIndexOf(const T\&, int32_t) const method


يبحث عن الكائن المحدد ويعيد الفهرس الصفري للظهور الأخير ضمن نطاق العناصر في الـ [List](../) الذي يمتد من العنصر الأول إلى الفهرس المحدد.

```cpp
int32_t System::Collections::Generic::List<T>::LastIndexOf(const T &item, int32_t index) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| item | const T\& | الكائن المراد تحديد موقعه في القائمة |
| المؤشر | int32_t | الفهرس الصفري للبداية في البحث العكسي. |

### ReturnValue

الفهرس الصفري للظهور الأخير للعنصر ضمن نطاق العناصر في الـ [List](../) الذي يمتد من العنصر الأول إلى الفهرس، إذا وُجد؛ وإلا -1.

## انظر أيضًا

* Class [List](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## List::LastIndexOf(const T\&, int32_t, int32_t) const method


يبحث عن الكائن المحدد ويعيد الفهرس الصفري للظهور الأخير ضمن نطاق العناصر في الـ [List](../) الذي يحتوي على العدد المحدد من العناصر وينتهي عند الفهرس المحدد.

```cpp
int32_t System::Collections::Generic::List<T>::LastIndexOf(const T &item, int32_t index, int32_t count) const
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| item | const T\& | الكائن المراد تحديد موقعه في الـ [List](../) |
| المؤشر | int32_t | الفهرس الصفري للبداية في البحث العكسي. |
| عدد | int32_t | عدد العناصر في القسم المراد البحث فيه. |

### ReturnValue

الفهرس الصفري للظهور الأخير للعنصر ضمن نطاق العناصر في الـ [List](../) الذي يحتوي على عدد count من العناصر وينتهي عند الفهرس، إذا وُجد؛ وإلا -1.

## انظر أيضًا

* Class [List](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
