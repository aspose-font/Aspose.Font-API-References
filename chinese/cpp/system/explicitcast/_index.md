---
title: "System::ExplicitCast 方法"
linktitle: "显式转换"
second_title: "Aspose.Font 适用于 C++"
description: "System::ExplicitCast 方法。使用显式转换将源类型转换为结果类型。用于在 C++ 中进行数组之间的转换。"
type: docs
weight: 20100
url: /zh/cpp/system/explicitcast/
---
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于数组之间的转换。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Array, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Class [Array](../array/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于 nullptr 的转换。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Null, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于常规的拆箱。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Unboxing, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于接口的拆箱。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InterfaceUnboxing, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于对 [System::String](../string/) 的装箱。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::StringBoxing, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于常规的装箱。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Boxing, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于从值类型获取接口。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InterfaceBoxing, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于在需要将值类型作为智能指针引用时（在受接口约束的泛型中，但使用实现该接口的结构体进行特化），将值类型复制到堆上。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::HeapifyBoxing, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于枚举的装箱。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::EnumBoxing, SmartPtr<BoxedValueBase>> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Class [SmartPtr](../smartptr/)
* Class [BoxedValueBase](../boxedvaluebase/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于可空对象的拆箱。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::NullableUnboxing, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于对可空类型进行装箱。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::NullableBoxing, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于将对象拆箱为可空类型。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::UnboxingToNullable, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。当源和结果都是智能指针时使用（结果类型中显式使用 [SmartPtr<...>](../smartptr/)）。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::PointerToPointer, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于当源和结果都是智能指针（结果类型中没有显式的 [SmartPtr<...>](../smartptr/)）。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Pointer, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于将对象转换为异常。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::ObjectToException, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于异常包装器。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Exception, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Typedef [Exception](../exception/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于需要简单的类似构造函数的转换时。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Static, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


使用显式转换将源类型转换为结果类型。用于源类型和结果类型相同的情况。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::None, Result> System::ExplicitCast(const Source &value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(Source) method


使用显式转换将源类型转换为结果类型。用于将原始指针转换为智能指针时。

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::RawPointer, typename CastResult<std::remove_pointer_t<Result>>::type> System::ExplicitCast(Source value)
```


| 参数 | 描述 |
| --- | --- |
| 源 | 源类型。 |
| 结果 | 结果类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | Source | [Object](../object/) 用于转换。 |

### ReturnValue

转换结果。

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
