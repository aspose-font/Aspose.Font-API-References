---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip طريقة"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font لـ C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip method. تُطبق دالة محددة على العناصر المقابلة في سلسلتين، وتنتج سلسلة من النتائج في C++."
type: docs
weight: 3900
url: /ar/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


يطبق دالة محددة على العناصر المقابلة في تسلسلين، منتجًا تسلسلًا للنتائج.

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| معامل | الوصف |
| --- | --- |
| TSecond | نوع العناصر في السلسلة الإدخال الثانية. |
| TResult | نوع العناصر في سلسلة النتائج. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| الثانية | SharedPtr\<IEnumerable\<TSecond\>\> | السلسلة الثانية للدمج. |
| resultSelector | const Func\<T, TSecond, TResult\>\& | دالة تحدد كيفية دمج العناصر من السلسلتين. |

### ReturnValue

[System::Collections::Generic::IEnumerable](../) يحتوي على عناصر مدمجة من سلسلتين إدخال.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<TFirst, TSecond, TResult\>\&) method




```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<TFirst, TSecond, TResult> &resultSelector)
```

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
