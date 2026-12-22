---
title: "طريقة System::IterateOver"
linktitle: "التكرار على"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::IterateOver. هذه الخاصية الوظيفية تغلف كائنًا قابلًا للتعداد (أو قابلًا للتكرار) بحيث يمكن استخدامه مع حلقة for القائمة على النطاق. هذا التحميل لـ Enumerable بدون طريقتي begin()، end() مع معامل نوع الهدف لـ (auto& value : IterateOver<SomeType>(enumerable)) في C++."
type: docs
weight: 25000
url: /ar/cpp/system/iterateover/
---
## System::IterateOver(const Enumerable *) method


هذه الخاصية الوظيفية تغلف كائنًا قابلًا للتعداد (أو قابلًا للتكرار) بحيث يمكن استخدامه مع حلقة for القائمة على النطاق. هذا التحميل لـ Enumerable بدون طريقتي begin()، end() مع معامل نوع الهدف لـ (auto& value : IterateOver<SomeType>(enumerable)).

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| معامل | الوصف |
| --- | --- |
| T | نوع الهدف، يجب إرجاعه من المتكرر. |
| Enumerable | نوع الكائن المغلف. |

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(const Enumerable *) method


هذه الخاصية الوظيفية تغلف كائنًا قابلًا للتعداد (أو قابلًا للتكرار) بحيث يمكن استخدامه مع حلقة for القائمة على النطاق. هذا التحميل لـ Enumerable هذا مع نوع الهدف الافتراضي.

```cpp
template<typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, Details::ValueTypeOfEnumerable<Enumerable>, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| معامل | الوصف |
| --- | --- |
| Enumerable | نوع الكائن المغلف. |

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


هذه الخاصية الوظيفية تغلف كائنًا قابلًا للتعداد (أو قابلًا للتكرار) بحيث يمكن استخدامه مع حلقة for القائمة على النطاق. هذا التحميل لـ Enumerable مع طريقتي begin() و end() مع نوع هدف مختلف والنوع الأصلي value_type للمتكرر.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&!std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, Details::CppIteratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| معامل | الوصف |
| --- | --- |
| Enumerable | نوع الكائن المغلف. |
| T | نوع الهدف الذي يجب إرجاعه من المتكرر. |

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


هذه الخاصية الوظيفية تغلف كائنًا قابلًا للتعداد (أو قابلًا للتكرار) بحيث يمكن استخدامه مع حلقة for القائمة على النطاق. هذا التحميل لـ Enumerable مع طريقتي begin() و end() مع نوع هدف يساوي النوع الأصلي value_type للمتكرر.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| معامل | الوصف |
| --- | --- |
| Enumerable | نوع الكائن المغلف. |
| T | نوع الهدف الذي يجب إرجاعه من المتكرر. |

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


هذه الخاصية الوظيفية تغلف كائنًا قابلًا للتعداد (أو قابلًا للتكرار) بحيث يمكن استخدامه مع حلقة for القائمة على النطاق. هذا التحميل لـ Enumerable مع معامل نوع الهدف الافتراضي لـ (auto& value : IterateOver(enumerable)).

```cpp
template<typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| معامل | الوصف |
| --- | --- |
| Enumerable | نوع الكائن المغلف. |

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


هذه الخاصية الوظيفية تغلف كائنًا قابلًا للتعداد (أو قابلًا للتكرار) بحيث يمكن استخدامه مع حلقة for القائمة على النطاق. هذا التحميل لـ Enumerable بدون طريقتي begin() و end() مع معامل نوع الهدف الافتراضي لـ (auto& value : IterateOver(enumerable)) مماثل للكود C# التالي foreach (var value in enumerable).

```cpp
template<typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| معامل | الوصف |
| --- | --- |
| Enumerable | نوع الكائن المغلف. |

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


هذه الخاصية الوظيفية تغلف كائنًا قابلًا للتعداد (أو قابلًا للتكرار) بحيث يمكن استخدامه مع حلقة for القائمة على النطاق. هذا التحميل لـ Enumerable بدون طريقتي begin()، end() مع معامل نوع الهدف لـ (auto& value : IterateOver<SomeType>(enumerable)).

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| معامل | الوصف |
| --- | --- |
| T | نوع الهدف، يجب إرجاعه من المتكرر. |
| Enumerable | نوع الكائن المغلف. |

## انظر أيضًا

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
