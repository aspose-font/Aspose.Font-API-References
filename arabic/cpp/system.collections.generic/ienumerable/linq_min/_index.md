---
title: "System::Collections::Generic::IEnumerable::LINQ_Min طريقة"
linktitle: "LINQ_Min"
second_title: "Aspose.Font لـ C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Min method. يرجع العنصر الأدنى في التسلسل في C++."
type: docs
weight: 2300
url: /ar/cpp/system.collections.generic/ienumerable/linq_min/
---
## IEnumerable::LINQ_Min() method


يعيد العنصر الأدنى في التسلسل.

```cpp
Source System::Collections::Generic::IEnumerable<Source>::LINQ_Min()
```


### ReturnValue

القيمة الأدنى في التسلسل.

## انظر أيضًا

* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Min(const Func\<Source, ResultType\>\&) method




```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Min(const Func<Source, ResultType> &selector)
```

## انظر أيضًا

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Min(const Func\<T, ResultType\>\&) method


يستدعي دالة تحويل على كل عنصر من تسلسل عام ويعيد القيمة الدنيا الناتجة.

```cpp
template<typename ResultType> ResultType System::Collections::Generic::IEnumerable<T>::LINQ_Min(const Func<T, ResultType> &selector)
```


| معامل | الوصف |
| --- | --- |
| ResultType | نوع القيمة التي تُرجعها selector. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| selector | const Func\<T, ResultType\>\& | دالة تحويل لتطبيقها على كل عنصر. |

### ReturnValue

القيمة الصغرى في التسلسل.

## انظر أيضًا

* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
