---
title: "System::Get 方法"
linktitle: "获取"
second_title: "Aspose.Font 适用于 C++"
description: "System::Get 方法。获取给定元组的第 N 个元素的函数。针对 C++ 中的基对象的重载。"
type: docs
weight: 22300
url: /zh/cpp/system/get/
---
## System::Get(const SharedPtr\<Object\>\&) method


获取给定元组的第 N 个元素的函数。针对基对象的重载。

```cpp
template<std::size_t> auto System::Get(const SharedPtr<Object> &object)
```


| 参数 | 描述 |
| --- | --- |
| N | 元素索引。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 对象 | const SharedPtr\<Object\>\& | 要检查的对象。 |

### ReturnValue

第 N 个元组元素的值，已转换为对象。

## 另请参阅

* Typedef [SharedPtr](../sharedptr/)
* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const SharedPtr\<T\>\&) method


获取给定元组的第 N 个元素的函数。针对共享指针的重载。

```cpp
template<std::size_t,typename T> auto System::Get(const SharedPtr<T> &pointer)
```


| 参数 | 描述 |
| --- | --- |
| N | 元素索引。 |
| T | 被检查对象的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 对象 | const SharedPtr\<T\>\& | 要检查的对象。 |

### ReturnValue

第 N 个元组元素的值。

## 另请参阅

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const T\&) method


获取给定元组的第 N 个元素的函数。针对具有 Deconstruct 方法的对象的重载。

```cpp
template<std::size_t,typename T> auto System::Get(const T &object)
```


| 参数 | 描述 |
| --- | --- |
| N | 元素索引。 |
| T | 被检查对象的类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 对象 | const T\& | 要检查的对象。 |

### ReturnValue

第 N 个元组元素的值。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const ValueTuple\<Args...\>\&) method


获取值元组的第 N 个元素。

```cpp
template<std::size_t,typename...> auto System::Get(const ValueTuple<Args...> &tuple)
```


| 参数 | 描述 |
| --- | --- |
| N | 元素索引。 |
| 参数 | 元组元素。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 元组 | const ValueTuple\<Args...\>\& | 要获取元素的元组。 |

### ReturnValue

第 N 个元组元素的值。

## 另请参阅

* Class [ValueTuple](../valuetuple/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Index\&) method


针对 collection[index] 表达式的实现。

```cpp
template<typename T> auto & System::Get(T &collection, const Index &index)
```


| 参数 | 描述 |
| --- | --- |
| T | 集合类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 集合 | T\& | 集合对象。 |
| index | const Index\& | 类型为 [System.Index](../index/) 的元素索引。 |

### ReturnValue

在计算偏移量处的集合元素。

## 另请参阅

* Class [Index](../index/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Range\&) method


返回由提供的范围定义的指定集合的切片。

```cpp
template<typename T> auto System::Get(T &collection, const Range &range)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| 集合 | T\& | 要切片的集合。 |
| 范围 | const Range\& | 指定切片边界的范围。 |

### ReturnValue

从计算得到的起始偏移和长度得到的集合视图或切片。

## 另请参阅

* Class [Range](../range/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
