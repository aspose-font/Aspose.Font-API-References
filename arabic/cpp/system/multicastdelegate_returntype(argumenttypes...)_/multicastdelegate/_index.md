---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate method"
linktitle: "MulticastDelegate"
second_title: "Aspose.Font لـ C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate method. يبني مجموعة فارغة في C++."
type: docs
weight: 100
url: /ar/cpp/system/multicastdelegate_returntype(argumenttypes...)_/multicastdelegate/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate() method


ينشئ مجموعة فارغة.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate()
```

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback\&&) method


ينشئ كائنًا ويضع المفوض المحدد في مجموعة المفوضين.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback &&initial)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| initial | Callback\\&& | مفوض لوضعه في مجموعة المفوضين |

## انظر أيضًا

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate\&) method


يقوم بعمل نسخة سطحية من مجموعة المفوضين.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate &o)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| o | const MulticastDelegate\\& | مثال من فئة MulticastDelegate لنسخ مجموعة المفوضين منها. |

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(F\&&) method


ينشئ كائنًا ويضع القابل للاستدعاء المحدد في مجموعة المفوضين. يقبل الدوال المجهولة (lambdas)، الكائنات القابلة للنداء (functors)، وأي قابل للاستدعاء يمكن تحويله إلى std::function<ReturnType(ArgumentTypes...)>.

```cpp
template<class F,typename std::enable_if< !std::is_same< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_convertible< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_same< typename std::decay< F >::type, std::nullptr_t >::value &&std::is_convertible< decltype(std::declval< typename std::decay< F >::type & >()(std::declval< ArgumentTypes >()...)), ReturnType >::value,int,::type> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(F &&arg)
```


| معامل | الوصف |
| --- | --- |
| ف | نوع الكائن القابل للاستدعاء؛ يجب أن يكون قابلًا للاستدعاء بقائمة معلمات المفوض وإرجاع قيمة يمكن تحويلها إلى نوع إرجاع المفوض. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| arg | F\&& | كائن قابل للاستدعاء لوضعه في مجموعة المفوضين |

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate\&&) method


منشئ النقل.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate &&o) noexcept
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| o | MulticastDelegate\\&& | مثال من فئة MulticastDelegate لنقل مجموعة المفوضين منه. |

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function\<ReturnType(ArgumentTypes...)>) method


ينشئ كائنًا ويضع القيمة المحددة في مجموعة المفوضين.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function<ReturnType(ArgumentTypes...)> arg)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| arg | std::function\\<ReturnType(ArgumentTypes...)> | قيمة لوضعها في مجموعة المفوضين |

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t) method


ما يعادل المُنشئ الافتراضي.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t)
```

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(T) method


ينشئ كائنًا ويضع القيمة المحددة في مجموعة المفوضين.

```cpp
template<class T,typename> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(T arg)
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة التي توضع في مجموعة المفوضين للنسخة التي تم إنشاؤها حديثًا؛ يجب أن يكون النوع قابلًا للتحويل إلى نوع [Callback](../callback/). |

| معامل | نوع | الوصف |
| --- | --- | --- |
| arg | T | قيمة لوضعها في مجموعة المفوضين |

## انظر أيضًا

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
