---
title: "طريقة System::AsCast"
linktitle: "AsCast"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::AsCast. تُحوِّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل ''as''. تُستخدم للتحويل بين المصفوفات في C++."
type: docs
weight: 14900
url: /ar/cpp/system/ascast/
---
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم للتحويل بين المصفوفات.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Array, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل. تُعيد nullptr إذا لم يتوفر أي تحويل لأي عنصر في المصفوفة.

## انظر أيضًا

* Class [Array](../array/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم لحالة nullptr.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Null, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم لإلغاء تغليف السلسلة.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::UnboxingToString, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم لتغليف كائن عام.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Boxing, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم لتغليف كائن عام.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InterfaceBoxing, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم لتغليف كائن قابل للفراغ.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::NullableBoxing, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


إلغاء تغليف غير صالح إلى نوع غير كائن.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InvalidUnboxing, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

دائمًا يُعيد null.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. إلغاء تغليف غير صالح إلى نوع غير كائن.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InterfaceUnboxingToNullable, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

دائمًا يُعيد null.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم لإلغاء تغليف كائن إلى قابل للفراغ.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::UnboxingToNullable, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل. تُعيد قيمة فارغة قابلة للفراغ إذا لم يتوفر تحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم عندما يكون كل من المصدر والنتيجة مؤشرات ذكية (مع [SmartPtr<...>](../smartptr/) صريحة في نوع النتيجة).

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::PointerToPointer, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل. تُعيد nullptr إذا لم يتوفر تحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوّل النوع المصدر إلى نوع النتيجة باستخدام عملية التحويل 'as'. يُستخدم عندما يكون كل من المصدر والنتيجة مؤشرات ذكية.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Pointer, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل. تُعيد nullptr إذا لم يتوفر تحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوِّل نوع المصدر إلى نوع النتيجة باستخدام تحويل المشغل 'as'. يُستخدم لتحويل الكائن إلى استثناء.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::ObjectToException, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل. تُعيد nullptr إذا لم يتوفر تحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوِّل نوع المصدر إلى نوع النتيجة باستخدام تحويل المشغل 'as'. يُستخدم لأغلفة الاستثناء.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Exception, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل. تُعيد nullptr إذا لم يتوفر تحويل.

## انظر أيضًا

* Typedef [Exception](../exception/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوِّل نوع المصدر إلى نوع النتيجة باستخدام تحويل المشغل 'as'. يُستخدم عندما يكون نوع المصدر ونوع النتيجة متماثلين.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::None, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


يحوِّل نوع المصدر إلى نوع النتيجة باستخدام تحويل المشغل 'as'. يُستخدم عندما يكون هناك حاجة إلى تحويل بسيط يشبه المُنشئ.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Static, Result> System::AsCast(const Source &value)
```


| معامل | الوصف |
| --- | --- |
| المصدر | نوع المصدر. |
| النتيجة | نوع النتيجة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) للتحويل. |

### ReturnValue

نتيجة التحويل.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
