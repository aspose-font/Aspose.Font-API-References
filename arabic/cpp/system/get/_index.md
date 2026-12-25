---
title: "System::Get method"
linktitle: "احصل"
second_title: "Aspose.Font لـ C++"
description: "System::Get method. دالة للحصول على العنصر N من الـ tuple المعطى. تحميل زائد للكائن الأساسي في C++."
type: docs
weight: 22300
url: /ar/cpp/system/get/
---
## System::Get(const SharedPtr\<Object\>\&) method


دالة للحصول على العنصر N من الـ tuple المعطى. تحميل زائد للكائن الأساسي.

```cpp
template<std::size_t> auto System::Get(const SharedPtr<Object> &object)
```


| معامل | الوصف |
| --- | --- |
| N | فهرس العنصر. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| كائن | const SharedPtr\<Object\>\& | كائن للتفتيش. |

### ReturnValue

قيمة العنصر N من الـ tuple محولة إلى كائن.

## انظر أيضًا

* Typedef [SharedPtr](../sharedptr/)
* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const SharedPtr\<T\>\&) method


دالة للحصول على العنصر N من الـ tuple المعطى. تحميل زائد للمؤشرات المشتركة.

```cpp
template<std::size_t,typename T> auto System::Get(const SharedPtr<T> &pointer)
```


| معامل | الوصف |
| --- | --- |
| N | فهرس العنصر. |
| T | نوع الكائن المفحوص. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| كائن | const SharedPtr\<T\>\& | كائن للتفتيش. |

### ReturnValue

قيمة العنصر N من الـ tuple.

## انظر أيضًا

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const T\&) method


دالة للحصول على العنصر N من الـ tuple المعطى. تحميل زائد للكائنات التي تحتوي على طريقة Deconstruct.

```cpp
template<std::size_t,typename T> auto System::Get(const T &object)
```


| معامل | الوصف |
| --- | --- |
| N | فهرس العنصر. |
| T | نوع الكائن المفحوص. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| كائن | const T\& | كائن للتفتيش. |

### ReturnValue

قيمة العنصر N من الـ tuple.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const ValueTuple\<Args...\>\&) method


يحصل على العنصر N من tuple القيم.

```cpp
template<std::size_t,typename...> auto System::Get(const ValueTuple<Args...> &tuple)
```


| معامل | الوصف |
| --- | --- |
| N | فهرس العنصر. |
| Args | عناصر tuple. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| tuple | const ValueTuple\<Args...\>\& | tuple للحصول على العنصر منه. |

### ReturnValue

قيمة العنصر N من الـ tuple.

## انظر أيضًا

* Class [ValueTuple](../valuetuple/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Index\&) method


تنفيذ لتعبيرات collection[index].

```cpp
template<typename T> auto & System::Get(T &collection, const Index &index)
```


| معامل | الوصف |
| --- | --- |
| T | نوع Collection. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| collection | T\& | كائن Collection. |
| index | const Index\& | مؤشر العنصر من النوع [System.Index](../index/). |

### ReturnValue

عنصر Collection عند الإزاحة المحسوبة.

## انظر أيضًا

* Class [Index](../index/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Range\&) method


يعيد شريحة من Collection المحددة المعرفة بالنطاق المقدم.

```cpp
template<typename T> auto System::Get(T &collection, const Range &range)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| collection | T\& | Collection المراد تقطيعه. |
| range | const Range\& | النطاق الذي يحدد حدود الشريحة. |

### ReturnValue

عرض أو شريحة من Collection من الإزاحة الابتدائية المحسوبة والطول.

## انظر أيضًا

* Class [Range](../range/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
