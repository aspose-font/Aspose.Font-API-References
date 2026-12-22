---
title: "System::Array::IndexOf method"
linktitle: "IndexOf"
second_title: "Aspose.Font لـ C++"
description: "System::Array::IndexOf method. يحدِّد فهرس أول ظهور للعنصر المحدد في المصفوفة في C++."
type: docs
weight: 2900
url: /ar/cpp/system/array/indexof/
---
## Array::IndexOf(const T\&) const method


يحدد فهرس أول ظهور للعنصر المحدد في المصفوفة.

```cpp
virtual int System::Array<T>::IndexOf(const T &item) const override
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| item | const T\& | فهرس العنصر الذي يجب تحديده |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## انظر أيضًا

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&) method


يحدد فهرس أول ظهور للعنصر المحدد في المصفوفة.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value)
```


| معامل | الوصف |
| --- | --- |
| ArrayType | نوع العناصر في المصفوفة المستهدفة |
| ValueType | نوع العنصر للبحث عنه في المصفوفة |

| معامل | نوع | الوصف |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) للبحث عن العنصر المحدد فيه |
| القيمة | const ValueType\& | فهرس العنصر الذي يجب تحديده |

### ReturnValue

[Index](../../index/) of the first occurrence specified item if the item is found, otherwise -1

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) method


يحدد فهرس أول ظهور للعنصر المحدد في المصفوفة بدءًا من الفهرس المحدد.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex)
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

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) method


يحدد فهرس أول ظهور للعنصر المحدد في نطاق من العناصر في المصفوفة المحددة بواسطة فهرس البداية وعدد العناصر في النطاق.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex, int count)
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

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## انظر أيضًا

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
