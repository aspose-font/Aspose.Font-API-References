---
title: "طريقة System::SmartPtr::Cast"
linktitle: "Cast"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::SmartPtr::Cast. تحول المؤشر إلى النوع المشتق باستخدام dynamic_cast في C++."
type: docs
weight: 400
url: /ar/cpp/system/smartptr/cast/
---
## SmartPtr::Cast() const method


يحوّل المؤشر إلى النوع المشتق باستخدام dynamic_cast.

```cpp
template<class Y,typename Check> std::enable_if_t<!Check::value &&!std::is_same<Y, T>::value &&!std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| معامل | الوصف |
| --- | --- |
| Y | نوع الهدف للكائن المشار إليه. |
| تحقق | علامات لإلقاء استثناء إذا لم يتوفر تحويل. |

### ReturnValue

مؤشر من نوع متغير يكون دائمًا في وضع المشاركة. يُعيد nullptr إذا لم تتوفر أي تحويل.

## انظر أيضًا

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


يحوّل المؤشر إلى النوع المشتق باستخدام dynamic_cast.

```cpp
template<class Y,typename Check> std::enable_if_t<Check::value &&!std::is_same<Y, T>::value &&!std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| معامل | الوصف |
| --- | --- |
| Y | نوع الهدف للكائن المشار إليه. |
| تحقق | علامات لإلقاء استثناء إذا لم يتوفر تحويل. |

### ReturnValue

مؤشر من نوع متغير يكون دائمًا في وضع المشاركة. يرمي InvalidCastException إذا لم تتوفر أي تحويل.

## انظر أيضًا

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


يحوّل المؤشر إلى النوع الأساسي باستخدام static_cast.

```cpp
template<class Y,typename Check> std::enable_if_t<!std::is_same<Y, T>::value &&std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| معامل | الوصف |
| --- | --- |
| Y | نوع الهدف للكائن المشار إليه. |
| تحقق | علامات لإلقاء استثناء إذا لم يتوفر تحويل. |

### ReturnValue

مؤشر من نوع متغير يكون دائمًا في وضع المشاركة.

## انظر أيضًا

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


يحوّل المؤشر إلى نوعه نفسه.

```cpp
template<class Y,typename Check> std::enable_if_t<std::is_same<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| معامل | الوصف |
| --- | --- |
| Y | نوع الهدف للكائن المشار إليه. |
| تحقق | علامات لإلقاء استثناء إذا لم يتوفر تحويل. |

### ReturnValue

مؤشر من نوع متغير يكون دائمًا في وضع المشاركة.

## انظر أيضًا

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
