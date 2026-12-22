---
title: "منشئ System::SmartPtr::SmartPtr"
linktitle: "SmartPtr"
second_title: "Aspose.Font لـ C++"
description: "منشئ System::SmartPtr::SmartPtr. يُنشئ SmartPtr يشارك معلومات الملكية مع القيمة الأولية للمتغير ptr، لكنه يحتفظ بمؤشر غير مرتبط وغير مُدار p في C++."
type: docs
weight: 100
url: /ar/cpp/system/smartptr/smartptr/
---
## SmartPtr::SmartPtr(const SmartPtr\<P\>\&, Pointee_ *, SmartPtrMode) constructor


ينشئ [SmartPtr](../) يشارك معلومات الملكية مع القيمة الأولية للمتغير ptr، لكنه يحتفظ بمؤشر غير مرتبط وغير مُدار p.

```cpp
template<typename P> System::SmartPtr<T>::SmartPtr(const SmartPtr<P> &ptr, Pointee_ *p, SmartPtrMode mode=SmartPtrMode::Shared)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| ptr | const SmartPtr\<P\>\& | مؤشر ذكي آخر لمشاركة الملكية من الملكية. |
| p | Pointee_ * | مؤشر إلى كائن لإدارته. |
| mode | SmartPtrMode | وضع المؤشر. |

## انظر أيضًا

* Typedef [Pointee_](../pointee_/)
* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(const SmartPtr\<Q\>\&, SmartPtrMode) constructor


ينشئ نسخة من كائن [SmartPtr](../). كلا المؤشرين يشيران إلى نفس الكائن بعد ذلك. يُجري تحويل النوع إذا كان مسموحًا.

```cpp
template<class Q,typename> System::SmartPtr<T>::SmartPtr(const SmartPtr<Q> &x, SmartPtrMode mode=SmartPtrMode::Shared)
```


| معامل | الوصف |
| --- | --- |
| Q | نوع الكائن الذي يشير إليه x. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | const SmartPtr\<Q\>\& | مؤشر للنسخ. |
| mode | SmartPtrMode | وضع المؤشر. |

## انظر أيضًا

* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(const SmartPtr_\&, SmartPtrMode) constructor


ينشئ نسخة من كائن [SmartPtr](../). كلا المؤشرين يشيران إلى نفس الكائن بعد ذلك.

```cpp
System::SmartPtr<T>::SmartPtr(const SmartPtr_ &ptr, SmartPtrMode mode=SmartPtrMode::Shared)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| ptr | const SmartPtr_\& | مؤشر للنسخ. |
| mode | SmartPtrMode | وضع المؤشر. |

## انظر أيضًا

* Typedef [SmartPtr_](../smartptr_/)
* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(const Y\&) constructor


يُهيئ مصفوفة فارغة. يُستخدم لترجمة بعض تراكيب كود C#.

```cpp
template<typename Y,typename> System::SmartPtr<T>::SmartPtr(const Y &)
```


| معامل | الوصف |
| --- | --- |
| Y | عنصر نائب من نوع EmptyArrayInitializer. |

## انظر أيضًا

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(Pointee_ *, SmartPtrMode) constructor


ينشئ [SmartPtr](../) يشير إلى الكائن المحدد، أو يحول المؤشر الخام إلى [SmartPtr](../).

```cpp
System::SmartPtr<T>::SmartPtr(Pointee_ *object, SmartPtrMode mode=SmartPtrMode::Shared)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| كائن | Pointee_ * | Pointee. |
| mode | SmartPtrMode | وضع المؤشر. |

## انظر أيضًا

* Typedef [Pointee_](../pointee_/)
* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(SmartPtr_\&&, SmartPtrMode) constructor


ينشئ نسخة من كائن [SmartPtr](../) عن طريق النقل.فعليًا، يبدل مؤشرين إذا كانا من نفس الوضع. قد يصبح x غير قابل للاستخدام بعد الاستدعاء.

```cpp
System::SmartPtr<T>::SmartPtr(SmartPtr_ &&x, SmartPtrMode mode=SmartPtrMode::Shared) noexcept
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| x | SmartPtr_\&& | مؤشر للنقل. |
| mode | SmartPtrMode | وضع المؤشر. |

## انظر أيضًا

* Typedef [SmartPtr_](../smartptr_/)
* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(SmartPtrMode) constructor


ينشئ كائن [SmartPtr](../) بالوضع المطلوب.

```cpp
System::SmartPtr<T>::SmartPtr(SmartPtrMode mode)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| mode | SmartPtrMode | وضع المؤشر. |

## انظر أيضًا

* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(std::nullptr_t, SmartPtrMode) constructor


ينشئ كائن [SmartPtr](../) مؤشره null بالوضع المطلوب.

```cpp
System::SmartPtr<T>::SmartPtr(std::nullptr_t=nullptr, SmartPtrMode mode=SmartPtrMode::Shared)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| mode | std::nullptr_t | وضع المؤشر. |

## انظر أيضًا

* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
