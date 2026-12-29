---
title: "طريقة System::Array::LastIndexOf"
linktitle: "LastIndexOf"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Array::LastIndexOf. تحدد فهرس آخر ظهور للعنصر المحدد في نطاق من العناصر في المصفوفة المحدد بواسطة فهرس البداية وعدد العناصر في النطاق في C++."
type: docs
weight: 5700
url: /ar/cpp/system/array/lastindexof/
---
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) method


يحدد فهرس آخر ظهور للعنصر المحدد في نطاق من العناصر في المصفوفة المحددة بواسطة فهرس البداية وعدد العناصر في النطاق.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex, int count)
```


| معامل | الوصف |
| --- | --- |
| ArrayType | نوع العناصر في المصفوفة المستهدفة |
| ValueType | نوع العنصر للبحث عنه في المصفوفة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) للبحث عن العنصر المحدد فيه |
| القيمة | const ValueType\& | فهرس العنصر الذي يجب تحديده |
| startIndex | int | [Index](../../index/) الذي يبدأ عنده البحث |
| عدد | int | عدد العناصر في النطاق المراد البحث فيه |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&) method


يحدد فهرس آخر ظهور للعنصر المحدد في المصفوفة.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &items, const ValueType &value)
```


| معامل | الوصف |
| --- | --- |
| ArrayType | نوع العناصر في المصفوفة المستهدفة |
| ValueType | نوع العنصر للبحث عنه في المصفوفة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| items | const ArrayPtr\<ArrayType\>\& | [Array](../) للبحث عن العنصر المحدد فيه |
| القيمة | const ValueType\& | فهرس العنصر الذي يجب تحديده |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) method


يحدد فهرس آخر ظهور للعنصر المحدد في المصفوفة بدءًا من الفهرس المحدد.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &items, const ValueType &value, int startIndex)
```


| معامل | الوصف |
| --- | --- |
| ArrayType | نوع العناصر في المصفوفة المستهدفة |
| ValueType | نوع العنصر للبحث عنه في المصفوفة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| items | const ArrayPtr\<ArrayType\>\& | [Array](../) للبحث عن العنصر المحدد فيه |
| القيمة | const ValueType\& | فهرس العنصر الذي يجب تحديده |
| startIndex | int | [Index](../../index/) الذي يبدأ عنده البحث |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
