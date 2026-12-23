---
title: "System::IterateOver 方法"
linktitle: "IterateOver"
second_title: "Aspose.Font 适用于 C++"
description: "System::IterateOver 方法。此函数属性包装可枚举（或可迭代）对象，使其能够在基于范围的 for 循环中使用。此重载适用于没有 begin()、end() 方法的 Enumerable，并使用目标类型参数，如 (auto& value : IterateOver<SomeType>(enumerable))，在 C++ 中。"
type: docs
weight: 25000
url: /zh/cpp/system/iterateover/
---
## System::IterateOver(const Enumerable *) method


此函数属性包装可枚举（或可迭代）对象，使其能够在基于范围的 for 循环中使用。此重载适用于没有 begin()、end() 方法的 Enumerable，并使用目标类型参数，如 (auto& value : IterateOver<SomeType>(enumerable))。

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| 参数 | 描述 |
| --- | --- |
| T | 目标类型，必须从迭代器返回。 |
| Enumerable | 被包装对象的类型。 |

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(const Enumerable *) method


此函数属性包装可枚举（或可迭代）对象，使其能够在基于范围的 for 循环中使用。此重载适用于默认目标类型的 Enumerable。

```cpp
template<typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, Details::ValueTypeOfEnumerable<Enumerable>, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| 参数 | 描述 |
| --- | --- |
| Enumerable | 被包装对象的类型。 |

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


此函数属性包装可枚举（或可迭代）对象，使其能够在基于范围的 for 循环中使用。此重载适用于具有 begin()、end() 方法的 Enumerable，使用不同的目标类型和迭代器的原始 value_type。

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&!std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, Details::CppIteratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| 参数 | 描述 |
| --- | --- |
| Enumerable | 被包装对象的类型。 |
| T | 必须从迭代器返回的目标类型。 |

## 另请参阅

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


此函数属性包装可枚举（或可迭代）对象，使其能够在基于范围的 for 循环中使用。此重载适用于具有 begin()、end() 方法的 Enumerable，目标类型与迭代器的原始 value_type 相同。

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| 参数 | 描述 |
| --- | --- |
| Enumerable | 被包装对象的类型。 |
| T | 必须从迭代器返回的目标类型。 |

## 另请参阅

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


此函数属性包装可枚举（或可迭代）对象，使其能够在基于范围的 for 循环中使用。此重载适用于具有 begin()、end() 方法的 Enumerable，使用默认目标类型参数，如 (auto& value : IterateOver(enumerable))。

```cpp
template<typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| 参数 | 描述 |
| --- | --- |
| Enumerable | 被包装对象的类型。 |

## 另请参阅

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


此函数属性包装可枚举（或可迭代）对象，使其能够在基于范围的 for 循环中使用。此重载适用于没有 begin()、end() 方法的 Enumerable，使用默认目标类型参数，如 (auto& value : IterateOver(enumerable))，相当于以下 C# 代码 foreach (var value in enumerable)。

```cpp
template<typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| 参数 | 描述 |
| --- | --- |
| Enumerable | 被包装对象的类型。 |

## 另请参阅

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


此函数属性包装可枚举（或可迭代）对象，使其能够在基于范围的 for 循环中使用。此重载适用于没有 begin()、end() 方法的 Enumerable，并使用目标类型参数，如 (auto& value : IterateOver<SomeType>(enumerable))。

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| 参数 | 描述 |
| --- | --- |
| T | 目标类型，必须从迭代器返回。 |
| Enumerable | 被包装对象的类型。 |

## 另请参阅

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
