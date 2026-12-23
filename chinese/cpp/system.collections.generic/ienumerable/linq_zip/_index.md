---
title: "System::Collections::Generic::IEnumerable::LINQ_Zip 方法"
linktitle: "LINQ_Zip"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IEnumerable::LINQ_Zip 方法。对两个序列的对应元素应用指定函数，在 C++ 中生成结果序列。"
type: docs
weight: 3900
url: /zh/cpp/system.collections.generic/ienumerable/linq_zip/
---
## IEnumerable::LINQ_Zip(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) method


对两个序列的对应元素应用指定函数，生成结果序列。

```cpp
template<typename TSecond,typename TResult> SharedPtr<IEnumerable<TResult>> System::Collections::Generic::IEnumerable<T>::LINQ_Zip(SharedPtr<IEnumerable<TSecond>> second, const Func<T, TSecond, TResult> &resultSelector)
```


| 参数 | 描述 |
| --- | --- |
| TSecond | 第二个输入序列中元素的类型。 |
| TResult | 结果序列中元素的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 秒 | SharedPtr\<IEnumerable\<TSecond\>\> | 要合并的第二个序列。 |
| resultSelector | const Func\<T, TSecond, TResult\>\& | 指定如何合并两个序列中元素的函数。 |

### ReturnValue

一个 [System::Collections::Generic::IEnumerable](../) 包含两个输入序列的合并元素。

## 另请参阅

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

## 另请参阅

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IEnumerable](../)
* Class [Func](../../../system/func/)
* Class [IEnumerable](../)
* Namespace [System::Collections::Generic](../../)
* Library [Aspose.Font for C++](../../../)
