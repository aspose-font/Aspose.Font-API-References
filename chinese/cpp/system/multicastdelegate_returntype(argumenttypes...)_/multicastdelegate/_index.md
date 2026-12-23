---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate 方法"
linktitle: "MulticastDelegate"
second_title: "Aspose.Font 适用于 C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate 方法。构造一个空集合（在 C++ 中）。"
type: docs
weight: 100
url: /zh/cpp/system/multicastdelegate_returntype(argumenttypes...)_/multicastdelegate/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate() method


构造一个空集合。

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate()
```

## 另请参阅

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback\&&) method


构造实例并将指定的委托放入委托集合中。

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback &&initial)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| initial | Callback\\&& | 要放入委托集合的委托 |

## 另请参阅

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate\&) method


对委托集合执行浅拷贝。

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate &o)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| o | const MulticastDelegate\& | 用于从中复制委托集合的 MulticastDelegate 类实例。 |

## 另请参阅

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(F\&&) method


构造实例并将指定的可调用对象放入委托集合中。接受 lambda、函数对象以及任何可转换为 std::function<ReturnType(ArgumentTypes...)> 的可调用对象。

```cpp
template<class F,typename std::enable_if< !std::is_same< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_convertible< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_same< typename std::decay< F >::type, std::nullptr_t >::value &&std::is_convertible< decltype(std::declval< typename std::decay< F >::type & >()(std::declval< ArgumentTypes >()...)), ReturnType >::value,int,::type> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(F &&arg)
```


| 参数 | 描述 |
| --- | --- |
| F | 可调用对象的类型；它必须能够使用委托的参数列表进行调用，并返回一个可转换为委托返回类型的值。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg | F\\&& | 可放入委托集合的可调用对象 |

## 另请参阅

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate\&&) method


移动构造函数。

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate &&o) noexcept
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| o | MulticastDelegate\&& | 一个用于移动委托集合的 MulticastDelegate 类实例。 |

## 另请参阅

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function\<ReturnType(ArgumentTypes...)>) method


构造实例并将指定的值放入委托集合中。

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function<ReturnType(ArgumentTypes...)> arg)
```


| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg | std::function\<ReturnType(ArgumentTypes...)> | 可放入委托集合的值 |

## 另请参阅

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t) method


等同于默认构造函数。

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t)
```

## 另请参阅

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(T) method


构造实例并将指定的值放入委托集合中。

```cpp
template<class T,typename> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(T arg)
```


| 参数 | 描述 |
| --- | --- |
| T | 新构造实例的委托集合中要放入的值的类型；该类型必须可转换为 [Callback](../callback/) 类型。 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| arg | T | 可放入委托集合的值 |

## 另请参阅

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
