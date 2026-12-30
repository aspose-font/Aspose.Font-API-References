---
title: "System::Collections::Generic::_net_binnary_search طريقة"
linktitle: "_net_binnary_search"
second_title: "Aspose.Font لـ C++"
description: "System::Collections::Generic::_net_binnary_search طريقة. ينفّذ بحثًا ثنائيًا في حاوية وصول عشوائي. تخصيص للأنواع العددية. يقارن العناصر باستخدام عمليات أكبر وأصغر في C++."
type: docs
weight: 5400
url: /ar/cpp/system.collections.generic/_net_binnary_search/
---
## System::Collections::Generic::_net_binnary_search(const containterT\<T, Allocator\>\&, int, int, T) method


ينفّذ بحثًا ثنائيًا في حاوية وصول عشوائي. تخصيص للأنواع العددية. يقارن العناصر باستخدام عمليات أكبر وأصغر.

```cpp
template<template< typename, typename > class,class T,class Allocator> std::enable_if<std::is_scalar<T>::value, int>::type System::Collections::Generic::_net_binnary_search(const containterT<T, Allocator> &container, int index, int count, T value)
```


| معامل | الوصف |
| --- | --- |
| containerT | نوع قالب حاوية على نمط STL مع معاملين قالب: نوع العنصر ونوع المخصص. |
| T | نوع العنصر. |
| Allocator | نوع المخصص. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| container | const containterT\\<T, Allocator\\>\\& | حاوية للبحث فيها. |
| المؤشر | int | فهرس بداية نطاق البحث. |
| عدد | int | طول نطاق البحث. |
| القيمة | T | القيمة المراد البحث عنها. |

### ReturnValue

إذا وُجدت، فهرس العنصر التالي؛ وإلا، مكمل الفهرس حيث توقّف البحث.

## انظر أيضًا

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
## System::Collections::Generic::_net_binnary_search(const containterT\<T, Allocator\>\&, int, int, T) method


ينفّذ بحثًا ثنائيًا في حاوية وصول عشوائي. تخصيص لأنواع القيم. يستخدم طريقة CompareTo.

```cpp
template<template< typename, typename > class,class T,class Allocator> std::enable_if<!IsSmartPtr<T>::value &&!std::is_scalar<T>::value, int>::type System::Collections::Generic::_net_binnary_search(const containterT<T, Allocator> &container, int index, int count, T value)
```


| معامل | الوصف |
| --- | --- |
| containerT | نوع قالب حاوية على نمط STL مع معاملين قالب: نوع العنصر ونوع المخصص. |
| T | نوع العنصر. |
| Allocator | نوع المخصص. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| container | const containterT\\<T, Allocator\\>\\& | حاوية للبحث فيها. |
| المؤشر | int | فهرس بداية نطاق البحث. |
| عدد | int | طول نطاق البحث. |
| القيمة | T | القيمة المراد البحث عنها. |

### ReturnValue

إذا وُجدت، فهرس العنصر التالي؛ وإلا، مكمل الفهرس حيث توقّف البحث.

## انظر أيضًا

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
## System::Collections::Generic::_net_binnary_search(const containterT\<T, Allocator\>\&, int, int, T) method


ينفّذ بحثًا ثنائيًا في حاوية وصول عشوائي. تخصيص للمؤشرات الذكية. يستخدم طريقة System::Object::CompareTo.

```cpp
template<template< typename, typename > class,class T,class Allocator> std::enable_if<IsSmartPtr<T>::value, int>::type System::Collections::Generic::_net_binnary_search(const containterT<T, Allocator> &container, int index, int count, T value)
```


| معامل | الوصف |
| --- | --- |
| containerT | نوع قالب حاوية على نمط STL مع معاملين قالب: نوع العنصر ونوع المخصص. |
| T | نوع العنصر. |
| Allocator | نوع المخصص. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| container | const containterT\\<T, Allocator\\>\\& | حاوية للبحث فيها. |
| المؤشر | int | فهرس بداية نطاق البحث. |
| عدد | int | طول نطاق البحث. |
| القيمة | T | القيمة المراد البحث عنها. |

### ReturnValue

إذا وُجدت، فهرس العنصر التالي؛ وإلا، مكمل الفهرس حيث توقّف البحث.

## انظر أيضًا

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
## System::Collections::Generic::_net_binnary_search(const containterT\<T, Allocator\>\&, int, int, T, const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\&) method


ينفّذ بحثًا ثنائيًا في حاوية وصول عشوائي.

```cpp
template<template< typename, typename > class,class T,class Allocator> int System::Collections::Generic::_net_binnary_search(const containterT<T, Allocator> &container, int index, int count, T value, const SharedPtr<System::Collections::Generic::IComparer<T>> &comparer)
```


| معامل | الوصف |
| --- | --- |
| containerT | نوع قالب حاوية على نمط STL مع معاملين قالب: نوع العنصر ونوع المخصص. |
| T | نوع العنصر. |
| Allocator | نوع المخصص. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| container | const containterT\\<T, Allocator\\>\\& | حاوية للبحث فيها. |
| المؤشر | int | فهرس بداية نطاق البحث. |
| عدد | int | طول نطاق البحث. |
| القيمة | T | القيمة المراد البحث عنها. |
| comparer | const SharedPtr\<System::Collections::Generic::IComparer\<T\>\>\& | [Comparer](../comparer/) كائن. |

### ReturnValue

إذا وُجدت، فهرس العنصر التالي؛ وإلا، مكمل الفهرس حيث توقّف البحث.

## انظر أيضًا

* Typedef [SharedPtr](../../system/sharedptr/)
* Class [IComparer](../icomparer/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
