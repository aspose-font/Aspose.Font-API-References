---
title: "منشئ System::ReadOnlySpan::ReadOnlySpan"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font لـ C++"
description: "منشئ System::ReadOnlySpan::ReadOnlySpan. يُنشئ نطاقًا للقراءة فقط فارغًا في C++."
type: docs
weight: 100
url: /ar/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


ينشئ span للقراءة فقط فارغ.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## انظر أيضًا

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


ينشئ span للقراءة فقط من span عادي.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| span | const Span\<T\>\& | النطاق لإنشاء عرض للقراءة فقط منه. |

## انظر أيضًا

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


ينشئ span للقراءة فقط من نص حرفي.

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| معامل | الوصف |
| --- | --- |
| N | حجم حرفي. |
| T1 | نوع SFINAE لـ Serice. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| مصفوفة | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | النطاق لإنشاء عرض للقراءة فقط منه. |

## انظر أيضًا

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
