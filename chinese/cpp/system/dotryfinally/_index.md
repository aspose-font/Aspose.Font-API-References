---
title: "System::DoTryFinally 方法"
linktitle: "执行TryFinally"
second_title: "Aspose.Font 适用于 C++"
description: "System::DoTryFinally 方法。模拟 C#''的 try[-catch]-finally 语句行为的唯一函数。在使用翻译器的选项 finally_statement_as_lambda 设置为 true 时，对 C#''的 try[-catch]-finally 语句进行翻译，语句会被转换为调用此方法。此重载处理函数对象实现的 try[-catch] 部分的返回值在 C++ 中为 bool& 的情况。"
type: docs
weight: 18100
url: /zh/cpp/system/dotryfinally/
---
## System::DoTryFinally(T\&&, F\&&) method


唯一函数，模拟 C#'的 try[-catch]-finally 语句行为。在使用翻译器的选项 finally_statement_as_lambda 设置为 true 时，对 C#'的 try[-catch]-finally 语句进行翻译，语句会被转换为调用此方法。此重载处理函数对象实现的 try[-catch] 部分的返回值在 C++ 中为 bool& 的情况。

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_nonovoid_boolref<T>::value, std::optional<Details::ResultOf<T, bool &>>> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| 参数 | 描述 |
| --- | --- |
| T | 被模拟的 try[-catch]-finally 语句中实现 try[-catch] 部分的函数对象的类型 |
| F | 被模拟的 try[-catch]-finally 语句中实现 finally 部分的函数对象的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tryBlock | T\\&& | 函数对象，其主体包含正在模拟的 try[-catch]-finally 语句中 try[-catch] 部分的实现。 |
| finallyBlock | F\\&& | 函数对象，其主体包含正在模拟的 try[-catch]-finally 语句中 finally 部分的实现。 |

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::DoTryFinally(T\&&, F\&&) method


单一函数，用于模拟 C# 的 try[-catch]-finally 语句的行为。在使用翻译器选项 finally_statement_as_lambda 设置为 true 时，C# 的 try[-catch]-finally 语句会被翻译为对该方法的调用。此重载处理函数对象实现的 try[-catch] 部分返回值为 bool 的情况。

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_void_boolref<T>::value, bool> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| 参数 | 描述 |
| --- | --- |
| T | 被模拟的 try[-catch]-finally 语句中实现 try[-catch] 部分的函数对象的类型 |
| F | 被模拟的 try[-catch]-finally 语句中实现 finally 部分的函数对象的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tryBlock | T\\&& | 函数对象，其主体包含正在模拟的 try[-catch]-finally 语句中 try[-catch] 部分的实现。 |
| finallyBlock | F\\&& | 函数对象，其主体包含正在模拟的 try[-catch]-finally 语句中 finally 部分的实现。 |

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::DoTryFinally(T\&&, F\&&) method


单一函数，用于模拟 C# 的 try[-catch]-finally 语句的行为。在使用翻译器选项 finally_statement_as_lambda 设置为 true 时，C# 的 try[-catch]-finally 语句会被翻译为对该方法的调用。

```cpp
template<typename T,typename F> std::enable_if_t<Details::is_lambda_void_void<T>::value> System::DoTryFinally(T &&tryBlock, F &&finallyBlock)
```


| 参数 | 描述 |
| --- | --- |
| T | 被模拟的 try[-catch]-finally 语句中实现 try[-catch] 部分的函数对象的类型 |
| F | 被模拟的 try[-catch]-finally 语句中实现 finally 部分的函数对象的类型 |

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| tryBlock | T\\&& | 函数对象，其主体包含正在模拟的 try[-catch]-finally 语句中 try[-catch] 部分的实现。 |
| finallyBlock | F\\&& | 函数对象，其主体包含正在模拟的 try[-catch]-finally 语句中 finally 部分的实现。 |

## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
